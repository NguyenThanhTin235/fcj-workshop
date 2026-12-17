---
title: "Các bước chuẩn bị"
weight: 2
chapter: false
pre: "<b>5.2. </b>"
---

#### Yêu cầu tài khoản và quyền IAM

Để thiết lập toàn bộ dịch vụ trên AWS Management Console và triển khai Frontend Amplify, tài khoản AWS của bạn cần:
- Quyền quản trị (hoặc IAM Policy tương đương) đối với: `IAM`, `KMS`, `S3`, `DynamoDB`, `SQS`, `Cognito`, `Lambda`, `API Gateway`, `CloudFront`, `WAFv2`, `Step Functions`, `EventBridge`, `EventBridge Pipes`, `GuardDuty`, `Textract`, `Bedrock`, `SES`, `SNS`, `CloudWatch`, `Amplify`.
- Region thực hành: **US East (N. Virginia) `us-east-1`**.

#### Kích hoạt Amazon Bedrock Model Access

Hệ thống sử dụng model **Claude Haiku 4.5** (`us.anthropic.claude-haiku-4-5-20251001-v1:0`) để chấm điểm CV.

1. Mở **Amazon Bedrock Console** tại region `us-east-1`.
2. Chọn **Model access** (hoặc **Model catalog**) ở thanh điều hướng bên trái.
3. Kích hoạt quyền truy cập cho model **Anthropic Claude Haiku 4.5** (`us.anthropic.claude-haiku-4-5-20251001-v1:0`).

![Amazon Bedrock Claude Haiku 4.5 Usage](/images/5-workshop/aws-bedrock-model-access.png)

#### Xác thực Amazon SES Verified Identity

Ở chế độ mặc định (SES Sandbox), Amazon SES chỉ cho phép gửi email từ và đến các địa chỉ đã được xác thực.

1. Mở **Amazon SES Console** tại region `us-east-1`.
2. Vào **Verified identities** -> nhấp **Create identity** -> chọn **Email address**.
3. Nhập địa chỉ email dùng để gửi thông báo và xác nhận qua liên kết gửi về hộp thư.

![Amazon SES Verified Identity](/images/5-workshop/aws-ses-verified-identity.png)

#### Chuẩn bị mã nguồn trên máy cục bộ

Để đóng gói mã nguồn Lambda và chạy các script seed dữ liệu / kiểm thử ở các bước sau, đảm bảo máy tính đã cài đặt **Node.js** (khuyến nghị v20.x) và tải về mã nguồn dự án:

```bash
cd backend
npm install
npm run build
```
