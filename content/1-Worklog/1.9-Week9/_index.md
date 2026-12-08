---
title: "Worklog Week 9"
date: 2026-10-05
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

**Duration:** 30/11/2026 → 04/12/2026  
**Topic:** AWS Security & Access Control (IAM Permission Boundaries, IAM Conditions, S3 VPC Endpoints, AWS WAF & AWS KMS)  
**Status:** Completed

### Objectives for Week 9:

* Enforce maximum effective permissions for IAM users using IAM Permission Boundaries
* Control access dynamically with IAM Roles, Switch Role, and IP-based / time-based IAM Policy Conditions
* Secure hybrid access to Amazon S3 from VPC and on-premises environments using Gateway Endpoints, Interface Endpoints, and VPC Endpoint Policies
* Protect web applications against common exploits using AWS WAF (Web ACLs, Managed Rules, Custom Rules, and Request Logging)
* Implement encryption at rest on Amazon S3 with AWS KMS customer-managed keys and audit key usage via AWS CloudTrail and Amazon Athena

---

### Planned Tasks for This Week:

| Day | Task | Start Date | End Date | Resource Link |
| --- | --- | --- | --- | --- |
| Mon | - Understand IAM Permission Boundaries concepts and create restriction policy<br>- Create an IAM User with an attached Permission Boundary and test permission limits<br>- Clean up IAM users and policies | 30/11/2026 | 30/11/2026 | <https://000030.awsfcaj.com/> |
| Tue | - Create IAM Group, IAM User, and Admin IAM Role; configure Switch Role<br>- Restrict Switch Role access using IAM Policy Conditions (source IP and time-based conditions)<br>- Validate role switching behavior and clean up resources | 01/12/2026 | 01/12/2026 | <https://000044.awsfcaj.com/> |
| Wed | - Create and test an S3 Gateway Endpoint for private S3 access from within a VPC<br>- Configure an S3 Interface Endpoint and on-premises DNS simulation for hybrid S3 access<br>- Apply VPC Endpoint Policies to restrict bucket access and clean up resources | 02/12/2026 | 02/12/2026 | <https://000111.awsfcaj.com/> |
| Thu | - Create S3 bucket and deploy sample web application<br>- Configure AWS WAF Web ACLs with Managed Rules, Custom Rules, and Advanced Custom Rules<br>- Test rule blocking/allowing behavior, enable request logging, and clean up resources | 03/12/2026 | 03/12/2026 | <https://000026.awsfcaj.com/> |
| Fri | - Create IAM Policy, Role, Group, User, and AWS KMS key; configure S3 bucket with KMS encryption<br>- Set up AWS CloudTrail logging and Amazon Athena to query KMS/S3 audit events<br>- Test sharing encrypted S3 data, wrap up Week 9, and clean up all lab resources | 04/12/2026 | 04/12/2026 | <https://000033.awsfcaj.com/> |

---

### Key Outcomes for Week 9:

* **IAM Access Control & Governance:**
  * Applied IAM Permission Boundaries to cap maximum permissions granted to delegated IAM users regardless of identity-based policies.
  * Configured conditional IAM Role assumption (Switch Role) restricted by source IP address and time window.
* **Private Network & Application Security:**
  * Enabled private S3 access from both VPC (Gateway Endpoint) and simulated on-premises networks (Interface Endpoint + PrivateLink DNS), enforced with VPC Endpoint Policies.
  * Deployed AWS WAF Web ACLs combining AWS Managed Rules and custom rules with request logging to filter malicious web traffic.
* **Data Encryption & Auditing (AWS KMS, CloudTrail & Athena):**
  * Encrypted S3 objects at rest using AWS KMS keys and verified key usage permissions when sharing encrypted data.
  * Audited KMS and S3 API activity by routing CloudTrail logs to S3 and querying them with Amazon Athena.
