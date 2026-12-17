---
title: "Dọn dẹp tài nguyên"
weight: 7
chapter: false
pre: "<b>5.7. </b>"
---

#### Tổng kết

Chúc mừng bạn đã hoàn thành bài workshop xây dựng nền tảng **AI CV Screening Portal** theo kiến trúc Pure Serverless trên AWS. Qua bài thực hành này, bạn đã thiết lập và tích hợp thành công GuardDuty Malware Protection, Amazon Textract, Amazon Bedrock, Step Functions, EventBridge Pipes, API Gateway (REST & WebSocket), CloudWatch và AWS Amplify Hosting.

#### Dọn dẹp tài nguyên trên AWS Console

Để tránh phát sinh chi phí ngoài ý muốn và tránh lỗi phụ thuộc khi xóa, thực hiện xóa lần lượt các tài nguyên theo đúng thứ tự sau:

1. **Xóa ứng dụng AWS Amplify:**
   - Mở **AWS Amplify Console**, chọn ứng dụng Frontend đã deploy -> **App settings** -> **General** -> nhấp **Delete app**.

2. **Xóa CloudFront Distribution và AWS WAF v2:**
   - Mở **Amazon CloudFront Console**, chọn `ApiDistribution` -> nhấp **Disable**, chờ trạng thái chuyển sang **Disabled** rồi nhấp **Delete**.
   - Mở **AWS WAF & Shield Console** (region `us-east-1`), chọn `cv-portal-dev-regional-web-acl` -> tab **Associated AWS resources** -> **Disassociate** khỏi API Gateway, sau đó xóa Web ACL.

3. **Xóa API Gateway (REST và WebSocket):**
   - Mở **Amazon API Gateway Console**, chọn lần lượt REST API và WebSocket API đã tạo -> **Actions** -> **Delete**.

4. **Xóa EventBridge Pipe, EventBridge Rule và Step Functions:**
   - Mở **Amazon EventBridge Console** -> **Pipes** -> xóa `cv-portal-dev-cv-to-sfn-pipe`.
   - Chọn **Rules** -> xóa `GuardDutyCleanScanRule`.
   - Mở **AWS Step Functions Console** -> chọn `cv-portal-dev-ai-pipeline` -> nhấp **Delete**.

5. **Xóa các Lambda Functions:**
   - Mở **AWS Lambda Console**, chọn các function đã tạo (nhóm API, Pipeline, Auth triggers, WebSocket, Worker) -> **Actions** -> **Delete**.

6. **Gỡ GuardDuty Malware Protection, làm rỗng và xóa S3 Buckets:**
   - Mở **Amazon GuardDuty Console** -> **Malware Protection for S3** -> chọn plan của `QuarantineBucket` và nhấp **Disable** / **Delete**.
   - Mở **Amazon S3 Console**, chọn lần lượt `QuarantineBucket` và `AuditTrailBucket` -> nhấp **Empty** (xóa toàn bộ object và các phiên bản cũ), sau đó nhấp **Delete**.

7. **Xóa DynamoDB, SQS, Cognito, CloudWatch, SNS và KMS:**
   - **DynamoDB:** Chọn bảng `cv-portal-dev-main` -> nhấp **Delete**.
   - **SQS:** Xóa các queue `CvQueue`, `CvDlq`, `CvAnalysisQueue`, `CvAnalysisDlq`, `NotificationQueue`, `NotificationDlq`.
   - **Cognito:** Chọn `cv-portal-dev-user-pool` -> **Delete user pool**.
   - **CloudWatch & SNS:** Xóa Dashboard `cv-portal-dev-system-dashboard`, các Alarms, Log Groups và SNS Topic `cv-portal-dev-ops-alerts`.
   - **AWS KMS:** Mở **Customer managed keys**, chọn `cv-portal-dev-kms-key` -> **Key actions** -> **Schedule key deletion**.
