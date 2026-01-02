# 📊 Monitoring và Logging

## 📋 Mục Lục
1. [CloudWatch Overview](#cloudwatch-overview)
2. [CloudWatch Metrics](#cloudwatch-metrics)
3. [CloudWatch Logs](#cloudwatch-logs)
4. [CloudWatch Alarms](#cloudwatch-alarms)
5. [CloudWatch Dashboards](#cloudwatch-dashboards)
6. [CloudTrail](#cloudtrail)
7. [X-Ray](#x-ray)
8. [Config](#config)
9. [Best Practices](#best-practices)
10. [Ví Dụ Thực Tế](#ví-dụ-thực-tế)

---

## CloudWatch Overview

### CloudWatch là gì?
**Amazon CloudWatch** là monitoring và observability service cho AWS resources và applications.

### Key Features
- **Metrics**: Collect và track metrics
- **Logs**: Collect, monitor, và analyze logs
- **Alarms**: Set alarms based on metrics
- **Dashboards**: Visualize metrics
- **Events**: React to events (now EventBridge)

### Use Cases
- **Monitor**: AWS resources
- **Troubleshoot**: Debug issues
- **Optimize**: Performance optimization
- **Automate**: React to events

---

## CloudWatch Metrics

### Metrics Overview
**Metrics** là data points về performance của AWS resources.

### Metric Namespaces
- **AWS services**: EC2, S3, RDS, Lambda, etc.
- **Custom metrics**: Your applications
- **Format**: `AWS/ServiceName` (e.g., `AWS/EC2`)

### Standard Metrics

#### EC2 Metrics
- **CPUUtilization**: CPU usage percentage
- **NetworkIn/Out**: Network traffic
- **DiskReadOps/WriteOps**: Disk I/O
- **StatusCheckFailed**: Instance health

#### S3 Metrics
- **BucketSizeBytes**: Bucket size
- **NumberOfObjects**: Number of objects
- **AllRequests**: Total requests

#### RDS Metrics
- **CPUUtilization**: CPU usage
- **DatabaseConnections**: Active connections
- **FreeStorageSpace**: Available storage
- **ReadLatency/WriteLatency**: Database latency

#### Lambda Metrics
- **Invocations**: Number of invocations
- **Duration**: Execution time
- **Errors**: Error count
- **Throttles**: Throttled invocations

### Custom Metrics
- **PutMetricData API**: Send custom metrics
- **Namespaces**: Organize metrics
- **Dimensions**: Key-value pairs
- **Use case**: Application-specific metrics

**Example**:
```python
cloudwatch.put_metric_data(
    Namespace='MyApp',
    MetricData=[
        {
            'MetricName': 'UserSignups',
            'Value': 10,
            'Unit': 'Count'
        }
    ]
)
```

### Metric Statistics
- **Average**: Mean value
- **Sum**: Total value
- **Minimum/Maximum**: Min/max values
- **SampleCount**: Number of data points

### Metric Retention
- **1 minute**: 15 days
- **5 minutes**: 63 days
- **1 hour**: 455 days (15 months)

---

## CloudWatch Logs

### CloudWatch Logs Overview
**CloudWatch Logs** collect, monitor, và analyze log files từ AWS resources.

### Log Groups
- **Container**: Collection of log streams
- **Retention**: 1 day - Never
- **Encryption**: KMS encryption
- **Use case**: Organize logs

### Log Streams
- **Sequence**: Log events từ same source
- **Auto-create**: Tự động tạo khi log events arrive
- **Use case**: Individual instances, functions

### Log Sources
- **EC2**: Via CloudWatch Logs Agent
- **Lambda**: Automatic
- **VPC Flow Logs**: Network traffic
- **API Gateway**: API requests
- **CloudTrail**: API calls
- **Custom**: Applications

### Log Insights
- **Query language**: Query logs
- **Real-time**: Analyze logs in real-time
- **Use case**: Troubleshooting, analysis

**Query Example**:
```
fields @timestamp, @message
| filter @message like /ERROR/
| sort @timestamp desc
| limit 20
```

### Log Retention
- **1 day - Never**: Configurable retention
- **Cost**: Based on ingestion và storage
- **Archive**: Archive to S3 (cheaper)

### VPC Flow Logs
- **Network traffic**: Capture network traffic
- **Logs**: Source IP, destination IP, ports, protocol
- **Use case**: Security, troubleshooting

---

## CloudWatch Alarms

### Alarms Overview
**CloudWatch Alarms** monitor metrics và trigger actions khi thresholds are breached.

### Alarm States
- **OK**: Metric within threshold
- **ALARM**: Metric breached threshold
- **INSUFFICIENT_DATA**: Not enough data

### Alarm Configuration
- **Metric**: Which metric to monitor
- **Statistic**: Average, Sum, Min, Max
- **Period**: Evaluation period (1-60 minutes)
- **Threshold**: Alarm threshold
- **Comparison**: GreaterThan, LessThan, etc.

**Example**:
```
Alarm: High CPU
  Metric: CPUUtilization
  Statistic: Average
  Period: 5 minutes
  Threshold: > 80%
  Action: Send SNS notification
```

### Alarm Actions
- **SNS**: Send notification
- **Auto Scaling**: Scale up/down
- **EC2 Actions**: Stop, terminate, reboot
- **Lambda**: Invoke function
- **Systems Manager**: Run command

### Composite Alarms
- **Multiple alarms**: Combine multiple alarms
- **Logic**: AND/OR logic
- **Use case**: Complex conditions

---

## CloudWatch Dashboards

### Dashboards Overview
**CloudWatch Dashboards** visualize metrics và logs trong single view.

### Dashboard Features
- **Widgets**: Graphs, numbers, text
- **Multiple metrics**: Combine metrics
- **Auto-refresh**: Real-time updates
- **Sharing**: Share với team

### Widget Types
- **Line**: Line charts
- **Number**: Single number
- **Stacked area**: Stacked area charts
- **Text**: Custom text
- **Logs**: Log insights

### Use Cases
- **Operations**: Monitor production
- **Troubleshooting**: Debug issues
- **Reporting**: Business metrics
- **Alerting**: Visual alarms

---

## CloudTrail

### CloudTrail Overview
**AWS CloudTrail** ghi lại API calls và events trong AWS account.

### CloudTrail Features
- **API logging**: Tất cả API calls
- **Event history**: 90 days (free)
- **CloudTrail logs**: S3 bucket (long-term)
- **Multi-region**: Log từ tất cả regions
- **Integrations**: CloudWatch Logs, S3, EventBridge

### Event Types

#### Management Events
- **Control plane**: Create, delete, modify resources
- **Examples**: 
  - Create EC2 instance
  - Modify security group
  - Delete S3 bucket

#### Data Events
- **Data plane**: Operations on resources
- **Examples**:
  - S3 object operations (GetObject, PutObject)
  - Lambda function invocations

### CloudTrail Logs
- **JSON format**: Structured logs
- **S3 bucket**: Long-term storage
- **Encryption**: SSE-S3 hoặc SSE-KMS
- **Log file validation**: Detect tampering

### CloudTrail Best Practices
1. **Enable** trong tất cả regions
2. **Log to S3**: Long-term storage
3. **Enable log file validation**: Detect tampering
4. **Encrypt logs**: SSE-S3 hoặc SSE-KMS
5. **Monitor**: CloudWatch Alarms

---

## X-Ray

### X-Ray Overview
**AWS X-Ray** giúp analyze và debug distributed applications.

### X-Ray Features
- **Service map**: Visualize application architecture
- **Trace analysis**: Analyze requests
- **Performance insights**: Identify bottlenecks
- **Error analysis**: Find errors

### X-Ray Concepts

#### Traces
- **Request journey**: End-to-end request
- **Segments**: Individual service calls
- **Subsegments**: Operations within services

#### Service Map
- **Visual representation**: Application architecture
- **Dependencies**: Service dependencies
- **Performance**: Latency, errors

### X-Ray Integration
- **Lambda**: Automatic
- **API Gateway**: Enable tracing
- **EC2**: X-Ray SDK
- **ECS**: X-Ray daemon
- **Elastic Beanstalk**: X-Ray SDK

### Use Cases
- **Debug**: Distributed applications
- **Performance**: Identify bottlenecks
- **Dependencies**: Understand service dependencies
- **Errors**: Find và fix errors

---

## Config

### Config Overview
**AWS Config** track resource changes và compliance.

### Config Features
- **Resource inventory**: Track all resources
- **Configuration history**: Change history
- **Compliance**: Check compliance rules
- **Notifications**: SNS notifications

### Config Rules
- **Compliance checks**: Automated checks
- **Custom rules**: Lambda-based rules
- **Managed rules**: AWS-managed rules
- **Examples**:
  - Encrypted EBS volumes
  - S3 bucket encryption
  - Security group rules

### Config Best Practices
1. **Enable Config**: Track all resources
2. **Config rules**: Automated compliance
3. **Notifications**: Alert on non-compliance
4. **Remediation**: Auto-remediate issues

---

## Best Practices

### Monitoring Best Practices
1. **Enable monitoring**: CloudWatch cho tất cả resources
2. **Custom metrics**: Application-specific metrics
3. **Alarms**: Set alarms cho critical metrics
4. **Dashboards**: Visualize metrics
5. **Logs**: Centralize logs

### Logging Best Practices
1. **Centralize logs**: CloudWatch Logs
2. **Retention**: Set appropriate retention
3. **Encryption**: Encrypt logs
4. **Log Insights**: Query và analyze logs
5. **VPC Flow Logs**: Network traffic

### Cost Optimization
1. **Custom metrics**: Chỉ send khi cần
2. **Log retention**: Delete old logs
3. **Alarms**: Chỉ create khi cần
4. **Dashboards**: Limit number of dashboards

### Security
1. **CloudTrail**: Enable trong tất cả regions
2. **Log encryption**: Encrypt logs
3. **Access control**: IAM policies
4. **Monitoring**: Monitor CloudTrail

---

## Ví Dụ Thực Tế

### Case Study 1: Application Monitoring

**Yêu cầu**:
- Monitor application performance
- Alert on errors
- Dashboard cho operations

**Kiến trúc**:
```
Application (EC2)
  ↓
CloudWatch Agent
  ↓
CloudWatch Logs
  ├─ Application Logs
  └─ Custom Metrics
  ↓
CloudWatch Alarms
  ├─ High Error Rate → SNS
  └─ High CPU → Auto Scaling
  ↓
CloudWatch Dashboard
```

**Cấu hình**:
- **Log Group**: `/aws/ec2/myapp`
- **Custom Metrics**: RequestCount, ErrorCount
- **Alarms**: 
  - ErrorRate > 5% → SNS
  - CPU > 80% → Auto Scaling
- **Dashboard**: Real-time metrics

### Case Study 2: Distributed Application Tracing

**Yêu cầu**:
- Trace requests across services
- Identify bottlenecks
- Debug errors

**Kiến trúc**:
```
API Gateway
  ↓
Lambda (API)
  ↓
DynamoDB
  ↓
X-Ray Service Map
```

**Cấu hình**:
- **X-Ray**: Enabled trên API Gateway, Lambda
- **Service Map**: Visualize architecture
- **Traces**: Analyze requests
- **Performance**: Identify bottlenecks

### Case Study 3: Compliance Monitoring

**Yêu cầu**:
- Track resource changes
- Check compliance
- Alert on violations

**Kiến trúc**:
```
AWS Resources
  ↓
Config
  ├─ Resource Inventory
  ├─ Configuration History
  └─ Config Rules
  ↓
Compliance Checks
  ├─ Encrypted EBS volumes
  ├─ S3 bucket encryption
  └─ Security group rules
  ↓
SNS Notifications
```

**Cấu hình**:
- **Config**: Enabled trong tất cả regions
- **Config Rules**: 
  - Encrypted EBS volumes
  - S3 bucket encryption
  - Security group rules
- **Notifications**: SNS khi non-compliance

---

## 📝 Tóm Tắt

### Key Points
1. **CloudWatch**: Metrics, logs, alarms, dashboards
2. **Metrics**: Standard và custom metrics
3. **Logs**: Centralized logging, Log Insights
4. **Alarms**: Monitor metrics, trigger actions
5. **Dashboards**: Visualize metrics
6. **CloudTrail**: API logging, compliance
7. **X-Ray**: Distributed tracing
8. **Config**: Resource tracking, compliance

### Exam Tips
- **CloudWatch Metrics**: 1-minute, 5-minute, 1-hour retention
- **CloudWatch Logs**: Retention 1 day - Never
- **CloudWatch Alarms**: OK, ALARM, INSUFFICIENT_DATA states
- **CloudTrail**: 90 days event history (free)
- **X-Ray**: Distributed tracing, service maps
- **Config**: Resource tracking, compliance rules
- **VPC Flow Logs**: Network traffic logging
- **Custom Metrics**: PutMetricData API

---

**Chúc bạn học tốt! 🚀**

