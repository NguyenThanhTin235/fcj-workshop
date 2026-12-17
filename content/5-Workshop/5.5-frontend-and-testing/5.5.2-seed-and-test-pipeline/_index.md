---
title: "Seed Data and Test AI Pipeline"
weight: 2
chapter: false
pre: "<b>5.5.2. </b>"
---

#### Seed Sample Data

The project includes scripts to seed sample data into DynamoDB `MainTable`:

```bash
node scripts/seed-data.cjs
node scripts/seed-cms.cjs
```

Sample CV and JD files for testing are stored in `samples/cvs/` and `samples/jobs/`.

#### Test CV Submission and AI Scoring Flow

1. Sign in to the application with a **Candidate** account (or register a new account via Cognito).
2. Select a job posting and upload a sample CV file (under 5 MB).
3. Observe the processing flow:
   - The file is uploaded to `QuarantineBucket` via a Presigned URL.
   - GuardDuty scans for malware and emits a clean event through EventBridge -> `CvQueue` -> `CvQueueToSfnPipe`.
   - Step Functions `AiStateMachine` executes `resolve` -> `extract` (Textract) -> `score` (Bedrock) -> `persist` (DynamoDB) -> `send-email` (SES) sequentially.
4. Verify the scoring result displayed in the UI and the new record in DynamoDB `MainTable`.

![AWS Step Functions Execution Succeeded](/images/5-workshop/aws-stepfunctions-execution-succeeded.jpg)
