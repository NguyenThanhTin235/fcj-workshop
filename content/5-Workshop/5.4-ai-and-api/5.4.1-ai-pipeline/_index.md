---
title: "Set Up AI Pipeline and WebSocket API"
weight: 1
chapter: false
pre: "<b>5.4.1. </b>"
---

#### 1. Create 5 Lambda Functions for the AI Pipeline

Open the **AWS Lambda Console** (region `us-east-1`) and create 5 Node.js 20.x functions from `backend/functions/pipeline/`:
1. `resolve` (`backend/functions/pipeline/resolve/index.ts`): Grant read permissions for S3 `QuarantineBucket` and DynamoDB `MainTable`.
2. `extract` (`backend/functions/pipeline/extract/index.ts`): Grant permissions to call **Amazon Textract** (`textract:StartDocumentTextDetection`, `textract:GetDocumentTextDetection`) and read/write S3.
3. `score` (`backend/functions/pipeline/score/index.ts`): Grant permissions to call **Amazon Bedrock** (`bedrock:InvokeModel` with model `us.anthropic.claude-haiku-4-5-20251001-v1:0`).
4. `persist` (`backend/functions/pipeline/persist/index.ts`): Grant write permissions to DynamoDB `MainTable`.
5. `send-email` (`backend/functions/pipeline/send-email/index.ts`): Grant permissions to call **Amazon SES** (`ses:SendEmail`).

#### 2. Create AWS Step Functions (`AiStateMachine`)

1. Open the **AWS Step Functions Console** -> select **State machines** -> click **Create state machine**.
2. Choose **Write your workflow in code** (Standard workflow) and name it `cv-portal-dev-ai-pipeline`.
3. Define the sequential flow invoking the 5 Lambdas: `ResolveAndLock` -> `CheckSkipOrRescore` -> `MarkScoring` -> `NotifyScoring` -> `BedrockScore` -> `PersistResult` -> `NotifyCompleted` -> `SendEmailNotification` -> `ScreeningCompleted`.
4. Enable logging to a CloudWatch Log Group and click **Create state machine**.

#### 3. Create EventBridge Rule and EventBridge Pipe

1. **EventBridge Rule (`GuardDutyCleanScanRule`):**
   - Open the **Amazon EventBridge Console** -> **Rules** -> **Create rule**.
   - Configure the Event pattern to match `GuardDuty Malware Protection Object Scan Result` with status `NO_THREATS_FOUND` from `QuarantineBucket`.
   - Set the Target to SQS queue `cv-portal-dev-cv-queue`.
2. **EventBridge Pipe (`cv-portal-dev-cv-to-sfn-pipe`):**
   - Select **Pipes** in the left menu -> click **Create pipe**.
   - Name it `cv-portal-dev-cv-to-sfn-pipe`.
   - Set **Source** to SQS `cv-portal-dev-cv-queue` and **Target** to Step Functions `cv-portal-dev-ai-pipeline` -> click **Create pipe**.

![Amazon EventBridge Pipe cv-portal-dev-cv-to-sfn-pipe](/images/5-workshop/aws-eventbridge-pipe.png)

#### 4. Create API Gateway WebSocket

1. Open the **Amazon API Gateway Console** -> **Create API** -> select **WebSocket API**.
2. Create 3 Lambda functions from `backend/functions/ws/` (`connect`, `disconnect`, `notify`) and attach them to the `$connect`, `$disconnect`, and `notify` routes.
3. Deploy the API to stage `dev` and save the WebSocket URL.
