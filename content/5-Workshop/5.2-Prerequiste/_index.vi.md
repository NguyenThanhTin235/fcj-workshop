---
title: "Các bước chuẩn bị"
weight: 2
chapter: false
pre: "<b>5.2. </b>"
---

#### Yêu cầu tài khoản và quyền IAM

Để triển khai toàn bộ 5 Stack AWS CDK và Frontend Amplify, tài khoản AWS của bạn cần:
- Quyền quản trị (hoặc IAM Policy tương đương) đối với: `CloudFormation`, `IAM`, `KMS`, `S3`, `DynamoDB`, `SQS`, `Cognito`, `Lambda`, `API Gateway`, `CloudFront`, `WAFv2`, `Step Functions`, `EventBridge`, `EventBridge Pipes`, `GuardDuty`, `Textract`, `Bedrock`, `SES`, `SNS`, `CloudWatch`, `Amplify`.
- Region triển khai mặc định: `us-east-1`.

#### Kích hoạt Amazon Bedrock Model Access

Hệ thống sử dụng model **Claude Haiku 4.5** (`us.anthropic.claude-haiku-4-5-20251001-v1:0`) trong `backend/shared/ai/bedrock-client.ts` để chấm điểm CV.

1. Mở **Amazon Bedrock Console** tại region `us-east-1`.
2. Chọn **Model access** ở thanh điều hướng bên trái.
3. Kích hoạt quyền truy cập cho model **Anthropic Claude Haiku 4.5** (`us.anthropic.claude-haiku-4-5-20251001-v1:0`).

![Amazon Bedrock Claude Haiku 4.5 Usage](/images/5-workshop/aws-bedrock-model-access.png)

#### Xác thực Amazon SES Verified Identity

Ở chế độ mặc định (SES Sandbox), Amazon SES chỉ cho phép gửi email từ và đến các địa chỉ đã được xác thực.

1. Mở **Amazon SES Console** tại region `us-east-1`.
2. Vào **Verified identities** -> **Create identity** -> chọn **Email address**.
3. Nhập email dùng làm `SES_SENDER_EMAIL` và xác nhận qua liên kết gửi về hộp thư.

![Amazon SES Verified Identity](/images/5-workshop/aws-ses-verified-identity.png)

#### Cài đặt công cụ trên máy cục bộ

Đảm bảo máy tính đã cài đặt:
- **Node.js** (khuyến nghị v20.x) và `npm`
- **AWS CLI v2** đã cấu hình credentials (`aws configure`)
- **AWS CDK v2**:

```bash
npm install -g aws-cdk
cdk --version
```

#### Cấu hình biến môi trường và Bootstrap CDK

1. Tạo hoặc kiểm tra file `.env.local` tại thư mục gốc dự án (`D:\AWS\workshop\.env.local`) với các tham số chính:
   - `STAGE=dev`
   - `AWS_REGION=us-east-1`
   - `SES_SENDER_EMAIL=<email-da-xac-thuc>`
   - `OPS_ALERT_EMAIL=<email-nhan-canh-bao>`
   - `ENABLE_WAF=true` (nếu muốn bật WAF ở môi trường dev)

2. Cài đặt dependencies và bootstrap CDK:

```bash
cd infra
npm install
npx cdk bootstrap
```
