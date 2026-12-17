---
title: "Resource Cleanup"
weight: 7
chapter: false
pre: "<b>5.7. </b>"
---

#### Summary

Congratulations on completing the workshop on building the **AI CV Screening Portal** with a Pure Serverless architecture on AWS. Throughout this workshop, you configured and integrated GuardDuty Malware Protection, Amazon Textract, Amazon Bedrock, Step Functions, EventBridge Pipes, API Gateway (REST & WebSocket), CloudWatch, and AWS Amplify Hosting.

#### Resource Cleanup on AWS Console

To avoid unexpected charges and dependency errors during deletion, delete the resources in the following order:

1. **Delete the AWS Amplify App:**
   - Open **AWS Amplify Console**, select the deployed Frontend app -> **App settings** -> **General** -> click **Delete app**.

2. **Delete CloudFront Distribution and AWS WAF v2:**
   - Open **Amazon CloudFront Console**, select `ApiDistribution` -> click **Disable**, wait for the status to become **Disabled**, then click **Delete**.
   - Open **AWS WAF & Shield Console** (region `us-east-1`), select `cv-portal-dev-regional-web-acl` -> **Associated AWS resources** tab -> **Disassociate** from API Gateway, then delete the Web ACL.

3. **Delete API Gateway (REST and WebSocket):**
   - Open **Amazon API Gateway Console**, select the REST API and WebSocket API -> **Actions** -> **Delete**.

4. **Delete EventBridge Pipe, EventBridge Rule, and Step Functions:**
   - Open **Amazon EventBridge Console** -> **Pipes** -> delete `cv-portal-dev-cv-to-sfn-pipe`.
   - Select **Rules** -> delete `GuardDutyCleanScanRule`.
   - Open **AWS Step Functions Console** -> select `cv-portal-dev-ai-pipeline` -> click **Delete**.

5. **Delete Lambda Functions:**
   - Open **AWS Lambda Console**, select all created functions (API, Pipeline, Auth triggers, WebSocket, Worker) -> **Actions** -> **Delete**.

6. **Disable GuardDuty Malware Protection, Empty and Delete S3 Buckets:**
   - Open **Amazon GuardDuty Console** -> **Malware Protection for S3** -> select the plan for `QuarantineBucket` and click **Disable** / **Delete**.
   - Open **Amazon S3 Console**, select `QuarantineBucket` and `AuditTrailBucket` -> click **Empty** (delete all objects and previous versions), then click **Delete**.

7. **Delete DynamoDB, SQS, Cognito, CloudWatch, SNS, and KMS:**
   - **DynamoDB:** Select table `cv-portal-dev-main` -> click **Delete**.
   - **SQS:** Delete queues `CvQueue`, `CvDlq`, `CvAnalysisQueue`, `CvAnalysisDlq`, `NotificationQueue`, `NotificationDlq`.
   - **Cognito:** Select `cv-portal-dev-user-pool` -> **Delete user pool**.
   - **CloudWatch & SNS:** Delete Dashboard `cv-portal-dev-system-dashboard`, Alarms, Log Groups, and SNS Topic `cv-portal-dev-ops-alerts`.
   - **AWS KMS:** Open **Customer managed keys**, select `cv-portal-dev-kms-key` -> **Key actions** -> **Schedule key deletion**.
