---
title: "Deploy AI Pipeline and WebSocket Stack"
weight: 1
chapter: false
pre: "<b>5.4.1. </b>"
---

#### Deployed Components (`infra/lib/stacks/ai-pipeline-stack.ts`)

The `cv-portal-dev-ai-pipeline` Stack connects events from `QuarantineBucket` to the asynchronous AI processing pipeline and real-time notifications:
- **Amazon EventBridge (`GuardDutyCleanScanRule`):** Listens for GuardDuty clean-scan events (`NO_THREATS_FOUND`) and routes them to `CvQueue`.
- **EventBridge Pipes (`CvQueueToSfnPipe`):** Connects `CvQueue` directly to `AiStateMachine` without an intermediate Lambda function.
- **AWS Step Functions (`AiStateMachine`):** Orchestrates 5 CV processing steps:
  1. `resolve` (`backend/functions/pipeline/resolve/index.ts`): Validates metadata and the S3 object.
  2. `extract` (`backend/functions/pipeline/extract/index.ts`): Calls **Amazon Textract** to extract text from the CV.
  3. `score` (`backend/functions/pipeline/score/index.ts`): Calls **Amazon Bedrock** (`us.anthropic.claude-haiku-4-5-20251001-v1:0`) to score JD compatibility and validates the output with Zod.
  4. `persist` (`backend/functions/pipeline/persist/index.ts`): Saves scoring results to DynamoDB `MainTable`.
  5. `send-email` (`backend/functions/pipeline/send-email/index.ts`): Sends notification emails via **Amazon SES**.
- **API Gateway WebSocket (`webSocketApi`, `webSocketStage`):** Manages connections (`connect`, `disconnect`, `notify`) to push processing status to the browser in real time.

#### Deployment Command

```bash
npx cdk deploy cv-portal-dev-ai-pipeline --require-approval never
```

![Amazon EventBridge Pipe cv-portal-dev-cv-to-sfn-pipe](/images/5-workshop/aws-eventbridge-pipe.png)
