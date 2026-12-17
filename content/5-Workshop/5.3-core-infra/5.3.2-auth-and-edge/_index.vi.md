---
title: "Triển khai Auth và Edge Stack"
weight: 2
chapter: false
pre: "<b>5.3.2. </b>"
---

#### Thành phần triển khai (`infra/lib/stacks/auth-and-edge-stack.ts`)

Stack `cv-portal-dev-auth-and-edge` phụ thuộc vào `StorageAndQueueStack` và khởi tạo lớp xác thực, phân quyền và bảo vệ biên:
- **Amazon Cognito (`UserPool`, `WebClient`):** Quản lý người dùng với các custom attributes: `company_id`, `platform_role`, `company_role`, `account_status`, `token_version`.
- **Cognito Groups (RBAC):** 6 nhóm quyền gồm `SuperAdminGroup`, `AdminGroup`, `OpsAdminGroup`, `ModeratorGroup`, `RecruiterGroup`, `CandidateGroup`.
- **Lambda Triggers:**
  - `PostConfirmation`: Đồng bộ thông tin người dùng mới vào `MainTable` sau khi xác thực.
  - `PreTokenGeneration`: Bổ sung thông tin role và tenant vào JWT token.
- **AWS WAF v2 (`RegionalWebAcl`):** Tường lửa ứng dụng web gắn với API Gateway REST.

#### Lệnh triển khai

Tại thư mục `infra/`, chạy lệnh sau:

```bash
npx cdk deploy cv-portal-dev-auth-and-edge --require-approval never
```
