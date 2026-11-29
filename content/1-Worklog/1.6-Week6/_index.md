---
title: "Week 6 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Understand how Amazon Route 53 manages DNS domains, Alias records, and basic routing policies.
* Speed up static website delivery and block common web attacks using Amazon CloudFront (CDN) + AWS WAF.
* Collect logs and set up basic threshold alerts with Amazon CloudWatch.
* Track account-level API activity history using AWS CloudTrail.
* Sketch and summarize an Edge Architecture that improves both web speed and security.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn Amazon Route 53 (DNS): <br>&emsp; + How DNS maps domain names to AWS endpoints <br>&emsp; + Hosted Zones, `A` / `CNAME` records, and why AWS `Alias` records are useful for S3/CloudFront/ALB <br>&emsp; + Overview of Routing Policies (Simple, Weighted, Failover) <br> - **Practice:** <br>&emsp; + Create a test Private Hosted Zone linked to my VPC <br>&emsp; + Create sample DNS records and check name resolution with `nslookup` / `dig` <br>&emsp; + Review how Route 53 Health Checks detect endpoint downtime | 11/02/2026 | 11/02/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Learn Amazon CloudFront (CDN): <br>&emsp; + How Edge Locations cache website files closer to users <br>&emsp; + Connecting CloudFront to a private S3 bucket safely using Origin Access Control (OAC) <br>&emsp; + Redirecting HTTP to HTTPS and clearing cache (Invalidation) when files update <br> - **Practice:** <br>&emsp; + Upload a sample static website to a private S3 bucket (`Block Public Access` ON) <br>&emsp; + Create a CloudFront Distribution with OAC and update the S3 Bucket Policy <br>&emsp; + Open the CloudFront URL in a browser to confirm HTTPS works while the direct S3 link is blocked | 11/03/2026 | 11/03/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Learn AWS WAF (Web Application Firewall): <br>&emsp; + Why a CDN or Load Balancer still needs WAF to filter malicious requests <br>&emsp; + Using AWS Managed Rules (common exploits, SQL injection) and simple Rate Limiting <br>&emsp; + How AWS Shield Standard automatically helps protect against basic DDoS attacks <br> - **Practice:** <br>&emsp; + Create an AWS WAF Web ACL with AWS Managed Core & SQLi rules plus a Rate Limit rule <br>&emsp; + Attach the Web ACL to the CloudFront Distribution <br>&emsp; + Test sending a fake SQLi query in the URL to confirm WAF blocks it with `403 Forbidden` | 11/04/2026 | 11/04/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Learn Amazon CloudWatch & AWS CloudTrail: <br>&emsp; + Difference between CloudWatch (performance metrics, app logs, alarms) and CloudTrail (who called what AWS API and when) <br>&emsp; + Reading CloudWatch Log Groups and creating simple Email Alarms <br>&emsp; + Searching CloudTrail Event History to audit account changes <br> - **Practice:** <br>&emsp; + Create a simple CloudWatch Dashboard watching CloudFront requests and WAF blocked counts <br>&emsp; + Create a CloudWatch Alarm notifying my email via SNS if `5xx` errors spike <br>&emsp; + Open CloudTrail Event History and look up who created/modified the WAF or S3 bucket today | 11/05/2026 | 11/05/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Summarize Edge Architecture & Clean Up Week 6 Lab: <br>&emsp; + Put Route 53, CloudFront, AWS WAF, CloudWatch, and CloudTrail into one clear diagram <br>&emsp; + Summarize how caching + WAF + monitoring work together at the edge <br>&emsp; + Clean up CloudFront, WAF, and Route 53 test resources <br> - **Practice:** <br>&emsp; + Draw the Edge Architecture diagram (`User -> Route 53 -> CloudFront + WAF -> Private S3 / ALB`) <br>&emsp; + Write Week 6 notes explaining each service's role simply <br>&emsp; + Disable and delete the CloudFront distribution, WAF Web ACL, Route 53 test zone, and S3 bucket | 11/06/2026 | 11/06/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 6 Achievements:

* **DNS & Global Content Delivery (Route 53 + CloudFront):**
  * Learned how domain routing and caching work together:
    * Understood Route 53 Hosted Zones, Alias records, and basic routing policies
    * Hosted a private S3 static site behind **CloudFront** with **OAC**, so users access fast HTTPS pages while direct public S3 access stays locked

* **Edge Security with AWS WAF:**
  * Added an application firewall in front of the website:
    * Attached an AWS WAF Web ACL with Managed Rules (common attacks + SQLi) and Rate Limiting
    * Tested a fake SQL injection URL and saw WAF block it automatically with HTTP `403`

* **Monitoring & Auditing (CloudWatch + CloudTrail):**
  * Clarified the two main AWS monitoring tools:
    * **CloudWatch** tracks metrics, logs, and sends alerts when something breaks (like `5xx` errors)
    * **CloudTrail** records every console and CLI action (`who did what, when`) for security auditing

* **Edge Architecture Diagram:**
  * Documented a clear Edge Architecture showing how Route 53, CloudFront, WAF, CloudWatch, and CloudTrail protect and speed up a web app before traffic even hits the VPC

* **Key Takeaways:**
  * Learned that making an S3 bucket private behind CloudFront OAC is much safer than enabling public bucket access
  * Understood clearly when to check CloudWatch (app/system health) vs. CloudTrail (account activity history)
  * Practiced disabling and deleting CloudFront and WAF cleanly after labs
  * Ready to design my final project Proposal using the 6 Well-Architected Pillars in Week 7
