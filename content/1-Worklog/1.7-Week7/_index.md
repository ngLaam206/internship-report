---
title: "Week 7 Worklog"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Understand the 6 Pillars of the AWS Well-Architected Framework at a practical level and apply them to my capstone project design.
* Use the AWS Pricing Calculator to estimate monthly and lab-demo infrastructure costs.
* Write and finalize the project proposal inside `content/2-Proposal/` (both English and Vietnamese).
* Complete **Blog #2 (`3.2-Blog2`)**: sharing what I learned about Serverless architecture and saving costs on AWS.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn the 6 Pillars of AWS Well-Architected Framework (Part 1): <br>&emsp; + Operational Excellence (automating setup, keeping good docs) <br>&emsp; + Security (IAM Least Privilege, Private Subnets, Secrets Manager, WAF) <br>&emsp; + Reliability (2-AZ setup, ALB/ASG or SQS decoupling, RDS backups) <br> - **Practice:** <br>&emsp; + Choose my capstone topic: a Cloud-Native Web & Order Processing App applying Weeks 1–6 skills <br>&emsp; + List which AWS services I will use for frontend, backend, async queue, database, and monitoring <br>&emsp; + Sketch a clean architecture diagram for the Proposal | 11/09/2026 | 11/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Learn the 6 Pillars of AWS Well-Architected Framework (Part 2): <br>&emsp; + Performance Efficiency (CloudFront cache, picking the right server/Lambda size) <br>&emsp; + Cost Optimization (Serverless pay-per-use, S3 Gateway Endpoint, turning off unused resources) <br>&emsp; + Sustainability (not leaving idle EC2/servers running 24/7) <br> - **Practice:** <br>&emsp; + Map all 6 Pillars into a checklist for my capstone design <br>&emsp; + Write out the problem statement, solution overview, and expected benefits <br>&emsp; + List common project risks (like forgetting to delete NAT Gateway/RDS) and how to avoid them | 11/10/2026 | 11/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Learn Cost Estimation with AWS Pricing Calculator: <br>&emsp; + How to look up pricing for VPC NAT Gateway, ALB, ECS Fargate, Lambda, RDS, S3, and CloudFront <br>&emsp; + Difference between running 24/7 in production vs. short Free Tier student demo sessions <br>&emsp; + Seeing which services cost the most (usually NAT Gateway and Multi-AZ RDS) <br> - **Practice:** <br>&emsp; + Enter my capstone services into AWS Pricing Calculator <br>&emsp; + Export a simple cost comparison table (Student Demo Cost vs. Monthly Production Estimate) <br>&emsp; + Add the cost breakdown into my Proposal | 11/11/2026 | 11/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Complete `2-Proposal` Documentation: <br>&emsp; + Organize `2-Proposal` clearly: Summary, Problem/Solution, Architecture, 6 Pillars, Timeline, Budget, Risks <br>&emsp; + Make sure English and Vietnamese versions match cleanly <br>&emsp; + Embed a Mermaid diagram so the architecture renders directly in Hugo <br> - **Practice:** <br>&emsp; + Write and format `content/2-Proposal/_index.md` and `_index.vi.md` <br>&emsp; + Remove leftover sample template content (`IoT Weather Platform`) from `2-Proposal` <br>&emsp; + Check in Hugo that all tables and Mermaid diagrams render cleanly | 11/12/2026 | 11/12/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Write Blog #2 (`3.2-Blog2`) on Serverless & Cost Savings: <br>&emsp; + Summarize why Serverless (`API Gateway + Lambda + SQS + DynamoDB`) saves money for student/startup projects <br>&emsp; + List 5 beginner-friendly cost tips learned in Weeks 1–6 (Budgets, SQS Long Polling, Gateway Endpoint, S3 Lifecycle, Log Retention) <br>&emsp; + Keep explanations clear and practical for beginners <br> - **Practice:** <br>&emsp; + Write **Blog #2 (`3.2-Blog2`)**: *"Serverless Architecture & Cloud Cost Optimization on AWS"* (EN & VI) <br>&emsp; + Proofread both `2-Proposal` and `3.2-Blog2` <br>&emsp; + Check `3-BlogsPosted` index page links | 11/13/2026 | 11/13/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 7 Achievements:

* **Applying the 6 AWS Well-Architected Pillars:**
  * Used the framework as a practical design checklist:
    * Checked Security (Private Subnets, OAC, WAF, Secrets Manager), Reliability (2 AZs, SQS queue), Performance (CloudFront), and Cost Optimization (Serverless + Gateway Endpoint + Budgets)
    * Practiced explaining *why* I chose each AWS service rather than picking services at random

* **Cost Estimation with AWS Pricing Calculator:**
  * Built a realistic budget table before building the final project:
    * Compared a full monthly production estimate against a low-cost student sandbox demo (< `$2`–`$5` by using Free Tier and deleting resources right after testing)
    * Spotted that NAT Gateway and RDS hours are the biggest cost items to watch out for

* **Completed `2-Proposal` & Blog #2 (`3.2-Blog2`):**
  * Replaced the template proposal with my own project blueprint in `content/2-Proposal/` (EN & VI)
  * Published **Blog #2 (`3.2-Blog2`)** sharing practical Serverless and AWS cost-saving tips for beginners

* **Key Takeaways:**
  * Learned how to plan an AWS project properly (architecture + 6 Pillars + cost estimate) before starting deployment
  * Realized how helpful AWS Pricing Calculator is for avoiding budget surprises
  * Completed two major internship deliverables (`2-Proposal` and `3.2-Blog2`) on schedule
  * Ready to learn Docker, ECS Fargate, and Infrastructure as Code in Week 8 to prepare for building the project
