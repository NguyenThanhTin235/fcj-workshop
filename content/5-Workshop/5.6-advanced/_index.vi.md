---
title: "Phần nâng cao: Bảo mật, Quyền riêng tư DSR và Tối ưu chi phí"
weight: 6
chapter: false
pre: "<b>5.6. </b>"
---

#### 1. Bảo vệ API với AWS WAF v2 và GuardDuty

- **AWS WAF v2 (`RegionalWebAcl`):** Bảo vệ `RestApi` khỏi các cuộc tấn công phổ biến (SQLi, XSS, rate limiting). Khi triển khai ở stage `prod`, `enableWaf` tự động bật.
- **GuardDuty Malware Protection:** Cô lập file CV tải lên tại `QuarantineBucket`, chỉ cho phép kích hoạt AI Pipeline khi nhận được sự kiện quét sạch từ EventBridge.

#### 2. Tuân thủ quyền riêng tư dữ liệu (DSR Anonymization)

Hệ thống hỗ trợ yêu cầu xóa/ẩn danh dữ liệu cá nhân của người dùng thông qua API `privacy` và Lambda `dsr-anonymize` (`backend/functions/pipeline/dsr-anonymize/index.ts`):
- Liệt kê và xóa toàn bộ các phiên bản (versions) của file CV trên S3 (`ListObjectVersionsCommand`, `DeleteObjectCommand`).
- Ẩn danh thông tin định danh cá nhân (PII) trong bảng DynamoDB `MainTable`.

#### 3. Quản trị và đối chiếu chi phí

Tài liệu dự toán chi phí chi tiết từ AWS Pricing Calculator và báo cáo đối chiếu thực tế được lưu tại thư mục `docs/cost/` (`cost-estimation.md`, `actual-vs-estimated-cost-report.md`).

![AWS Budget Overview](/images/5-workshop/aws-budget-overview.png)

![AWS Budget Alerts](/images/5-workshop/aws-budget-alerts.png)
