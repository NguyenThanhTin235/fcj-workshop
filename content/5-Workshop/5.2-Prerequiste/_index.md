---
title: "Prerequisites"
weight: 2
chapter: false
pre: "<b>5.2. </b>"
---

#### AWS Account and IAM Permissions

To configure all services on the AWS Management Console and deploy the Amplify Frontend, your AWS account requires:
- Administrative permissions (or equivalent IAM Policies) for: `IAM`, `KMS`, `S3`, `DynamoDB`, `SQS`, `Cognito`, `Lambda`, `API Gateway`, `CloudFront`, `WAFv2`, `Step Functions`, `EventBridge`, `EventBridge Pipes`, `GuardDuty`, `Textract`, `Bedrock`, `SES`, `SNS`, `CloudWatch`, `Amplify`.
- Workshop region: **US East (N. Virginia) `us-east-1`**.

#### Enable Amazon Bedrock Model Access

The system uses **Claude Haiku 4.5** (`us.anthropic.claude-haiku-4-5-20251001-v1:0`) for CV scoring.

1. Open the **Amazon Bedrock Console** in region `us-east-1`.
2. Select **Model access** (or **Model catalog**) in the left navigation pane.
3. Enable access for **Anthropic Claude Haiku 4.5** (`us.anthropic.claude-haiku-4-5-20251001-v1:0`).

![Amazon Bedrock Claude Haiku 4.5 Usage](/images/5-workshop/aws-bedrock-model-access.png)

#### Verify Amazon SES Identity

In the default SES Sandbox mode, Amazon SES only allows sending emails from and to verified addresses.

1. Open the **Amazon SES Console** in region `us-east-1`.
2. Go to **Verified identities** -> click **Create identity** -> select **Email address**.
3. Enter the email address used for sending notifications and confirm via the verification link sent to your inbox.

![Amazon SES Verified Identity](/images/5-workshop/aws-ses-verified-identity.png)

#### Prepare Local Source Code

To package Lambda source code and run data seeding / test scripts in later steps, ensure **Node.js** (v20.x recommended) is installed and build the backend project:

```bash
cd backend
npm install
npm run build
```
