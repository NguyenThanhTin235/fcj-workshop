---
title: "Seed dữ liệu và kiểm thử AI Pipeline"
weight: 2
chapter: false
pre: "<b>5.5.2. </b>"
---

#### Khởi tạo dữ liệu mẫu

Dự án cung cấp sẵn các script seed dữ liệu vào DynamoDB `MainTable`:

```bash
node scripts/seed-data.cjs
node scripts/seed-cms.cjs
```

Các file CV và JD mẫu phục vụ kiểm thử được lưu tại `samples/cvs/` và `samples/jobs/`.

#### Kiểm thử luồng nộp CV và chấm điểm AI

1. Đăng nhập vào ứng dụng bằng tài khoản **Candidate** (hoặc tạo tài khoản mới qua Cognito).
2. Chọn một tin tuyển dụng và tải lên file CV mẫu (dưới 5 MB).
3. Theo dõi quá trình xử lý:
   - File được tải lên `QuarantineBucket` qua Presigned URL.
   - GuardDuty quét mã độc và phát sự kiện sạch qua EventBridge -> `CvQueue` -> `CvQueueToSfnPipe`.
   - Step Functions `AiStateMachine` thực thi tuần tự `resolve` -> `extract` (Textract) -> `score` (Bedrock) -> `persist` (DynamoDB) -> `send-email` (SES).
4. Kiểm tra kết quả chấm điểm hiển thị trên giao diện và bản ghi mới trong DynamoDB `MainTable`.

![AWS Step Functions Execution Succeeded](/images/5-workshop/aws-stepfunctions-execution-succeeded.jpg)
