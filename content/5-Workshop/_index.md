---
title: "Workshop"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Secure Hybrid Access to S3 using VPC Endpoints

#### Overview

**AWS PrivateLink** provides private connectivity to AWS services from VPCs and on-premises networks without exposing traffic to the Public Internet.

In this hands-on workshop (which directly complements [Blog #1 - VPC Gateway Endpoint for S3](../3-blogsposted/3.1-blog1/)), you will create, configure, and verify VPC endpoints enabling compute workloads to reach Amazon S3 privately:

+ **Gateway Endpoint** – Routes traffic from Private Subnets to Amazon S3 or DynamoDB over AWS's private backbone using Route Table prefix lists at zero endpoint cost.
+ **Interface Endpoint (AWS PrivateLink)** – Provisions ENIs with private IPs inside your VPC so both VPC and on-premises workloads (over VPN/Transit Gateway) can resolve and reach S3 privately via DNS.

#### Content

1. [Workshop overview](5.1-workshop-overview/)
2. [Prerequiste](5.2-prerequiste/)
3. [Access S3 from VPC](5.3-s3-vpc/)
4. [Access S3 from On-premises](5.4-s3-onprem/)
5. [VPC Endpoint Policies (Bonus)](5.5-policy/)
6. [Clean up](5.6-cleanup/)
