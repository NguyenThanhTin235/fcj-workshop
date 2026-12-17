---
title: "Deploy Observability Stack"
weight: 3
chapter: false
pre: "<b>5.4.3. </b>"
---

#### Deployed Components (`infra/lib/stacks/observability-stack.ts`)

The `cv-portal-dev-observability` Stack sets up centralized monitoring and incident alerting:
- **Amazon CloudWatch Dashboard (`SystemDashboard`):** Aggregates metrics for API Gateway, Lambda Functions, SQS/DLQ (`CvQueue`, `CvDlq`, `NotificationQueue`, `NotificationDlq`), Step Functions `AiStateMachine`, and DynamoDB `MainTable`.
- **Amazon CloudWatch Alarms:**
  - `DlqMessagesAlarm` and `NotificationDlqMessagesAlarm`: Alert when messages land in a DLQ.
  - `Api5xxErrorsAlarm`: Alerts on 5xx errors from API Gateway.
  - `AggregateLambdaErrorsAlarm`: Alerts on aggregated errors across Lambda functions.
  - `SfnExecutionsFailedAlarm`: Alerts when Step Functions executions fail.
- **Amazon SNS (`OpsAlertTopic`):** Sends alert emails to `OPS_ALERT_EMAIL` when an Alarm triggers.
- **Amazon S3 (`AuditTrailBucket`):** Stores CloudTrail audit logs.

#### Deployment Command

```bash
npx cdk deploy cv-portal-dev-observability --require-approval never
```

#### Verify CloudWatch Dashboard

![CloudWatch System Dashboard](/images/5-workshop/aws-cloudwatch-dashboard.png)
