---
title: "Week 3 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

* Launch Amazon EC2 instances, connect securely via AWS Systems Manager Session Manager (without opening SSH port `22`), and create an AMI.
* Set up an Application Load Balancer (ALB) paired with an Auto Scaling Group (ASG).
* Practice Amazon S3 features (Bucket Policy, Versioning, Lifecycle Rules, Static Website) and understand how S3 differs from EBS.
* Follow the template `5-Workshop` lab to connect a Private Subnet VPC to Amazon S3 using a VPC Gateway Endpoint.
* Complete **Blog #1 (`3.1-Blog1`)**: *"Securing VPC-to-Amazon S3 Connectivity with VPC Gateway Endpoint"*.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn Amazon EC2, AMI & Session Manager: <br>&emsp; + Basic EC2 concepts: Instance Types (`t2.micro`/`t3.micro`), AMI, Key Pair, User Data <br>&emsp; + Why connecting via SSM Session Manager is safer than opening SSH port `22` to the internet <br>&emsp; + Creating a custom AMI backup from a configured EC2 instance <br> - **Practice:** <br>&emsp; + Create an EC2 IAM Role with `AmazonSSMManagedInstanceCore` attached <br>&emsp; + Launch an Amazon Linux EC2 instance in a Private Subnet with port `22` closed and Nginx installed via User Data <br>&emsp; + Connect to the EC2 terminal using SSM Session Manager and create an AMI snapshot | 10/12/2026 | 10/12/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Learn Application Load Balancer (ALB) & Auto Scaling Group (ASG): <br>&emsp; + How ALB distributes web traffic across EC2 instances in multiple AZs <br>&emsp; + Target Groups and Health Checks so dead instances stop receiving traffic <br>&emsp; + How ASG automatically adds or replaces EC2 instances using a Launch Template <br> - **Practice:** <br>&emsp; + Create a Launch Template using my custom AMI and Security Group <br>&emsp; + Create an ALB in Public Subnets forwarding HTTP traffic to a Target Group <br>&emsp; + Create an ASG (`Min=2, Max=3`) in Private Subnets and test terminating one EC2 to watch ASG replace it | 10/13/2026 | 10/13/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Learn Amazon S3 vs. Amazon EBS: <br>&emsp; + EBS (virtual hard drive attached to one EC2) vs. S3 (object storage accessed over HTTP/API) <br>&emsp; + S3 Bucket Policies, Versioning (recovering deleted files), and Lifecycle Rules (moving old files to cheaper tiers) <br>&emsp; + Hosting a simple Static Website on S3 <br> - **Practice:** <br>&emsp; + Create an S3 bucket, enable Versioning, and add a Lifecycle Rule to move old files after 30 days <br>&emsp; + Upload a simple `index.html` and test S3 Static Website Hosting, then turn Block Public Access back on <br>&emsp; + Compare attaching an EBS volume to EC2 versus uploading files with `aws s3 cp` | 10/14/2026 | 10/14/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Learn VPC Gateway Endpoint for S3 (following `5-Workshop` template lab): <br>&emsp; + What happens when a Private EC2 calls S3 without an Endpoint (needs NAT Gateway / internet path) <br>&emsp; + How a free S3 Gateway Endpoint adds a route directly inside the Private Route Table <br>&emsp; + Adding a Bucket Policy condition (`aws:SourceVpce`) so only our VPC Endpoint can access the bucket <br> - **Practice:** <br>&emsp; + Read and walk through the `5-Workshop` lab steps for creating an S3 Gateway Endpoint <br>&emsp; + Attach the Gateway Endpoint to `Private-RT` and inspect the new `pl-xxxxxx` route <br>&emsp; + Connect via SSM to Private EC2 and verify `aws s3 ls` works cleanly without a NAT Gateway | 10/15/2026 | 10/15/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Write Blog #1 (`3.1-Blog1`) & Clean Up Week 3 Lab: <br>&emsp; + Organize notes from Day 5's `5-Workshop` Gateway Endpoint lab into a beginner-friendly blog post <br>&emsp; + Explain clearly why Gateway Endpoints improve security and save NAT Gateway fees <br>&emsp; + Clean up all EC2, ALB, ASG, AMI, and S3 lab resources <br> - **Practice:** <br>&emsp; + Write **Blog #1 (`3.1-Blog1`)**: *"Securing VPC-to-Amazon S3 Connectivity with VPC Gateway Endpoint"* (EN & VI) <br>&emsp; + Verify all code snippets and links to `5-Workshop` in the blog <br>&emsp; + Set ASG to `0`, delete ALB, ASG, Endpoint, deregister the test AMI/snapshot, and empty/delete test S3 buckets | 10/16/2026 | 10/16/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 3 Achievements:

* **EC2, SSM Session Manager & Custom AMI:**
  * Practiced launching and accessing EC2 securely:
    * Connected to a Private Subnet EC2 instance via **SSM Session Manager** without opening SSH port `22` or managing `.pem` files
    * Used User Data to install Nginx automatically on boot and saved the setup as a reusable AMI

* **ALB & Auto Scaling Group (ASG):**
  * Built a basic resilient web setup:
    * Placed an Application Load Balancer in Public Subnets sending traffic to Private EC2 instances
    * Configured an ASG (`Min=2, Max=3`) and confirmed it automatically launched a replacement EC2 when one instance was terminated

* **Amazon S3 Features vs. Amazon EBS:**
  * Practiced key S3 storage features:
    * Configured Bucket Versioning, Lifecycle Rules, Bucket Policies, and tested Static Website Hosting
    * Understood when to use **EBS** (operating system & local disk for one EC2) vs. **S3** (storing images, backups, logs, and static web files)

* **S3 VPC Gateway Endpoint & Blog #1 (`3.1-Blog1`):**
  * Applied the template `5-Workshop` lab in practice:
    * Created an S3 Gateway Endpoint and verified Private EC2 could run `aws s3 ls` without needing a NAT Gateway or public internet
  * Completed **Blog #1 (`3.1-Blog1`)**:
    * Published a step-by-step blog post explaining how to secure VPC-to-S3 traffic with a VPC Gateway Endpoint

* **Key Takeaways:**
  * Finished Phase 1 (IAM, VPC, EC2, ALB/ASG, S3) with real hands-on confidence
  * Learned that SSM Session Manager and S3 Gateway Endpoints are simple habits that make AWS setups much safer and cheaper
  * Completed my first technical blog (`3.1-Blog1`) directly from my lab experience
  * Ready to move into Phase 2 and connect EC2 applications to RDS and DynamoDB databases in Week 4
