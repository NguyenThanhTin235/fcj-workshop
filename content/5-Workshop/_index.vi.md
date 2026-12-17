---
title: "Workshop"
weight: 5
chapter: false
pre: "<b>5. </b>"
---

# Xây dựng nền tảng sàng lọc CV tự động bằng AI theo kiến trúc Pure Serverless trên AWS

#### Tổng quan

**AI CV Screening Portal** (`cv-portal`) là nền tảng tuyển dụng ứng dụng trí tuệ nhân tạo, được thiết kế hoàn toàn theo kiến trúc **Pure Serverless** trên AWS. Hệ thống cho phép ứng viên tải lên CV (PDF/DOCX), tự động quét mã độc bằng **Amazon GuardDuty Malware Protection**, trích xuất văn bản bằng **Amazon Textract**, chấm điểm mức độ phù hợp với mô tả công việc (JD) bằng **Amazon Bedrock** (model `us.anthropic.claude-haiku-4-5-20251001-v1:0`), lưu trữ dữ liệu trên **Amazon DynamoDB** và gửi thông báo thời gian thực qua **WebSocket** cùng email qua **Amazon SES**.

Trong bài workshop này, bạn sẽ từng bước cấu hình thủ công toàn bộ hạ tầng trực tiếp trên **AWS Management Console**, triển khai giao diện React/Vite lên **AWS Amplify Hosting**, kiểm thử luồng xử lý CV tự động, theo dõi hệ thống qua **Amazon CloudWatch** và dọn dẹp tài nguyên an toàn.

#### Nội dung

1. [5.1. Giới thiệu và kiến trúc tổng quan](5.1-workshop-overview/)
2. [5.2. Các bước chuẩn bị](5.2-prerequiste/)
3. [5.3. Thiết lập hạ tầng lõi: Storage, Queue và Auth](5.3-core-infra/)
4. [5.4. Thiết lập AI Pipeline, API và Observability](5.4-ai-and-api/)
5. [5.5. Triển khai Frontend, Seed dữ liệu và Kiểm thử](5.5-frontend-and-testing/)
6. [5.6. Phần nâng cao: Bảo mật, Quyền riêng tư DSR và Tối ưu chi phí](5.6-advanced/)
7. [5.7. Dọn dẹp tài nguyên](5.7-cleanup/)
