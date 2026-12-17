---
title: "Create Auth and Edge (Cognito, RBAC Groups, WAF v2)"
weight: 2
chapter: false
pre: "<b>5.3.2. </b>"
---

#### 1. Create Amazon Cognito User Pool

1. Open the **Amazon Cognito Console** (region `us-east-1`) -> click **Create user pool**.
2. Under **Sign-in options**, select **Email**.
3. Under **Configure sign-up experience**, add the Custom attributes (String/Number, Mutable):
   - `company_id`, `platform_role`, `company_role`, `account_status`, `token_version`.
4. Name the User Pool `cv-portal-dev-user-pool` and create an App Client (`WebClient`) supporting OAuth 2.0 Authorization code grant -> click **Create user pool**.

#### 2. Create 6 RBAC Groups (Cognito Groups)

1. Open the newly created User Pool -> select the **Groups** tab -> click **Create group** for each of the 6 groups:
   - `SuperAdmin`
   - `Admin`
   - `OpsAdmin`
   - `Moderator`
   - `Recruiter`
   - `Candidate`

#### 3. Create and Attach Lambda Triggers for Cognito

1. Open the **AWS Lambda Console** -> create 2 Node.js 20.x functions from `backend/functions/auth/post-confirmation` and `backend/functions/auth/pre-token-generation`.
2. Return to **Cognito User Pool** -> **User pool properties** tab -> **Lambda triggers** -> attach:
   - **Post confirmation trigger:** point to `post-confirmation`.
   - **Pre token generation trigger:** point to `pre-token-generation`.

#### 4. Create AWS WAF v2 (`RegionalWebAcl`)

1. Open the **AWS WAF & Shield Console** -> select **Web ACLs** -> switch Region to **US East (N. Virginia)** -> click **Create web ACL**.
2. Name it `cv-portal-dev-regional-web-acl`, select **Resource type** as **Regional resources (Application Load Balancers, APIs, ...)**.
3. Add AWS Managed Rule Groups (e.g., `AWSManagedRulesCommonRuleSet`, `AWSManagedRulesKnownBadInputsRuleSet`) and a Rate limiting rule -> click **Create web ACL**.
