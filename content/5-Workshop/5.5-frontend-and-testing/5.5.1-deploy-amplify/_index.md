---
title: "Deploy Frontend to AWS Amplify Hosting"
weight: 1
chapter: false
pre: "<b>5.5.1. </b>"
---

#### Build Configuration (`amplify.yml`)

The Frontend uses React 18, Vite 5, and React Router DOM 6 (`frontend/package.json`). The `amplify.yml` file at the repository root is preconfigured to:
- Install dependencies (`npm ci`) and build (`npm run build`) inside `frontend/`.
- Output artifacts from `frontend/dist`.
- Attach HTTP Security Headers: `Strict-Transport-Security`, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`.

#### Deployment Steps on AWS Amplify Console

1. Open **AWS Amplify Console** -> **Create new app**.
2. Connect the GitHub repository containing the project source code and select the main branch (e.g., `main`).
3. Amplify automatically detects `amplify.yml`. Configure environment variables (API URL, Cognito User Pool ID, App Client ID, WebSocket URL) created in Sections 5.3 and 5.4.
4. Run the build and wait for the **Deployed** status.

![Amplify Console Deployed](/images/5-workshop/aws-amplify-console-deployed.png)

![Amplify Hosting Live](/images/5-workshop/aws-amplify-hosting-live.png)
