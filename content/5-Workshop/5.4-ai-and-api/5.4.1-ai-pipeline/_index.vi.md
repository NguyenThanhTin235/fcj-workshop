---
title: "Triển khai AI Pipeline và WebSocket Stack"
weight: 1
chapter: false
pre: "<b>5.4.1. </b>"
---

#### Thành phần triển khai (`infra/lib/stacks/ai-pipeline-stack.ts`)

Stack `cv-portal-dev-ai-pipeline` kết nối sự kiện từ `QuarantineBucket` đến luồng xử lý AI bất đồng bộ và thông báo thời gian thực:
- **Amazon EventBridge (`GuardDutyCleanScanRule`):** Lắng nghe sự kiện GuardDuty xác nhận file CV sạch (`NO_THREATS_FOUND`) và chuyển vào `CvQueue`.
- **EventBridge Pipes (`CvQueueToSfnPipe`):** Nối trực tiếp `CvQueue` tới `AiStateMachine` mà không cần Lambda trung gian.
- **AWS Step Functions (`AiStateMachine`):** Điều phối 5 bước xử lý CV:
  1. `resolve` (`backend/functions/pipeline/resolve/index.ts`): Xác thực metadata và file trên S3.
  2. `extract` (`backend/functions/pipeline/extract/index.ts`): Gọi **Amazon Textract** trích xuất văn bản từ CV.
  3. `score` (`backend/functions/pipeline/score/index.ts`): Gọi **Amazon Bedrock** (`us.anthropic.claude-haiku-4-5-20251001-v1:0`) chấm điểm mức độ phù hợp với JD và validate đầu ra bằng Zod.
  4. `persist` (`backend/functions/pipeline/persist/index.ts`): Lưu kết quả chấm điểm vào DynamoDB `MainTable`.
  5. `send-email` (`backend/functions/pipeline/send-email/index.ts`): Gửi email thông báo qua **Amazon SES**.
- **API Gateway WebSocket (`webSocketApi`, `webSocketStage`):** Quản lý kết nối (`connect`, `disconnect`, `notify`) để đẩy trạng thái xử lý về trình duyệt theo thời gian thực.

#### Lệnh triển khai

```bash
npx cdk deploy cv-portal-dev-ai-pipeline --require-approval never
```

![Amazon EventBridge Pipe cv-portal-dev-cv-to-sfn-pipe](/images/5-workshop/aws-eventbridge-pipe.png)
