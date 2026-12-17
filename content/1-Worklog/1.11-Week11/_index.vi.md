---
title: "Worklog Tuần 11"
date: 2026-10-05
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

**Thời gian:** 14/12/2026 → 18/12/2026  
**Chủ đề:** Containerization (Docker), Container Orchestration (Amazon ECS & CDK) và CI/CD Pipeline (GitLab, GitHub Actions, CodeBuild, CodeDeploy & CodePipeline)  
**Trạng thái:** Đã hoàn thành

### Mục tiêu tuần 11:

* Đóng gói ứng dụng bằng Docker và Docker Compose, đồng thời đẩy container image lên Amazon ECR và Docker Hub
* Điều phối các dịch vụ container trên Amazon ECS kết hợp AWS Cloud Map, Application Load Balancer (ALB), rolling deployment và service scaling
* Triển khai hạ tầng ECS Fargate bằng AWS CDK TypeScript (Spring Boot, ECR, VPC, DynamoDB, NLB, API Gateway VPC Link và giám sát AWS X-Ray)
* Xây dựng các quy trình CI/CD tự động cho Amazon ECS bằng GitLab Runner, GitHub Actions và AWS CodeBuild, kết hợp CloudWatch Container Insights và FireLens
* Tự động hóa quy trình build và triển khai ứng dụng lên EC2 thông qua AWS CodeCommit, CodeBuild, CodeDeploy và AWS CodePipeline

---

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Chạy thử ứng dụng trên local và chuẩn bị hạ tầng VPC, Security Group, IAM Role, RDS và EC2<br>- Triển khai ứng dụng bằng Docker Image và Docker Compose trên EC2<br>- Đẩy image lên Amazon ECR, Docker Hub và dọn dẹp tài nguyên | 14/12/2026 | 14/12/2026 | <https://000015.awsfcaj.com/> |
| 3 | - Cấu hình VPC/NAT Gateway/Route Table và đẩy container image lên ECR, Docker Hub<br>- Đăng ký namespace trên Cloud Map, tạo ECS Cluster, Task Definition (frontend/backend), Target Group và ALB<br>- Tạo ECS Service với rolling deployment và scaling, kiểm thử kết quả và dọn dẹp tài nguyên | 15/12/2026 | 15/12/2026 | <https://000016.awsfcaj.com/> |
| 4 | - Tạo dịch vụ Spring Boot kết nối DynamoDB/X-Ray, viết Dockerfile và đẩy image lên ECR bằng AWS CDK TypeScript<br>- Viết các CDK stack cho VPC/NAT Gateway, DynamoDB, ECS Fargate + NLB và API Gateway + VPC Link<br>- Kích hoạt AWS X-Ray theo dõi hiệu năng, cập nhật revision mới cho image và dọn dẹp tài nguyên | 16/12/2026 | 16/12/2026 | <https://000118.awsfcaj.com/> |
| 5 | - Thiết lập CI/CD triển khai container lên Amazon ECS bằng GitLab Runner, GitHub Actions và AWS CodeBuild<br>- Giám sát container với CloudWatch Container Insights và định tuyến log về S3 qua FireLens<br>- Kiểm tra kết quả pipeline và dọn dẹp tài nguyên ECS, ECR, RDS, VPC, S3 | 17/12/2026 | 17/12/2026 | <https://000017.awsfcaj.com/> |
| 6 | - Chuẩn bị S3 bucket, Git credential/connection, Service Role, EC2 Instance Profile và CodeDeploy Agent<br>- Cấu hình AWS CodeCommit, CodeBuild, CodeDeploy và AWS CodePipeline cho triển khai tự động lên EC2 và quy trình DevOps<br>- Xử lý lỗi pipeline (Troubleshooting), tổng kết tuần 11 và dọn dẹp toàn bộ tài nguyên lab | 18/12/2026 | 18/12/2026 | <https://000023.awsfcaj.com/><br><https://000152.awsfcaj.com/> |

---

### Kết quả đạt được tuần 11:

* **Containerization & Điều phối Container (Docker & Amazon ECS):**
  * Đóng gói và vận hành ứng dụng đa container với Docker/Docker Compose, quản lý image tập trung trên Amazon ECR và Docker Hub.
  * Triển khai thành công kiến trúc microservice (frontend/backend) trên Amazon ECS với ALB, Cloud Map service discovery và cơ chế rolling update.
* **Infrastructure as Code cho ECS (AWS CDK TypeScript):**
  * Xây dựng bộ CDK TypeScript stack hoàn chỉnh cho ứng dụng Spring Boot chạy trên ECS Fargate kết nối DynamoDB, Network Load Balancer, API Gateway VPC Link và AWS X-Ray.
* **Tự động hóa CI/CD & DevOps (CodeBuild, CodeDeploy & CodePipeline):**
  * Thiết lập đa dạng luồng CI/CD cho ECS từ GitLab, GitHub Actions đến AWS CodeBuild, kèm giám sát Container Insights và thu thập log qua FireLens.
  * Hoàn thiện pipeline triển khai tự động lên EC2 bằng AWS CodePipeline kết nối CodeCommit, CodeBuild và CodeDeploy.
