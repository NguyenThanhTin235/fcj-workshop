---
title: "Overview"
weight: 1
chapter: false
pre: "<b>5.1. </b>"
---

#### Pure Serverless Architecture Overview

The **AI CV Screening Portal** is built entirely on AWS Serverless and Managed Services, without any EC2 instances or self-managed container clusters. This approach enables automatic scaling based on actual traffic, pay-as-you-go cost optimization, and minimal infrastructure operations overhead.

#### 5-Stack Architecture on AWS CDK v2

The entire infrastructure is organized into 5 Stacks in `infra/bin/app.ts` and deployed in dependency order:

| Order | Stack Name (dev) | CDK Class | Primary AWS Services |
| :--- | :--- | :--- | :--- |
| 1 | `cv-portal-dev-storage-and-queue` | `StorageAndQueueStack` | KMS, S3 Quarantine, GuardDuty Malware Protection, DynamoDB, SQS, DLQ |
| 2 | `cv-portal-dev-auth-and-edge` | `AuthAndEdgeStack` | Cognito User Pool, 6 RBAC Groups, Lambda Triggers, WAF v2 |
| 3 | `cv-portal-dev-ai-pipeline` | `AiPipelineStack` | EventBridge, EventBridge Pipes, Step Functions, Textract, Bedrock, WebSocket API |
| 4 | `cv-portal-dev-compute-and-api` | `ComputeAndApiStack` | API Gateway REST, Cognito Authorizer, Lambda, SQS, CloudFront |
| 5 | `cv-portal-dev-observability` | `ObservabilityStack` | CloudWatch Dashboard, CloudWatch Alarms, SNS, S3 AuditTrail |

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
- **Stage:** Supports `dev` (default, `RemovalPolicy.DESTROY`) and `prod` (`RemovalPolicy.RETAIN`, WAF v2 enabled by default).
- **Cost Optimization:** During the workshop, monitor your budget with AWS Budgets and complete the resource cleanup steps in Section 5.7 when finished.
