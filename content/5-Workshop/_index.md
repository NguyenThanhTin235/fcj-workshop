---
title: "Workshop"
weight: 5
chapter: false
pre: "<b>5. </b>"
---

# Building an AI-Powered CV Screening Portal with Pure Serverless Architecture on AWS

#### Overview

**AI CV Screening Portal** (`cv-portal`) is an AI-driven recruitment platform built entirely on a **Pure Serverless** architecture on AWS. The system enables candidates to upload CVs (PDF/DOCX), automatically scans for malware with **Amazon GuardDuty Malware Protection**, extracts text using **Amazon Textract**, scores job description (JD) compatibility with **Amazon Bedrock** (`us.anthropic.claude-haiku-4-5-20251001-v1:0`), stores data in **Amazon DynamoDB**, and sends real-time notifications via **WebSocket** and emails via **Amazon SES**.

In this workshop, you will manually configure the entire infrastructure step by step directly on the **AWS Management Console**, deploy the React/Vite frontend to **AWS Amplify Hosting**, test the automated CV processing pipeline, monitor the system through **Amazon CloudWatch**, and safely clean up all resources.

#### Contents

1. [5.1. Overview and System Architecture](5.1-workshop-overview/)
2. [5.2. Prerequisites](5.2-prerequiste/)
3. [5.3. Core Infrastructure Setup: Storage, Queue, and Auth](5.3-core-infra/)
4. [5.4. AI Pipeline, API, and Observability Setup](5.4-ai-and-api/)
5. [5.5. Frontend Deployment, Seeding, and Testing](5.5-frontend-and-testing/)
6. [5.6. Advanced: Security, DSR Privacy, and Cost Optimization](5.6-advanced/)
7. [5.7. Resource Cleanup](5.7-cleanup/)
