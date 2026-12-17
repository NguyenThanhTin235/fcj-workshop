---
title: "Resource Cleanup"
weight: 7
chapter: false
pre: "<b>5.7. </b>"
---

#### Summary

Congratulations on completing the workshop on building the **AI CV Screening Portal** with a Pure Serverless architecture on AWS. Throughout this workshop, you deployed 5 AWS CDK v2 Stacks and integrated GuardDuty Malware Protection, Amazon Textract, Amazon Bedrock, Step Functions, API Gateway (REST & WebSocket), CloudWatch, and AWS Amplify Hosting.

#### Resource Cleanup Order

To avoid unexpected charges and CloudFormation Stack dependency errors, follow this order:

1. **Empty the S3 Buckets:**
   - Open **Amazon S3 Console**, select `QuarantineBucket` and `AuditTrailBucket`.
   - Choose **Empty** to delete all objects (including previous versions if versioning is enabled).

2. **Delete the AWS Amplify App:**
   - Open **AWS Amplify Console**, select the deployed Frontend app -> **App settings** -> **General** -> **Delete app**.

3. **Destroy the 5 AWS CDK Stacks:**
   From the `infra/` directory, run:

```bash
npx cdk destroy --all --force
```

4. **Note for the `prod` Environment:**
   - In `infra/config/environment.ts`, if you deployed with `STAGE=prod`, `removalPolicy` is set to `RemovalPolicy.RETAIN`. In that case, `MainTable` (DynamoDB) and the S3 Buckets are not automatically deleted by `cdk destroy` and must be removed manually in the AWS Console.

5. **Verify on AWS Console:**
   - Confirm in **CloudFormation** that no `cv-portal-<stage>-*` Stacks remain.
   - Verify that **CloudWatch Log Groups** and **GuardDuty Malware Protection** have been completely removed.
