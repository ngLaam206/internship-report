---
title: "Blog 3 - Project Lessons & SAA-C03 Roadmap"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Real-World AWS Project Lessons & Solutions Architect – Associate (SAA-C03) Study Roadmap

## 1. Five Honest Lessons from My 10-Week Beginner Journey
Looking back at 10 weeks of learning AWS from scratch, these were the biggest practical lessons for me:

1. **Use SSM Session Manager instead of opening SSH port `22`:** It feels intimidating at first, but once you attach `AmazonSSMManagedInstanceCore` to an EC2 Role, connecting without `.pem` keys or open ports is much cleaner.
2. **Remember Ephemeral Ports (`1024-65535`) on Network ACLs:** One of the most common beginner bugs when testing custom NACLs is allowing port `80` inbound while forgetting return ports outbound.
3. **Keep Passwords Out of GitHub:** Putting RDS passwords inside **Secrets Manager** or **Parameter Store** saves you from accidentally leaking secrets in commits.
4. **Use SQS to Protect Your Database:** Sending requests into an SQS queue before a Lambda writes to the database keeps APIs fast and prevents crashes during bursts.
5. **Always Check the Billing Dashboard After Labs:** Practicing CloudFormation (`delete-stack`) makes cleanup fast, and checking Billing ensures no NAT Gateway or RDS instance was left behind.

---

## 2. How Our 10-Week Labs Connect to the SAA-C03 Exam
The **AWS Certified Solutions Architect – Associate (SAA-C03)** exam covers 4 main domains, and almost every lab from Weeks 1–9 maps straight to them:

| SAA-C03 Domain | Weight | What I Practiced in Weeks 1–10 |
| --- | --- | --- |
| **1. Secure Architectures** | **30%** | Root MFA, IAM JSON Policies & Roles (W1); SG vs. NACL (W2); SSM & S3 Gateway Endpoint (W3); Secrets Manager (W4); CloudFront OAC + WAF + CloudTrail (W6). |
| **2. Resilient Architectures** | **26%** | 2-AZ VPC (W2); ALB + ASG Multi-AZ & S3 Versioning (W3); RDS Multi-AZ & Backups (W4); SQS + DLQ + SNS (W5); Route 53 routing (W6). |
| **3. High-Performing Architectures** | **24%** | EBS vs. S3 (W3); RDS vs. DynamoDB Partition/Sort Keys (W4); Lambda + API Gateway (W5); CloudFront CDN (W6); Docker + ECS Fargate (W8). |
| **4. Cost-Optimized Architectures** | **20%** | AWS Budgets `$1–$5` (W1); S3 Gateway Endpoints & Lifecycle Rules (W3); Serverless & DynamoDB On-Demand (W4–W5); Pricing Calculator & Week 10 cleanup (W7, W10). |

---

## 3. A Realistic 6-Week Study Plan for SAA-C03
- **Weeks 1–2:** Review core networking & security (IAM, VPC, IGW/NAT, SG vs. NACL, VPC Endpoints, RDS Multi-AZ).
- **Weeks 3–4:** Review Serverless, Storage & Containers (S3 Storage Classes, SQS/SNS, CloudFront OAC, WAF, ECS Fargate).
- **Weeks 5–6:** Take timed 65-question practice tests (e.g., AWS Skill Builder / Tutorials Dojo), read explanations carefully for every wrong answer, and book the exam.

---

## 4. Final Thought
The best way to prepare for AWS certifications is not memorizing slides—it is breaking things in your own sandbox, fixing Security Groups and IAM policies, and deploying a real project from start to finish.
