---
title: "Deploy Auth and Edge Stack"
weight: 2
chapter: false
pre: "<b>5.3.2. </b>"
---

#### Deployed Components (`infra/lib/stacks/auth-and-edge-stack.ts`)

The `cv-portal-dev-auth-and-edge` Stack depends on `StorageAndQueueStack` and provisions the authentication, authorization, and edge protection layer:
- **Amazon Cognito (`UserPool`, `WebClient`):** User management with custom attributes: `company_id`, `platform_role`, `company_role`, `account_status`, `token_version`.
- **Cognito Groups (RBAC):** 6 role groups including `SuperAdminGroup`, `AdminGroup`, `OpsAdminGroup`, `ModeratorGroup`, `RecruiterGroup`, `CandidateGroup`.
- **Lambda Triggers:**
  - `PostConfirmation`: Syncs new user information into `MainTable` after confirmation.
  - `PreTokenGeneration`: Injects role and tenant claims into the JWT token.
- **AWS WAF v2 (`RegionalWebAcl`):** Web application firewall attached to API Gateway REST.

#### Deployment Command

From the `infra/` directory, run:

```bash
npx cdk deploy cv-portal-dev-auth-and-edge --require-approval never
```
