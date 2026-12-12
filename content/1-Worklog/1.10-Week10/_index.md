---
title: "Worklog Week 10"
date: 2026-10-05
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

**Duration:** 07/12/2026 → 11/12/2026  
**Topic:** Credentials Management (Secrets Manager), Cross-Domain Authentication (Cognito), S3 Security, AWS Backup, VPC Peering & Event-Driven Messaging (SNS/SQS)  
**Status:** Completed

### Objectives for Week 10:

* Manage and securely rotate database and container credentials using AWS Secrets Manager with Amazon RDS and AWS Fargate
* Implement cross-domain/cross-site authentication using Amazon Cognito
* Apply S3 security best practices including HTTPS enforcement, SSE-S3 encryption, Block Public Access, VPC Endpoint restrictions, AWS Config rules, and IAM Access Analyzer
* Automate centralized data protection, notifications, and restore testing using AWS Backup
* Configure private network connectivity between VPCs with VPC Peering and build event-driven messaging systems using Amazon SNS and Amazon SQS (fan-out and message filtering)

---

### Planned Tasks for This Week:

| Day | Task | Start Date | End Date | Resource Link |
| --- | --- | --- | --- | --- |
| Mon | - Prepare environment and integrate AWS Secrets Manager with Amazon RDS for credential management<br>- Configure AWS Fargate tasks to securely retrieve secrets from Secrets Manager without hardcoding credentials<br>- Clean up RDS, Fargate, and Secrets Manager resources | 07/12/2026 | 07/12/2026 | <https://000096.awsfcaj.com/> |
| Tue | - Prepare Amazon Cognito resources and review authentication code flow<br>- Deploy and test cross-site/cross-domain authentication with Amazon Cognito<br>- Clean up Cognito user pool and application resources | 08/12/2026 | 08/12/2026 | <https://000141.awsfcaj.com/> |
| Wed | - Deploy CloudFormation lab environment and connect via Session Manager<br>- Enforce HTTPS, SSE-S3 encryption, block public ACLs, configure S3 Block Public Access, and restrict access via VPC Endpoint<br>- Detect public buckets using AWS Config rules and IAM Access Analyzer for S3, then clean up resources | 09/12/2026 | 09/12/2026 | <https://000069.awsfcaj.com/> |
| Thu | - Create S3 bucket and deploy sample infrastructure for AWS Backup<br>- Create Backup Plan, configure event notifications, and execute restore testing<br>- Clean up Backup plans, vaults, and lab resources | 10/12/2026 | 10/12/2026 | <https://000013.awsfcaj.com/> |
| Fri | - Set up VPC Peering connection between VPCs, update route tables and security groups, and verify private connectivity<br>- Deploy event-driven architecture with Amazon SNS and SQS via CloudFormation; test pub/sub fan-out, message filtering, and advanced filter policies<br>- Week 10 wrap-up and clean up all remaining lab resources | 11/12/2026 | 11/12/2026 | <https://000019.awsfcaj.com/><br><https://000077.awsfcaj.com/> |

---

### Key Outcomes for Week 10:

* **Credentials & Identity Management (Secrets Manager & Cognito):**
  * Eliminated hardcoded secrets by integrating AWS Secrets Manager with Amazon RDS and AWS Fargate.
  * Configured and validated cross-domain authentication flows using Amazon Cognito across multiple sites.
* **Storage Security & Data Protection (S3 & AWS Backup):**
  * Hardened Amazon S3 buckets with bucket policies requiring HTTPS/SSE-S3, Block Public Access, VPC Endpoint restriction, AWS Config compliance checks, and IAM Access Analyzer.
  * Implemented centralized backup plans, notifications, and verified end-to-end recovery procedures with AWS Backup.
* **Networking & Event-Driven Messaging (VPC Peering, SNS & SQS):**
  * Established private inter-VPC routing using VPC Peering connections and appropriate route table/security group rules.
  * Built decoupled event-driven workflows using SNS-to-SQS fan-out patterns, email subscriptions, and standard/advanced message filter policies.
