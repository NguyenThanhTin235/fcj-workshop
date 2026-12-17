---
title: "Monitoring and Automated Test Suites"
weight: 3
chapter: false
pre: "<b>5.5.3. </b>"
---

#### Run Project Test Suites

1. **Backend Unit Tests & Typecheck:**

```bash
cd backend
npm test
```

2. **Pure Serverless Architecture and WAF Tests (`tests/infra/`):**

```bash
node --test tests/infra/verify-pure-serverless.test.mjs
node --test tests/infra/verify-waf.test.mjs
```

3. **Security Tests (`tests/security/`):**

```bash
node --test tests/security/security-defense.test.mjs
```

4. **Concurrent Load Testing (optional with k6):**

```bash
k6 run tests/load/concurrent-50-cv.k6.js
```

#### Inspect Logs and Metrics

After running the tests, open **CloudWatch Dashboard (`SystemDashboard`)** to inspect API Gateway request counts, Lambda execution durations, SQS/DLQ status (ensure DLQ = 0), and the `AiStateMachine` success rate.
