---
title: "Week 8 Worklog"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Package a sample web backend into a Docker Image and push it to Amazon ECR.
* Deploy the containerized app on Amazon ECS (using AWS Fargate) in Private Subnets behind an Application Load Balancer.
* Get familiar with Infrastructure as Code (AWS CloudFormation or Terraform) to create and delete AWS resources with code instead of manual Console clicks.
* Document the serverless container deployment steps and save a starter IaC template for the Week 9 project build.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn Docker Basics & Amazon ECR: <br>&emsp; + Why Docker containers solve "it works on my machine" deployment issues <br>&emsp; + Writing a simple `Dockerfile` and testing the container locally <br>&emsp; + How Amazon ECR stores private Docker images on AWS <br> - **Practice:** <br>&emsp; + Write a simple `Dockerfile` for a Node.js/Python backend API with a `/health` route <br>&emsp; + Build and test the image locally using `docker build` and `docker run` <br>&emsp; + Create a private ECR repository, log in via AWS CLI, and `docker push` the image | 11/16/2026 | 11/16/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Learn Amazon ECS & AWS Fargate: <br>&emsp; + Core ECS terms: Cluster, Task Definition, Service, and Task <br>&emsp; + Why AWS Fargate is easier for beginners than ECS on EC2 (no EC2 servers to manage or patch) <br>&emsp; + Difference between Task Execution Role (pulling ECR + logs) and Task Role (app permissions) <br> - **Practice:** <br>&emsp; + Create an ECS Cluster and register a Fargate Task Definition (`0.25 vCPU`, `0.5 GB`) <br>&emsp; + Configure CloudWatch Logs inside the Task Definition so I can see container console logs <br>&emsp; + Create an ALB and IP Target Group ready to forward traffic to Fargate | 11/17/2026 | 11/17/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Run ECS Fargate Behind ALB: <br>&emsp; + Deploying an ECS Service into Private Subnets while keeping the ALB in Public Subnets <br>&emsp; + How ECS checks health and restarts crashed containers automatically <br>&emsp; + Updating a service smoothly when pushing a new image version <br> - **Practice:** <br>&emsp; + Launch the ECS Fargate Service (`Desired = 2`) connected to the ALB Target Group <br>&emsp; + Open the ALB URL in a browser to verify the container responds properly <br>&emsp; + Check container logs inside CloudWatch Logs and test pushing an updated `v2` image | 11/18/2026 | 11/18/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Learn Infrastructure as Code (CloudFormation / Terraform): <br>&emsp; + Why creating 15+ AWS resources by hand is slow and easy to mess up (and hard to clean up!) <br>&emsp; + Basic structure of a CloudFormation YAML template (`Parameters`, `Resources`, `Outputs`) <br>&emsp; + Overview of Terraform (`init`, `plan`, `apply`, `destroy`) as an alternative tool <br> - **Practice:** <br>&emsp; + Write a starter CloudFormation YAML file creating a VPC, 2 Public + 2 Private Subnets, IGW, and Security Group <br>&emsp; + Validate and deploy the template via `aws cloudformation deploy` <br>&emsp; + Test deleting the entire stack cleanly with one command (`aws cloudformation delete-stack`) | 11/19/2026 | 11/19/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Document Container Workflow & Clean Up Week 8 Lab: <br>&emsp; + Write down the step-by-step flow from `Dockerfile -> ECR -> ECS Fargate -> ALB` <br>&emsp; + Save the starter CloudFormation YAML template for reuse in Week 9 <br>&emsp; + Clean up ALB, ECS, and ECR test resources <br> - **Practice:** <br>&emsp; + Write the Week 8 worklog summarizing serverless containers and starter IaC templates <br>&emsp; + Set ECS Desired tasks to `0`, delete the ECS Service, Cluster, ALB, and ECR test images <br>&emsp; + Verify the CloudFormation test stack is deleted completely (`DELETE_COMPLETE`) | 11/20/2026 | 11/20/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 8 Achievements:

* **Docker & Amazon ECR:**
  * Packaged and stored a containerized backend:
    * Wrote a working `Dockerfile`, tested it locally, and pushed tagged images (`v1`, `v2`) to a private **Amazon ECR** repository

* **Running Containers on ECS Fargate:**
  * Deployed containers without managing EC2 hosts:
    * Created an ECS Cluster, Task Definition, and Fargate Service running inside Private Subnets behind a Public ALB
    * Separated the Task Execution Role (ECR + CloudWatch Logs) from the application Task Role and verified live container logs

* **Getting Started with IaC (CloudFormation / Terraform):**
  * Built and deleted infrastructure using code:
    * Wrote a clean CloudFormation YAML template to create a VPC, subnets, IGW, and Security Group automatically
    * Tested deleting everything cleanly with `aws cloudformation delete-stack` instead of hunting down resources manually

* **Key Takeaways:**
  * Saw how much faster and cleaner ECS Fargate is when you only want to run Docker containers without managing Linux servers
  * Realized why IaC is a lifesaver for rebuilding environments consistently and cleaning up labs without forgetting hidden resources
  * Ready to deploy the full Capstone project and automate builds with GitHub Actions in Week 9
