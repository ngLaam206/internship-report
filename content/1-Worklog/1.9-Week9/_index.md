---
title: "Week 9 Worklog"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

* Build and deploy the complete system designed in the Week 7 Proposal.
* Set up a basic CI/CD workflow using GitHub Actions so pushing code automatically updates the deployment.
* Capture architecture diagrams and step-by-step screenshots while testing the full system.
* Organize and polish the step-by-step **S3 VPC Endpoints** workshop documentation inside `content/5-Workshop/` (fixing broken paths and template notices) alongside capturing project deployment evidence so readers can reproduce the lab easily.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Deploy Core Network & Database Layers from Proposal: <br>&emsp; + Launch the 2-AZ VPC, Subnets, IGW, and S3 Gateway Endpoint using the Week 8 CloudFormation template <br>&emsp; + Set up the Private RDS / DynamoDB tables and store DB credentials in Secrets Manager <br>&emsp; + Double-check Security Group connections between App and DB tiers <br> - **Practice:** <br>&emsp; + Run `aws cloudformation deploy` to create the project network foundation <br>&emsp; + Create the project database and secret in Secrets Manager <br>&emsp; + Verify private database connectivity from inside the VPC | 11/23/2026 | 11/23/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Deploy Application, Async Queue & Edge Layers: <br>&emsp; + Deploy the ECS Fargate backend behind ALB and the async `API Gateway -> Lambda -> SQS -> SNS` flow <br>&emsp; + Host the static frontend in Private S3 behind CloudFront OAC + AWS WAF <br>&emsp; + Test all user flows end-to-end <br> - **Practice:** <br>&emsp; + Deploy the backend container to ECS Fargate and test API endpoints <br>&emsp; + Upload frontend files to S3 and connect CloudFront + OAC + WAF <br>&emsp; + Send test requests end-to-end and check CloudWatch Logs and email alerts | 11/24/2026 | 11/24/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Set Up Basic CI/CD with GitHub Actions: <br>&emsp; + How GitHub Actions workflows (`.github/workflows/deploy.yml`) run automatically on `git push` <br>&emsp; + Configuring AWS credentials safely in GitHub (using IAM Role / OIDC or scoped deploy user secrets) <br>&emsp; + Automating S3 sync + CloudFront invalidation or ECR build + ECS update <br> - **Practice:** <br>&emsp; + Create a `.github/workflows/deploy.yml` file in the project repo <br>&emsp; + Configure repository permissions/secrets so GitHub Actions can push updates to AWS <br>&emsp; + Push a small UI/API change and watch GitHub Actions deploy it automatically | 11/25/2026 | 11/25/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Package the S3 VPC Endpoints Workshop in `5-Workshop`: <br>&emsp; + Review `content/5-Workshop/` (`5.1` Overview, `5.2` Prerequisites, `5.3` VPC Access, `5.4` On-Premises, `5.5` Policies, `5.6` Cleanup) <br>&emsp; + Fix broken template sub-links and image paths while linking `5-Workshop` cleanly with Blog #1 and our project's S3 security layer <br>&emsp; + Make sure English and Vietnamese sections match cleanly <br> - **Practice:** <br>&emsp; + Clean up `content/5-Workshop/_index.md` and `_index.vi.md` (remove template reference warnings) <br>&emsp; + Review all `5.1`–`5.6` pages and verify all screenshots in `static/images/5-Workshop/` display properly <br>&emsp; + Walk through the cleanup steps in `5.6-Cleanup` to verify completeness | 11/26/2026 | 11/26/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Final Project Testing & Evidence Collection: <br>&emsp; + Verify the deployed project meets all goals listed in `2-Proposal` <br>&emsp; + Check CloudWatch metrics, WAF blocks, and Billing Dashboard usage <br>&emsp; + Save a clear list of running resources to delete in Week 10 <br> - **Practice:** <br>&emsp; + Run final smoke tests on the live frontend, backend API, and async SQS/SNS pipeline <br>&emsp; + Save architecture diagrams and verification screenshots <br>&emsp; + Document the Week 9 deployment and workshop packaging progress | 11/27/2026 | 11/27/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 9 Achievements:

* **Full Capstone Project Deployment:**
  * Built the complete system planned in my Week 7 Proposal:
    * Deployed the 2-AZ VPC via CloudFormation, Private RDS/DynamoDB + Secrets Manager, ECS Fargate + ALB, async `Lambda + SQS + SNS`, and CloudFront + OAC + WAF
    * Verified that all components communicate properly and log cleanly to CloudWatch

* **Basic CI/CD Pipeline via GitHub Actions:**
  * Automated repetitive manual deployment steps:
    * Wrote a `.github/workflows/deploy.yml` workflow that automatically builds and deploys updates whenever I push code to `main`

* **Workshop Documentation Packaging (`5-Workshop`):**
  * Finalized the step-by-step lab documentation:
    * Polished `content/5-Workshop/` (`5.1` through `5.6`) with clear explanations, architecture diagrams, screenshots, and cleanup instructions so readers can replicate the lab reliably

* **Key Takeaways:**
  * Experienced the full satisfaction of seeing every AWS service learned over 8 weeks work together as one live application
  * Learned how much time GitHub Actions CI/CD saves compared to manually uploading files or rebuilding Docker images every time
  * Understood the discipline required to write clear, reproducible step-by-step workshop instructions for other learners
  * Ready to audit Billing, clean up all running cloud resources, write Blog #3, and wrap up the report in Week 10
