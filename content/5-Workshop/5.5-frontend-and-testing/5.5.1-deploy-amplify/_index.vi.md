---
title: "Deploy Frontend lên AWS Amplify Hosting"
weight: 1
chapter: false
pre: "<b>5.5.1. </b>"
---

#### Cấu hình Build (`amplify.yml`)

Frontend sử dụng React 18, Vite 5 và React Router DOM 6 (`frontend/package.json`). File `amplify.yml` ở thư mục gốc đã cấu hình sẵn:
- Cài đặt dependencies (`npm ci`) và build (`npm run build`) trong thư mục `frontend/`.
- Xuất artifact tại `frontend/dist`.
- Gắn các HTTP Security Headers: `Strict-Transport-Security`, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`.

#### Các bước triển khai trên AWS Amplify Console

1. Mở **AWS Amplify Console** -> **Create new app**.
2. Kết nối repository GitHub chứa mã nguồn dự án và chọn nhánh chính (ví dụ `main`).
3. Amplify tự động nhận diện file `amplify.yml`. Khai báo các biến môi trường (API URL, Cognito User Pool ID, App Client ID, WebSocket URL) đã tạo ở mục 5.3 và 5.4.
4. Chạy build và chờ trạng thái **Deployed**.

![Amplify Console Deployed](/images/5-workshop/aws-amplify-console-deployed.png)

![Amplify Hosting Live](/images/5-workshop/aws-amplify-hosting-live.png)
