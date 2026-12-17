---
title: "Thiết lập CloudWatch Dashboard, Alarms và SNS"
weight: 3
chapter: false
pre: "<b>5.4.3. </b>"
---

#### 1. Tạo Amazon SNS Topic và Subscription

1. Mở **Amazon SNS Console** -> chọn **Topics** -> nhấp **Create topic**.
2. Chọn **Standard**, đặt tên `cv-portal-dev-ops-alerts` -> nhấp **Create topic**.
3. Chọn **Create subscription** -> Protocol: **Email** -> nhập địa chỉ email nhận cảnh báo và xác nhận qua email.

#### 2. Tạo Amazon CloudWatch Alarms

Mở **Amazon CloudWatch Console** -> **Alarms** -> **Create alarm** và tạo các cảnh báo trỏ tới SNS Topic `cv-portal-dev-ops-alerts`:
- **DLQ Messages Alarm:** Theo dõi metric `ApproximateNumberOfMessagesVisible` của `CvDlq` và `NotificationDlq` (> 0).
- **API 5xx Errors Alarm:** Theo dõi metric `5XXError` của API Gateway REST.
- **Step Functions Failed Alarm:** Theo dõi metric `ExecutionsFailed` của `AiStateMachine`.
- **Lambda Errors Alarm:** Theo dõi metric `Errors` của các Lambda nghiệp vụ và pipeline.

#### 3. Tạo CloudWatch Dashboard (`SystemDashboard`)

1. Chọn **Dashboards** -> nhấp **Create dashboard**, đặt tên `cv-portal-dev-system-dashboard`.
2. Thêm các widget biểu đồ cho API Gateway, Lambda, SQS/DLQ, Step Functions và DynamoDB.

![CloudWatch System Dashboard](/images/5-workshop/aws-cloudwatch-dashboard.png)

#### 4. Tạo S3 AuditTrailBucket

1. Mở **Amazon S3 Console**, tạo bucket `cv-portal-dev-audit-trail-<account-id>` (bật Block all public access) để lưu trữ log kiểm toán CloudTrail.
