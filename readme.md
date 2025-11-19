Stock Data SQS-Lambda Project

This project generates dummy stock data for multiple stock symbols and updates CSV files in an S3 bucket automatically using AWS Lambda, SQS, and EventBridge.

Features

Generates realistic stock data for the past 30 days.

Automatically updates CSV files per stock symbol in S3.

Event-driven architecture:

EventBridge triggers Lambda every minute.

Lambda generates stock data and uploads to S3.

Optionally, SQS can be used to queue updates for reliability.

Supports up to 50 stock symbols.

CSV format: date, open, close, high, low, volume.

Prerequisites

Python 3.9+ (Lambda runtime compatible)

AWS account

IAM Role with:

s3:PutObject

lambda:InvokeFunction (if using SQS triggers)

events:PutRule / events:PutTargets (for EventBridge)

Setup

Clone or copy the Python code for Lambda function.

Create S3 Bucket:

Name it as configured in BUCKET_NAME.

Enable proper permissions for Lambda to write CSVs.

Create Lambda function:

Runtime: Python 3.9

Paste code or upload .zip

Handler: lambda_function.lambda_handler

Assign IAM role with S3 write permissions

Set up EventBridge Rule:

Schedule: rate(1 minute) or as desired

Target: Lambda function

Optional: SQS Queue

Lambda can send messages to SQS for downstream processing or retry handling.

CSV Structure
date	open	close	high	low	volume
2025-11-01	125.5	127.0	128.2	124.7	3500000
How It Works

EventBridge triggers Lambda every minute.

Lambda iterates over STOCK_SYMBOLS.

For each symbol:

Generates dummy stock data for 30 days.

Saves data as CSV in memory.

Uploads CSV to S3: stocks/{symbol}.csv.

(Optional) Lambda can send SQS messages with stock updates.

New CSV replaces old CSV in S3, giving a continuously updated dataset.