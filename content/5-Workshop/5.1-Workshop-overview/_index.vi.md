---
title: "Giới thiệu"
weight: 1
chapter: false
pre: "<b>5.1. </b>"
---

#### Giới thiệu về kiến trúc Pure Serverless

Hệ thống **AI CV Screening Portal** được xây dựng hoàn toàn trên các dịch vụ Serverless và Managed Services của AWS, không sử dụng máy chủ EC2 hay cụm container tự quản lý. Cách tiếp cận này giúp hệ thống tự động mở rộng theo lưu lượng thực tế, tối ưu chi phí theo mức sử dụng (pay-as-you-go) và giảm tải vận hành hạ tầng.

#### Kiến trúc phân lớp dịch vụ trên AWS

Toàn bộ hạ tầng được tổ chức thành 5 lớp dịch vụ liên kết chặt chẽ với nhau:

| Thứ tự | Lớp dịch vụ | Nhóm dịch vụ AWS chính |
| :--- | :--- | :--- |
| 1 | Lưu trữ và Hàng đợi | AWS KMS, Amazon S3 (`QuarantineBucket`), GuardDuty Malware Protection, Amazon DynamoDB (`MainTable`), Amazon SQS (`CvQueue`, `CvDlq`) |
| 2 | Xác thực và Bảo vệ biên | Amazon Cognito (`UserPool`, 6 RBAC Groups, Lambda Triggers), AWS WAF v2 (`RegionalWebAcl`) |
| 3 | AI Pipeline và WebSocket | Amazon EventBridge, EventBridge Pipes, AWS Step Functions (`AiStateMachine`), Amazon Textract, Amazon Bedrock, API Gateway WebSocket |
| 4 | Compute và REST API | API Gateway REST, Cognito Authorizer, AWS Lambda, SQS (`CvAnalysisQueue`, `NotificationQueue`), Amazon CloudFront |
| 5 | Giám sát và Hosting | Amazon CloudWatch (Dashboard, Alarms), Amazon SNS (`OpsAlertTopic`), S3 (`AuditTrailBucket`), AWS Amplify Hosting |

#### Luồng xử lý CV tự động

{{< mermaid >}}
graph LR
    U[Ứng viên] -->|1. Presigned URL| S3[S3 QuarantineBucket]
    S3 -->|2. Quét mã độc| GD[GuardDuty Malware Protection]
    GD -->|3. Clean Scan Event| EB[EventBridge Rule]
    EB -->|4. Đẩy message| SQS[SQS CvQueue]
    SQS -->|5. EventBridge Pipe| SFN[Step Functions AiStateMachine]
    SFN -->|6. resolve & extract| TX[Amazon Textract]
    SFN -->|7. score| BR[Amazon Bedrock]
    SFN -->|8. persist| DDB[DynamoDB MainTable]
    SFN -->|9. send-email & notify| SES[Amazon SES & WebSocket]
{{< /mermaid >}}

> Tài liệu sơ đồ kiến trúc chi tiết dạng `.drawio` được lưu tại `docs/architecture/diagrams/system-architecture-v13.drawio`.

![Kiến trúc hệ thống AI CV Screening Portal](/images/5-workshop/system-architecture-v13.jpg)

#### Lưu ý về môi trường và chi phí

- **Region mặc định:** `us-east-1` (nơi hỗ trợ đầy đủ Amazon Bedrock, Textract và GuardDuty Malware Protection).
- **Tối ưu chi phí:** Trong quá trình thực hành, luôn kiểm soát ngân sách bằng AWS Budgets và thực hiện đầy đủ bước dọn dẹp tài nguyên ở mục 5.7 sau khi hoàn thành.
