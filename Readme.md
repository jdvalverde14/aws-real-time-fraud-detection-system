# Real-Time Fraud Detection System

A cloud-based project designed to detect suspicious banking transactions in near real time using AWS serverless services.

## Overview

This project proposes a serverless fraud detection solution focused on analyzing transaction events, identifying suspicious behavior, and generating alerts for risk monitoring.

The solution is designed as an introductory cloud architecture project that combines AWS services such as Lambda, DynamoDB, SNS, and CloudWatch to simulate a real-world banking fraud detection workflow.

## Project Goal

The main goal of this project is to design and implement a real-time fraud detection system capable of:

- Receiving transaction-related events
- Evaluating suspicious patterns
- Assigning a fraud risk score
- Triggering alerts when necessary
- Providing visibility through logs and monitoring

## Proposed Architecture

The initial solution is based on the following AWS services:

- **AWS Lambda** – Processes incoming transaction events and applies fraud detection logic
- **Amazon DynamoDB** – Stores fraud rules, thresholds, or transaction-related data
- **Amazon SNS** – Sends notifications and fraud alerts
- **Amazon CloudWatch** – Monitors logs, metrics, and system activity

## Repository Structure

```text
.
├── README.md
├── .gitignore
├── docs/
├── diagrams/
├── screenshots/
├── lambda/
│   └── fraud-detector/
└── notes/
```

## Current Status

This repository is currently under active development.

The first phase is focused on:

- Defining the project scope
- Organizing the repository structure
- Designing the initial architecture
- Preparing the first implementation of the Lambda function
- Planning the integration with DynamoDB and alerting services

## Documentation Roadmap

The repository documentation will progressively include:

- Project overview
- Architecture explanation
- AWS service configuration
- Lambda implementation details
- Testing evidence
- Screenshots and diagrams
- Final presentation material

## Technologies

- AWS Lambda
- Amazon DynamoDB
- Amazon SNS
- Amazon CloudWatch
- Python
- Git and GitHub
- Markdown documentation

## Author

**Joel David Gonzalez**
Mechanical Engineer transitioning into IT, currently focused on Cloud Engineering, Data Analysis, AWS, Python, SQL, and applied AI systems.

## Notes

This project is being developed as part of an integrative cloud learning process and as a practical portfolio piece focused on serverless architecture in AWS.
