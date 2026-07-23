# AWS Assignment - Scalable Web Application with Monitoring and Automation

## Project Overview

This project demonstrates the deployment of a scalable ASP.NET Core web application on AWS using Elastic Beanstalk along with networking, database, messaging, serverless computing, storage, and monitoring services.

The solution includes:
- Custom VPC with public and private subnets
- ASP.NET Core application deployed on Elastic Beanstalk
- Amazon RDS (MySQL) deployed in a private subnet
- Secure communication between Elastic Beanstalk and RDS
- Amazon S3 bucket configured with event notifications
- Amazon SQS for message queuing
- AWS Lambda triggered by SQS
- Amazon CloudWatch Logs and CPU alarms
- Public access configuration for static files stored in S3

---

# Architecture

```
                     Internet
                         │
                 Internet Gateway
                         │
                 Public Subnets
                         │
                Elastic Beanstalk
                  (.NET 8 Web App)
                         │
                Security Group (3306)
                         │
                 Private Subnets
                         │
                  Amazon RDS (MySQL)

Amazon S3
     │
Object Upload
     │
S3 Event Notification
     │
Amazon SQS
     │
AWS Lambda
     │
CloudWatch Logs

CloudWatch
     │
CPU Alarms
```

---

# AWS Services Used

- Amazon VPC
- Elastic Beanstalk
- Amazon EC2
- Amazon RDS (MySQL)
- Amazon S3
- Amazon SQS
- AWS Lambda
- Amazon CloudWatch
- IAM

---

# Features Implemented

## Networking

- Created a custom VPC
- Configured 2 Public Subnets
- Configured 2 Private Subnets
- Internet Gateway attached
- Route Tables configured

## Application Deployment

- Developed ASP.NET Core 8 Web API
- Published application
- Deployed using AWS Elastic Beanstalk
- Successfully verified deployment

## Database

- Created Amazon RDS MySQL instance
- Used db.t4g.micro instance type
- Database deployed in private subnet
- Configured security groups to allow access only from Elastic Beanstalk

## Storage

- Created Amazon S3 Bucket
- Configured bucket policy for public read access
- Uploaded static files

## Messaging

- Created Amazon SQS Queue
- Configured S3 Event Notification to SQS

## Serverless

- Created AWS Lambda Function
- Lambda triggered automatically from SQS
- Logged incoming messages to CloudWatch

## Monitoring

- CloudWatch Logs enabled
- CPU Alarm created for Elastic Beanstalk
- CPU Alarm created for Amazon RDS
- Elastic Beanstalk logs reviewed

---

# Folder Structure

```
AWS-Assignment/
│
├── AwsAssignmentApp/
│
├── Lambda/
│   └── lambda_function.py
│
├── Screenshots/
│   ├── 01-VPC.png
│   ├── 02-ElasticBeanstalk.png
│   ├── 03-Application.png
│   ├── 04-RDS.png
│   ├── 05-RDS-SecurityGroup.png
│   ├── 06-S3-Bucket.png
│   ├── 07-SQS-Queue.png
│   ├── 08-S3-Notification.png
│   ├── 09-CloudWatch-Lambda.png
│   ├── 10-EBS-CPU-Alarm.png
│   ├── 11-RDS-CPU-Alarm.png
│   └── 12-ElasticBeanstalk-Logs.png
│
├── README.md
│
└── Database/
    └── SQL Scripts
```

---

# Application Flow

```
User Uploads File
        │
        ▼
Amazon S3
        │
        ▼
S3 Event Notification
        │
        ▼
Amazon SQS
        │
        ▼
AWS Lambda
        │
        ▼
CloudWatch Logs
```

---

# Technologies Used

- ASP.NET Core 8
- AWS Elastic Beanstalk
- Amazon RDS (MySQL)
- Amazon S3
- Amazon SQS
- AWS Lambda
- Amazon CloudWatch
- AWS IAM

---

# Deployment Steps

1. Created Custom VPC
2. Created Public and Private Subnets
3. Created Elastic Beanstalk Environment
4. Published ASP.NET Core Application
5. Created Amazon RDS MySQL Database
6. Configured Security Groups
7. Created Amazon S3 Bucket
8. Created Amazon SQS Queue
9. Configured S3 Event Notifications
10. Created AWS Lambda Function
11. Connected Lambda with SQS
12. Verified CloudWatch Logs
13. Created CPU Utilization Alarms
14. Reviewed Elastic Beanstalk Logs

---

# Deliverables

- Source Code
- AWS Infrastructure
- Lambda Function
- Database Configuration
- CloudWatch Monitoring
- Screenshots of all completed tasks

---

# Author

**Siddhant Shukla**
