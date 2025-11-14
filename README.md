# LocalStack
A comprehensive guide/cheatsheet for learning localStack
# LocalStack Complete Guide & Cheatsheet

## Table of Contents
- [What is LocalStack?](#what-is-localstack)
- [Installation](#installation)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [AWS Services Support](#aws-services-support)
- [Common Commands](#common-commands)
- [Service-Specific Examples](#service-specific-examples)
- [Advanced Topics](#advanced-topics)
- [Troubleshooting](#troubleshooting)
- [Best Practices](#best-practices)

## What is LocalStack?

LocalStack is a cloud service emulator that runs AWS services locally on your machine. It provides a testing/mocking framework for developing cloud applications without connecting to actual AWS infrastructure.

**Key Benefits:**
- Develop and test AWS applications offline
- Reduce cloud development costs
- Faster feedback loops
- No risk of accidentally affecting production resources
- Consistent development environment across teams

## Installation

### Using Docker (Recommended)

```bash
# Pull the LocalStack Docker image
docker pull localstack/localstack

# Run LocalStack
docker run --rm -it -p 4566:4566 -p 4510-4559:4510-4559 localstack/localstack
```

### Using Docker Compose

Create a `docker-compose.yml` file:

```yaml
version: "3.8"

services:
  localstack:
    container_name: localstack
    image: localstack/localstack:latest
    ports:
      - "4566:4566"            # LocalStack Gateway
      - "4510-4559:4510-4559"  # External services port range
    environment:
      - SERVICES=s3,dynamodb,lambda,sqs,sns,apigateway
      - DEBUG=1
      - DOCKER_HOST=unix:///var/run/docker.sock
    volumes:
      - "${LOCALSTACK_VOLUME_DIR:-./volume}:/var/lib/localstack"
      - "/var/run/docker.sock:/var/run/docker.sock"
```

Start LocalStack:
```bash
docker-compose up -d
```

### Using Python Package

```bash
# Install LocalStack CLI
pip install localstack

# Start LocalStack
localstack start
```

### Using Homebrew (macOS)

```bash
brew install localstack/tap/localstack-cli
localstack start
```

## Getting Started

### Verify Installation

```bash
# Check if LocalStack is running
curl http://localhost:4566/_localstack/health

# Expected output shows available services
```

### Configure AWS CLI

Set up AWS CLI to point to LocalStack:

```bash
# Set environment variables
export AWS_ACCESS_KEY_ID="test"
export AWS_SECRET_ACCESS_KEY="test"
export AWS_DEFAULT_REGION="us-east-1"

# Use the --endpoint-url flag
aws --endpoint-url=http://localhost:4566 s3 ls
```

### Create AWS Profile for LocalStack

Add to `~/.aws/config`:

```ini
[profile localstack]
region = us-east-1
output = json
endpoint_url = http://localhost:4566
```

Add to `~/.aws/credentials`:

```ini
[localstack]
aws_access_key_id = test
aws_secret_access_key = test
```

Use the profile:
```bash
aws s3 ls --profile localstack
```

## Configuration

### Environment Variables

Key environment variables for LocalStack configuration:

```bash
# Services to start (comma-separated)
SERVICES=s3,dynamodb,lambda,sqs

# Debug mode
DEBUG=1

# Data directory for persistence
DATA_DIR=/tmp/localstack/data

# Disable SSL/TLS
DISABLE_CORS_CHECKS=1

# Lambda executor (local or docker)
LAMBDA_EXECUTOR=docker

# Port configuration
EDGE_PORT=4566

# Enable specific features
LOCALSTACK_API_KEY=your-api-key  # For Pro features
```

### Docker Compose Configuration

```yaml
environment:
  - SERVICES=s3,dynamodb,lambda,sqs,sns,apigateway,cloudformation
  - DEBUG=1
  - DATA_DIR=/tmp/localstack/data
  - LAMBDA_EXECUTOR=docker
  - DOCKER_HOST=unix:///var/run/docker.sock
  - LOCALSTACK_API_KEY=${LOCALSTACK_API_KEY}
  - PERSISTENCE=1
```

## AWS Services Support

### Community Edition (Free)

- **Compute**: Lambda, ECS, EKS
- **Storage**: S3, EFS
- **Database**: DynamoDB, RDS, DocumentDB
- **Messaging**: SQS, SNS, Kinesis, EventBridge
- **API & Integration**: API Gateway, AppSync, Step Functions
- **Infrastructure**: CloudFormation, CloudWatch, IAM
- **And many more...**

### Pro Edition

Additional services and enhanced features including:
- Advanced IAM features
- Advanced Lambda features
- XRay tracing
- And more enterprise features

## Common Commands

### S3 Commands

```bash
# Create bucket
aws --endpoint-url=http://localhost:4566 s3 mb s3://my-bucket

# List buckets
aws --endpoint-url=http://localhost:4566 s3 ls

# Upload file
aws --endpoint-url=http://localhost:4566 s3 cp file.txt s3://my-bucket/

# Download file
aws --endpoint-url=http://localhost:4566 s3 cp s3://my-bucket/file.txt ./

# Delete bucket
aws --endpoint-url=http://localhost:4566 s3 rb s3://my-bucket --force
```

### DynamoDB Commands

```bash
# Create table
aws --endpoint-url=http://localhost:4566 dynamodb create-table \
    --table-name Users \
    --attribute-definitions AttributeName=id,AttributeType=S \
    --key-schema AttributeName=id,KeyType=HASH \
    --billing-mode PAY_PER_REQUEST

# List tables
aws --endpoint-url=http://localhost:4566 dynamodb list-tables

# Put item
aws --endpoint-url=http://localhost:4566 dynamodb put-item \
    --table-name Users \
    --item '{"id": {"S": "123"}, "name": {"S": "John Doe"}}'

# Get item
aws --endpoint-url=http://localhost:4566 dynamodb get-item \
    --table-name Users \
    --key '{"id": {"S": "123"}}'

# Scan table
aws --endpoint-url=http://localhost:4566 dynamodb scan \
    --table-name Users
```

### Lambda Commands

```bash
# Create function (assumes code.zip exists)
aws --endpoint-url=http://localhost:4566 lambda create-function \
    --function-name my-function \
    --runtime python3.9 \
    --role arn:aws:iam::000000000000:role/lambda-role \
    --handler index.handler \
    --zip-file fileb://code.zip

# List functions
aws --endpoint-url=http://localhost:4566 lambda list-functions

# Invoke function
aws --endpoint-url=http://localhost:4566 lambda invoke \
    --function-name my-function \
    --payload '{"key": "value"}' \
    response.json

# Update function code
aws --endpoint-url=http://localhost:4566 lambda update-function-code \
    --function-name my-function \
    --zip-file fileb://new-code.zip

# Delete function
aws --endpoint-url=http://localhost:4566 lambda delete-function \
    --function-name my-function
```

### SQS Commands

```bash
# Create queue
aws --endpoint-url=http://localhost:4566 sqs create-queue \
    --queue-name my-queue

# List queues
aws --endpoint-url=http://localhost:4566 sqs list-queues

# Send message
aws --endpoint-url=http://localhost:4566 sqs send-message \
    --queue-url http://localhost:4566/000000000000/my-queue \
    --message-body "Hello World"

# Receive messages
aws --endpoint-url=http://localhost:4566 sqs receive-message \
    --queue-url http://localhost:4566/000000000000/my-queue

# Delete message
aws --endpoint-url=http://localhost:4566 sqs delete-message \
    --queue-url http://localhost:4566/000000000000/my-queue \
    --receipt-handle <receipt-handle>
```

### SNS Commands

```bash
# Create topic
aws --endpoint-url=http://localhost:4566 sns create-topic \
    --name my-topic

# List topics
aws --endpoint-url=http://localhost:4566 sns list-topics

# Subscribe to topic
aws --endpoint-url=http://localhost:4566 sns subscribe \
    --topic-arn arn:aws:sns:us-east-1:000000000000:my-topic \
    --protocol email \
    --notification-endpoint test@example.com

# Publish message
aws --endpoint-url=http://localhost:4566 sns publish \
    --topic-arn arn:aws:sns:us-east-1:000000000000:my-topic \
    --message "Hello World"
```

## Service-Specific Examples

### Complete S3 Workflow

```bash
# 1. Create bucket
aws --endpoint-url=http://localhost:4566 s3 mb s3://test-bucket

# 2. Enable versioning
aws --endpoint-url=http://localhost:4566 s3api put-bucket-versioning \
    --bucket test-bucket \
    --versioning-configuration Status=Enabled

# 3. Add bucket policy
aws --endpoint-url=http://localhost:4566 s3api put-bucket-policy \
    --bucket test-bucket \
    --policy file://policy.json

# 4. Upload with metadata
aws --endpoint-url=http://localhost:4566 s3api put-object \
    --bucket test-bucket \
    --key myfile.txt \
    --body file.txt \
    --metadata key1=value1,key2=value2

# 5. Create presigned URL
aws --endpoint-url=http://localhost:4566 s3 presign \
    s3://test-bucket/myfile.txt \
    --expires-in 3600
```

### Complete DynamoDB Workflow

```bash
# 1. Create table with GSI
aws --endpoint-url=http://localhost:4566 dynamodb create-table \
    --table-name Orders \
    --attribute-definitions \
        AttributeName=orderId,AttributeType=S \
        AttributeName=userId,AttributeType=S \
        AttributeName=orderDate,AttributeType=S \
    --key-schema \
        AttributeName=orderId,KeyType=HASH \
    --global-secondary-indexes \
        "[{\"IndexName\": \"UserIndex\",
           \"KeySchema\": [{\"AttributeName\":\"userId\",\"KeyType\":\"HASH\"},
                          {\"AttributeName\":\"orderDate\",\"KeyType\":\"RANGE\"}],
           \"Projection\": {\"ProjectionType\":\"ALL\"},
           \"ProvisionedThroughput\": {\"ReadCapacityUnits\":5,\"WriteCapacityUnits\":5}}]" \
    --billing-mode PAY_PER_REQUEST

# 2. Batch write items
aws --endpoint-url=http://localhost:4566 dynamodb batch-write-item \
    --request-items file://items.json

# 3. Query with GSI
aws --endpoint-url=http://localhost:4566 dynamodb query \
    --table-name Orders \
    --index-name UserIndex \
    --key-condition-expression "userId = :uid" \
    --expression-attribute-values '{":uid":{"S":"user123"}}'
```

### Lambda with API Gateway

```bash
# 1. Create Lambda function
aws --endpoint-url=http://localhost:4566 lambda create-function \
    --function-name api-handler \
    --runtime python3.9 \
    --role arn:aws:iam::000000000000:role/lambda-role \
    --handler index.handler \
    --zip-file fileb://function.zip

# 2. Create REST API
aws --endpoint-url=http://localhost:4566 apigateway create-rest-api \
    --name my-api

# 3. Get root resource
API_ID=<api-id>
ROOT_ID=$(aws --endpoint-url=http://localhost:4566 apigateway get-resources \
    --rest-api-id $API_ID --query 'items[0].id' --output text)

# 4. Create resource
RESOURCE_ID=$(aws --endpoint-url=http://localhost:4566 apigateway create-resource \
    --rest-api-id $API_ID \
    --parent-id $ROOT_ID \
    --path-part users \
    --query 'id' --output text)

# 5. Create method
aws --endpoint-url=http://localhost:4566 apigateway put-method \
    --rest-api-id $API_ID \
    --resource-id $RESOURCE_ID \
    --http-method GET \
    --authorization-type NONE

# 6. Set integration
aws --endpoint-url=http://localhost:4566 apigateway put-integration \
    --rest-api-id $API_ID \
    --resource-id $RESOURCE_ID \
    --http-method GET \
    --type AWS_PROXY \
    --integration-http-method POST \
    --uri arn:aws:apigateway:us-east-1:lambda:path/2015-03-31/functions/arn:aws:lambda:us-east-1:000000000000:function:api-handler/invocations
```

## Advanced Topics

### Using with Different SDKs

#### Python (Boto3)

```python
import boto3

# Create client with LocalStack endpoint
s3_client = boto3.client(
    's3',
    endpoint_url='http://localhost:4566',
    aws_access_key_id='test',
    aws_secret_access_key='test',
    region_name='us-east-1'
)

# Use as normal
s3_client.create_bucket(Bucket='my-bucket')
```

#### Node.js (AWS SDK)

```javascript
const AWS = require('aws-sdk');

const s3 = new AWS.S3({
  endpoint: 'http://localhost:4566',
  accessKeyId: 'test',
  secretAccessKey: 'test',
  region: 'us-east-1',
  s3ForcePathStyle: true
});

// Use as normal
s3.createBucket({ Bucket: 'my-bucket' }, (err, data) => {
  console.log(data);
});
```

#### Java (AWS SDK)

```java
import com.amazonaws.client.builder.AwsClientBuilder;
import com.amazonaws.services.s3.AmazonS3;
import com.amazonaws.services.s3.AmazonS3ClientBuilder;

AmazonS3 s3 = AmazonS3ClientBuilder
    .standard()
    .withEndpointConfiguration(
        new AwsClientBuilder.EndpointConfiguration(
            "http://localhost:4566",
            "us-east-1"
        )
    )
    .withPathStyleAccessEnabled(true)
    .build();
```

### CloudFormation Templates

```yaml
# template.yaml
AWSTemplateFormatVersion: '2010-09-09'
Resources:
  MyBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: my-cf-bucket
  
  MyQueue:
    Type: AWS::SQS::Queue
    Properties:
      QueueName: my-cf-queue
  
  MyTable:
    Type: AWS::DynamoDB::Table
    Properties:
      TableName: my-cf-table
      AttributeDefinitions:
        - AttributeName: id
          AttributeType: S
      KeySchema:
        - AttributeName: id
          KeyType: HASH
      BillingMode: PAY_PER_REQUEST
```

Deploy:
```bash
aws --endpoint-url=http://localhost:4566 cloudformation create-stack \
    --stack-name my-stack \
    --template-body file://template.yaml
```

### Terraform with LocalStack

```hcl
# main.tf
provider "aws" {
  access_key                  = "test"
  secret_key                  = "test"
  region                      = "us-east-1"
  skip_credentials_validation = true
  skip_metadata_api_check     = true
  skip_requesting_account_id  = true

  endpoints {
    s3             = "http://localhost:4566"
    dynamodb       = "http://localhost:4566"
    lambda         = "http://localhost:4566"
    sqs            = "http://localhost:4566"
  }
}

resource "aws_s3_bucket" "test_bucket" {
  bucket = "terraform-test-bucket"
}
```

### Persistence

Enable data persistence between restarts:

```yaml
# docker-compose.yml
services:
  localstack:
    environment:
      - PERSISTENCE=1
    volumes:
      - "./volume:/var/lib/localstack"
```

Or use snapshots:
```bash
# Save state
localstack state export > snapshot.json

# Restore state
localstack state import snapshot.json
```

## Troubleshooting

### Common Issues

**Issue: Connection refused**
```bash
# Check if LocalStack is running
docker ps | grep localstack

# Check logs
docker logs localstack
```

**Issue: Services not available**
```bash
# Verify service is enabled
curl http://localhost:4566/_localstack/health | jq

# Restart with specific services
SERVICES=s3,dynamodb localstack start
```

**Issue: Lambda execution fails**
```bash
# Check Lambda executor setting
docker exec -it localstack env | grep LAMBDA_EXECUTOR

# Try local executor instead of docker
LAMBDA_EXECUTOR=local localstack start
```

**Issue: DNS resolution problems**
```bash
# Use localhost instead of localstack hostname
# Add to /etc/hosts if needed
127.0.0.1 localstack
```

### Debugging Tips

```bash
# Enable debug mode
DEBUG=1 localstack start

# Check LocalStack logs
docker logs -f localstack

# Use verbose AWS CLI output
aws s3 ls --endpoint-url=http://localhost:4566 --debug

# Check service health
curl http://localhost:4566/_localstack/health | jq
```

## Best Practices

### Development Workflow

1. **Use Docker Compose** for consistent environments
2. **Create initialization scripts** to set up resources
3. **Use profiles** in AWS CLI for easy switching
4. **Implement health checks** before running tests
5. **Clean up resources** between test runs

### Testing Strategy

```bash
# Example test setup script
#!/bin/bash
set -e

# Wait for LocalStack
until curl -s http://localhost:4566/_localstack/health | grep -q "running"; do
  sleep 1
done

# Create test resources
aws --endpoint-url=http://localhost:4566 s3 mb s3://test-bucket
aws --endpoint-url=http://localhost:4566 dynamodb create-table \
    --table-name TestTable \
    --attribute-definitions AttributeName=id,AttributeType=S \
    --key-schema AttributeName=id,KeyType=HASH \
    --billing-mode PAY_PER_REQUEST

# Run tests
npm test

# Cleanup (optional)
aws --endpoint-url=http://localhost:4566 s3 rb s3://test-bucket --force
```

### CI/CD Integration

```yaml
# GitHub Actions example
name: Test with LocalStack

on: [push]

jobs:
  test:
    runs-on: ubuntu-latest
    
    services:
      localstack:
        image: localstack/localstack:latest
        ports:
          - 4566:4566
        env:
          SERVICES: s3,dynamodb,lambda
          DEBUG: 1
    
    steps:
      - uses: actions/checkout@v2
      
      - name: Install dependencies
        run: npm install
      
      - name: Wait for LocalStack
        run: |
          until curl -s http://localhost:4566/_localstack/health | grep -q "running"; do
            sleep 1
          done
      
      - name: Run tests
        run: npm test
        env:
          AWS_ENDPOINT_URL: http://localhost:4566
```

### Resource Management

```bash
# Create cleanup script
#!/bin/bash

# Delete all S3 buckets
for bucket in $(aws --endpoint-url=http://localhost:4566 s3 ls | awk '{print $3}'); do
    aws --endpoint-url=http://localhost:4566 s3 rb s3://$bucket --force
done

# Delete all DynamoDB tables
for table in $(aws --endpoint-url=http://localhost:4566 dynamodb list-tables --query 'TableNames[]' --output text); do
    aws --endpoint-url=http://localhost:4566 dynamodb delete-table --table-name $table
done

# Delete all Lambda functions
for func in $(aws --endpoint-url=http://localhost:4566 lambda list-functions --query 'Functions[].FunctionName' --output text); do
    aws --endpoint-url=http://localhost:4566 lambda delete-function --function-name $func
done
```

## Additional Resources

- **Official Documentation**: https://docs.localstack.cloud
- **GitHub Repository**: https://github.com/localstack/localstack
- **Community Slack**: https://localstack.cloud/contact
- **AWS CLI Reference**: https://docs.aws.amazon.com/cli/latest/reference/

## Quick Reference

### Essential Commands

```bash
# Start LocalStack
docker-compose up -d

# Stop LocalStack
docker-compose down

# View logs
docker logs -f localstack

# Check health
curl http://localhost:4566/_localstack/health

# Reset all data
docker-compose down -v && docker-compose up -d
```

### Endpoint URL Alias

Add to `.bashrc` or `.zshrc`:
```bash
alias awslocal="aws --endpoint-url=http://localhost:4566"
```

Usage:
```bash
awslocal s3 ls
awslocal dynamodb list-tables
```

---

**Happy Local Development!** 🚀
