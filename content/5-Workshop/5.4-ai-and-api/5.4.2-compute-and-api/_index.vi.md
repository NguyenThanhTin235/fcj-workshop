---
title: "Triển khai Compute và API Stack"
weight: 2
chapter: false
pre: "<b>5.4.2. </b>"
---

#### Thành phần triển khai (`infra/lib/stacks/compute-and-api-stack.ts`)

Stack `cv-portal-dev-compute-and-api` cung cấp toàn bộ REST API cho Frontend và các hàng đợi tác vụ phụ trợ:
- **API Gateway REST (`RestApi`) & `CognitoAuthorizer`:** Định tuyến các endpoint công khai và các endpoint yêu cầu xác thực JWT từ Cognito.
- **AWS WAF Association (`ApiGatewayWebAclAssociation`):** Gắn `RegionalWebAcl` vào `RestApi`.
- **Amazon CloudFront (`ApiDistribution`):** Phân phối và cache có kiểm soát cho các Public API (`PublicApiCachePolicy`).
- **AWS Lambda Functions:** `health`, `jobs`, `companies`, `applications`, `users`, `ai-review`, `cv-assistant`, `privacy`, `dsr-anonymize`, `admin`, `accounts`, `monitoring`, `notifications`, `cv-analysis-worker`.
- **Amazon SQS:** `CvAnalysisQueue` / `CvAnalysisDlq` (cho trợ lý cải thiện CV) và `NotificationQueue` / `NotificationDlq` (cho thông báo).

#### Lệnh triển khai

```bash
npx cdk deploy cv-portal-dev-compute-and-api --require-approval never
```

#### Kiểm tra API Gateway và Lambda trên Console

![API Gateway Jobs Routes](/images/5-workshop/aws-apigateway-jobs-routes.png)

![API Gateway Applications Routes](/images/5-workshop/aws-apigateway-applications-routes.png)

![API Gateway Companies Routes](/images/5-workshop/aws-apigateway-companies-routes.png)

![Lambda Functions](/images/5-workshop/aws-lambda-functions-phase2.jpg)
