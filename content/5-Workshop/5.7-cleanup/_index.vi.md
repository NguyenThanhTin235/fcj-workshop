---
title: "Dọn dẹp tài nguyên"
weight: 7
chapter: false
pre: "<b>5.7. </b>"
---

#### Tổng kết

Chúc mừng bạn đã hoàn thành bài workshop xây dựng nền tảng **AI CV Screening Portal** theo kiến trúc Pure Serverless trên AWS. Qua bài thực hành này, bạn đã triển khai thành công 5 Stack AWS CDK v2, tích hợp GuardDuty Malware Protection, Amazon Textract, Amazon Bedrock, Step Functions, API Gateway (REST & WebSocket), CloudWatch và AWS Amplify Hosting.

#### Thứ tự dọn dẹp tài nguyên

Để tránh phát sinh chi phí ngoài ý muốn và tránh lỗi phụ thuộc khi xóa CloudFormation Stack, thực hiện theo đúng thứ tự sau:

1. **Làm rỗng các S3 Bucket:**
   - Mở **Amazon S3 Console**, chọn `QuarantineBucket` và `AuditTrailBucket`.
   - Chọn **Empty** để xóa toàn bộ object (bao gồm cả các phiên bản cũ nếu versioning đang bật).

2. **Xóa ứng dụng trên AWS Amplify:**
   - Mở **AWS Amplify Console**, chọn ứng dụng Frontend đã deploy -> **App settings** -> **General** -> **Delete app**.

3. **Xóa 5 Stack AWS CDK:**
   Tại thư mục `infra/`, chạy lệnh:

```bash
npx cdk destroy --all --force
```

4. **Lưu ý đối với môi trường `prod`:**
   - Trong `infra/config/environment.ts`, nếu bạn triển khai với `STAGE=prod`, `removalPolicy` được đặt là `RemovalPolicy.RETAIN`. Khi đó, `MainTable` (DynamoDB) và các S3 Bucket sẽ không bị xóa tự động bởi `cdk destroy` và cần được xóa thủ công trên AWS Console.

5. **Kiểm tra lại trên AWS Console:**
   - Xác nhận trong **CloudFormation** không còn Stack nào của `cv-portal-<stage>-*`.
   - Kiểm tra **CloudWatch Log Groups** và **GuardDuty Malware Protection** đã được gỡ bỏ hoàn toàn.
