---
title: "Week 1 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Week 1 Objectives:

* Get familiar with AWS concepts (Regions, Availability Zones) and core service groups.
* Create an AWS Free Tier account safely, enable MFA for the Root user, and set up AWS Budgets ($1–$5 alerts).
* Learn IAM basics: creating Users, Groups, JSON Policies, and Roles following Least Privilege.
* Install and configure AWS CLI on my personal computer.
* Write a beginner-friendly guide for setting up a safe AWS account along with a simple IAM permission diagram.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Meet FCAJ mentors and teammates, read bootcamp guidelines <br> - Learn AWS basics: <br>&emsp; + What Cloud Computing & AWS are, Regions and Availability Zones <br>&emsp; + Shared Responsibility Model (what AWS manages vs. what I manage) <br>&emsp; + Risks of using the Root account daily <br> - **Practice:** <br>&emsp; + Create an AWS Free Tier account <br>&emsp; + Enable MFA using an authenticator app on the Root user <br>&emsp; + Turn on Billing access for IAM users and create a personal Admin user | 09/28/2026 | 09/28/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Learn Cost Management on AWS: <br>&emsp; + Understand AWS Free Tier limits (what is free for 12 months vs. Always Free) <br>&emsp; + How AWS Budgets works to warn me before spending too much <br>&emsp; + Basic Billing Dashboard and CloudWatch Billing Alerts <br> - **Practice:** <br>&emsp; + Create a Monthly Cost Budget with email alerts at `$1`, `$3`, and `$5` <br>&emsp; + Enable Free Tier Usage Alerts in Billing Preferences <br>&emsp; + Test receiving the budget confirmation email | 09/29/2026 | 09/29/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Learn IAM (Identity and Access Management): <br>&emsp; + Difference between IAM User, Group, Policy, and Role <br>&emsp; + Basic structure of a JSON Policy (`Effect`, `Action`, `Resource`) <br>&emsp; + Principle of Least Privilege (only give permissions that are actually needed) <br> - **Practice:** <br>&emsp; + Create `Developers` and `ReadOnly` IAM Groups and add test users <br>&emsp; + Write a simple JSON Policy allowing read-only access to S3 <br>&emsp; + Create a basic IAM Role for EC2 to access S3 without using Access Keys | 09/30/2026 | 09/30/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Learn AWS CLI Basics: <br>&emsp; + Why developers use AWS CLI instead of clicking everything in the Console <br>&emsp; + How Access Key ID, Secret Access Key, and Default Region work <br>&emsp; + Basic read commands to check account and service status <br> - **Practice:** <br>&emsp; + Install AWS CLI v2 on Windows and run `aws configure` <br>&emsp; + Run `aws sts get-caller-identity` to verify my IAM user login <br>&emsp; + Try listing IAM users and Regions (`aws iam list-users`, `aws ec2 describe-regions`) | 10/01/2026 | 10/01/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Review Week 1 & Prepare Documentation: <br>&emsp; + Review everything learned about account safety, Budgets, IAM, and CLI <br>&emsp; + Organize steps clearly so another beginner can follow easily <br>&emsp; + Sketch a simple diagram showing Users -> Groups -> Policies and Services -> Roles <br> - **Practice:** <br>&emsp; + Draw the IAM permission diagram for beginners <br>&emsp; + Write a short guide on setting up a safe AWS Free Tier account <br>&emsp; + Double-check Billing Dashboard to make sure current cost is `$0.00` | 10/02/2026 | 10/02/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 1 Achievements:

* **Getting Started with AWS & Account Safety:**
  * Understood AWS core concepts:
    * Regions (such as Singapore `ap-southeast-1`) and Availability Zones (separate data centers inside a Region)
    * Shared Responsibility Model: AWS secures the physical cloud, while I am responsible for my account, passwords, and settings
  * Secured my new AWS Free Tier account:
    * Enabled MFA for the Root user and stopped using Root for daily practice
    * Created a dedicated IAM Admin user for Console and CLI work

* **Cost Control with AWS Budgets ($1–$5):**
  * Set up early billing protection for peace of mind while practicing:
    * Created a Monthly Budget that emails me immediately if spending reaches `$1`, `$3`, or `$5`
    * Enabled Free Tier Usage Alerts so I get warned before exceeding free monthly limits

* **IAM Permissions & JSON Policies:**
  * Learned how to organize permissions cleanly:
    * Placed IAM Users into Groups (`Developers`, `ReadOnly`) instead of attaching policies one by one
    * Read and wrote simple JSON Policies (`Allow` / `Deny`, `Action`, `Resource`) following Least Privilege
    * Understood why IAM Roles are safer than putting Access Keys on servers

* **AWS CLI Setup & Beginner Guide:**
  * Installed and tested AWS CLI v2 locally:
    * Configured credentials with `aws configure` and verified my login using `aws sts get-caller-identity`
    * Practiced simple commands like `aws ec2 describe-regions` and `aws iam list-users`
  * Completed Week 1 output:
    * Wrote a beginner AWS setup guide and drew an easy-to-follow IAM permission diagram

* **Key Takeaways:**
  * Learned that securing the account (MFA + IAM) and setting up Budgets must always come before creating any cloud resources
  * Got comfortable switching between the AWS web console and basic AWS CLI commands
  * Understood how Users, Groups, Policies, and Roles fit together
  * Ready to learn how to build my own isolated network with Amazon VPC in Week 2
