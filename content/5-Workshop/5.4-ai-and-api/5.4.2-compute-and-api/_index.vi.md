---
title: "Thiết lập Lambda, API Gateway REST và CloudFront"
weight: 2
chapter: false
pre: "<b>5.4.2. </b>"
---

#### 1. Tạo các SQS Queues phụ trợ và Lambda Functions nghiệp vụ

1. Mở **Amazon SQS Console**, tạo thêm 2 cặp hàng đợi (Main + DLQ): `CvAnalysisQueue` / `CvAnalysisDlq` và `NotificationQueue` / `NotificationDlq`.
2. Mở **AWS Lambda Console**, tạo các Lambda Functions từ `backend/functions/api/*` (`health`, `jobs`, `companies`, `applications`, `users`, `ai-review`, `cv-assistant`, `privacy`, `admin`, `monitoring`, `notifications`), `backend/functions/pipeline/dsr-anonymize` và `backend/functions/worker/notification-dispatcher`.
3. Cấu hình biến môi trường (`MAIN_TABLE_NAME`, `QUARANTINE_BUCKET_NAME`, `CV_QUEUE_URL`, `USER_POOL_ID`, `WS_CALLBACK_URL`) và IAM Role theo nguyên tắc Least Privilege cho từng function.

#### 2. Tạo API Gateway REST và gắn WAF

1. Mở **Amazon API Gateway Console** -> **Create API** -> chọn **REST API**.
2. Tại mục **Authorizers**, tạo **Cognito Authorizer** trỏ tới `cv-portal-dev-user-pool`.
3. Tạo các Resources và Methods (`/jobs`, `/companies`, `/applications`, `/users`, `/ai-review`, `/cv-assistant`, `/privacy`, `/admin`, `/monitoring`, `/notifications`, `/health`) trỏ tới các Lambda tương ứng; bật **Cognito Authorizer** cho các route yêu cầu đăng nhập.
4. Nhấp **Deploy API** lên stage `dev`.
5. Mở **AWS WAF & Shield Console** -> chọn `cv-portal-dev-regional-web-acl` -> tab **Associated AWS resources** -> **Add AWS resources** -> gắn vào API Gateway stage `dev`.

#### 3. Tạo Amazon CloudFront Distribution

1. Mở **Amazon CloudFront Console** -> **Create distribution**.
2. Chọn **Origin domain** là domain của API Gateway REST vừa deploy, tạo Cache Policy cho các Public API (`GET /jobs`, `GET /companies`) -> nhấp **Create distribution**.

#### Kiểm tra API Gateway và Lambda trên Console

![API Gateway Jobs Routes](/images/5-workshop/aws-apigateway-jobs-routes.png)

![API Gateway Applications Routes](/images/5-workshop/aws-apigateway-applications-routes.png)

![API Gateway Companies Routes](/images/5-workshop/aws-apigateway-companies-routes.png)

![Lambda Functions](/images/5-workshop/aws-lambda-functions-phase2.jpg)
