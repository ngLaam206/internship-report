---
title: "Blog 2 - Serverless & Cost Optimization"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Serverless Architecture & Cloud Cost Optimization on AWS

## 1. Why Beginners Accidentally Pay Too Much on AWS
When starting out on AWS, it is easy to leave an EC2 instance, an RDS database, or a NAT Gateway running 24/7 just for a small student project that only gets tested a few hours a week.

During Weeks 5–7 of my internship, learning how **Serverless** works (`API Gateway + Lambda + SQS + DynamoDB`) showed me how to build real APIs and background jobs while paying almost `$0` when there is no traffic.

---

## 2. Always-On EC2 vs. Serverless at a Glance

| What Matters | Always-On EC2 | Serverless (`API Gateway + Lambda + SQS + DynamoDB`) |
| --- | --- | --- |
| **When nobody uses the app** | Still billed hourly for EC2 + EBS | **$0.00** (only billed when requests run) |
| **Handling sudden traffic spikes** | Needs manual or ASG scaling (takes minutes) | Scales automatically; SQS holds messages safely |
| **Server maintenance** | You update Linux and security patches | AWS manages the underlying servers |

---

## 3. Five Simple Cost-Saving Habits Every Beginner Should Use

1. **Set AWS Budgets ($1–$5) on Day 1:** Never skip creating a budget email alert (`$1`, `$3`, `$5`) so you get notified right away if you forget to turn something off.
2. **Use SQS Long Polling (`WaitTimeSeconds = 20`):** Short Polling checks an empty queue repeatedly and wastes API requests; Long Polling waits calmly for new messages.
3. **Add Free S3 / DynamoDB Gateway Endpoints:** Keeps Private Subnet traffic off your NAT Gateway so you don't pay hourly/per-GB NAT fees just to access S3.
4. **Set S3 Lifecycle Rules & CloudWatch Log Retention:** Automatically move old files to cheaper S3 storage after 30–90 days, and set CloudWatch logs to expire (e.g., 14 or 30 days) instead of keeping them forever.
5. **Clean Up NAT Gateways & Elastic IPs Right After Labs:** Remember that an idle NAT Gateway or unattached Elastic IP still adds up on your bill every hour.

---

## 4. Conclusion
You don't need a big budget to learn cloud engineering well. Combining Serverless services with simple habits like Budgets, Gateway Endpoints, and post-lab cleanups keeps your AWS bill near `$0` while building realistic projects.
