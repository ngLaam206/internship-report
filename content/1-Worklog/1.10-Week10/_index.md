---
title: "Week 10 Worklog"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* Check the AWS Billing Dashboard and delete all lab/project resources (EC2, NAT Gateway, RDS, ALB, ECS, S3, CloudFront, WAF) to avoid ongoing charges.
* Write and publish **Blog #3 (`3.3-Blog3`)** sharing real lessons learned from my 10-week project and a practical study plan for **AWS Solutions Architect – Associate (SAA-C03)**.
* Complete personal reflections and feedback inside `content/6-Self-evaluation/` and `content/7-Feedback/`.
* Build and publish the completed Hugo report website cleanly.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Check Billing Dashboard & Delete All AWS Resources: <br>&emsp; + Review AWS Billing Dashboard and Free Tier usage across all Regions <br>&emsp; + Common resources that keep charging if forgotten: NAT Gateway, Elastic IP, RDS, ALB, CloudFront <br>&emsp; + Delete resources in safe dependency order <br> - **Practice:** <br>&emsp; + Disable/delete CloudFront, WAF Web ACL, ECS Service (`Desired=0`), ALB, and Target Groups <br>&emsp; + Delete RDS instance (skip final snapshot), DynamoDB table, Secrets Manager secret, and empty/delete S3 buckets <br>&emsp; + Delete NAT Gateway, release Elastic IPs, run `aws cloudformation delete-stack`, and verify `$0` new charges | 11/30/2026 | 11/30/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Write Blog #3 (`3.3-Blog3`) — Project Lessons & SAA-C03 Roadmap: <br>&emsp; + Reflect on real mistakes and lessons from 10 weeks (e.g. NACL ephemeral ports, forgotten NAT costs, SSM vs. port `22`) <br>&emsp; + Review the 4 AWS SAA-C03 exam domains (Secure, Resilient, High-Performing, Cost-Optimized) <br>&emsp; + Build a realistic 6-week SAA-C03 study plan for beginners <br> - **Practice:** <br>&emsp; + Map what I built in Weeks 1–9 to SAA-C03 exam topics <br>&emsp; + Write **Blog #3 (`3.3-Blog3`)** in both English and Vietnamese <br>&emsp; + Verify all 3 blog posts appear properly under `3-BlogsPosted` | 12/01/2026 | 12/01/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Complete `6-Self-evaluation` & `7-Feedback`: <br>&emsp; + Review my 10-week progress honestly (strengths, skills gained, and areas to improve) <br>&emsp; + Write constructive feedback about the FCAJ learning environment, mentors, and labs <br>&emsp; + Remove all leftover template placeholders across the project <br> - **Practice:** <br>&emsp; + Write `content/6-Self-evaluation/_index.md` and `_index.vi.md` <br>&emsp; + Write `content/7-Feedback/_index.md` and `_index.vi.md` answering all reflection prompts <br>&emsp; + Check `config.toml` author email and homepage student info | 12/02/2026 | 12/02/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Review & Test the Full Hugo Website: <br>&emsp; + Check every page (`1-Worklog` through `7-Feedback`) in both English and Vietnamese <br>&emsp; + Verify all tables, Mermaid diagrams, links, and images display cleanly <br>&emsp; + Fix any typos or formatting glitches <br> - **Practice:** <br>&emsp; + Run `hugo server` locally and browse through all 7 report sections <br>&emsp; + Switch between English (`/`) and Vietnamese (`/vi/`) on each page to check consistency <br>&emsp; + Fix any broken formatting or wording issues | 12/03/2026 | 12/03/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Publish Hugo Site & Final Billing Check: <br>&emsp; + Build the static site with `hugo --gc` and publish to GitHub / hosting <br>&emsp; + Re-check AWS Billing Dashboard one last time to ensure everything is clean <br>&emsp; + Wrap up the 10-week internship report <br> - **Practice:** <br>&emsp; + Run `hugo --gc` and push final project changes <br>&emsp; + Verify AWS Billing Dashboard shows zero active billable resources <br>&emsp; + Finalize everything for FCAJ internship review | 12/04/2026 | 12/04/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 10 Achievements:

* **Full AWS Resource Cleanup & Billing Verification:**
  * Safely shut down and deleted all test/project resources:
    * Removed CloudFront, WAF, ECS Fargate, ALB, RDS, DynamoDB, Secrets Manager, S3 buckets, NAT Gateways, Elastic IPs, and CloudFormation stacks
    * Checked the Billing Dashboard across Regions to make sure no forgotten resources continue charging

* **Blog #3 (`3.3-Blog3`) Published:**
  * Shared practical lessons from my 10-week journey plus a beginner-friendly **SAA-C03** study roadmap connecting hands-on labs to the 4 exam domains

* **Report Completed (`6-Self-evaluation`, `7-Feedback` & Hugo Site):**
  * Filled out honest self-evaluation and program feedback with zero leftover template placeholders
  * Checked all 7 sections in English and Vietnamese, verified Hugo rendering, and finalized the website

* **Key Takeaways:**
  * Completed the full learning cycle from AWS beginner basics (Week 1) to deploying a project with CI/CD and cleaning up safely (Week 10)
  * Built the habit of always checking the Billing Dashboard and deleting resources in the right order
  * Left the internship with a complete personal portfolio (10-week Worklog, Proposal, 3 Blogs, Workshop) and a clear plan to take **SAA-C03**
