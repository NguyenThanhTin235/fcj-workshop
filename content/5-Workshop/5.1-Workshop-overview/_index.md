---
title: "Overview"
weight: 1
chapter: false
pre: "<b>5.1. </b>"
---

#### Pure Serverless Architecture Overview

The **AI CV Screening Portal** is built entirely on AWS Serverless and Managed Services, without any EC2 instances or self-managed container clusters. This approach enables automatic scaling based on actual traffic, pay-as-you-go cost optimization, and minimal infrastructure operations overhead.

#### Layered Service Architecture on AWS

The entire infrastructure is organized into 5 tightly integrated service layers:

| Order | Service Layer | Primary AWS Services |
| :--- | :--- | :--- |
| 1 | Storage and Queue | AWS KMS, Amazon S3 (`QuarantineBucket`), GuardDuty Malware Protection, Amazon DynamoDB (`MainTable`), Amazon SQS (`CvQueue`, `CvDlq`) |
| 2 | Auth and Edge Protection | Amazon Cognito (`UserPool`, 6 RBAC Groups, Lambda Triggers), AWS WAF v2 (`RegionalWebAcl`) |
| 3 | AI Pipeline and WebSocket | Amazon EventBridge, EventBridge Pipes, AWS Step Functions (`AiStateMachine`), Amazon Textract, Amazon Bedrock, API Gateway WebSocket |
| 4 | Compute and REST API | API Gateway REST, Cognito Authorizer, AWS Lambda, SQS (`CvAnalysisQueue`, `NotificationQueue`), Amazon CloudFront |
| 5 | Monitoring and Hosting | Amazon CloudWatch (Dashboard, Alarms), Amazon SNS (`OpsAlertTopic`), S3 (`AuditTrailBucket`), AWS Amplify Hosting |

#### Automated CV Processing Flow

{{< mermaid >}}
graph LR
    U[Candidate] -->|1. Presigned URL| S3[S3 QuarantineBucket]
    S3 -->|2. Malware Scan| GD[GuardDuty Malware Protection]
    GD -->|3. Clean Scan Event| EB[EventBridge Rule]
    EB -->|4. Enqueue Message| SQS[SQS CvQueue]
    SQS -->|5. EventBridge Pipe| SFN[Step Functions AiStateMachine]
    SFN -->|6. resolve & extract| TX[Amazon Textract]
    SFN -->|7. score| BR[Amazon Bedrock]
    SFN -->|8. persist| DDB[DynamoDB MainTable]
    SFN -->|9. send-email & notify| SES[Amazon SES & WebSocket]
{{< /mermaid >}}

> The detailed `.drawio` architecture diagram is stored at `docs/architecture/diagrams/system-architecture-v13.drawio`.

![AI CV Screening Portal System Architecture](/images/5-workshop/system-architecture-v13.jpg)

#### Environment and Cost Notes

- **Default Region:** `us-east-1` (supports Amazon Bedrock, Textract, and GuardDuty Malware Protection).
- **Stage:** Supports `dev` and `prod` (WAF v2 enabled by default).
- **Cost Optimization:** During the workshop, monitor your budget with AWS Budgets and complete the manual resource cleanup steps in Section 5.7 when finished.
