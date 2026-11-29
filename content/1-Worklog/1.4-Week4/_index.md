---
title: "Week 4 Worklog"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

* Launch Amazon RDS (PostgreSQL or MySQL) inside Private Subnets (Multi-AZ) and connect from an EC2 instance.
* Create and query a NoSQL table in Amazon DynamoDB using Partition Key and Sort Key.
* Store database passwords and app configuration safely using Parameter Store or Secrets Manager instead of hardcoding them.
* Understand clear criteria for choosing between Amazon RDS and Amazon DynamoDB.
* Document best practices for managing environment variables securely without hardcoding credentials.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn Amazon RDS & Private Subnet Placement: <br>&emsp; + What managed RDS handles for us (installation, backups, patching) <br>&emsp; + Why databases should always stay in Private Subnets (`PubliclyAccessible = No`) <br>&emsp; + Difference between Multi-AZ (automatic standby backup) and Read Replicas (extra read copy) <br> - **Practice:** <br>&emsp; + Create a DB Subnet Group using the 2 Private Subnets in my VPC <br>&emsp; + Create a `DB-SG` Security Group allowing port `5432`/`3306` only from my EC2 Security Group <br>&emsp; + Launch an Amazon RDS (PostgreSQL/MySQL) Free Tier / Multi-AZ test database | 10/19/2026 | 10/19/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Learn Connecting EC2 to RDS & Basic Backups: <br>&emsp; + How to test database connectivity from a Private EC2 using SSM + `psql`/`mysql` client <br>&emsp; + Automated Backups and Manual Snapshots in RDS <br>&emsp; + Common troubleshooting when EC2 cannot reach RDS (wrong Security Group or Subnet Group) <br> - **Practice:** <br>&emsp; + Open an SSM session into the EC2 instance and install the database CLI client <br>&emsp; + Connect to the RDS endpoint, create a sample table, and insert test rows <br>&emsp; + Create a manual Snapshot to see how RDS backups work | 10/20/2026 | 10/20/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Learn Amazon DynamoDB (NoSQL): <br>&emsp; + Key-Value / Document NoSQL model vs. relational SQL tables <br>&emsp; + Primary Key design: Partition Key (`PK`) and optional Sort Key (`SK`) <br>&emsp; + Basic `Query` (fast lookup by key) vs. `Scan` (reads the whole table) and On-Demand vs. Provisioned mode <br> - **Practice:** <br>&emsp; + Create a DynamoDB table (`Orders`) with `CustomerId` as Partition Key and `OrderId` as Sort Key <br>&emsp; + Add sample JSON items in the AWS Console and via `aws dynamodb put-item` <br>&emsp; + Query items for a single customer using `aws dynamodb query` | 10/21/2026 | 10/21/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Learn Secrets Manager & SSM Parameter Store: <br>&emsp; + Why putting DB passwords in `.env` files or GitHub code is dangerous <br>&emsp; + SSM Parameter Store (great for config values and encrypted `SecureString` parameters) <br>&emsp; + AWS Secrets Manager (built for database credentials and automatic password rotation) <br> - **Practice:** <br>&emsp; + Save non-secret values (like DB host and DB name) in SSM Parameter Store <br>&emsp; + Save the RDS username and password in AWS Secrets Manager <br>&emsp; + Give EC2 an IAM Role permission to fetch the secret via `aws secretsmanager get-secret-value` | 10/22/2026 | 10/22/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Compare RDS vs. DynamoDB & Clean Up Week 4 Lab: <br>&emsp; + Summarize when to pick RDS (joins, strict schemas, transactions) vs. DynamoDB (speed, flexible schema, serverless) <br>&emsp; + Document how apps read secrets at runtime instead of hardcoding `.env` files <br>&emsp; + Delete RDS instance and temporary secrets so no charges accumulate <br> - **Practice:** <br>&emsp; + Write the Week 4 comparison guide (RDS vs. DynamoDB + secret management) <br>&emsp; + Delete the test secret, SSM parameters, and DynamoDB table <br>&emsp; + Terminate the test RDS database (skipping final snapshot) and delete the DB Subnet Group | 10/23/2026 | 10/23/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 4 Achievements:

* **Amazon RDS in Private Subnets:**
  * Learned how to deploy and isolate a relational database:
    * Created a DB Subnet Group inside Private Subnets with `PubliclyAccessible` turned off
    * Configured `DB-SG` to accept connections only from the EC2 Security Group on port `5432`/`3306`
    * Connected from EC2 via SSM, ran basic SQL commands, and understood Multi-AZ (high availability) vs. Read Replicas (read scaling)

* **Amazon DynamoDB Basics:**
  * Practiced NoSQL table design and operations:
    * Built a table using a composite primary key (`Partition Key` + `Sort Key`)
    * Inserted and queried items via Console and AWS CLI (`put-item`, `query`), learning why `Query` is much faster and cheaper than `Scan`

* **Safe Password & Environment Variable Management:**
  * Stopped hardcoding database credentials:
    * Stored regular app settings in **SSM Parameter Store** and database passwords in **AWS Secrets Manager**
    * Retrieved credentials dynamically from EC2 using an IAM Role instead of saving passwords in source code

* **RDS vs. DynamoDB Selection Criteria:**
  * Documented practical guidelines for future projects:
    * Pick **RDS** when data has clear relationships, needs `JOIN` queries, or requires strict SQL transactions
    * Pick **DynamoDB** when needing fast key-based lookups, flexible JSON schemas, or seamless integration with Serverless Lambda

* **Key Takeaways:**
  * Understood why databases belong inside Private Subnets with zero direct internet access
  * Practiced both SQL (RDS) and NoSQL (DynamoDB) basics on AWS
  * Learned to replace hardcoded `.env` passwords with Secrets Manager and Parameter Store
  * Ready to connect these databases to serverless APIs with Lambda and SQS in Week 5
