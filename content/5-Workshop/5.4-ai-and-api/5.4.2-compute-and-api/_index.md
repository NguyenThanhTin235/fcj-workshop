---
title: "Deploy Compute and API Stack"
weight: 2
chapter: false
pre: "<b>5.4.2. </b>"
---

#### Deployed Components (`infra/lib/stacks/compute-and-api-stack.ts`)

The `cv-portal-dev-compute-and-api` Stack provides the full REST API for the Frontend and supporting task queues:
- **API Gateway REST (`RestApi`) & `CognitoAuthorizer`:** Routes public endpoints and endpoints requiring Cognito JWT authentication.
- **AWS WAF Association (`ApiGatewayWebAclAssociation`):** Attaches `RegionalWebAcl` to `RestApi`.
- **Amazon CloudFront (`ApiDistribution`):** Distributes and caches public APIs (`PublicApiCachePolicy`).
- **AWS Lambda Functions:** `health`, `jobs`, `companies`, `applications`, `users`, `ai-review`, `cv-assistant`, `privacy`, `dsr-anonymize`, `admin`, `accounts`, `monitoring`, `notifications`, `cv-analysis-worker`.
- **Amazon SQS:** `CvAnalysisQueue` / `CvAnalysisDlq` (for the CV improvement assistant) and `NotificationQueue` / `NotificationDlq` (for notifications).

#### Deployment Command

```bash
npx cdk deploy cv-portal-dev-compute-and-api --require-approval never
```

#### Verify API Gateway and Lambda on Console

![API Gateway Jobs Routes](/images/5-workshop/aws-apigateway-jobs-routes.png)

![API Gateway Applications Routes](/images/5-workshop/aws-apigateway-applications-routes.png)

![API Gateway Companies Routes](/images/5-workshop/aws-apigateway-companies-routes.png)

![Lambda Functions](/images/5-workshop/aws-lambda-functions-phase2.jpg)
