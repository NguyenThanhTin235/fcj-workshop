---
title: "Giới thiệu"
weight: 1
chapter: false
pre: "<b>5.1. </b>"
---

#### Giới thiệu về kiến trúc Pure Serverless

Hệ thống **AI CV Screening Portal** được xây dựng hoàn toàn trên các dịch vụ Serverless và Managed Services của AWS, không sử dụng máy chủ EC2 hay cụm container tự quản lý. Cách tiếp cận này giúp hệ thống tự động mở rộng theo lưu lượng thực tế, tối ưu chi phí theo mức sử dụng (pay-as-you-go) và giảm tải vận hành hạ tầng.

#### Kiến trúc 5 Stack trên AWS CDK v2

Toàn bộ hạ tầng được tổ chức thành 5 Stack trong `infra/bin/app.ts` và triển khai theo đúng thứ tự phụ thuộc:

| Thứ tự | Tên Stack (dev) | Class CDK | Nhóm dịch vụ AWS chính |
| :--- | :--- | :--- | :--- |
| 1 | `cv-portal-dev-storage-and-queue` | `StorageAndQueueStack` | KMS, S3 Quarantine, GuardDuty Malware Protection, DynamoDB, SQS, DLQ |
| 2 | `cv-portal-dev-auth-and-edge` | `AuthAndEdgeStack` | Cognito User Pool, 6 RBAC Groups, Lambda Triggers, WAF v2 |
| 3 | `cv-portal-dev-ai-pipeline` | `AiPipelineStack` | EventBridge, EventBridge Pipes, Step Functions, Textract, Bedrock, WebSocket API |
| 4 | `cv-portal-dev-compute-and-api` | `ComputeAndApiStack` | API Gateway REST, Cognito Authorizer, Lambda, SQS, CloudFront |
| 5 | `cv-portal-dev-observability` | `ObservabilityStack` | CloudWatch Dashboard, CloudWatch Alarms, SNS, S3 AuditTrail |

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
- **Stage:** Hỗ trợ `dev` (mặc định, `RemovalPolicy.DESTROY`) và `prod` (`RemovalPolicy.RETAIN`, bật sẵn WAF v2).
- **Tối ưu chi phí:** Trong quá trình thực hành, luôn kiểm soát ngân sách bằng AWS Budgets và thực hiện đầy đủ bước dọn dẹp tài nguyên ở mục 5.7 sau khi hoàn thành.
