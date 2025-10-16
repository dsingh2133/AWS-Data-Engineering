# AWS Data Engineering Pipeline

This project showcases an end-to-end AWS Data Engineering pipeline that automates data ingestion, transformation, and loading using serverless architecture.

## Tech Stack & Tools
| Category | Tools/Technologies |
|-----------|--------------------|
| Cloud Platform | AWS |
| Data Storage | Amazon S3, Redshift |
| Data Processing | AWS Glue, AWS Lambda, Apache Spark |
| Streaming | Amazon Kinesis |
| Messaging | SNS, SQS |
| Orchestration | Step Functions |
| Infrastructure as Code | Terraform |
| Monitoring | CloudWatch |
| Programming | Python, SQL |
| Security | IAM, KMS |

## Architecture Overview
1. Data is ingested into Amazon S3.
2. AWS Lambda triggers upon S3 upload to validate and preprocess data.
3. AWS Glue performs ETL and stores the cleaned data in Amazon Redshift.
4. Amazon Athena or QuickSight can be used for visualization.
5. CloudWatch monitors and logs execution.

## Setup Instructions
1. Clone this repo  
   ```bash
   git clone https://github.com/<your-username>/aws-data-engineering-pipeline.git
   cd aws-data-engineering-pipeline
   ```
2. Install dependencies  
   ```bash
   pip install -r requirements.txt
   ```
3. Deploy AWS infrastructure using Terraform  
   ```bash
   terraform init
   terraform apply
   ```
4. Upload sample data to S3 bucket and trigger Lambda for processing.
