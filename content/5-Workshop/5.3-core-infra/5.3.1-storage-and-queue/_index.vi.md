---
title: "Tạo Storage và Queue (KMS, S3, GuardDuty, DynamoDB, SQS)"
weight: 1
chapter: false
pre: "<b>5.3.1. </b>"
---

#### 1. Tạo khóa mã hóa AWS KMS

1. Mở **AWS KMS Console** (region `us-east-1`) -> chọn **Customer managed keys** -> nhấp **Create key**.
2. Chọn loại **Symmetric** -> **Encrypt and decrypt** -> nhấp **Next**.
3. Đặt Alias là `cv-portal-dev-kms-key` -> chọn Key administrators và Key users -> nhấp **Finish**.

#### 2. Tạo S3 Bucket (`QuarantineBucket`)

1. Mở **Amazon S3 Console** -> nhấp **Create bucket**.
2. Đặt tên bucket (ví dụ: `cv-portal-dev-quarantine-<account-id>`), chọn Region `us-east-1`.
3. Giữ nguyên tùy chọn **Block all public access** (được tích chọn toàn bộ).
4. Tại mục **Default encryption**, chọn **AWS Key Management Service key (SSE-KMS)** và trỏ tới khóa `cv-portal-dev-kms-key` vừa tạo.
5. Bật **Bucket Versioning** -> nhấp **Create bucket**.

#### 3. Kích hoạt GuardDuty Malware Protection cho S3

1. Mở **Amazon GuardDuty Console** -> ở menu trái chọn **Malware Protection for S3**.
2. Nhấp **Enable Malware Protection**.
3. Chọn `QuarantineBucket` vừa tạo, tạo hoặc chọn IAM Role có quyền quét và gắn tag kết quả lên object -> nhấp **Enable**.

#### 4. Tạo bảng Amazon DynamoDB (`MainTable`)

1. Mở **Amazon DynamoDB Console** -> chọn **Tables** -> nhấp **Create table**.
2. Đặt Table name là `cv-portal-dev-main`.
3. Cấu hình khóa chính theo mô hình Single-Table Design:
   - Partition key: `PK` (String)
   - Sort key: `SK` (String)
4. Tại **Table settings**, chọn **Customize settings** -> **On-demand** capacity mode và mã hóa bằng KMS key đã tạo -> nhấp **Create table**.

#### 5. Tạo hàng đợi Amazon SQS (`CvDlq` và `CvQueue`)

1. Mở **Amazon SQS Console** -> nhấp **Create queue**.
2. Tạo Dead-Letter Queue trước: chọn **Standard**, đặt tên `cv-portal-dev-cv-dlq`, giữ nguyên cấu hình mặc định -> nhấp **Create queue**.
3. Tạo hàng đợi chính: nhấp **Create queue** -> chọn **Standard**, đặt tên `cv-portal-dev-cv-queue`.
4. Kéo xuống mục **Dead-letter queue**, chọn **Enabled**, trỏ tới `cv-portal-dev-cv-dlq` và đặt **Maximum receives** là `3` -> nhấp **Create queue**.
