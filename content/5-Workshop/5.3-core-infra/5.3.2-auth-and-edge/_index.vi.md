---
title: "Tạo Auth và Edge (Cognito, RBAC Groups, WAF v2)"
weight: 2
chapter: false
pre: "<b>5.3.2. </b>"
---

#### 1. Tạo Amazon Cognito User Pool

1. Mở **Amazon Cognito Console** (region `us-east-1`) -> nhấp **Create user pool**.
2. Tại **Sign-in options**, chọn **Email**.
3. Tại **Configure sign-up experience**, thêm các Custom attributes (kiểu String/Number, Mutable):
   - `company_id`, `platform_role`, `company_role`, `account_status`, `token_version`.
4. Đặt tên User Pool là `cv-portal-dev-user-pool` và tạo App Client (`WebClient`) hỗ trợ OAuth 2.0 Authorization code grant -> nhấp **Create user pool**.

#### 2. Tạo 6 nhóm quyền RBAC (Cognito Groups)

1. Mở User Pool vừa tạo -> chọn tab **Groups** -> nhấp **Create group** lần lượt cho 6 nhóm:
   - `SuperAdmin`
   - `Admin`
   - `OpsAdmin`
   - `Moderator`
   - `Recruiter`
   - `Candidate`

#### 3. Tạo và gắn Lambda Triggers cho Cognito

1. Mở **AWS Lambda Console** -> tạo 2 function Node.js 20.x từ mã nguồn `backend/functions/auth/post-confirmation` và `backend/functions/auth/pre-token-generation`.
2. Quay lại **Cognito User Pool** -> tab **User pool properties** -> **Lambda triggers** -> gắn:
   - **Post confirmation trigger:** trỏ tới function `post-confirmation`.
   - **Pre token generation trigger:** trỏ tới function `pre-token-generation`.

#### 4. Tạo AWS WAF v2 (`RegionalWebAcl`)

1. Mở **AWS WAF & Shield Console** -> chọn **Web ACLs** -> chuyển Region sang **US East (N. Virginia)** -> nhấp **Create web ACL**.
2. Đặt tên `cv-portal-dev-regional-web-acl`, chọn **Resource type** là **Regional resources (Application Load Balancers, APIs, ...)**.
3. Thêm các AWS Managed Rule Groups (ví dụ: `AWSManagedRulesCommonRuleSet`, `AWSManagedRulesKnownBadInputsRuleSet`) và rule Rate limiting -> nhấp **Create web ACL**.
