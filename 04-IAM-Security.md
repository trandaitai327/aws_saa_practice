# 🔐 IAM và Security

## 📋 Mục Lục
1. [IAM Overview](#iam-overview)
2. [IAM Components](#iam-components)
3. [IAM Policies](#iam-policies)
4. [IAM Best Practices](#iam-best-practices)
5. [Security Groups](#security-groups)
6. [Network ACLs](#network-acls)
7. [AWS KMS](#aws-kms)
8. [Secrets Manager](#secrets-manager)
9. [CloudTrail](#cloudtrail)
10. [AWS WAF](#aws-waf)
11. [Shield](#shield)
12. [Best Practices](#best-practices)
13. [Ví Dụ Thực Tế](#ví-dụ-thực-tế)

---

## IAM Overview

### IAM là gì?
**AWS Identity and Access Management (IAM)** là dịch vụ quản lý access control cho AWS resources.

### Key Concepts
- **Authentication**: Xác định bạn là ai (login)
- **Authorization**: Bạn được phép làm gì (permissions)
- **Centralized**: Quản lý access cho toàn bộ AWS account

### IAM Features
- **Free**: Không có phí
- **Global**: Không gắn với region
- **Integrated**: Tích hợp với tất cả AWS services
- **Fine-grained**: Control chi tiết permissions

---

## IAM Components

### 1. Users
- **Identity** đại diện cho người hoặc application
- **Có thể login** vào AWS Console
- **Có thể có access keys** cho programmatic access
- **Root user**: Account owner (không nên dùng hàng ngày)

### 2. Groups
- **Collection** của users
- **Attach policies** vào groups
- **Users inherit** permissions từ groups
- **Use case**: Organize users theo roles (Developers, Admins)

**Ví dụ**:
```
Group: Developers
  - User: dev1
  - User: dev2
  - Policy: DeveloperPolicy
```

### 3. Roles
- **Identity** có permissions
- **Không có credentials** (không thể login)
- **Assume role**: Temporary credentials
- **Use case**: 
  - EC2 instances access S3
  - Cross-account access
  - Federated access

**Ví dụ EC2 Role**:
```
EC2 Instance
  → Assume Role: S3ReadOnlyRole
  → Access S3 Bucket
```

### 4. Policies
- **Document** định nghĩa permissions
- **JSON format**
- **Attach** vào users, groups, roles
- **Types**: Managed policies, Inline policies

---

## IAM Policies

### Policy Structure
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-bucket/*"
    }
  ]
}
```

### Policy Elements

#### Effect
- **Allow**: Cho phép action
- **Deny**: Từ chối action (override Allow)

#### Action
- **Service:Action** format
- **Ví dụ**: `s3:GetObject`, `ec2:RunInstances`
- **Wildcards**: `s3:*`, `ec2:Describe*`

#### Resource
- **ARN** của resource
- **Ví dụ**: `arn:aws:s3:::my-bucket/*`
- **Wildcards**: `*`

#### Condition
- **Additional constraints**
- **Ví dụ**: IP address, time, tags

**Ví dụ Policy với Condition**:
```json
{
  "Effect": "Allow",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::my-bucket/*",
  "Condition": {
    "IpAddress": {
      "aws:SourceIp": "203.0.113.0/24"
    }
  }
}
```

### Policy Types

#### 1. Managed Policies
- **AWS managed**: Tạo bởi AWS (ví dụ: `AmazonS3ReadOnlyAccess`)
- **Customer managed**: Tạo bởi bạn
- **Reusable**: Attach vào nhiều identities
- **Versioning**: Có version control

#### 2. Inline Policies
- **Embedded** trong user/group/role
- **Không reusable**
- **Use case**: Specific permissions cho 1 identity

### Policy Evaluation Logic
1. **Default**: Deny all
2. **Explicit Allow**: Override default deny
3. **Explicit Deny**: Override everything (highest priority)

**Evaluation Order**:
```
1. Check Explicit Deny → Deny
2. Check Explicit Allow → Allow
3. Default → Deny
```

---

## IAM Best Practices

### 1. Root Account
- **Không dùng** cho daily operations
- **Enable MFA**
- **Không tạo access keys**
- **Chỉ dùng** cho account management

### 2. Users
- **1 user per person**
- **Enable MFA**
- **Rotate access keys** regularly
- **Delete unused** users và access keys

### 3. Groups
- **Organize users** theo job function
- **Attach policies** vào groups, không phải users
- **Users inherit** từ groups

### 4. Roles
- **Dùng roles** thay vì access keys khi có thể
- **EC2 roles**: Cho EC2 instances
- **Cross-account roles**: Cho cross-account access
- **Least privilege**: Chỉ permissions cần thiết

### 5. Policies
- **Principle of Least Privilege**: Minimum permissions
- **Use managed policies** khi có thể
- **Test policies** trước khi apply
- **Review policies** regularly

### 6. Access Keys
- **Không commit** vào code
- **Rotate** regularly
- **Delete unused** keys
- **Dùng roles** thay vì keys khi có thể

### 7. Password Policy
- **Minimum length**: 8+ characters
- **Complexity**: Uppercase, lowercase, numbers, symbols
- **Expiration**: Force password change
- **Prevent reuse**: Không dùng lại passwords cũ

---

## Security Groups

### Security Groups Overview
- **Virtual firewall** cho EC2 instances
- **Stateful**: Nếu allow inbound, outbound tự động allow
- **Chỉ có ALLOW rules**, không có DENY
- **Default**: Deny all inbound, Allow all outbound

### Security Group Rules
- **Type**: Protocol (SSH, HTTP, HTTPS, Custom TCP, etc.)
- **Port Range**: Port numbers
- **Source/Destination**: 
  - CIDR blocks (IP ranges)
  - Other security groups
  - Prefix Lists

**Ví dụ Security Group**:
```
Inbound Rules:
- SSH (22) from 10.0.0.0/16
- HTTP (80) from 0.0.0.0/0
- HTTPS (443) from 0.0.0.0/0

Outbound Rules:
- All traffic (default)
```

### Security Group Best Practices
1. **Least privilege**: Chỉ mở ports cần thiết
2. **Specific sources**: Không dùng 0.0.0.0/0 khi không cần
3. **Separate SGs**: Cho different tiers (web, app, DB)
4. **Reference SGs**: Dùng security group IDs thay vì IPs
5. **Review regularly**: Remove unused rules

---

## Network ACLs

### Network ACLs Overview
- **Stateless firewall** cho subnets
- **Có cả ALLOW và DENY rules**
- **Default**: Allow all traffic
- **Evaluate rules** theo thứ tự (số thấp nhất trước)

### NACL Rules
- **Rule Number**: Thứ tự evaluate (1-32766)
- **Type**: Protocol
- **Port Range**: Port numbers
- **Source/Destination**: CIDR blocks
- **Allow/Deny**: Action

**Ví dụ NACL**:
```
Rule #  Type    Protocol  Port  Source        Action
100     SSH     TCP       22    10.0.0.0/16   ALLOW
200     HTTP    TCP       80    0.0.0.0/0     ALLOW
*       All     All       All   0.0.0.0/0     DENY
```

### NACL Best Practices
1. **Use Security Groups** làm primary defense
2. **NACLs**: Additional layer cho subnet-level filtering
3. **Explicit deny**: Rule cuối cùng deny all
4. **Test rules**: Tránh block legitimate traffic

---

## AWS KMS

### KMS Overview
**AWS Key Management Service (KMS)** là managed service để tạo và quản lý encryption keys.

### Key Concepts

#### Customer Master Keys (CMKs)
- **Encryption keys** để encrypt/decrypt data
- **Types**:
  - **AWS managed**: Tự động tạo bởi AWS services
  - **Customer managed**: Tạo và quản lý bởi bạn
- **Can enable/disable/rotate**

#### Key Policies
- **Control access** đến CMKs
- **Default**: Root user có full access
- **Grant permissions** cho users/roles

**Ví dụ Key Policy**:
```json
{
  "Sid": "Enable IAM User Permissions",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::123456789012:root"
  },
  "Action": "kms:*",
  "Resource": "*"
}
```

### KMS Features
- **Automatic key rotation**: Customer managed keys (annually)
- **Audit trail**: CloudTrail logs
- **Regional**: Keys trong specific region
- **Integration**: Với nhiều AWS services

### Use Cases
- **Encrypt S3 objects**: SSE-KMS
- **Encrypt EBS volumes**: EBS encryption
- **Encrypt RDS databases**: RDS encryption
- **Encrypt application data**: Application-level encryption

---

## Secrets Manager

### Secrets Manager Overview
**AWS Secrets Manager** lưu trữ và quản lý secrets (passwords, API keys, database credentials).

### Features
- **Automatic rotation**: Rotate secrets automatically
- **Encryption**: Encrypted với KMS
- **Fine-grained access**: IAM policies
- **Audit trail**: CloudTrail integration
- **Multi-region**: Replicate secrets

### Use Cases
- **Database credentials**: RDS, Redshift
- **API keys**: Third-party services
- **Passwords**: Application passwords
- **Certificates**: SSL/TLS certificates

### Secrets Manager vs Systems Manager Parameter Store

| Feature | Secrets Manager | Parameter Store |
|---------|----------------|-----------------|
| **Cost** | $0.40/secret/month | Free (Standard) |
| **Rotation** | Automatic | Manual |
| **Size** | 64 KB | 4 KB (Standard), 8 KB (Advanced) |
| **Use Case** | Secrets cần rotation | Configuration data |

---

## CloudTrail

### CloudTrail Overview
**AWS CloudTrail** ghi lại API calls và events trong AWS account.

### Features
- **API logging**: Tất cả API calls
- **Event history**: 90 days (free)
- **CloudTrail logs**: S3 bucket (long-term storage)
- **Multi-region**: Log từ tất cả regions
- **Integrations**: CloudWatch Logs, S3, EventBridge

### CloudTrail Events
- **Management events**: Control plane operations
- **Data events**: Data plane operations (S3 object-level)

**Ví dụ Events**:
- Create/delete EC2 instances
- Modify security groups
- S3 object operations
- IAM changes

### Use Cases
- **Compliance**: Audit requirements
- **Security**: Detect unauthorized access
- **Troubleshooting**: Debug issues
- **Governance**: Track changes

### CloudTrail Best Practices
1. **Enable** trong tất cả regions
2. **Log to S3**: Long-term storage
3. **Enable log file validation**: Detect tampering
4. **Encrypt logs**: SSE-S3 hoặc SSE-KMS
5. **Monitor**: CloudWatch Alarms

---

## AWS WAF

### WAF Overview
**AWS Web Application Firewall (WAF)** bảo vệ web applications khỏi common web exploits.

### Features
- **Rule-based**: Custom rules
- **Managed rules**: AWS và third-party
- **Rate limiting**: Prevent DDoS
- **IP filtering**: Allow/block IPs
- **Integration**: CloudFront, ALB, API Gateway

### Common Rules
- **SQL injection**: Block SQL injection attacks
- **XSS**: Block cross-site scripting
- **Rate limiting**: Limit requests per IP
- **Geo-blocking**: Block countries
- **IP whitelist/blacklist**: Allow/block IPs

### Use Cases
- **Protect web applications**: Common exploits
- **DDoS protection**: Rate limiting
- **Compliance**: Security requirements
- **Custom rules**: Business logic

---

## Shield

### Shield Overview
**AWS Shield** bảo vệ applications khỏi DDoS attacks.

### Types

#### Shield Standard
- **Free** cho tất cả AWS customers
- **Automatic protection**
- **Layer 3/4 protection**

#### Shield Advanced
- **Paid service** ($3,000/month)
- **Enhanced protection**
- **24/7 DDoS response team**
- **Cost protection**: Refund for scaling costs
- **WAF integration**

### Use Cases
- **Protect applications**: DDoS attacks
- **High availability**: Ensure uptime
- **Cost protection**: Shield Advanced

---

## Best Practices

### IAM Security
1. **Enable MFA** cho root account và privileged users
2. **Use roles** thay vì access keys
3. **Principle of least privilege**
4. **Rotate credentials** regularly
5. **Monitor** với CloudTrail
6. **Review permissions** regularly

### Network Security
1. **Security Groups**: Primary defense
2. **NACLs**: Additional layer
3. **Private subnets**: Cho sensitive resources
4. **VPC Endpoints**: Private access to AWS services
5. **VPN/Direct Connect**: Secure connectivity

### Data Security
1. **Encryption at rest**: KMS
2. **Encryption in transit**: SSL/TLS
3. **Secrets Manager**: Store secrets securely
4. **Backup encryption**: Encrypt backups

### Monitoring
1. **CloudTrail**: Log all API calls
2. **CloudWatch**: Monitor metrics và logs
3. **Config**: Track resource changes
4. **GuardDuty**: Threat detection

---

## Ví Dụ Thực Tế

### Case Study 1: Multi-Account Strategy

**Yêu cầu**:
- Development account
- Production account
- Shared services account
- Cross-account access

**Kiến trúc**:
```
Account A (Dev)
  → Assume Role: CrossAccountRole
  → Account B (Prod)
  → Access: S3, RDS
```

**Cấu hình**:
- **Role trong Account B**: Trust Account A
- **Policy**: Allow specific actions
- **IAM User trong Account A**: Assume role permission

### Case Study 2: EC2 Access S3

**Yêu cầu**:
- EC2 instances cần access S3
- Không dùng access keys
- Secure

**Kiến trúc**:
```
EC2 Instance
  → IAM Role: S3ReadOnlyRole
  → S3 Bucket
```

**Cấu hình**:
- **IAM Role**: S3ReadOnlyRole
- **Policy**: s3:GetObject, s3:ListBucket
- **Attach role** vào EC2 instance
- **Instance tự động** có credentials

### Case Study 3: Application Secrets

**Yêu cầu**:
- Application cần database password
- Rotate password regularly
- Secure storage

**Kiến trúc**:
```
Application (EC2)
  → IAM Role: SecretsManagerRole
  → Secrets Manager
  → Database Credentials
  → RDS Database
```

**Cấu hình**:
- **Secrets Manager**: Store database credentials
- **Automatic rotation**: Every 30 days
- **IAM Role**: Allow GetSecretValue
- **Application**: Retrieve secret at runtime

---

## 📝 Tóm Tắt

### Key Points
1. **IAM**: Centralized access management
2. **Users**: People hoặc applications
3. **Groups**: Organize users
4. **Roles**: Temporary credentials
5. **Policies**: Define permissions
6. **Security Groups**: Instance-level firewall
7. **NACLs**: Subnet-level firewall
8. **KMS**: Encryption key management
9. **Secrets Manager**: Secrets storage và rotation
10. **CloudTrail**: API logging

### Exam Tips
- **Root account**: Không dùng cho daily operations
- **Roles**: Dùng thay vì access keys khi có thể
- **Security Groups**: Stateful, chỉ có ALLOW
- **NACLs**: Stateless, có ALLOW và DENY
- **KMS**: Customer managed keys có thể rotate
- **Secrets Manager**: Automatic rotation
- **CloudTrail**: Logs API calls (90 days free)
- **Principle of Least Privilege**: Minimum permissions

---

**Chúc bạn học tốt! 🚀**

