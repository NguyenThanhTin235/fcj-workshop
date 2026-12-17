---
title: "Worklog Week 11"
date: 2026-10-05
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

**Duration:** 14/12/2026 → 18/12/2026  
**Topic:** Containerization (Docker), Container Orchestration (Amazon ECS & CDK), and CI/CD Pipelines (GitLab, GitHub Actions, CodeBuild, CodeDeploy & CodePipeline)  
**Status:** Completed

### Objectives for Week 11:

* Containerize applications with Docker and Docker Compose, and push container images to Amazon ECR and Docker Hub
* Orchestrate containerized microservices on Amazon ECS with Cloud Map service discovery, Application Load Balancer (ALB), rolling deployments, and service scaling
* Provision production-grade ECS Fargate infrastructure with AWS CDK TypeScript (Spring Boot, ECR, VPC, DynamoDB, NLB, API Gateway VPC Link, and AWS X-Ray observability)
* Build automated CI/CD pipelines for Amazon ECS using GitLab Runner, GitHub Actions, and AWS CodeBuild, along with CloudWatch Container Insights and FireLens log routing
* Automate end-to-end application builds and deployments to EC2 using AWS CodeCommit, CodeBuild, CodeDeploy, and AWS CodePipeline

---

### Planned Tasks for This Week:

| Day | Task | Start Date | End Date | Resource Link |
| --- | --- | --- | --- | --- |
| Mon | - Deploy and test application locally, then provision VPC, Security Groups, IAM Roles, RDS, and EC2<br>- Package and run the application using Docker images and Docker Compose<br>- Push Docker images to Amazon ECR and Docker Hub, then clean up resources | 14/12/2026 | 14/12/2026 | <https://000015.awsfcaj.com/> |
| Tue | - Prepare VPC/NAT Gateway/Route Tables and push container images to ECR and Docker Hub<br>- Register namespace in AWS Cloud Map, create ECS Cluster, Task Definitions (frontend/backend), Target Groups, and ALB<br>- Deploy ECS Services with rolling deployments and scaling, test end-to-end, and clean up resources | 15/12/2026 | 15/12/2026 | <https://000016.awsfcaj.com/> |
| Wed | - Prepare Spring Boot service with DynamoDB/X-Ray, build Dockerfile, and push image to ECR via AWS CDK TypeScript<br>- Implement CDK stacks for VPC/NAT Gateway, DynamoDB, ECS Fargate + NLB, and API Gateway + VPC Link<br>- Enable AWS X-Ray observability, deploy a new image revision, and clean up resources | 16/12/2026 | 16/12/2026 | <https://000118.awsfcaj.com/> |
| Thu | - Set up CI/CD pipelines deploying containers to Amazon ECS via GitLab Runner, GitHub Actions, and AWS CodeBuild<br>- Configure monitoring with CloudWatch Container Insights and route container logs to S3 using FireLens<br>- Verify pipeline results and clean up ECS, ECR, RDS, VPC, and S3 resources | 17/12/2026 | 17/12/2026 | <https://000017.awsfcaj.com/> |
| Fri | - Prepare S3 bucket, Git credentials/connection, Service Role, EC2 Instance Profile, and CodeDeploy Agent<br>- Configure AWS CodeCommit, CodeBuild, CodeDeploy, and AWS CodePipeline for automated EC2 deployments and DevOps workflows<br>- Troubleshoot pipeline stages, wrap up Week 11, and clean up all remaining lab resources | 18/12/2026 | 18/12/2026 | <https://000023.awsfcaj.com/><br><https://000152.awsfcaj.com/> |

---

### Key Outcomes for Week 11:

* **Containerization & Orchestration (Docker & Amazon ECS):**
  * Built and ran multi-container applications with Docker and Docker Compose, managing images in Amazon ECR and Docker Hub.
  * Deployed scalable frontend/backend ECS services behind an Application Load Balancer with AWS Cloud Map service discovery and rolling updates.
* **Infrastructure as Code for ECS (AWS CDK TypeScript):**
  * Authored modular CDK TypeScript stacks for a Spring Boot microservice on ECS Fargate integrated with DynamoDB, Network Load Balancer, API Gateway VPC Link, and AWS X-Ray tracing.
* **CI/CD & DevOps Automation (CodeBuild, CodeDeploy & CodePipeline):**
  * Implemented container CI/CD pipelines across GitLab CI, GitHub Actions, and AWS CodeBuild, backed by CloudWatch Container Insights and FireLens S3 log routing.
  * Automated EC2 application delivery end-to-end using AWS CodePipeline orchestrating CodeCommit, CodeBuild, and CodeDeploy.
