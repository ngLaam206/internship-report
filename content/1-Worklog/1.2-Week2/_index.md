---
title: "Week 2 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

* Understand IPv4 addressing and CIDR blocks to divide a VPC network cleanly.
* Build a standard Amazon VPC with 2 Public Subnets and 2 Private Subnets across 2 Availability Zones.
* Configure Internet Gateway (IGW), NAT Gateway, and separate Route Tables.
* Understand and configure Security Groups and Network ACLs for two-layer network protection.
* Explain how network packets travel from the Internet into Public/Private Subnets and compare Security Groups vs. NACLs.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn VPC & IP CIDR Basics: <br>&emsp; + What a VPC (Virtual Private Cloud) is on AWS <br>&emsp; + Basic CIDR notation (e.g. `10.0.0.0/16` for VPC and `/24` for subnets) <br>&emsp; + Why we split resources across 2 Availability Zones <br> - **Practice:** <br>&emsp; + Plan IP ranges: VPC `10.0.0.0/16`, 2 Public Subnets (`10.0.1.0/24`, `10.0.2.0/24`), 2 Private Subnets (`10.0.11.0/24`, `10.0.12.0/24`) <br>&emsp; + Create the custom VPC in AWS Console with DNS hostnames enabled <br>&emsp; + Create all 4 subnets across AZ-a and AZ-b | 10/05/2026 | 10/05/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Learn Internet Gateway, NAT Gateway & Route Tables: <br>&emsp; + What makes a subnet "Public" vs. "Private" (having a route to an IGW) <br>&emsp; + Why Private Subnets use a NAT Gateway to download updates safely without letting outsiders in <br>&emsp; + How Route Tables decide where traffic goes <br> - **Practice:** <br>&emsp; + Create and attach an Internet Gateway to the VPC <br>&emsp; + Create a `Public-RT` pointing `0.0.0.0/0` to the IGW and associate both Public Subnets <br>&emsp; + Launch a NAT Gateway (with an Elastic IP) in a Public Subnet and link `Private-RT` to it | 10/06/2026 | 10/06/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Learn Two-Layer Network Security (Security Group vs. Network ACL): <br>&emsp; + Security Group (stateful firewall at the EC2/instance level, only Allow rules) <br>&emsp; + Network ACL (stateless firewall at the subnet level, Allow & Deny rules with rule numbers) <br>&emsp; + Why stateless NACLs need ephemeral ports (`1024-65535`) for return traffic <br> - **Practice:** <br>&emsp; + Create a `Public-SG` (HTTP/HTTPS) and `Private-SG` (only accept traffic from `Public-SG`) <br>&emsp; + Create a custom Network ACL allowing web ports (`80`/`443`) and ephemeral return ports (`1024-65535`) <br>&emsp; + Test blocking an IP/port in the NACL to see how it stops traffic before reaching the Security Group | 10/07/2026 | 10/07/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Learn Packet Flow & Cost Awareness: <br>&emsp; + Trace inbound flow: Internet -> IGW -> Public NACL -> Public Route Table -> Security Group -> EC2 <br>&emsp; + Trace outbound private flow: Private EC2 -> SG -> NACL -> Private Route Table -> NAT Gateway -> IGW <br>&emsp; + Understand that NAT Gateway charges per hour even when idle <br> - **Practice:** <br>&emsp; + Inspect VPC, Subnets, and Route Tables via AWS CLI (`aws ec2 describe-subnets`, `describe-route-tables`) <br>&emsp; + Test connectivity paths between Public and Private Subnets <br>&emsp; + Delete the lab NAT Gateway and release its Elastic IP after finishing the test to save money | 10/08/2026 | 10/08/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Review Week 2 & Document Packet Flow: <br>&emsp; + Summarize the differences between Security Groups and Network ACLs in a clear table <br>&emsp; + Draw the 2-AZ VPC architecture showing how traffic moves in and out <br>&emsp; + Double-check that no paid NAT Gateway is left running <br> - **Practice:** <br>&emsp; + Draw the VPC diagram with 2 Public + 2 Private Subnets, IGW, and NAT Gateway <br>&emsp; + Write the Week 2 worklog notes explaining packet flow and SG vs. NACL <br>&emsp; + Check the Billing Dashboard to verify `$0` or minimal lab cost | 10/09/2026 | 10/09/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 2 Achievements:

* **IP CIDR Planning & 2-AZ VPC Setup:**
  * Learned how to plan clean IP ranges for an AWS network:
    * Divided `10.0.0.0/16` into 2 Public Subnets (`10.0.1.0/24`, `10.0.2.0/24`) and 2 Private Subnets (`10.0.11.0/24`, `10.0.12.0/24`)
    * Placed subnets across 2 Availability Zones so the system does not rely on a single data center
    * Learned that AWS reserves 5 IP addresses in every subnet (`.0`, `.1`, `.2`, `.3`, `.255`)

* **Routing with IGW, NAT Gateway & Route Tables:**
  * Understood what separates a Public Subnet from a Private Subnet:
    * Public Subnets use a Route Table pointing `0.0.0.0/0` to the Internet Gateway (IGW)
    * Private Subnets use a Route Table pointing `0.0.0.0/0` to a NAT Gateway so servers can make outbound requests without being directly reachable from the internet
  * Practiced safe lab cost habits:
    * Remembered to delete the NAT Gateway and release its Elastic IP right after testing, since NAT Gateways charge hourly

* **Two-Layer Defense (Security Group vs. Network ACL):**
  * Compared the two AWS firewall layers clearly:
    * **Security Group** works at the instance level, is *stateful* (automatically allows return traffic), and only supports `Allow` rules
    * **Network ACL** works at the subnet border, is *stateless* (checks both inbound and outbound rules including ephemeral ports `1024-65535`), and supports explicit `Deny` rules

* **Packet Flow & Architecture Documentation:**
  * Mapped out the full packet journey from the Internet into Public and Private Subnets:
    * Traced step-by-step checks through IGW -> NACL -> Route Table -> Security Group -> EC2
    * Summarized the SG vs. NACL comparison in clear beginner-friendly notes

* **Key Takeaways:**
  * Successfully built a standard 2-AZ VPC from scratch instead of relying only on the AWS Default VPC
  * Understood why both Route Tables, NACLs, and Security Groups must align when troubleshooting "can't connect" issues
  * Learned to always clean up NAT Gateways and Elastic IPs after each networking lab
  * Ready to launch EC2 servers, Load Balancers, and S3 storage inside this VPC in Week 3
