---
title: "Blog 1 - VPC Gateway Endpoint for S3"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Securing VPC-to-Amazon S3 Connectivity with VPC Gateway Endpoint

## 1. The Problem Beginners Run Into
When I first launched an EC2 instance inside a **Private Subnet** and tried running `aws s3 ls`, I expected it to just work because both EC2 and S3 are on AWS. In reality, Amazon S3 sits outside your VPC on public AWS endpoints—so without extra setup, your Private EC2 needs a **NAT Gateway** and an **Internet Gateway** just to reach S3!

That creates two headaches for a beginner project:
1. **Security:** Traffic leaves your private subnet path through a NAT Gateway instead of staying inside private AWS routing.
2. **Cost:** A NAT Gateway charges per hour plus **per-GB data fees** every time your EC2 uploads backups or downloads files from S3.

---

## 2. How a VPC Gateway Endpoint Fixes This (for $0)
Following the [5-Workshop S3 VPC Endpoint Lab](../../5-workshop/5.3-s3-vpc/), creating a **VPC Gateway Endpoint** (`com.amazonaws.<region>.s3`) gives your VPC a direct private shortcut to S3:
- **100% Free:** AWS charges `$0` per hour and `$0` per GB for S3 and DynamoDB Gateway Endpoints.
- **No Internet / No NAT Needed:** Traffic goes straight from your Private Route Table to S3 inside AWS's private network.
- **Automatic Route Entry:** Once attached to your Private Route Table, AWS automatically adds a Prefix List route (`pl-xxxxxx -> vpce-xxxxxx`).

---

## 3. Quick Step-by-Step Setup Summary

### Step 1: Create the S3 Gateway Endpoint
1. Open **VPC Console -> Endpoints -> Create endpoint**.
2. Choose **AWS services** and select `com.amazonaws.<region>.s3` with **Type = Gateway**.
3. Pick your VPC and check the **Private Subnet Route Tables** (`Private-RT`).

### Step 2: Lock Down the S3 Bucket Policy (Optional Extra Safety)
If you want to make sure your bucket only accepts requests coming through your specific VPC Endpoint (`vpce-...`), add a simple `Deny` condition like this:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "OnlyAllowFromMyVPCEndpoint",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::my-private-lab-bucket",
        "arn:aws:s3:::my-private-lab-bucket/*"
      ],
      "Condition": {
        "StringNotEquals": {
          "aws:SourceVpce": "vpce-0123456789abcdef0"
        }
      }
    }
  ]
}
```

### Step 3: Test from a Private EC2 Instance
1. Connect to the Private EC2 using **SSM Session Manager** (no port `22` needed).
2. Check your Private Route Table and confirm the `pl-xxxxxx` route points to `vpce-...`.
3. Run `aws s3 ls` and `aws s3 cp test.txt s3://my-private-lab-bucket/` — both work smoothly even without a NAT Gateway!

---

## 4. Conclusion
For anyone starting on AWS, adding an **S3 Gateway Endpoint** to your Private Route Tables is one of the easiest wins: it takes 2 minutes, costs nothing, keeps traffic off the public internet, and saves NAT Gateway data fees. (And if you ever need on-premises servers to access S3 privately over VPN, check out [Interface Endpoints in Section 5.4 of the Workshop](../../5-workshop/5.4-s3-onprem/)!)
