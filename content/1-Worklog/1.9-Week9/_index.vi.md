---
title: "Worklog Tuần 9"
date: 2026-10-05
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

**Thời gian:** 30/11/2026 → 04/12/2026  
**Chủ đề:** Bảo mật & Kiểm soát truy cập AWS (IAM Permission Boundaries, IAM Conditions, S3 VPC Endpoints, AWS WAF & AWS KMS)  
**Trạng thái:** Đã hoàn thành

### Mục tiêu tuần 9:

* Giới hạn quyền tối đa cho IAM User thông qua cơ chế IAM Permission Boundaries
* Kiểm soát truy cập động bằng IAM Role, Switch Role và các điều kiện trong IAM Policy (theo địa chỉ IP và theo thời gian)
* Thiết lập truy cập riêng tư tới Amazon S3 từ VPC và môi trường on-premises bằng Gateway Endpoint, Interface Endpoint và VPC Endpoint Policies
* Bảo vệ ứng dụng web với AWS WAF (Web ACLs, Managed Rules, Custom Rules và Request Logging)
* Triển khai mã hóa dữ liệu tĩnh (Encryption at Rest) trên Amazon S3 bằng AWS KMS và kiểm toán nhật ký truy cập với AWS CloudTrail và Amazon Athena

---

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu IAM Permission Boundaries và tạo Restriction Policy<br>- Tạo IAM User gắn Permission Boundary và kiểm thử giới hạn quyền thực tế<br>- Dọn dẹp IAM user và policy | 30/11/2026 | 30/11/2026 | <https://000030.awsfcaj.com/> |
| 3 | - Tạo IAM Group, IAM User, Admin IAM Role và cấu hình Switch Role<br>- Thiết lập điều kiện giới hạn Switch Role theo địa chỉ IP và theo thời gian (Time-based Condition)<br>- Kiểm thử quyền truy cập khi chuyển đổi Role và dọn dẹp tài nguyên | 01/12/2026 | 01/12/2026 | <https://000044.awsfcaj.com/> |
| 4 | - Tạo và kiểm thử S3 Gateway Endpoint để truy cập S3 nội bộ từ VPC<br>- Tạo S3 Interface Endpoint và mô phỏng DNS từ on-premises để truy cập S3 hybrid<br>- Cấu hình VPC Endpoint Policies giới hạn quyền truy cập bucket và dọn dẹp tài nguyên | 02/12/2026 | 02/12/2026 | <https://000111.awsfcaj.com/> |
| 5 | - Tạo S3 bucket và triển khai ứng dụng web mẫu<br>- Cấu hình AWS WAF Web ACLs với Managed Rules, Custom Rules và Advanced Custom Rules<br>- Kiểm thử các rule chặn/cho phép, bật Request Logging và dọn dẹp tài nguyên | 03/12/2026 | 03/12/2026 | <https://000026.awsfcaj.com/> |
| 6 | - Tạo IAM Policy, Role, Group, User, khóa AWS KMS và cấu hình mã hóa S3 Bucket<br>- Thiết lập AWS CloudTrail và Amazon Athena để ghi nhận và truy vấn lịch sử sử dụng khóa KMS/S3<br>- Kiểm thử chia sẻ dữ liệu đã mã hóa trên S3, tổng kết tuần 9 và dọn dẹp toàn bộ tài nguyên | 04/12/2026 | 04/12/2026 | <https://000033.awsfcaj.com/> |

---

### Kết quả đạt được tuần 9:

* **Quản lý quyền & Kiểm soát truy cập IAM:**
  * Áp dụng thành công IAM Permission Boundaries để giới hạn ngưỡng quyền tối đa cho người dùng được ủy quyền, tránh leo thang đặc quyền.
  * Triển khai Switch Role kết hợp IAM Policy Conditions theo dải IP và khung thời gian cho phép.
* **Bảo mật mạng riêng tư & Ứng dụng Web:**
  * Thiết lập truy cập S3 an toàn không đi qua Internet công cộng bằng Gateway Endpoint (trong VPC) và Interface Endpoint + mô phỏng DNS (từ on-premises) kết hợp VPC Endpoint Policy.
  * Bảo vệ ứng dụng web bằng AWS WAF với Managed Rules, Custom Rules và ghi nhận log chi tiết các request bị chặn/cho phép.
* **Mã hóa dữ liệu & Kiểm toán (AWS KMS, CloudTrail & Athena):**
  * Triển khai mã hóa dữ liệu tĩnh trên Amazon S3 bằng AWS KMS và kiểm chứng cơ chế phân quyền khi chia sẻ dữ liệu mã hóa.
  * Tích hợp AWS CloudTrail với Amazon Athena để truy vấn và giám sát các sự kiện liên quan đến khóa KMS và dữ liệu S3.
