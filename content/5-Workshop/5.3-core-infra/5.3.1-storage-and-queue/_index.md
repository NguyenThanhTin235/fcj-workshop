---
title: "Create Storage and Queue (KMS, S3, GuardDuty, DynamoDB, SQS)"
weight: 1
chapter: false
pre: "<b>5.3.1. </b>"
---

#### 1. Create AWS KMS Encryption Key

1. Open the **AWS KMS Console** (region `us-east-1`) -> select **Customer managed keys** -> click **Create key**.
2. Choose **Symmetric** -> **Encrypt and decrypt** -> click **Next**.
3. Set the Alias to `cv-portal-dev-kms-key` -> select Key administrators and Key users -> click **Finish**.

#### 2. Create S3 Bucket (`QuarantineBucket`)

1. Open the **Amazon S3 Console** -> click **Create bucket**.
2. Enter a bucket name (e.g., `cv-portal-dev-quarantine-<account-id>`), select Region `us-east-1`.
3. Keep **Block all public access** enabled (all options checked).
4. Under **Default encryption**, select **AWS Key Management Service key (SSE-KMS)** and choose the `cv-portal-dev-kms-key` created above.
5. Enable **Bucket Versioning** -> click **Create bucket**.

#### 3. Enable GuardDuty Malware Protection for S3

1. Open the **Amazon GuardDuty Console** -> in the left menu select **Malware Protection for S3**.
2. Click **Enable Malware Protection**.
3. Select the `QuarantineBucket` created above, create or select an IAM Role with permissions to scan and tag objects with scan results -> click **Enable**.

#### 4. Create Amazon DynamoDB Table (`MainTable`)

1. Open the **Amazon DynamoDB Console** -> select **Tables** -> click **Create table**.
2. Set the Table name to `cv-portal-dev-main`.
3. Configure the primary key using Single-Table Design:
   - Partition key: `PK` (String)
   - Sort key: `SK` (String)
4. Under **Table settings**, select **Customize settings** -> **On-demand** capacity mode and encrypt with the KMS key created above -> click **Create table**.

#### 5. Create Amazon SQS Queues (`CvDlq` and `CvQueue`)

1. Open the **Amazon SQS Console** -> click **Create queue**.
2. Create the Dead-Letter Queue first: select **Standard**, name it `cv-portal-dev-cv-dlq`, keep default settings -> click **Create queue**.
3. Create the main queue: click **Create queue** -> select **Standard**, name it `cv-portal-dev-cv-queue`.
4. Scroll down to **Dead-letter queue**, select **Enabled**, point to `cv-portal-dev-cv-dlq`, and set **Maximum receives** to `3` -> click **Create queue**.
