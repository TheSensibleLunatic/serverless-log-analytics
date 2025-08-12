# Serverless Real-Time Log Analytics & Alerting Pipeline

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Amazon_AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white" alt="AWS"/>
  <img src="https://img.shields.io/badge/Serverless-FD5750?style=for-the-badge&logo=serverless&logoColor=white" alt="Serverless"/>
  <img src="https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white" alt="Terraform"/>
</p>

An event-driven, serverless pipeline on AWS to ingest, process, and analyze application logs in real-time, with automated alerting for critical error patterns.

---

## 💡 The Problem Statement

Modern applications produce a constant stream of logs. When a critical error starts happening (e.g., payment failures, login errors), engineers need to know *immediately*. The traditional approach is to store logs in a centralized system and search them later, but this is slow and reactive. By the time an engineer manually queries the logs and finds the pattern of errors, hundreds of users could have been affected, leading to lost revenue and customer frustration.

## 🚀 The Solution: A Technical Deep-Dive

This project builds a **real-time, serverless log analytics pipeline** on AWS to solve this problem. The system is designed to be highly scalable, resilient, and cost-effective.

The architecture is event-driven and connects several managed AWS services:

1.  **Ingestion (Amazon Kinesis Data Streams):** Application logs are sent to a Kinesis Data Stream. Kinesis is used as the ingestion point because it can handle massive volumes of streaming data from thousands of sources simultaneously.

2.  **Processing (AWS Lambda):** A Lambda function is configured to trigger on batches of new records arriving in the Kinesis stream. This function, written in Python, is the core processing engine. It parses each log entry, extracts key information (like status codes and endpoints), and checks for specific error patterns.

3.  **State Management & Aggregation (Amazon DynamoDB):** To detect error *rates* (e.g., "more than 10 errors per minute"), the processing Lambda needs to maintain state. It uses a DynamoDB table to keep a running count of specific errors within a rolling time window.

4.  **Alerting (Amazon SNS & AWS Lambda):** If the processing Lambda detects that an error count has breached a predefined threshold, it publishes a message to an Amazon SNS (Simple Notification Service) topic. A second, separate Lambda function is subscribed to this SNS topic. This "alerting" Lambda is responsible for formatting the alert message and sending it to a destination like a Slack channel via a webhook.

5.  **Infrastructure as Code (Terraform):** The entire cloud infrastructure (Kinesis stream, Lambda functions, DynamoDB table, SNS topic, and all necessary IAM roles and permissions) is defined and managed using Terraform. This ensures the architecture is reproducible, version-controlled, and easy to deploy or tear down.

## 🛠️ Tech Stack

- **Cloud Provider:** AWS
- **Core Services:** AWS Lambda, Amazon Kinesis, Amazon DynamoDB, Amazon SNS, IAM
- **Language:** Python
- **Infrastructure as Code:** Terraform
- **Core Concepts:** Serverless, Event-Driven Architecture, Real-Time Data Processing, Infrastructure as Code (IaC)

## ⚙️ Deployment

1.  Clone the repository.
2.  Navigate to the `terraform` directory.
3.  Run `terraform init` to initialize the providers.
4.  Run `terraform apply` to deploy the entire AWS infrastructure.
5.  Configure your application to send logs to the newly created Kinesis Data Stream.

## 📜 License

This project is licensed under the MIT License.
