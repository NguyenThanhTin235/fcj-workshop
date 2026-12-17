---
title: "Triển khai Observability Stack"
weight: 3
chapter: false
pre: "<b>5.4.3. </b>"
---

#### Thành phần triển khai (`infra/lib/stacks/observability-stack.ts`)

Stack `cv-portal-dev-observability` thiết lập hệ thống giám sát tập trung và cảnh báo sự cố:
- **Amazon CloudWatch Dashboard (`SystemDashboard`):** Tổng hợp biểu đồ metrics của API Gateway, các Lambda Functions, SQS/DLQ (`CvQueue`, `CvDlq`, `NotificationQueue`, `NotificationDlq`), Step Functions `AiStateMachine` và DynamoDB `MainTable`.
- **Amazon CloudWatch Alarms:**
  - `DlqMessagesAlarm` và `NotificationDlqMessagesAlarm`: Cảnh báo khi có message rơi vào DLQ.
  - `Api5xxErrorsAlarm`: Cảnh báo lỗi 5xx từ API Gateway.
  - `AggregateLambdaErrorsAlarm`: Cảnh báo tổng hợp lỗi từ các Lambda.
  - `SfnExecutionsFailedAlarm`: Cảnh báo khi Step Functions thực thi thất bại.
- **Amazon SNS (`OpsAlertTopic`):** Kênh gửi email cảnh báo tới `OPS_ALERT_EMAIL` khi Alarm kích hoạt.
- **Amazon S3 (`AuditTrailBucket`):** Bucket lưu trữ log kiểm toán (CloudTrail).

#### Lệnh triển khai

```bash
npx cdk deploy cv-portal-dev-observability --require-approval never
```

#### Kiểm tra CloudWatch Dashboard

![CloudWatch System Dashboard](/images/5-workshop/aws-cloudwatch-dashboard.png)
