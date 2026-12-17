---
title: "Verify Core Resources on AWS Console"
weight: 3
chapter: false
pre: "<b>5.3.3. </b>"
---

After configuring the core resources on the AWS Console, verify the following:

1. **Amazon S3 & GuardDuty Malware Protection:** Verify `QuarantineBucket` has Block Public Access enabled and `QuarantineMalwareProtectionPlan` attached.

![S3 Quarantine Block Public Access](/images/5-workshop/aws-s3-quarantine-block-public-access.png)

![GuardDuty Malware Protection Plan](/images/5-workshop/aws-s3-guardduty-malware-plan.png)

2. **Amazon Cognito:** Verify `UserPool` and all 6 RBAC groups are created.

![Cognito User Pool](/images/5-workshop/aws-cognito-user-pool.png)

3. **Amazon DynamoDB:** Verify `MainTable` is Active.

![DynamoDB MainTable](/images/5-workshop/aws-dynamodb-items-phase2.jpg)
