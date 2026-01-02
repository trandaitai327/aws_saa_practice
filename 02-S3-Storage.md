# 📦 S3 và Storage Services

## 📋 Mục Lục
1. [S3 Overview](#s3-overview)
2. [S3 Storage Classes](#s3-storage-classes)
3. [S3 Features](#s3-features)
4. [S3 Security](#s3-security)
5. [S3 Versioning](#s3-versioning)
6. [S3 Lifecycle Policies](#s3-lifecycle-policies)
7. [S3 Transfer Acceleration](#s3-transfer-acceleration)
8. [EBS vs EFS vs S3](#ebs-vs-efs-vs-s3)
9. [Storage Gateway](#storage-gateway)
10. [Best Practices](#best-practices)
11. [Ví Dụ Thực Tế](#ví-dụ-thực-tế)

---

## S3 Overview

### S3 là gì?
**Amazon Simple Storage Service (S3)** là object storage service có thể scale vô hạn. S3 lưu trữ data dưới dạng objects trong buckets.

### Key Concepts

#### Buckets
- **Container** cho objects
- **Tên bucket phải unique globally** (không chỉ trong account)
- **Naming rules**:
  - 3-63 characters
  - Lowercase letters, numbers, dots, hyphens
  - Không bắt đầu bằng `xn--` hoặc `sthree-`
  - Không kết thúc bằng `-s3alias`
- **Region**: Chọn region khi tạo bucket

#### Objects
- **Files** bạn upload lên S3
- **Có 3 components**:
  1. **Key**: Tên file (path)
  2. **Value**: Data (file content)
  3. **Metadata**: System metadata và user metadata
- **Max size**: 5 TB per object
- **Max upload**: 5 GB (single upload), > 5 GB dùng Multipart Upload

#### Keys
- **Full path** của object trong bucket
- **Ví dụ**: `folder1/subfolder/file.jpg`
- **Prefix**: Phần đầu của key (dùng cho filtering)

### S3 Consistency Model
- **Read-after-Write Consistency**: PUTs mới → immediate consistency
- **Eventual Consistency**: 
  - PUTs overwrite existing objects
  - DELETEs
  - Updates to existing objects

---

## S3 Storage Classes

### Standard Storage Classes

#### 1. S3 Standard
- **Durability**: 99.999999999% (11 9's)
- **Availability**: 99.99%
- **Use case**: Frequently accessed data
- **Giá**: Đắt nhất
- **Ví dụ**: Website content, mobile apps, big data analytics

#### 2. S3 Intelligent-Tiering
- **Tự động move** objects giữa access tiers
- **4 tiers**: Frequent, Infrequent, Archive Instant, Deep Archive
- **Monitoring fee**: $0.0025 per 1,000 objects
- **Use case**: Data với unknown/changeable access patterns
- **Ví dụ**: User-generated content, data lakes

#### 3. S3 Standard-IA (Infrequent Access)
- **Durability**: 99.999999999%
- **Availability**: 99.9%
- **Min billable object size**: 128 KB
- **Retrieval fee**: Phải trả khi retrieve
- **Use case**: Backup, disaster recovery, long-term storage
- **Ví dụ**: Backup databases, log files

#### 4. S3 One Zone-IA
- **Tương tự Standard-IA** nhưng chỉ lưu trong 1 AZ
- **Giá rẻ hơn 20%** so với Standard-IA
- **Risk**: Mất data nếu AZ fail
- **Use case**: Secondary backup, recreatable data
- **Ví dụ**: Thumbnail images, transcoded media

#### 5. S3 Glacier Instant Retrieval
- **Retrieval time**: Milliseconds
- **Min storage duration**: 90 days
- **Use case**: Archive data cần access nhanh
- **Ví dụ**: Medical images, news media assets

#### 6. S3 Glacier Flexible Retrieval
- **Retrieval options**:
  - **Expedited**: 1-5 minutes
  - **Standard**: 3-5 hours
  - **Bulk**: 5-12 hours (rẻ nhất)
- **Min storage duration**: 90 days
- **Use case**: Archive data, backup
- **Ví dụ**: Compliance archives, backup tapes

#### 7. S3 Glacier Deep Archive
- **Cheapest storage class**
- **Retrieval time**: 12 hours
- **Min storage duration**: 180 days
- **Use case**: Long-term archive, compliance
- **Ví dụ**: Regulatory archives, digital preservation

#### 8. S3 Outposts
- **S3 API** trên AWS Outposts
- **Use case**: Local data processing, low latency requirements

### Storage Class Comparison

| Storage Class | Durability | Availability | Use Case | Cost |
|--------------|------------|--------------|----------|------|
| Standard | 11 9's | 99.99% | Frequently accessed | Highest |
| Intelligent-Tiering | 11 9's | 99.99% | Unknown patterns | Medium |
| Standard-IA | 11 9's | 99.9% | Infrequent access | Medium |
| One Zone-IA | 11 9's | 99.5% | Recreatable data | Low |
| Glacier Instant | 11 9's | 99.9% | Archive, fast retrieval | Low |
| Glacier Flexible | 11 9's | 99.99% | Archive | Very Low |
| Deep Archive | 11 9's | 99.99% | Long-term archive | Lowest |

---

## S3 Features

### 1. Static Website Hosting
- **Host static websites** trên S3
- **URL format**: `http://bucket-name.s3-website-region.amazonaws.com`
- **Cấu hình**:
  - Enable static website hosting
  - Set index document: `index.html`
  - Set error document: `error.html`
- **Public access**: Cần enable public read access

**Ví dụ**:
```
Bucket: my-website-bucket
Index: index.html
Error: 404.html
URL: http://my-website-bucket.s3-website-us-east-1.amazonaws.com
```

### 2. Server-Side Encryption (SSE)
- **SSE-S3**: AWS-managed keys
- **SSE-KMS**: AWS KMS-managed keys (có audit trail)
- **SSE-C**: Customer-provided keys
- **Default**: Objects không được encrypt (trừ khi enable)

### 3. CORS (Cross-Origin Resource Sharing)
- **Cho phép** web pages từ domain khác access S3 resources
- **Cấu hình**: CORS configuration trên bucket
- **Use case**: Web app ở domain A access S3 ở domain B

**Ví dụ CORS Config**:
```json
[
  {
    "AllowedHeaders": ["*"],
    "AllowedMethods": ["GET", "PUT"],
    "AllowedOrigins": ["https://example.com"],
    "ExposeHeaders": ["ETag"],
    "MaxAgeSeconds": 3000
  }
]
```

### 4. MFA Delete
- **Yêu cầu MFA** để delete objects
- **Bảo vệ** chống accidental deletion
- **Chỉ enable được khi versioning enabled**

### 5. Object Lock
- **WORM** (Write Once Read Many)
- **Compliance mode**: Không thể delete/overwrite
- **Governance mode**: Admins có thể override
- **Retention period**: Set thời gian giữ object
- **Use case**: Compliance, regulatory requirements

### 6. Requester Pays
- **Requester trả tiền** cho data transfer và requests
- **Bucket owner** chỉ trả storage
- **Use case**: Large datasets, public datasets

### 7. Event Notifications
- **Trigger events** khi objects thay đổi
- **Destinations**:
  - SNS
  - SQS
  - Lambda
  - EventBridge
- **Events**: PUT, POST, COPY, DELETE, etc.

**Ví dụ**:
```
Object uploaded → S3 Event → Lambda → Process image → Save to another bucket
```

---

## S3 Security

### Access Control

#### 1. Bucket Policies
- **JSON policies** áp dụng cho bucket
- **Có thể allow/deny** access từ accounts, IPs, VPCs
- **Use case**: Public access, cross-account access

**Ví dụ Bucket Policy** (Public Read):
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-bucket/*"
    }
  ]
}
```

#### 2. ACLs (Access Control Lists)
- **Legacy**, không nên dùng
- **Fine-grained control** cho objects
- **Use case**: Specific use cases (không khuyến khích)

#### 3. IAM Policies
- **User/role-based** access control
- **Attach** policies vào IAM users/roles
- **Use case**: Control access từ IAM users/roles

#### 4. Block Public Access
- **4 settings** để block public access:
  - Block public ACLs
  - Ignore public ACLs
  - Block public bucket policies
  - Block public and cross-account access
- **Default**: Tất cả enabled (block public access)

### Encryption

#### Encryption in Transit
- **SSL/TLS** khi upload/download
- **HTTPS** endpoints
- **Enforce**: S3 bucket policy chỉ cho phép HTTPS

#### Encryption at Rest
- **SSE-S3**: AWS-managed keys (default)
- **SSE-KMS**: KMS-managed keys (audit trail, rotation)
- **SSE-C**: Customer-provided keys
- **Client-side encryption**: Encrypt trước khi upload

---

## S3 Versioning

### Versioning là gì?
- **Giữ nhiều versions** của cùng một object
- **Protect** chống accidental deletion/overwrite
- **Enable/disable** ở bucket level
- **Khi enable**: Không thể disable, chỉ suspend

### How It Works
```
Object: file.txt
Version 1: file.txt (original)
Version 2: file.txt (updated) - becomes current version
Version 1: file.txt (previous version) - still exists
```

### Use Cases
1. **Accidental deletion**: Restore previous version
2. **Accidental overwrite**: Recover old version
3. **Compliance**: Keep history of changes

### MFA Delete
- **Yêu cầu MFA** để delete version
- **Chỉ enable được khi versioning enabled**

---

## S3 Lifecycle Policies

### Lifecycle Policies là gì?
Tự động chuyển objects giữa storage classes hoặc delete dựa trên rules.

### Transitions
- **Move objects** giữa storage classes
- **Dựa trên age** của object
- **Ví dụ**: 
  - Sau 30 ngày → Standard-IA
  - Sau 90 ngày → Glacier
  - Sau 365 ngày → Deep Archive

### Expiration
- **Tự động delete** objects sau thời gian nhất định
- **Ví dụ**: Delete logs sau 90 ngày

### Lifecycle Policy Example
```json
{
  "Rules": [
    {
      "Id": "Move to IA after 30 days",
      "Status": "Enabled",
      "Transitions": [
        {
          "Days": 30,
          "StorageClass": "STANDARD_IA"
        },
        {
          "Days": 90,
          "StorageClass": "GLACIER"
        }
      ],
      "Expiration": {
        "Days": 365
      }
    }
  ]
}
```

### Use Cases
1. **Cost optimization**: Move old data đến cheaper storage
2. **Compliance**: Auto-delete sau retention period
3. **Log management**: Archive logs, delete sau thời gian

---

## S3 Transfer Acceleration

### Transfer Acceleration là gì?
- **Sử dụng CloudFront Edge Locations** để accelerate uploads
- **Route traffic** qua edge location gần nhất
- **Optimized path** từ edge đến S3 bucket
- **Use case**: Upload từ xa, large files

### How It Works
```
Client (Vietnam) 
  → CloudFront Edge (Singapore) 
  → Optimized AWS Backbone 
  → S3 Bucket (US East)
```

### Enable
- **Enable** ở bucket level
- **URL format**: `bucket-name.s3-accelerate.amazonaws.com`
- **Cost**: Additional fee per GB transferred

### Use Case
- Upload large files từ xa
- Global content distribution
- Backup từ multiple locations

---

## EBS vs EFS vs S3

### Comparison Table

| Feature | EBS | EFS | S3 |
|---------|-----|-----|-----|
| **Type** | Block storage | File system | Object storage |
| **Use Case** | EC2 boot/root volumes | Shared file system | Object storage, backup |
| **Access** | Single EC2 instance | Multiple EC2 instances | Internet, applications |
| **Size** | 1 GiB - 16 TiB | Petabytes | Unlimited |
| **Performance** | High IOPS | High throughput | High throughput |
| **Durability** | 99.8-99.9% | 99.999999999% | 99.999999999% |
| **Backup** | Snapshots | Backup to S3 | Versioning |
| **Cost** | $0.10/GB/month | $0.30/GB/month | $0.023/GB/month (Standard) |

### When to Use What?

#### EBS
- **EC2 boot volumes**
- **Databases** (RDS uses EBS)
- **Single instance** applications
- **High IOPS** requirements

#### EFS
- **Shared file system** cho multiple EC2 instances
- **Content management** systems
- **Web serving** (shared content)
- **Container storage** (ECS, EKS)

#### S3
- **Object storage**
- **Backup và archive**
- **Static website hosting**
- **Data lakes**
- **Big data analytics**

---

## Storage Gateway

### Storage Gateway là gì?
Hybrid cloud storage service kết nối on-premises với AWS cloud storage.

### Types

#### 1. File Gateway
- **NFS/SMB protocol**
- **Files stored as objects** trong S3
- **Use case**: File shares, backup to S3
- **Access**: On-premises qua NFS/SMB, S3 qua API

#### 2. Volume Gateway
- **iSCSI protocol**
- **Stored Volumes**: All data on-premises, async backup to S3
- **Cached Volumes**: Frequently accessed data on-premises, all data in S3
- **Use case**: Backup, disaster recovery

#### 3. Tape Gateway (VTL)
- **Virtual Tape Library**
- **Backup software** tưởng đang backup vào physical tapes
- **Actually backup** vào S3/Glacier
- **Use case**: Replace physical tape libraries

---

## Best Practices

### Security
1. **Enable encryption** (SSE-S3 hoặc SSE-KMS)
2. **Use bucket policies** để control access
3. **Enable versioning** cho important data
4. **Enable MFA Delete** cho critical buckets
5. **Use IAM roles** thay vì access keys
6. **Enable access logging** (CloudTrail, S3 access logs)

### Cost Optimization
1. **Right storage class**: Chọn phù hợp với access pattern
2. **Lifecycle policies**: Auto-transition đến cheaper storage
3. **Delete old versions**: Lifecycle policy để delete old versions
4. **S3 Intelligent-Tiering**: Cho unknown access patterns
5. **Compress data** trước khi upload
6. **Use appropriate storage class** cho backups

### Performance
1. **Multipart upload** cho files > 100 MB
2. **Parallel uploads** cho multiple files
3. **CloudFront** cho content distribution
4. **Transfer Acceleration** cho uploads từ xa
5. **Right prefix structure**: Avoid too many objects trong cùng prefix

### High Availability
1. **Cross-Region Replication**: Replicate đến region khác
2. **Versioning**: Protect chống accidental deletion
3. **MFA Delete**: Prevent accidental deletion
4. **Multiple storage classes**: Balance cost và availability

---

## Ví Dụ Thực Tế

### Case Study 1: Media Streaming Platform

**Yêu cầu**:
- Store video files
- Serve videos globally
- Cost-effective
- High availability

**Kiến trúc**:
```
Video Upload
  → S3 Standard (frequent access)
  → CloudFront (CDN distribution)
  → Users globally

Lifecycle Policy:
  - 0-30 days: Standard
  - 30-90 days: Standard-IA
  - 90+ days: Glacier
```

**Cấu hình**:
- **Upload**: Multipart upload cho large files
- **Storage**: Standard → Standard-IA → Glacier
- **Distribution**: CloudFront
- **Encryption**: SSE-S3

### Case Study 2: Backup Solution

**Yêu cầu**:
- Backup databases hàng ngày
- Long-term retention (7 years)
- Compliance requirements
- Cost-effective

**Kiến trúc**:
```
Database Backup (RDS)
  → S3 Standard (immediate backup)
  → Lifecycle Policy
  → After 30 days: Standard-IA
  → After 90 days: Glacier
  → After 1 year: Deep Archive
  → After 7 years: Delete
```

**Cấu hình**:
- **Versioning**: Enabled
- **MFA Delete**: Enabled
- **Encryption**: SSE-KMS (audit trail)
- **Lifecycle**: Auto-transition và expiration
- **Cross-Region Replication**: Replicate đến region khác

### Case Study 3: Data Lake

**Yêu cầu**:
- Store large amounts of data
- Unknown access patterns
- Cost optimization
- Analytics workloads

**Kiến trúc**:
```
Data Sources
  → S3 Intelligent-Tiering
  → Auto-move between tiers
  → Analytics: Athena, Redshift, EMR
```

**Cấu hình**:
- **Storage Class**: Intelligent-Tiering
- **Partitioning**: By date, region, etc.
- **Encryption**: SSE-S3
- **Access**: IAM roles cho analytics services

---

## 📝 Tóm Tắt

### Key Points
1. **S3** là object storage với unlimited capacity
2. **Storage Classes**: Chọn phù hợp với access pattern
3. **Versioning**: Protect chống accidental deletion
4. **Lifecycle Policies**: Auto-transition và expiration
5. **Security**: Encryption, bucket policies, IAM
6. **Transfer Acceleration**: Accelerate uploads từ xa
7. **Storage Gateway**: Hybrid cloud storage

### Exam Tips
- **S3 Standard** cho frequently accessed data
- **Glacier** cho archive (retrieval time 3-5 hours)
- **Deep Archive** cho long-term (retrieval time 12 hours)
- **Versioning** không thể disable, chỉ suspend
- **Lifecycle policies** có thể transition và expire
- **MFA Delete** chỉ enable được khi versioning enabled
- **Block Public Access** default enabled
- **Intelligent-Tiering** cho unknown access patterns

---

**Chúc bạn học tốt! 🚀**

