# Cloud Misconfiguration Auto-Fix Engine

## Project Overview
This project automatically detects insecure Amazon S3 buckets and fixes their Public Access Block settings using AWS Lambda.

## Features
- Detects S3 buckets without full Public Access Block.
- Automatically enables all Public Access Block settings.
- Sends email alerts using Amazon SNS.
- Uses AWS Lambda for serverless execution.
- Logs execution in Amazon CloudWatch.

## AWS Services Used
- AWS Lambda
- Amazon S3
- Amazon SNS
- Amazon CloudWatch
- IAM

## Tech Stack
- Python
- Boto3
- AWS

## Project Workflow
S3 Bucket → Lambda → Auto Fix → SNS Email → CloudWatch Logs

## Author
Thenmozhi