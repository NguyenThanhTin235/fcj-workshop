---
title: "Worklog Tuần 10"
date: 2026-10-05
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

**Thời gian:** 07/12/2026 → 11/12/2026  
**Chủ đề:** Quản lý thông tin đăng nhập (Secrets Manager), Xác thực liên miền (Cognito), Bảo mật S3, AWS Backup, VPC Peering & Hệ thống Messaging (SNS/SQS)  
**Trạng thái:** Đã hoàn thành

### Mục tiêu tuần 10:

* Quản lý và truy xuất an toàn thông tin đăng nhập cho cơ sở dữ liệu và container bằng AWS Secrets Manager kết hợp Amazon RDS và AWS Fargate
* Triển khai xác thực người dùng liên miền/liên trang (cross-domain/cross-site) với Amazon Cognito
* Áp dụng các thực hành bảo mật tốt nhất cho Amazon S3: bắt buộc HTTPS, mã hóa SSE-S3, Block Public Access, giới hạn qua VPC Endpoint, AWS Config và IAM Access Analyzer
* Tự động hóa sao lưu dữ liệu tập trung, cấu hình thông báo và kiểm thử khôi phục (restore) với AWS Backup
* Kết nối mạng riêng tư giữa các VPC bằng VPC Peering và xây dựng kiến trúc hướng sự kiện (event-driven) với Amazon SNS và Amazon SQS (fan-out và message filtering)

---

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Chuẩn bị môi trường và tích hợp AWS Secrets Manager với Amazon RDS để quản lý thông tin đăng nhập<br>- Cấu hình AWS Fargate lấy secrets an toàn từ Secrets Manager thay vì lưu cứng (hardcode)<br>- Dọn dẹp tài nguyên RDS, Fargate và Secrets Manager | 07/12/2026 | 07/12/2026 | <https://000096.awsfcaj.com/> |
| 3 | - Chuẩn bị tài nguyên Amazon Cognito và tìm hiểu luồng mã nguồn xác thực<br>- Triển khai và kiểm thử xác thực liên trang/liên miền (cross-site) với Amazon Cognito<br>- Dọn dẹp User Pool và tài nguyên ứng dụng | 08/12/2026 | 08/12/2026 | <https://000141.awsfcaj.com/> |
| 4 | - Triển khai hạ tầng CloudFormation và kết nối qua Session Manager<br>- Cấu hình bắt buộc HTTPS, mã hóa SSE-S3, chặn public ACLs, bật S3 Block Public Access và giới hạn truy cập qua VPC Endpoint<br>- Sử dụng AWS Config rule và IAM Access Analyzer để phát hiện bucket công khai, sau đó dọn dẹp tài nguyên | 09/12/2026 | 09/12/2026 | <https://000069.awsfcaj.com/> |
| 5 | - Tạo S3 bucket và triển khai hạ tầng mẫu cho AWS Backup<br>- Tạo Backup Plan, thiết lập thông báo sự kiện và thực hiện kiểm thử khôi phục dữ liệu (Test Restore)<br>- Dọn dẹp Backup Plan, Vault và tài nguyên lab | 10/12/2026 | 10/12/2026 | <https://000013.awsfcaj.com/> |
| 6 | - Thiết lập kết nối VPC Peering giữa các VPC, cập nhật Route Table/Security Group và kiểm thử kết nối riêng tư<br>- Triển khai kiến trúc hướng sự kiện với SNS và SQS qua CloudFormation; thực hành pub/sub fan-out, message filtering và advanced filter policy<br>- Tổng kết tuần 10 và dọn dẹp toàn bộ tài nguyên lab | 11/12/2026 | 11/12/2026 | <https://000019.awsfcaj.com/><br><https://000077.awsfcaj.com/> |

---

### Kết quả đạt được tuần 10:

* **Quản lý thông tin đăng nhập & Xác thực (Secrets Manager & Cognito):**
  * Loại bỏ việc lưu cứng mật khẩu bằng cách tích hợp AWS Secrets Manager với Amazon RDS và AWS Fargate.
  * Triển khai và kiểm thử thành công cơ chế xác thực liên miền (cross-domain) trên nhiều trang web với Amazon Cognito.
* **Bảo mật lưu trữ & Bảo vệ dữ liệu (S3 & AWS Backup):**
  * Củng cố bảo mật cho Amazon S3 bằng bucket policy bắt buộc HTTPS/SSE-S3, Block Public Access, giới hạn VPC Endpoint kết hợp giám sát tuân thủ qua AWS Config và IAM Access Analyzer.
  * Xây dựng lịch sao lưu tập trung, nhận thông báo trạng thái và kiểm chứng quy trình khôi phục dữ liệu bằng AWS Backup.
* **Kết nối mạng & Messaging hướng sự kiện (VPC Peering, SNS & SQS):**
  * Thiết lập định tuyến riêng tư giữa các VPC thông qua VPC Peering và cấu hình Route Table/Security Group tương ứng.
  * Xây dựng thành công luồng pub/sub fan-out giữa Amazon SNS và Amazon SQS cùng các chính sách lọc thông điệp cơ bản và nâng cao (message filtering).
