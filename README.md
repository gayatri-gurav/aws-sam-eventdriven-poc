# AWS SAM Event-Driven Serverless Stock Trader POC

![AWS SAM](https://img.shields.io/badge/AWS-SAM-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![AWS Step Functions](https://img.shields.io/badge/AWS-Step%20Functions-E7157B?style=for-the-badge&logo=amazonaws&logoColor=white)
![AWS Lambda](https://img.shields.io/badge/AWS-Lambda-FF9900?style=for-the-badge&logo=awslambda&logoColor=white)
![Amazon DynamoDB](https://img.shields.io/badge/Amazon-DynamoDB-4053D6?style=for-the-badge&logo=amazondynamodb&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

A production-style **event-driven serverless application** built with **AWS Serverless Application Model (AWS SAM)**, **AWS Step Functions**, **AWS Lambda (Python 3.12)**, **Amazon EventBridge**, and **Amazon DynamoDB** — complete with **AWS X-Ray tracing**, **structured JSON logging**, **CloudWatch Application Insights**, **automated unit & integration tests**, and a **2-stage GitHub Actions CI/CD pipeline** (`dev/testing` -> `prod`) with ephemeral feature-branch environments.

---

## Table of Contents

- [What This Project Is About](#what-this-project-is-about)
- [Architecture Overview](#architecture-overview)
- [State Machine Workflow & Data Flow](#state-machine-workflow--data-flow)
- [2-Stage CI/CD Pipeline Architecture](#2-stage-cicd-pipeline-architecture)
- [AWS Resources & Security](#aws-resources--security)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Local Setup & Development](#local-setup--development)
- [Testing (Unit & Integration)](#testing-unit--integration)
- [Manual Deployment](#manual-deployment)
- [CI/CD Pipeline Setup (GitHub Actions)](#cicd-pipeline-setup-github-actions)
- [Running & Monitoring the Workflow](#running--monitoring-the-workflow)
- [Cleanup](#cleanup)

---

## What This Project Is About

This POC demonstrates how to design, orchestrate, test, and continuously deploy an **event-driven serverless workflow** on AWS using Infrastructure as Code (IaC):

1. **Scheduled Event-Driven Execution:** An Amazon EventBridge schedule rule (`rate(1 hour)`) triggers an AWS Step Functions state machine (disabled by default in `template.yaml` to avoid unintended AWS charges).
2. **Serverless Orchestration with Built-In Resilience:** AWS Step Functions coordinates three Python 3.12 Lambda microservices (`StockCheckerFunction`, `StockBuyerFunction`, `StockSellerFunction`) with automatic exponential backoff retries and conditional branching.
3. **Direct AWS Service Integration (Functionless Persistence):** Instead of invoking a fourth Lambda function just to write to a database, Step Functions writes the final trade record directly to Amazon DynamoDB via the native `dynamodb:putItem` SDK integration.
4. **Built-In Observability:** Every Lambda function has **AWS X-Ray active tracing** and **structured JSON logging** enabled globally, paired with an **AWS CloudWatch Application Insights** resource group.
5. **Automated 2-Stage CI/CD with IAM Role Assumption:** Pushing to `main` builds once in a Lambda-compatible container, packages versioned artifacts for Testing and Production, assumes dedicated IAM pipeline/CloudFormation execution roles via STS, and deploys progressively across `stock-poc-stack` and `stock-poc-stack-prod`. Feature branches (`feature*`) automatically spin up isolated stacks and tear them down when deleted.

---

## Architecture Overview

```mermaid
flowchart TB
    subgraph Trigger["Event Trigger"]
        EB["Amazon EventBridge Schedule<br/>rate(1 hour) | disabled by default"]
    end

    subgraph Orchestration["AWS Step Functions — StockTradingStateMachine"]
        direction TB
        S1["1. Check Stock Value<br/>Task + Retry"]
        C1{"2. Buy or Sell?<br/>stock_price <= 50"}
        S2A["3a. Buy Stock<br/>Task + Retry"]
        S2B["3b. Sell Stock<br/>Task + Retry"]
        S3["4. Record Transaction<br/>Direct DynamoDB PutItem + Retry"]

        S1 --> C1
        C1 -- "price <= 50" --> S2A
        C1 -- "price > 50" --> S2B
        S2A --> S3
        S2B --> S3
    end

    subgraph Compute["AWS Lambda Functions (Python 3.12 | x86_64)"]
        L1["StockCheckerFunction<br/>Returns mock price (0-100)"]
        L2["StockBuyerFunction<br/>Generates buy tx (qty 1-10)"]
        L3["StockSellerFunction<br/>Generates sell tx (qty 1-10)"]
    end

    subgraph Storage["Data Persistence"]
        DDB[("Amazon DynamoDB<br/>TransactionTable<br/>PK: Id (String)")]
    end

    subgraph Observability["Observability & Monitoring"]
        XRAY["AWS X-Ray<br/>Active Tracing"]
        CW["CloudWatch Logs<br/>Structured JSON"]
        AI["Application Insights<br/>& Resource Group"]
    end

    EB -- "Triggers Execution" --> S1
    S1 -. "Invokes" .-> L1
    S2A -. "Invokes" .-> L2
    S2B -. "Invokes" .-> L3
    S3 -- "Native SDK PutItem" --> DDB

    L1 -. "Traces & Logs" .-> XRAY
    L2 -. "Traces & Logs" .-> CW
    L3 -. "Monitored by" .-> AI
```

---

## State Machine Workflow & Data Flow

The workflow is defined in Amazon States Language (ASL) inside [`statemachine/stock_trader.asl.json`](statemachine/stock_trader.asl.json).

```mermaid
sequenceDiagram
    autonumber
    participant EB as EventBridge / Manual Trigger
    participant SFN as Step Functions (StockTradingStateMachine)
    participant Checker as StockCheckerFunction
    participant Trader as StockBuyer / StockSeller
    participant DDB as DynamoDB (TransactionTable)

    EB->>SFN: StartExecution ({})
    SFN->>Checker: Invoke Lambda
    Checker-->>SFN: { "stock_price": 42 }

    Note over SFN: Choice State: Is stock_price <= 50?

    alt stock_price <= 50
        SFN->>Trader: Invoke StockBuyerFunction ({ "stock_price": 42 })
        Trader-->>SFN: { "id", "type": "buy", "price": "42", "qty": "7", "timestamp" }
    else stock_price > 50
        SFN->>Trader: Invoke StockSellerFunction ({ "stock_price": 78 })
        Trader-->>SFN: { "id", "type": "sell", "price": "78", "qty": "3", "timestamp" }
    end

    SFN->>DDB: Direct dynamodb:putItem (Id, Type, Price, Quantity, Timestamp)
    DDB-->>SFN: 200 OK (Execution SUCCEEDED)
```

### Retry & Fault-Tolerance Configuration

Every task in the state machine has tailored retry logic for `States.TaskFailed`:

| State | Target | Interval | Max Attempts | Backoff Rate |
| :--- | :--- | :---: | :---: | :---: |
| **Check Stock Value** | `StockCheckerFunction` | `15s` | `5` | `1.5x` |
| **Buy Stock** | `StockBuyerFunction` | `2s` | `3` | `1.0x` |
| **Sell Stock** | `StockSellerFunction` | `2s` | `3` | `1.0x` |
| **Record Transaction** | `DynamoDB PutItem` | `20s` | `5` | `10.0x` |

### DynamoDB Item Schema (`TransactionTable`)

| Attribute | DynamoDB Type | Example Value | Description |
| :--- | :---: | :--- | :--- |
| `Id` *(Partition Key)* | `S` (String) | `"9f1c2d3e-..."` | Unique UUID v4 transaction identifier |
| `Type` | `S` (String) | `"buy"` or `"sell"` | Trade action determined by the Choice state |
| `Price` | `N` (Number) | `"42"` | Mocked share price (`0`–`100`) |
| `Quantity` | `N` (Number) | `"7"` | Mocked share quantity (`1`–`10`) |
| `Timestamp` | `S` (String) | `"2026-12-08T21:00:00.123456"` | ISO-8601 UTC/local execution timestamp |

---

## 2-Stage CI/CD Pipeline Architecture

The repository includes an automated GitHub Actions pipeline defined in [`.github/workflows/pipeline.yaml`](.github/workflows/pipeline.yaml), bootstrapped with `sam pipeline`.

```mermaid
flowchart LR
    subgraph FeatureFlow["Feature Branch Lifecycle (feature*)"]
        FP["Push feature*"] --> FT["test"]
        FT --> FD["build-and-deploy-feature<br/>Ephemeral Stack"]
        FDEL["Delete feature*"] --> FCLN["delete-feature<br/>sam delete"]
    end

    subgraph MainFlow["Production Release Pipeline (main)"]
        MP["Push main"] --> MT["1. test"]
        MT --> BP["2. build-and-package<br/>sam build --use-container<br/>Package to Testing & Prod S3"]
        BP --> DT["3. deploy-testing<br/>Stack: stock-poc-stack"]
        DT --> IT["4. integration-test"]
        IT --> DP["5. deploy-prod<br/>Stack: stock-poc-stack-prod"]
    end
```

### How Security & Role Separation Work in CI/CD

- **Short-Lived STS Credentials:** GitHub Actions uses `aws-actions/configure-aws-credentials@v4` to assume dedicated stage-specific **Pipeline Execution Roles** (`role-session-name`, 1-hour duration).
- **Scoped CloudFormation Roles:** Each `sam deploy` passes a dedicated `--role-arn` (`CloudFormationExecutionRole`) so CloudFormation provisions stack resources under least-privilege boundaries.
- **Build Once, Deploy Everywhere:** `build-and-package` compiles dependencies once inside a SAM container image and uploads immutable packaged templates (`packaged-testing.yaml` and `packaged-prod.yaml`) as workflow artifacts.

---

## AWS Resources & Security

All infrastructure is declared in [`template.yaml`](template.yaml):

| Logical ID | AWS Resource Type | Purpose & Least-Privilege Details |
| :--- | :--- | :--- |
| `StockTradingStateMachine` | `AWS::Serverless::StateMachine` | Orchestrates stock check -> decision -> trade -> DynamoDB write. Scoped with `LambdaInvokePolicy` (3 functions) and `DynamoDBWritePolicy` (`TransactionTable`). |
| `HourlyTradingSchedule` | EventBridge `Schedule` *(implicit)* | Triggers `StockTradingStateMachine` every `rate(1 hour)`. **`Enabled: false`** by default for cost safety. |
| `StockCheckerFunction` | `AWS::Serverless::Function` | Python 3.12 (`x86_64`), X-Ray `Active`, JSON logs. Returns `{"stock_price": 0..100}`. |
| `StockBuyerFunction` | `AWS::Serverless::Function` | Python 3.12 (`x86_64`), X-Ray `Active`, JSON logs. Mocks a `buy` order (`qty: 1..10`). |
| `StockSellerFunction` | `AWS::Serverless::Function` | Python 3.12 (`x86_64`), X-Ray `Active`, JSON logs. Mocks a `sell` order (`qty: 1..10`). |
| `TransactionTable` | `AWS::Serverless::SimpleTable` | DynamoDB table (`Id: String`, `1 RCU / 1 WCU`) storing executed trade transactions. |
| `ApplicationResourceGroup` | `AWS::ResourceGroups::Group` | Groups all CloudFormation stack resources for unified monitoring. |
| `ApplicationInsightsMonitoring` | `AWS::ApplicationInsights::Application` | Automated CloudWatch Application Insights telemetry (`AutoConfigurationEnabled: true`). |

---

## Project Structure

```text
.
├── .aws-sam/
│   └── pipeline/
│       └── pipelineconfig.toml       # Bootstrapped dev & prod SAM pipeline parameters
├── .github/
│   └── workflows/
│       └── pipeline.yaml             # 2-stage GitHub Actions CI/CD workflow
├── functions/
│   ├── stock_checker/
│   │   ├── app.py                    # Lambda: generates mock stock price (0-100)
│   │   └── requirements.txt
│   ├── stock_buyer/
│   │   ├── app.py                    # Lambda: executes mock buy transaction
│   │   └── requirements.txt
│   └── stock_seller/
│       ├── app.py                    # Lambda: executes mock sell transaction
│       └── requirements.txt
├── statemachine/
│   └── stock_trader.asl.json         # Step Functions ASL workflow definition
├── tests/
│   ├── unit/
│   │   ├── test_checker.py           # Unit tests for StockCheckerFunction
│   │   ├── test_buyer.py             # Unit tests for StockBuyerFunction
│   │   └── test_seller.py            # Unit tests for StockSellerFunction
│   ├── integration/
│   │   └── test_state_machine.py     # End-to-end Step Functions + DynamoDB test
│   └── requirements.txt              # Test dependencies (pytest, pytest-mock, boto3)
├── samconfig.toml                    # AWS SAM CLI build/validate/deploy defaults
├── template.yaml                     # AWS SAM Infrastructure-as-Code template
└── README.md
```

---

## Prerequisites

Before running or deploying this project, make sure you have:

| Tool | Requirement | Install Guide |
| :--- | :--- | :--- |
| **AWS Account & IAM Credentials** | Permissions to deploy SAM/CloudFormation stacks | [AWS CLI Configuration](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html) |
| **AWS CLI v2** | `aws --version` | [Install AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) |
| **AWS SAM CLI** | `sam --version` | [Install AWS SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html) |
| **Python 3.12** | Matches Lambda runtime (`python3.12`) | [Download Python](https://www.python.org/downloads/) |
| **Docker** | Required for `sam build --use-container` | [Install Docker](https://docs.docker.com/get-docker/) |

---

## Local Setup & Development

### 1. Clone the Repository

```bash
git clone https://github.com/gayatri-gurav/aws-sam-eventdriven-poc.git
cd aws-sam-eventdriven-poc
```

### 2. Validate the SAM Template

```bash
sam validate --lint
```

### 3. Build Locally (Containerized for Lambda Parity)

```bash
sam build --use-container
```

> This installs each function's dependencies inside an Amazon Linux container matching AWS Lambda (`python3.12`) and outputs artifacts into `.aws-sam/build/`.

---

## Testing (Unit & Integration)

### Install Test Dependencies

```bash
pip install -r tests/requirements.txt
```

### Run Unit Tests

Unit tests validate all three Lambda handlers locally without needing AWS connectivity:

```bash
python -m pytest tests/unit -v
```

### Run End-to-End Integration Tests

The integration test in [`tests/integration/test_state_machine.py`](tests/integration/test_state_machine.py) discovers the deployed `StockTradingStateMachine` and `TransactionTable` from CloudFormation, triggers a live execution, verifies the DynamoDB item matches the execution payload, and cleans up the test record afterward.

**Bash / macOS / Linux:**
```bash
AWS_SAM_STACK_NAME="stock-poc-stack" python -m pytest tests/integration -v
```

**Windows PowerShell:**
```powershell
$env:AWS_SAM_STACK_NAME="stock-poc-stack"
python -m pytest tests/integration -v
```

---

## Manual Deployment

To deploy directly from your workstation:

```bash
sam build --use-container
sam deploy --guided
```

During the guided prompt:
- **Stack Name:** e.g. `stock-poc-stack`
- **AWS Region:** e.g. `us-east-1`
- **Allow SAM CLI IAM role creation:** `Y` (`CAPABILITY_IAM` is required for the Step Functions and Lambda IAM roles)

For subsequent deploys using the saved settings in [`samconfig.toml`](samconfig.toml):

```bash
sam build --use-container
sam deploy --resolve-s3
```

> **Note:** `resolve_s3` is intentionally omitted from `[default.deploy.parameters]` and `[default.package.parameters]` in [`samconfig.toml`](samconfig.toml), and `confirm_changeset` is set to `false`, so automated CI/CD deploys using `--s3-bucket` do not conflict or block on interactive prompts.

---

## CI/CD Pipeline Setup (GitHub Actions)

If you are setting up this pipeline in your own AWS account and GitHub repository:

### 1. Bootstrap AWS Pipeline Resources (Testing & Production)

Run `sam pipeline bootstrap` once per stage to provision the IAM Pipeline User, Pipeline Execution Roles, CloudFormation Execution Roles, and S3 Artifact Buckets:

```bash
# Stage 1: dev / testing
sam pipeline bootstrap --stage dev

# Stage 2: prod
sam pipeline bootstrap --stage prod
```

### 2. Configure GitHub Repository Secrets

In your GitHub repository, go to **Settings -> Secrets and variables -> Actions -> New repository secret** and add the IAM pipeline user credentials generated during bootstrap:

| Secret Name | Description |
| :--- | :--- |
| `AWS_ACCESS_KEY_ID` | Access Key ID for the SAM-managed Pipeline IAM user |
| `AWS_SECRET_ACCESS_KEY` | Secret Access Key for the SAM-managed Pipeline IAM user |

### 3. Update Role ARNs & Bucket Names in Workflow

Update the `env:` block at the top of [`.github/workflows/pipeline.yaml`](.github/workflows/pipeline.yaml) with your bootstrapped `TESTING_*` and `PROD_*` role ARNs and S3 bucket names.

### 4. (Optional) Add Manual Approval Gate for Production

In GitHub (**Settings -> Environments**), create a `production` environment with **Required reviewers**, then uncomment `environment: production` under the `deploy-prod` job in [`.github/workflows/pipeline.yaml`](.github/workflows/pipeline.yaml).

### 5. Trigger the Pipeline

- Push to **`main`** -> automatically runs `test` -> `build-and-package` -> `deploy-testing` -> `integration-test` -> `deploy-prod`.
- Push to **`feature/<name>`** -> deploys an isolated stack for that branch. Deleting the branch automatically triggers `delete-feature` to tear down the stack.

---

## Running & Monitoring the Workflow

### Trigger a Manual Execution via AWS CLI

Get the State Machine ARN from the stack outputs and start an execution:

```bash
# Retrieve the State Machine ARN
aws cloudformation describe-stacks \
  --stack-name stock-poc-stack \
  --query "Stacks[0].Outputs[?OutputKey=='StockTradingStateMachineArn'].OutputValue" \
  --output text

# Start an execution
aws stepfunctions start-execution \
  --state-machine-arn "<STATE_MACHINE_ARN>" \
  --input "{}"
```

### Enable the Hourly Schedule (Optional)

By default, `HourlyTradingSchedule` in [`template.yaml`](template.yaml) has `Enabled: false`. To enable automatic hourly runs, change `Enabled: true` and redeploy.

### Tail Live Lambda Logs

```bash
sam logs -n StockCheckerFunction --stack-name stock-poc-stack --tail
sam logs -n StockBuyerFunction --stack-name stock-poc-stack --tail
sam logs -n StockSellerFunction --stack-name stock-poc-stack --tail
```

### Inspect Traces & Insights in AWS Console

- **Step Functions Console:** Open `StockTradingStateMachine` to view the visual execution graph, state inputs/outputs, and execution history.
- **CloudWatch X-Ray Traces:** View end-to-end latency maps across Lambda invocations.
- **DynamoDB Console:** Explore `TransactionTable` items to inspect recorded `buy` and `sell` transactions.

---

## Cleanup

To remove deployed AWS resources and avoid ongoing charges:

```bash
# Delete testing stack
sam delete --stack-name stock-poc-stack --region us-east-1

# Delete production stack
sam delete --stack-name stock-poc-stack-prod --region us-east-1
```

---

## Helpful References

- [AWS SAM Developer Guide](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html)
- [AWS Step Functions Developer Guide](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html)
- [AWS SAM Pipelines Documentation](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-pipeline-init.html)
