---
title: "Deploy Storage and Queue Stack"
weight: 1
chapter: false
pre: "<b>5.3.1. </b>"
---

#### Deployed Components (`infra/lib/stacks/storage-and-queue-stack.ts`)

The `cv-portal-dev-storage-and-queue` Stack provisions the storage, encryption, and asynchronous processing queue layer:
- **AWS KMS (`PortalKmsKey`):** Shared encryption key for S3, DynamoDB, and related resources.
- **Amazon S3 (`QuarantineBucket`):** Bucket receiving uploaded CV files via Presigned URLs, with Block Public Access and KMS encryption enabled.
- **Amazon GuardDuty (`QuarantineMalwareProtectionPlan`):** Automated malware scanning plan for `QuarantineBucket` using IAM Role `GuardDutyScanRole`.
- **Amazon DynamoDB (`MainTable`):** Primary table designed with Single-Table Design.
- **Amazon SQS (`CvQueue`, `CvDlq`):** Main queue receiving clean CV events from GuardDuty/EventBridge and Dead-Letter Queue for failed messages.

#### Deployment Command

From the `infra/` directory, run the following command to deploy Stack 1:

```bash
npx cdk deploy cv-portal-dev-storage-and-queue --require-approval never
```

Wait until CloudFormation reaches `CREATE_COMPLETE` before proceeding to the next step.
