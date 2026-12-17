---
title: "Advanced: Security, DSR Privacy, and Cost Optimization"
weight: 6
chapter: false
pre: "<b>5.6. </b>"
---

#### 1. API Protection with AWS WAF v2 and GuardDuty

- **AWS WAF v2 (`RegionalWebAcl`):** Protects `RestApi` against common attacks (SQLi, XSS, rate limiting). When deploying to the `prod` stage, `enableWaf` is automatically enabled.
- **GuardDuty Malware Protection:** Isolates uploaded CV files in `QuarantineBucket` and only triggers the AI Pipeline upon receiving a clean-scan event from EventBridge.

#### 2. Data Subject Rights (DSR Anonymization)

The system supports user data deletion/anonymization requests through the `privacy` API and the `dsr-anonymize` Lambda (`backend/functions/pipeline/dsr-anonymize/index.ts`):
- Lists and deletes all object versions of CV files in S3 (`ListObjectVersionsCommand`, `DeleteObjectCommand`).
- Anonymizes personally identifiable information (PII) in DynamoDB `MainTable`.

#### 3. Cost Governance and Reconciliation

Detailed cost estimation from AWS Pricing Calculator and the actual-vs-estimated cost report are stored in `docs/cost/` (`cost-estimation.md`, `actual-vs-estimated-cost-report.md`).

![AWS Budget Overview](/images/5-workshop/aws-budget-overview.png)

![AWS Budget Alerts](/images/5-workshop/aws-budget-alerts.png)
