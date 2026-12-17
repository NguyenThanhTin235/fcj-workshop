---
title: "Set Up Lambda, API Gateway REST, and CloudFront"
weight: 2
chapter: false
pre: "<b>5.4.2. </b>"
---

#### 1. Create Supporting SQS Queues and Business Lambda Functions

1. Open the **Amazon SQS Console** and create 2 additional queue pairs (Main + DLQ): `CvAnalysisQueue` / `CvAnalysisDlq` and `NotificationQueue` / `NotificationDlq`.
2. Open the **AWS Lambda Console** and create the Lambda Functions from `backend/functions/api/*` (`health`, `jobs`, `companies`, `applications`, `users`, `ai-review`, `cv-assistant`, `privacy`, `admin`, `monitoring`, `notifications`), `backend/functions/pipeline/dsr-anonymize`, and `backend/functions/worker/notification-dispatcher`.
3. Configure environment variables (`MAIN_TABLE_NAME`, `QUARANTINE_BUCKET_NAME`, `CV_QUEUE_URL`, `USER_POOL_ID`, `WS_CALLBACK_URL`) and Least Privilege IAM Roles for each function.

#### 2. Create API Gateway REST and Attach WAF

1. Open the **Amazon API Gateway Console** -> **Create API** -> select **REST API**.
2. Under **Authorizers**, create a **Cognito Authorizer** pointing to `cv-portal-dev-user-pool`.
3. Create Resources and Methods (`/jobs`, `/companies`, `/applications`, `/users`, `/ai-review`, `/cv-assistant`, `/privacy`, `/admin`, `/monitoring`, `/notifications`, `/health`) pointing to their corresponding Lambdas; enable **Cognito Authorizer** on authenticated routes.
4. Click **Deploy API** to stage `dev`.
5. Open the **AWS WAF & Shield Console** -> select `cv-portal-dev-regional-web-acl` -> **Associated AWS resources** tab -> **Add AWS resources** -> associate it with the API Gateway stage `dev`.

#### 3. Create Amazon CloudFront Distribution

1. Open the **Amazon CloudFront Console** -> **Create distribution**.
2. Set **Origin domain** to the newly deployed API Gateway REST domain, create a Cache Policy for Public APIs (`GET /jobs`, `GET /companies`) -> click **Create distribution**.

#### Verify API Gateway and Lambda on Console

![API Gateway Jobs Routes](/images/5-workshop/aws-apigateway-jobs-routes.png)

![API Gateway Applications Routes](/images/5-workshop/aws-apigateway-applications-routes.png)

![API Gateway Companies Routes](/images/5-workshop/aws-apigateway-companies-routes.png)

![Lambda Functions](/images/5-workshop/aws-lambda-functions-phase2.jpg)
