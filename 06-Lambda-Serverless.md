# ⚡ Lambda và Serverless

## 📋 Mục Lục
1. [Lambda Overview](#lambda-overview)
2. [Lambda Features](#lambda-features)
3. [Lambda Configuration](#lambda-configuration)
4. [API Gateway](#api-gateway)
5. [Step Functions](#step-functions)
6. [EventBridge](#eventbridge)
7. [Serverless Best Practices](#serverless-best-practices)
8. [Ví Dụ Thực Tế](#ví-dụ-thực-tế)

---

## Lambda Overview

### Lambda là gì?
**AWS Lambda** là serverless compute service cho phép chạy code mà không cần quản lý servers.

### Key Concepts
- **Serverless**: No servers to manage
- **Event-driven**: Triggered by events
- **Pay per use**: Chỉ trả tiền khi code chạy
- **Auto-scaling**: Tự động scale từ 0 đến thousands

### Supported Languages
- **Node.js** (JavaScript)
- **Python**
- **Java**
- **C#** (.NET)
- **Go**
- **Ruby**
- **Custom Runtime**: Any language

### Use Cases
- **Data processing**: Transform data
- **Real-time file processing**: S3 events
- **Backend APIs**: REST APIs
- **Scheduled tasks**: Cron jobs
- **Event-driven applications**: React to events

---

## Lambda Features

### 1. Function Configuration

#### Runtime
- **Language version**: Python 3.9, Node.js 18.x, etc.
- **Custom runtime**: Bring your own runtime

#### Memory
- **128 MB - 10,240 MB** (1 GB increments)
- **CPU proportional**: More memory = more CPU
- **Cost**: Based on memory và execution time

#### Timeout
- **Max 15 minutes** (900 seconds)
- **Default**: 3 seconds
- **Use case**: Long-running tasks → Step Functions

#### Environment Variables
- **Key-value pairs**
- **Encryption**: KMS encryption
- **Use case**: Configuration, secrets

### 2. Execution Model

#### Invocation Types
- **Synchronous**: Wait for response (API Gateway, CLI)
- **Asynchronous**: Fire and forget (S3, SNS)
- **Event Source Mapping**: Polling (Kinesis, DynamoDB Streams)

#### Concurrency
- **Reserved concurrency**: Limit concurrent executions
- **Provisioned concurrency**: Pre-warm functions
- **Default**: 1,000 concurrent executions per region

### 3. Layers
- **Share code** giữa functions
- **Common libraries**: Dependencies
- **Max 5 layers** per function
- **Use case**: Reduce deployment package size

### 4. Versions và Aliases
- **Versions**: Immutable snapshots
- **Aliases**: Pointers to versions
- **Use case**: Blue/green deployments, canary releases

**Ví dụ**:
```
Function: my-function
  Version 1: $LATEST
  Version 2: v2 (immutable)
  Alias: PROD → Version 2
  Alias: DEV → $LATEST
```

### 5. Dead Letter Queue (DLQ)
- **Failed invocations** → DLQ
- **Destinations**: SQS, SNS
- **Use case**: Error handling, retry logic

### 6. VPC Configuration
- **Access VPC resources**: RDS, ElastiCache
- **ENI**: Lambda creates ENI trong VPC
- **Cold start**: Slower khi trong VPC
- **Use case**: Access private resources

---

## Lambda Configuration

### Handler
- **Entry point** của function
- **Format**: `filename.function_name`
- **Ví dụ**: `lambda_function.handler`

**Python Example**:
```python
def handler(event, context):
    # Your code here
    return {
        'statusCode': 200,
        'body': 'Hello from Lambda!'
    }
```

### Event Object
- **Input data** từ trigger
- **Structure**: Depends on trigger
- **Ví dụ**: S3 event, API Gateway event

**S3 Event Example**:
```json
{
  "Records": [
    {
      "s3": {
        "bucket": {
          "name": "my-bucket"
        },
        "object": {
          "key": "file.jpg"
        }
      }
    }
  ]
}
```

### Context Object
- **Runtime information**
- **Methods**: `get_remaining_time_in_millis()`
- **Properties**: `function_name`, `memory_limit_in_mb`

### Deployment Package
- **ZIP file**: Code + dependencies
- **Container image**: Up to 10 GB
- **Max size**: 50 MB (ZIP), 10 GB (container)

---

## API Gateway

### API Gateway Overview
**Amazon API Gateway** là managed service để tạo, publish, maintain, monitor, và secure APIs.

### API Types

#### REST API
- **RESTful** APIs
- **HTTP methods**: GET, POST, PUT, DELETE
- **Use case**: Web APIs, mobile backends

#### HTTP API
- **Simplified** REST API
- **Lower cost**: 50% cheaper
- **Lower latency**: Faster
- **Use case**: Simple APIs, Lambda integration

#### WebSocket API
- **Real-time** bidirectional communication
- **Persistent connection**
- **Use case**: Chat applications, real-time updates

### API Gateway Features

#### 1. Integration Types
- **Lambda**: Serverless backend
- **HTTP**: HTTP endpoints
- **Mock**: Return mock responses
- **AWS Service**: Direct integration với AWS services
- **VPC Link**: Private backend

#### 2. Stages
- **Deployment stages**: dev, staging, prod
- **Stage variables**: Configuration per stage
- **Use case**: Environment-specific configs

#### 3. Custom Domain
- **Custom domain name**: api.example.com
- **SSL certificate**: ACM certificate
- **Use case**: Branded API endpoints

#### 4. API Keys
- **API key authentication**
- **Usage plans**: Rate limiting, throttling
- **Use case**: Control access, monetization

#### 5. Throttling
- **Rate limiting**: Requests per second
- **Burst**: Burst capacity
- **Use case**: Prevent abuse, control costs

#### 6. Caching
- **Response caching**: Cache responses
- **TTL**: Time to live
- **Use case**: Reduce backend load

#### 7. CORS
- **Cross-Origin Resource Sharing**
- **Enable CORS**: Allow cross-origin requests
- **Use case**: Web applications

### API Gateway + Lambda

**Architecture**:
```
Client
  ↓
API Gateway
  ↓
Lambda Function
  ↓
Response
```

**Example**:
```
GET /users
  → API Gateway
  → Lambda: getUsers
  → DynamoDB: Query users
  → Response: JSON
```

---

## Step Functions

### Step Functions Overview
**AWS Step Functions** là serverless orchestration service cho workflows.

### Features
- **Visual workflows**: State machine
- **Error handling**: Retry, catch
- **Long-running**: Up to 1 year
- **Integration**: Lambda, ECS, SNS, etc.

### State Types

#### 1. Task State
- **Execute work**: Lambda, ECS, etc.
- **Synchronous**: Wait for completion
- **Asynchronous**: Fire and forget

#### 2. Choice State
- **Conditional branching**: If/else logic
- **Multiple conditions**: Complex logic

#### 3. Wait State
- **Delay execution**: Wait for time
- **Use case**: Scheduled tasks

#### 4. Parallel State
- **Execute in parallel**: Multiple branches
- **Use case**: Parallel processing

#### 5. Map State
- **Process array**: Iterate over items
- **Use case**: Batch processing

### Step Functions Example

**Workflow**:
```
Start
  ↓
Process Order (Lambda)
  ↓
Choice: Payment Success?
  ├─ Yes → Send Confirmation (Lambda)
  └─ No → Send Failure (Lambda)
  ↓
End
```

**JSON Definition**:
```json
{
  "StartAt": "ProcessOrder",
  "States": {
    "ProcessOrder": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...",
      "Next": "CheckPayment"
    },
    "CheckPayment": {
      "Type": "Choice",
      "Choices": [
        {
          "Variable": "$.paymentStatus",
          "StringEquals": "success",
          "Next": "SendConfirmation"
        }
      ],
      "Default": "SendFailure"
    }
  }
}
```

---

## EventBridge

### EventBridge Overview
**Amazon EventBridge** là serverless event bus để connect applications với data từ various sources.

### Features
- **Event-driven**: React to events
- **Multiple sources**: AWS services, SaaS, custom
- **Rules**: Route events to targets
- **Schema Registry**: Event schemas

### Event Sources
- **AWS services**: S3, EC2, Lambda, etc.
- **SaaS partners**: Datadog, PagerDuty, etc.
- **Custom applications**: Your applications

### Targets
- **Lambda**: Execute functions
- **SNS**: Send notifications
- **SQS**: Queue messages
- **Step Functions**: Start workflows
- **Kinesis**: Stream data

### EventBridge Rules
- **Event pattern**: Match events
- **Target**: Where to send
- **Use case**: Event routing, automation

**Example Rule**:
```
Event Pattern:
  source: aws.s3
  detail-type: Object Created
  detail.bucket.name: my-bucket

Target:
  Lambda Function: processFile
```

### EventBridge vs CloudWatch Events
- **EventBridge**: New service (recommended)
- **CloudWatch Events**: Legacy (still works)
- **Same functionality**: EventBridge có thêm features

---

## Serverless Best Practices

### Lambda Best Practices
1. **Right memory**: Optimize memory (affects CPU)
2. **Timeout**: Set appropriate timeout
3. **Error handling**: Use DLQ, retry logic
4. **VPC**: Chỉ dùng khi cần access VPC resources
5. **Layers**: Share common code
6. **Cold start**: Minimize dependencies
7. **Monitoring**: CloudWatch Logs, X-Ray

### API Gateway Best Practices
1. **Caching**: Enable caching khi có thể
2. **Throttling**: Set rate limits
3. **Stages**: Use stages cho environments
4. **Custom domains**: Branded endpoints
5. **CORS**: Enable CORS cho web apps
6. **API Keys**: Use cho authentication
7. **Monitoring**: CloudWatch metrics

### Cost Optimization
1. **Right memory**: Optimize memory allocation
2. **Timeout**: Set appropriate timeout
3. **Reserved concurrency**: Limit khi cần
4. **API Gateway caching**: Reduce Lambda invocations
5. **Batch processing**: Process multiple items

### Security
1. **IAM roles**: Use roles, not access keys
2. **VPC**: Deploy trong VPC khi cần
3. **Encryption**: Encrypt environment variables
4. **API Keys**: Use cho API authentication
5. **Resource policies**: Control access

---

## Ví Dụ Thực Tế

### Case Study 1: Image Processing Pipeline

**Yêu cầu**:
- Process images khi upload lên S3
- Resize, optimize images
- Store processed images
- Trigger notifications

**Kiến trúc**:
```
S3 Bucket (Upload)
  ↓ (Event)
EventBridge
  ↓
Lambda: ProcessImage
  ├─ Resize image
  ├─ Optimize image
  └─ Upload to S3 (processed/)
  ↓
SNS: SendNotification
  ↓
Email/SMS
```

**Cấu hình**:
- **Lambda**: Python, 1024 MB memory, 60s timeout
- **EventBridge Rule**: S3 Object Created
- **SNS**: Email notification
- **S3**: Processed images bucket

### Case Study 2: REST API Backend

**Yêu cầu**:
- REST API cho mobile app
- User authentication
- CRUD operations
- High availability

**Kiến trúc**:
```
Mobile App
  ↓
API Gateway (REST API)
  ├─ /users (GET) → Lambda: getUsers → DynamoDB
  ├─ /users (POST) → Lambda: createUser → DynamoDB
  ├─ /users/{id} (GET) → Lambda: getUser → DynamoDB
  └─ /users/{id} (PUT) → Lambda: updateUser → DynamoDB
```

**Cấu hình**:
- **API Gateway**: REST API, custom domain
- **Lambda**: Node.js, 512 MB memory
- **DynamoDB**: User table
- **CORS**: Enabled
- **API Keys**: Authentication

### Case Study 3: Order Processing Workflow

**Yêu cầu**:
- Process orders
- Payment processing
- Inventory check
- Send notifications
- Handle errors

**Kiến trúc**:
```
API Gateway
  ↓
Step Functions (State Machine)
  ├─ Validate Order (Lambda)
  ├─ Check Inventory (Lambda)
  ├─ Process Payment (Lambda)
  ├─ Update Inventory (Lambda)
  └─ Send Confirmation (Lambda)
  ↓
Success/Failure
```

**Cấu hình**:
- **Step Functions**: State machine với error handling
- **Lambda**: Multiple functions cho mỗi step
- **DLQ**: Error handling
- **Retry**: Exponential backoff

---

## 📝 Tóm Tắt

### Key Points
1. **Lambda**: Serverless compute, event-driven
2. **API Gateway**: REST, HTTP, WebSocket APIs
3. **Step Functions**: Workflow orchestration
4. **EventBridge**: Event bus, event routing
5. **Layers**: Share code between functions
6. **Versions/Aliases**: Deployment strategies
7. **DLQ**: Error handling
8. **VPC**: Access private resources

### Exam Tips
- **Lambda timeout**: Max 15 minutes
- **API Gateway**: REST (complex), HTTP (simple, cheaper)
- **Step Functions**: Long-running workflows
- **EventBridge**: Event routing, multiple sources
- **Cold start**: Slower khi trong VPC
- **Concurrency**: 1,000 per region (default)
- **Layers**: Share dependencies
- **DLQ**: Failed invocations

---

**Chúc bạn học tốt! 🚀**

