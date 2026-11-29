---
title: "Week 5 Worklog"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

* Build a simple serverless API using AWS Lambda and Amazon API Gateway without managing any EC2 servers.
* Understand basic Lambda settings: Execution Role, Memory, Timeout, and reading logs in CloudWatch.
* Learn how to decouple system components using Amazon SQS queues and Amazon SNS notifications.
* Design and test an asynchronous order flow: receive order via API -> push to SQS -> Worker Lambda processes and sends SNS notification.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn AWS Lambda Basics: <br>&emsp; + What Serverless means (no EC2 to maintain, pay only when code runs) <br>&emsp; + Lambda Execution Role, Memory size, Timeout (`900s` max), and Cold Start concept <br>&emsp; + Writing a simple Python/Node.js Lambda handler function <br> - **Practice:** <br>&emsp; + Create an IAM Role allowing Lambda to write logs and access DynamoDB/SQS <br>&emsp; + Create my first Lambda function (`hello-order-fn`) in the AWS Console <br>&emsp; + Run a test event and check the output and logs in CloudWatch Logs | 10/26/2026 | 10/26/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Learn Amazon API Gateway: <br>&emsp; + How API Gateway acts as the "front door" turning HTTP requests into Lambda triggers <br>&emsp; + Difference between HTTP API (simpler, cheaper) and REST API (more features) <br>&emsp; + Lambda Proxy Integration and enabling CORS for frontend calls <br> - **Practice:** <br>&emsp; + Create an API Gateway endpoint (`POST /orders` and `GET /orders`) connected to Lambda <br>&emsp; + Deploy a stage (`dev`) and enable CORS <br>&emsp; + Test sending JSON requests using `curl` or Postman | 10/27/2026 | 10/27/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Learn Decoupling with Amazon SQS & Amazon SNS: <br>&emsp; + Why calling everything synchronously can fail when many users send orders at once <br>&emsp; + How Amazon SQS acts as a waiting queue (Standard vs. FIFO, Visibility Timeout, Dead-Letter Queue) <br>&emsp; + How Amazon SNS sends emails or broadcasts messages to multiple subscribers <br> - **Practice:** <br>&emsp; + Create an SQS queue (`orders-queue`) and a backup Dead-Letter Queue (`orders-dlq`) for failed messages <br>&emsp; + Create an SNS Topic subscribed by my email address <br>&emsp; + Update the `POST /orders` Lambda to push order data into SQS instead of processing it right away | 10/28/2026 | 10/28/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Connect the Full Asynchronous Order Pipeline: <br>&emsp; + Setting SQS as an Event Source trigger for a second Worker Lambda <br>&emsp; + Why returning `202 Accepted` immediately makes the API feel much faster for users <br>&emsp; + What happens to bad messages after retry limits (moved to DLQ) <br> - **Practice:** <br>&emsp; + Create a Worker Lambda triggered by `orders-queue` to save the order to DynamoDB and send an SNS email <br>&emsp; + Send multiple test orders and check that DynamoDB records and email alerts arrive properly <br>&emsp; + Test a broken message to see it move into `orders-dlq` after failing retries | 10/29/2026 | 10/29/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Document Asynchronous Flow & Clean Up Week 5 Lab: <br>&emsp; + Draw the complete flow (`User -> API Gateway -> Lambda -> SQS -> Worker Lambda -> DynamoDB / SNS`) <br>&emsp; + Summarize why decoupling makes applications more reliable <br>&emsp; + Clean up temporary APIs, functions, queues, and topics <br> - **Practice:** <br>&emsp; + Write the Week 5 worklog notes explaining the async order processing flow <br>&emsp; + Review Lambda logs in CloudWatch to confirm both functions worked cleanly <br>&emsp; + Delete the API Gateway, Lambda functions, SQS queues, SNS topic, and test DynamoDB table | 10/30/2026 | 10/30/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 5 Achievements:

* **Building Serverless APIs (Lambda + API Gateway):**
  * Learned how to run backend code without managing servers:
    * Wrote Python/Node.js Lambda functions, configured Memory/Timeout, and checked execution logs in CloudWatch
    * Connected Amazon API Gateway (`POST /orders`, `GET /orders`) to Lambda and tested HTTP requests with `curl`/Postman

* **Decoupling with Amazon SQS & SNS:**
  * Understood how queues and notifications protect applications:
    * Used **Amazon SQS** (`orders-queue` + `orders-dlq`) to buffer incoming orders so spikes in traffic do not crash the database
    * Used **Amazon SNS** to send email notifications automatically when an order is processed

* **Asynchronous Order Processing Flow:**
  * Built and tested a working end-to-end async workflow:
    * `Client -> API Gateway -> Ingest Lambda (returns quickly) -> SQS Queue -> Worker Lambda -> DynamoDB + SNS`
    * Observed how failed messages safely land in the Dead-Letter Queue (`orders-dlq`) instead of disappearing

* **Key Takeaways:**
  * Experienced how Serverless services scale automatically and cost `$0` when nobody calls the API
  * Learned the practical difference between synchronous processing (wait for everything) and asynchronous decoupling (queue now, process reliably right after)
  * Got comfortable reading Lambda logs in CloudWatch when debugging JSON errors
  * Ready to learn Route 53, CloudFront, AWS WAF, and CloudWatch/CloudTrail monitoring in Week 6
