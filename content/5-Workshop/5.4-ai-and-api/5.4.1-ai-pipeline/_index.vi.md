---
title: "Thiết lập AI Pipeline và WebSocket API"
weight: 1
chapter: false
pre: "<b>5.4.1. </b>"
---

#### 1. Tạo 5 Lambda Functions cho AI Pipeline

Mở **AWS Lambda Console** (region `us-east-1`), tạo lần lượt 5 function Node.js 20.x từ mã nguồn `backend/functions/pipeline/`:
1. `resolve` (`backend/functions/pipeline/resolve/index.ts`): Gắn quyền đọc S3 `QuarantineBucket` và DynamoDB `MainTable`.
2. `extract` (`backend/functions/pipeline/extract/index.ts`): Gắn quyền gọi **Amazon Textract** (`textract:StartDocumentTextDetection`, `textract:GetDocumentTextDetection`) và đọc/ghi S3.
3. `score` (`backend/functions/pipeline/score/index.ts`): Gắn quyền gọi **Amazon Bedrock** (`bedrock:InvokeModel` với model `us.anthropic.claude-haiku-4-5-20251001-v1:0`).
4. `persist` (`backend/functions/pipeline/persist/index.ts`): Gắn quyền ghi vào DynamoDB `MainTable`.
5. `send-email` (`backend/functions/pipeline/send-email/index.ts`): Gắn quyền gọi **Amazon SES** (`ses:SendEmail`).

#### 2. Tạo AWS Step Functions (`AiStateMachine`)

1. Mở **AWS Step Functions Console** -> chọn **State machines** -> nhấp **Create state machine**.
2. Chọn **Write your workflow in code** (Standard workflow), đặt tên `cv-portal-dev-ai-pipeline`.
3. Định nghĩa luồng tuần tự gọi 5 Lambda: `ResolveAndLock` -> `CheckSkipOrRescore` -> `MarkScoring` -> `NotifyScoring` -> `BedrockScore` -> `PersistResult` -> `NotifyCompleted` -> `SendEmailNotification` -> `ScreeningCompleted`.
4. Bật logging tới CloudWatch Log Group và nhấp **Create state machine**.

#### 3. Tạo EventBridge Rule và EventBridge Pipe

1. **EventBridge Rule (`GuardDutyCleanScanRule`):**
   - Mở **Amazon EventBridge Console** -> **Rules** -> **Create rule**.
   - Chọn Event pattern lắng nghe sự kiện `GuardDuty Malware Protection Object Scan Result` với trạng thái `NO_THREATS_FOUND` từ `QuarantineBucket`.
   - Chọn Target là SQS queue `cv-portal-dev-cv-queue`.
2. **EventBridge Pipe (`cv-portal-dev-cv-to-sfn-pipe`):**
   - Chọn **Pipes** ở menu trái -> nhấp **Create pipe**.
   - Đặt tên `cv-portal-dev-cv-to-sfn-pipe`.
   - Chọn **Source** là SQS `cv-portal-dev-cv-queue` và **Target** là Step Functions `cv-portal-dev-ai-pipeline` -> nhấp **Create pipe**.

![Amazon EventBridge Pipe cv-portal-dev-cv-to-sfn-pipe](/images/5-workshop/aws-eventbridge-pipe.png)

#### 4. Tạo API Gateway WebSocket

1. Mở **Amazon API Gateway Console** -> **Create API** -> chọn **WebSocket API**.
2. Tạo 3 Lambda functions từ `backend/functions/ws/` (`connect`, `disconnect`, `notify`) và gắn vào các route `$connect`, `$disconnect`, `notify`.
3. Deploy API lên stage `dev` và lưu lại WebSocket URL.
