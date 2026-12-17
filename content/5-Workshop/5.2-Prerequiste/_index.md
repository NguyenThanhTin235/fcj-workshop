---
title: "Prerequisites"
weight: 2
chapter: false
pre: "<b>5.2. </b>"
---

#### AWS Account and IAM Permissions

To deploy all 5 AWS CDK Stacks and the Amplify Frontend, your AWS account requires:
- Administrative permissions (or equivalent IAM Policies) for: `CloudFormation`, `IAM`, `KMS`, `S3`, `DynamoDB`, `SQS`, `Cognito`, `Lambda`, `API Gateway`, `CloudFront`, `WAFv2`, `Step Functions`, `EventBridge`, `EventBridge Pipes`, `GuardDuty`, `Textract`, `Bedrock`, `SES`, `SNS`, `CloudWatch`, `Amplify`.
- Default deployment region: `us-east-1`.

#### Enable Amazon Bedrock Model Access

The system uses **Claude Haiku 4.5** (`us.anthropic.claude-haiku-4-5-20251001-v1:0`) in `backend/shared/ai/bedrock-client.ts` for CV scoring.

1. Open the **Amazon Bedrock Console** in region `us-east-1`.
2. Select **Model access** in the left navigation pane.
3. Enable access for **Anthropic Claude Haiku 4.5** (`us.anthropic.claude-haiku-4-5-20251001-v1:0`).

![Amazon Bedrock Claude Haiku 4.5 Usage](/images/5-workshop/aws-bedrock-model-access.png)

#### Verify Amazon SES Identity

In the default SES Sandbox mode, Amazon SES only allows sending emails from and to verified addresses.

1. Open the **Amazon SES Console** in region `us-east-1`.
2. Go to **Verified identities** -> **Create identity** -> select **Email address**.
3. Enter the email to use as `SES_SENDER_EMAIL` and confirm via the verification link sent to your inbox.

![Amazon SES Verified Identity](/images/5-workshop/aws-ses-verified-identity.png)

#### Local Tooling Setup

Ensure the following tools are installed on your machine:
- **Node.js** (v20.x recommended) and `npm`
- **AWS CLI v2** configured with credentials (`aws configure`)
- **AWS CDK v2**:

```bash
npm install -g aws-cdk
cdk --version
```

#### Environment Variables and CDK Bootstrap

1. Create or verify `.env.local` at the project root (`D:\AWS\workshop\.env.local`) with the key parameters:
   - `STAGE=dev`
   - `AWS_REGION=us-east-1`
   - `SES_SENDER_EMAIL=<verified-email>`
   - `OPS_ALERT_EMAIL=<alert-recipient-email>`
   - `ENABLE_WAF=true` (if you want WAF enabled in dev)

2. Install dependencies and bootstrap CDK:

```bash
cd infra
npm install
npx cdk bootstrap
```
