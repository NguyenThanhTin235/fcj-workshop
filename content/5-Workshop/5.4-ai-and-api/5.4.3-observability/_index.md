---
title: "Set Up CloudWatch Dashboard, Alarms, and SNS"
weight: 3
chapter: false
pre: "<b>5.4.3. </b>"
---

#### 1. Create Amazon SNS Topic and Subscription

1. Open the **Amazon SNS Console** -> select **Topics** -> click **Create topic**.
2. Choose **Standard**, name it `cv-portal-dev-ops-alerts` -> click **Create topic**.
3. Click **Create subscription** -> Protocol: **Email** -> enter the alert recipient email address and confirm via email.

#### 2. Create Amazon CloudWatch Alarms

Open the **Amazon CloudWatch Console** -> **Alarms** -> **Create alarm** and create alarms pointing to SNS Topic `cv-portal-dev-ops-alerts`:
- **DLQ Messages Alarm:** Monitor `ApproximateNumberOfMessagesVisible` for `CvDlq` and `NotificationDlq` (> 0).
- **API 5xx Errors Alarm:** Monitor `5XXError` on API Gateway REST.
- **Step Functions Failed Alarm:** Monitor `ExecutionsFailed` on `AiStateMachine`.
- **Lambda Errors Alarm:** Monitor `Errors` across business and pipeline Lambdas.

#### 3. Create CloudWatch Dashboard (`SystemDashboard`)

1. Select **Dashboards** -> click **Create dashboard**, name it `cv-portal-dev-system-dashboard`.
2. Add chart widgets for API Gateway, Lambda, SQS/DLQ, Step Functions, and DynamoDB.

![CloudWatch System Dashboard](/images/5-workshop/aws-cloudwatch-dashboard.png)

#### 4. Create S3 AuditTrailBucket

1. Open the **Amazon S3 Console** and create bucket `cv-portal-dev-audit-trail-<account-id>` (with Block all public access enabled) to store CloudTrail audit logs.
