---
title: "Giám sát và chạy bộ kiểm thử tự động"
weight: 3
chapter: false
pre: "<b>5.5.3. </b>"
---

#### Chạy các bộ kiểm thử trong dự án

1. **Unit test & Typecheck Backend:**

```bash
cd backend
npm test
```

2. **Kiểm thử kiến trúc Pure Serverless và WAF (`tests/infra/`):**

```bash
node --test tests/infra/verify-pure-serverless.test.mjs
node --test tests/infra/verify-waf.test.mjs
```

3. **Kiểm thử bảo mật (`tests/security/`):**

```bash
node --test tests/security/security-defense.test.mjs
```

4. **Kiểm thử hiệu năng tải đồng thời (tùy chọn với k6):**

```bash
k6 run tests/load/concurrent-50-cv.k6.js
```

#### Kiểm tra Logs và Metrics

Sau khi chạy kiểm thử, mở **CloudWatch Dashboard (`SystemDashboard`)** để quan sát số lượng request API Gateway, thời gian thực thi Lambda, trạng thái SQS/DLQ (đảm bảo DLQ = 0) và tỷ lệ thành công của `AiStateMachine`.
