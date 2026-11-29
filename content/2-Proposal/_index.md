---
title: "Proposal"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Web & Order Processing App on AWS
## A Beginner-Friendly Well-Architected Cloud Project

### 1. Executive Summary
This proposal summarizes my final internship project for the 10-week **Workforce Bootcamp - First Cloud AI Journey (FCAJ)** program. The goal is to build a practical **Web & Order Processing Application** on AWS using the skills I learned in Weeks 1–6 and applying the **6 Pillars of the AWS Well-Architected Framework**: a static frontend on **Private S3 + CloudFront + AWS WAF**, a backend API running on **ECS Fargate / Lambda + API Gateway + SQS + SNS**, and isolated databases (**Amazon RDS + DynamoDB**) inside a **2-AZ VPC**, managed via **IaC** and **GitHub Actions**.

---

### 2. Problem Statement & Solution

#### Why Move Away from a Single EC2 Server?
When beginners first deploy a web app, they often put the frontend, backend, and database all on one public EC2 server. That causes several common problems:
- **Security Risks:** Opening SSH port `22` or database ports to the public internet, or keeping passwords inside `.env` files on GitHub.
- **Slowdowns During Traffic Spikes:** If many orders arrive at once, a single server handling everything synchronously can freeze or drop requests.
- **Manual Setup Mistakes:** Clicking everything manually in the AWS Console makes it hard to rebuild or clean up resources reliably.

#### Proposed AWS Solution
- **Fast & Protected Frontend:** Store static web files in a private **Amazon S3** bucket served via **Amazon CloudFront** (using OAC so S3 stays private) and protected by **AWS WAF** + **Route 53**.
- **2-AZ Custom VPC:** Separate **2 Public Subnets** (for ALB) and **2 Private Subnets** (for backend & database), plus an **S3 VPC Gateway Endpoint** so internal S3 access stays private and avoids NAT Gateway charges.
- **Container + Async Serverless Backend:** Run main APIs on **Amazon ECS (AWS Fargate)** behind an **ALB**, and handle incoming orders asynchronously through **API Gateway -> Lambda -> SQS -> Worker Lambda -> SNS**.
- **Safe Database & Password Storage:** Store relational records in **Amazon RDS** (Private Subnet) and fast order logs in **Amazon DynamoDB**, keeping DB passwords in **AWS Secrets Manager** / **SSM Parameter Store**.
- **Monitoring & Automation:** Track logs/alerts with **CloudWatch + CloudTrail**, define infrastructure with **CloudFormation**, and automate deployments using **GitHub Actions**.

---

### 3. Solution Architecture

{{< mermaid >}}
flowchart LR
    User["Users"] --> R53["Amazon Route 53"]
    R53 --> CF["CloudFront + AWS WAF"]
    CF -- "OAC" --> S3["Private S3 Frontend"]
    CF --> ALB["Application Load Balancer"]
    CF --> APIGW["Amazon API Gateway"]

    subgraph VPC["Custom VPC 10.0.0.0/16 (2 AZs)"]
        ALB --> ECS["ECS Fargate (Private Subnets)"]
        ECS --> RDS["Amazon RDS (Private Subnets)"]
        ECS -. "Private Route" .-> VPCE["S3 Gateway Endpoint"]
        VPCE --> S3Data["Private S3 Bucket"]
    end

    APIGW --> L1["Ingest Lambda"]
    L1 --> SQS["Amazon SQS + DLQ"]
    SQS --> L2["Worker Lambda"]
    L2 --> DDB["Amazon DynamoDB"]
    L2 --> SNS["Amazon SNS Email"]
    ECS -. "IAM Role" .-> SM["Secrets Manager / SSM"]
    L2 -. "IAM Role" .-> SM
{{< /mermaid >}}

#### Applying the 6 AWS Well-Architected Pillars
1. **Operational Excellence:** Use CloudFormation templates for setup/cleanup and GitHub Actions to deploy updates automatically.
2. **Security:** Enable Root MFA, Least Privilege IAM Roles, Private Subnets, CloudFront OAC, WAF rules, SSM Session Manager (no port `22`), and Secrets Manager.
3. **Reliability:** Spread subnets across 2 AZs, use SQS queues (+ DLQ) so traffic bursts do not crash the database, and enable RDS backups.
4. **Performance Efficiency:** Use CloudFront CDN caching closer to users and fast DynamoDB key queries.
5. **Cost Optimization:** Use Serverless pay-per-use services (`Lambda`, `SQS`, `DynamoDB On-Demand`), free S3 Gateway Endpoints, and `$1–$5` AWS Budgets alerts.
6. **Sustainability:** Let serverless/Fargate scale down when idle and clean up all test resources right after demos.

---

### 4. Implementation Plan (Weeks 7 – 10)
- **Week 7:** Design architecture using the 6 Well-Architected Pillars, estimate budget via AWS Pricing Calculator, and finalize `2-Proposal` + Blog #2.
- **Week 8:** Package backend with Docker -> ECR -> ECS Fargate behind ALB and prepare starter CloudFormation/Terraform IaC templates.
- **Week 9:** Deploy the full project, set up basic GitHub Actions CI/CD, and document step-by-step guides inside `5-Workshop`.
- **Week 10:** Check AWS Billing Dashboard, delete all lab/project resources cleanly, write Blog #3 (`SAA-C03` & lessons learned), and publish the Hugo report.

---

### 5. Budget Estimation (AWS Pricing Calculator)
Comparison between **Student Lab Demo Mode** (short testing sessions + immediate cleanup) and an estimated **Light Monthly Production** setup (`ap-southeast-1`):

| AWS Service | What It Runs | Student Demo (Target) | Light Monthly Est. |
| --- | --- | --- | --- |
| **VPC & NAT Gateway** | 2-AZ VPC, S3 Gateway Endpoint ($0); 1 NAT GW (`~4h` demo vs. `730h` month) | ~$0.25 | ~$33.00 |
| **ALB + ECS Fargate** | 1 ALB + 2 small Fargate tasks (`0.25 vCPU`, `0.5 GB`) | ~$0.40 | ~$24.50 |
| **API Gateway + Lambda + SQS + SNS** | Covered under AWS Free Tier | $0.00 | ~$0.50 |
| **Amazon RDS** | `db.t3.micro` (`20 GB gp3`, Free Tier eligible for 12 months) | $0.00 | ~$28.00 |
| **DynamoDB + S3 + CloudFront** | Low storage & traffic (<10 GB) | $0.00 | ~$1.50 |
| **AWS WAF + Secrets Manager + CloudWatch** | 1 Web ACL, 1 Secret, standard Logs/Alarms | ~$0.60 | ~$7.50 |
| **Estimated Total** | **Protected by AWS Budgets ($1 / $3 / $5 alerts)** | **< $2.00 total** | **~$95.00 / month** |

---

### 6. Risks & Simple Prevention Steps
- **Forgetting to delete NAT Gateway / RDS / ALB:** Keep `$1–$5` AWS Budgets active and follow the Week 10 teardown checklist immediately after demos.
- **Accidentally pushing passwords to GitHub:** Never commit `.env` files; store DB credentials in Secrets Manager / Parameter Store.
- **Database overload on sudden bursts:** Route order writes through SQS + DLQ instead of hitting the database directly.

---

### 7. Expected Outcomes
- Successfully deploy a complete multi-service AWS project applying everything learned in Weeks 1–9.
- Keep total internship AWS sandbox spending under `$5`.
- Build a clean, honest portfolio (`2-Proposal`, `3-BlogsPosted`, `5-Workshop`) ready for internship evaluation.
