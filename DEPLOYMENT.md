# Docker & AWS Deployment Guide

This guide provides instructions on how to containerize the **PIMCO Bank WhatsApp Admin Dashboard** and deploy it to AWS.

## 1. Local Development with Docker

To test the Docker image locally, follow these steps:

### Build the Docker Image
```bash
docker build -t pimco-admin-app .
```

### Run the Container Locally
```bash
docker run -p 3000:3000 pimco-admin-app
```
*Your app will be available at `http://localhost:3000`.*

---

## 2. Deploying to AWS (ECR & App Runner)

AWS App Runner is the easiest way to deploy containerized web apps.

### Step A: Create an ECR Repository
1. Log in to the [AWS Management Console](https://console.aws.amazon.com/).
2. Navigate to **Elastic Container Registry (ECR)**.
3. Click **Create repository** and name it `pimco-admin-app`.

### Step B: Push Image to ECR
Run these commands in your terminal (replace `<AWS_ACCOUNT_ID>` and `<REGION>` with your actual details):

```bash
# 1. Authenticate Docker to your ECR registry
aws ecr get-login-password --region <REGION> | docker login --username AWS --password-stdin <AWS_ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com

# 2. Tag your image
docker tag pimco-admin-app:latest <AWS_ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/pimco-admin-app:latest

# 3. Push the image
docker push <AWS_ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/pimco-admin-app:latest
```

### Step C: Deploy to AWS App Runner
1. Navigate to **AWS App Runner** in the console.
2. Click **Create service**.
3. Source: **Container registry**.
4. Provider: **Amazon ECR**.
5. Container image URI: Select the image you just pushed.
6. Deployment settings: **Automatic** (so it redeploys when you push a new image).
7. Service configuration:
   - **Port**: 3000
   - **Environment Variables**: Add your `GEMINI_API_KEY` and any other secrets.
8. Review and **Create**.

---

## 3. Alternative: Deploying to ECS (Fargate)

If you prefer ECS, use the following high-level steps:
1. **Create a Cluster** in ECS (Fargate).
2. **Define a Task Definition** using the ECR image URI and Port 3000.
3. **Create a Service** to run the task and connect it to an **Application Load Balancer (ALB)**.

---
