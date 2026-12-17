---
title: "Kiểm tra tài nguyên lõi trên AWS Console"
weight: 3
chapter: false
pre: "<b>5.3.3. </b>"
---

Sau khi triển khai xong hai Stack đầu tiên, thực hiện kiểm tra xác nhận trên AWS Console:

1. **AWS CloudFormation:** Xác nhận các Stack đã ở trạng thái `CREATE_COMPLETE`.

![CloudFormation Stacks](/images/5-workshop/aws-cloudformation-stacks-phase2.png)

2. **Amazon S3 & GuardDuty Malware Protection:** Kiểm tra `QuarantineBucket` đã bật Block Public Access và đã gắn `QuarantineMalwareProtectionPlan`.

![S3 Quarantine Block Public Access](/images/5-workshop/aws-s3-quarantine-block-public-access.png)

![GuardDuty Malware Protection Plan](/images/5-workshop/aws-s3-guardduty-malware-plan.png)

3. **Amazon Cognito:** Kiểm tra `UserPool` và 6 nhóm quyền RBAC đã được tạo đầy đủ.

![Cognito User Pool](/images/5-workshop/aws-cognito-user-pool.png)

4. **Amazon DynamoDB:** Kiểm tra bảng `MainTable` đã sẵn sàng (Active).

![DynamoDB MainTable](/images/5-workshop/aws-dynamodb-items-phase2.jpg)
