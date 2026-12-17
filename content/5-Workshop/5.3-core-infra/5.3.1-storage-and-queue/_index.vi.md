---
title: "Triển khai Storage và Queue Stack"
weight: 1
chapter: false
pre: "<b>5.3.1. </b>"
---

#### Thành phần triển khai (`infra/lib/stacks/storage-and-queue-stack.ts`)

Stack `cv-portal-dev-storage-and-queue` khởi tạo lớp lưu trữ, mã hóa và hàng đợi xử lý bất đồng bộ:
- **AWS KMS (`PortalKmsKey`):** Khóa mã hóa dùng chung cho S3, DynamoDB và các tài nguyên liên quan.
- **Amazon S3 (`QuarantineBucket`):** Bucket tiếp nhận file CV tải lên qua Presigned URL, bật Block Public Access và mã hóa KMS.
- **Amazon GuardDuty (`QuarantineMalwareProtectionPlan`):** Kế hoạch quét mã độc tự động cho `QuarantineBucket` thông qua IAM Role `GuardDutyScanRole`.
- **Amazon DynamoDB (`MainTable`):** Bảng dữ liệu chính thiết kế theo mô hình Single-Table Design.
- **Amazon SQS (`CvQueue`, `CvDlq`):** Hàng đợi chính tiếp nhận sự kiện CV sạch từ GuardDuty/EventBridge và Dead-Letter Queue lưu các message xử lý lỗi.

#### Lệnh triển khai

Tại thư mục `infra/`, chạy lệnh sau để triển khai Stack 1:

```bash
npx cdk deploy cv-portal-dev-storage-and-queue --require-approval never
```

Chờ đến khi CloudFormation hoàn tất trạng thái `CREATE_COMPLETE` trước khi chuyển sang bước tiếp theo.
