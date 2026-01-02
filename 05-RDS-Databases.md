# 🗄️ RDS và Databases

## 📋 Mục Lục
1. [RDS Overview](#rds-overview)
2. [RDS Database Engines](#rds-database-engines)
3. [RDS Features](#rds-features)
4. [RDS Backup và Restore](#rds-backup-và-restore)
5. [RDS Multi-AZ và Read Replicas](#rds-multi-az-và-read-replicas)
6. [DynamoDB](#dynamodb)
7. [ElastiCache](#elasticache)
8. [Redshift](#redshift)
9. [Database Migration Service](#database-migration-service)
10. [Best Practices](#best-practices)
11. [Ví Dụ Thực Tế](#ví-dụ-thực-tế)

---

## RDS Overview

### RDS là gì?
**Amazon Relational Database Service (RDS)** là managed relational database service. RDS tự động xử lý provisioning, patching, backup, monitoring, và scaling.

### Key Benefits
- **Managed service**: AWS quản lý infrastructure
- **Automated backups**: Point-in-time recovery
- **Multi-AZ**: High availability
- **Read Replicas**: Scale read performance
- **Security**: Encryption, VPC, IAM

### Supported Engines
- **MySQL**
- **PostgreSQL**
- **MariaDB**
- **Oracle**
- **SQL Server**
- **Aurora** (MySQL và PostgreSQL compatible)

---

## RDS Database Engines

### MySQL
- **Open-source** relational database
- **Use case**: Web applications, e-commerce
- **Versions**: 5.7, 8.0
- **Features**: Read replicas, Multi-AZ

### PostgreSQL
- **Open-source** object-relational database
- **Use case**: Complex applications, geospatial data
- **Versions**: 11, 12, 13, 14, 15
- **Features**: Advanced data types, JSON support

### MariaDB
- **MySQL fork**
- **Use case**: Drop-in MySQL replacement
- **Versions**: 10.3, 10.4, 10.5, 10.6

### Oracle
- **Commercial** database
- **Licensing**: Bring Your Own License (BYOL) hoặc License Included
- **Use case**: Enterprise applications

### SQL Server
- **Microsoft** database
- **Editions**: Express, Web, Standard, Enterprise
- **Use case**: Windows applications, .NET applications

### Aurora
- **AWS-built** database engine
- **Compatible**: MySQL và PostgreSQL
- **Features**:
  - **5x performance** của MySQL
  - **3x performance** của PostgreSQL
  - **Auto-scaling** storage (10 GB - 128 TB)
  - **Up to 15 read replicas**
  - **Point-in-time recovery**
  - **Continuous backup to S3**

---

## RDS Features

### 1. Automated Backups
- **Enabled by default**
- **Retention**: 0-35 days (7 days default)
- **Backup window**: Maintenance window
- **Point-in-time recovery**: Restore đến bất kỳ thời điểm nào
- **Storage**: S3 (managed by AWS)

### 2. Manual Snapshots
- **User-initiated** snapshots
- **Retention**: Until deleted
- **Use case**: Before major changes, long-term backup
- **Copy**: Có thể copy giữa regions

### 3. Encryption
- **Encryption at rest**: KMS
- **Encryption in transit**: SSL/TLS
- **Enable**: Khi tạo database (không thể enable sau)
- **Snapshots**: Encrypted nếu source encrypted

### 4. Multi-AZ
- **Synchronous replication** đến standby instance
- **Automatic failover**: < 60 seconds
- **High availability**: 99.95% SLA
- **Use case**: Production databases

**How It Works**:
```
Primary (AZ-1)
  → Synchronous Replication
  → Standby (AZ-2)
  
Failover:
  Primary fails → Standby becomes Primary
```

### 5. Read Replicas
- **Asynchronous replication**
- **Scale read performance**
- **Up to 5 read replicas** (15 cho Aurora)
- **Cross-region**: Có thể tạo trong region khác
- **Promote**: Có thể promote thành standalone database

**Use Cases**:
- **Read-heavy workloads**: Scale reads
- **Reporting**: Separate reporting database
- **Disaster recovery**: Cross-region replica

### 6. Parameter Groups
- **Database configuration** settings
- **Default**: AWS-managed
- **Custom**: Tạo riêng
- **Apply**: Khi tạo hoặc modify database

### 7. Option Groups
- **Additional features** cho database
- **Ví dụ**: Oracle TDE, SQL Server TDE
- **Apply**: Khi tạo database

### 8. Maintenance Window
- **Time window** cho maintenance
- **Automatic**: Minor version upgrades
- **Manual**: Major version upgrades
- **Duration**: 30 minutes

### 9. Monitoring
- **CloudWatch**: Metrics và alarms
- **Enhanced Monitoring**: OS-level metrics
- **Performance Insights**: Database performance
- **Logs**: Export to CloudWatch Logs

---

## RDS Backup và Restore

### Automated Backups
- **Daily backups**: During backup window
- **Transaction logs**: Continuous
- **Point-in-time recovery**: Restore đến bất kỳ thời điểm nào
- **Retention**: 0-35 days

**Restore Process**:
```
1. Create new RDS instance từ backup
2. Restore đến specific point in time
3. New instance có unique endpoint
```

### Manual Snapshots
- **User-initiated**
- **Retention**: Until deleted
- **Copy**: Giữa regions
- **Share**: Với other AWS accounts

**Snapshot Workflow**:
```
1. Create snapshot
2. Wait for completion
3. Copy to other region (optional)
4. Restore from snapshot
```

### Backup Best Practices
1. **Enable automated backups**: 7+ days retention
2. **Create manual snapshots**: Before major changes
3. **Test restore**: Regularly test restore process
4. **Cross-region**: Copy snapshots cho disaster recovery

---

## RDS Multi-AZ và Read Replicas

### Multi-AZ
- **Synchronous replication**
- **1 standby instance** trong AZ khác
- **Automatic failover**: < 60 seconds
- **High availability**: 99.95% SLA
- **Cost**: 2x single-AZ (2 instances)

**Architecture**:
```
Primary (us-east-1a)
  ↓ (Synchronous)
Standby (us-east-1b)
  
Failover:
  Standby → Primary (automatic)
```

### Read Replicas
- **Asynchronous replication**
- **Up to 5 replicas** (15 cho Aurora)
- **Scale reads**: Distribute read traffic
- **Cross-region**: Có thể tạo trong region khác
- **Promote**: Có thể promote thành standalone

**Architecture**:
```
Primary (us-east-1a)
  ├─ Read Replica 1 (us-east-1b)
  ├─ Read Replica 2 (us-east-1c)
  └─ Read Replica 3 (us-west-2a) [Cross-region]
```

### Multi-AZ vs Read Replicas

| Feature | Multi-AZ | Read Replicas |
|---------|----------|---------------|
| **Purpose** | High availability | Scale reads |
| **Replication** | Synchronous | Asynchronous |
| **Failover** | Automatic | Manual (promote) |
| **Reads** | Primary only | Replicas |
| **Cost** | 2x | 1x per replica |
| **Use Case** | Production HA | Read scaling |

---

## DynamoDB

### DynamoDB Overview
**Amazon DynamoDB** là fully managed NoSQL database service.

### Key Features
- **Serverless**: No servers to manage
- **Auto-scaling**: Scale automatically
- **Single-digit millisecond** latency
- **Global Tables**: Multi-region replication
- **Backup**: Point-in-time recovery
- **Streams**: Real-time data changes

### Data Model

#### Tables
- **Collection** của items
- **No schema**: Flexible structure
- **Partition key**: Required (unique identifier)
- **Sort key**: Optional (composite key)

#### Items
- **Rows** trong table
- **Attributes**: Key-value pairs
- **Max size**: 400 KB

#### Attributes
- **Fields** trong item
- **Types**: String, Number, Binary, Boolean, etc.

### Primary Keys

#### Simple Primary Key
- **Partition key only**
- **Ví dụ**: UserID

#### Composite Primary Key
- **Partition key + Sort key**
- **Ví dụ**: UserID (partition) + Timestamp (sort)

### DynamoDB Features

#### 1. On-Demand vs Provisioned
- **On-Demand**: Pay per request, auto-scaling
- **Provisioned**: Set read/write capacity units
- **Auto Scaling**: Tự động scale provisioned capacity

#### 2. Global Tables
- **Multi-region** replication
- **Active-active**: Write to any region
- **Eventual consistency**: < 1 second
- **Use case**: Global applications

#### 3. DynamoDB Streams
- **Time-ordered** sequence of item changes
- **Real-time**: Process changes immediately
- **Integration**: Lambda, Kinesis
- **Use case**: Real-time analytics, replication

#### 4. TTL (Time To Live)
- **Auto-delete** items sau thời gian
- **Attribute**: TTL timestamp
- **Use case**: Session data, temporary data

#### 5. DAX (DynamoDB Accelerator)
- **In-memory caching** layer
- **Microsecond** latency
- **Use case**: Read-heavy workloads

### DynamoDB Best Practices
1. **Right partition key**: Distribute load evenly
2. **Use indexes**: Global Secondary Index (GSI), Local Secondary Index (LSI)
3. **Batch operations**: BatchGetItem, BatchWriteItem
4. **Avoid hot partitions**: Distribute keys
5. **Use TTL**: Auto-delete old data

---

## ElastiCache

### ElastiCache Overview
**Amazon ElastiCache** là managed in-memory caching service.

### Engines

#### Redis
- **In-memory** data store
- **Features**:
  - **Multi-AZ**: Automatic failover
  - **Backup/Restore**: Snapshot to S3
  - **Encryption**: At rest và in transit
  - **Pub/Sub**: Messaging
- **Use case**: Session store, real-time analytics

#### Memcached
- **Simple** in-memory cache
- **Features**:
  - **Multi-node**: Horizontal scaling
  - **No persistence**: No backup
- **Use case**: Simple caching

### ElastiCache Use Cases
1. **Database caching**: Reduce database load
2. **Session store**: Web application sessions
3. **Real-time analytics**: Fast data access
4. **Leaderboards**: Gaming applications

### ElastiCache vs DynamoDB DAX

| Feature | ElastiCache | DynamoDB DAX |
|---------|-------------|--------------|
| **Use Case** | General caching | DynamoDB caching |
| **Data Source** | Any | DynamoDB only |
| **Setup** | Manual | Automatic |
| **Cost** | Per node | Per node |

---

## Redshift

### Redshift Overview
**Amazon Redshift** là managed data warehouse service.

### Features
- **Columnar storage**: Optimized for analytics
- **Massively Parallel Processing (MPP)**: Scale to petabytes
- **SQL interface**: PostgreSQL compatible
- **Integration**: S3, EMR, Glue
- **Backup**: Automated backups to S3

### Architecture
- **Leader Node**: Query coordination
- **Compute Nodes**: Data storage và processing
- **Node Types**: 
  - **dc2**: Dense compute (SSD)
  - **ra3**: Managed storage (S3)

### Use Cases
- **Data warehousing**: Business intelligence
- **Analytics**: Large-scale analytics
- **ETL**: Extract, Transform, Load
- **Reporting**: Business reports

### Redshift vs RDS

| Feature | Redshift | RDS |
|---------|----------|-----|
| **Purpose** | Data warehouse | OLTP database |
| **Storage** | Columnar | Row-based |
| **Scale** | Petabytes | Terabytes |
| **Use Case** | Analytics | Transactions |

---

## Database Migration Service

### DMS Overview
**AWS Database Migration Service (DMS)** migrate databases to AWS.

### Features
- **Homogeneous**: Same engine (MySQL → MySQL)
- **Heterogeneous**: Different engines (Oracle → Aurora)
- **Continuous replication**: Keep source và target in sync
- **Minimal downtime**: Migrate với minimal downtime

### Migration Types
1. **Full load**: One-time migration
2. **CDC (Change Data Capture)**: Continuous replication
3. **Full load + CDC**: Full load + ongoing changes

### Use Cases
- **Database migration**: On-premises → AWS
- **Database consolidation**: Multiple → One
- **Continuous replication**: Disaster recovery

---

## Best Practices

### RDS Best Practices
1. **Multi-AZ**: Cho production databases
2. **Read Replicas**: Scale read performance
3. **Automated backups**: 7+ days retention
4. **Encryption**: Enable encryption
5. **Parameter Groups**: Optimize performance
6. **Monitoring**: CloudWatch, Performance Insights
7. **Right sizing**: Chọn instance type phù hợp

### DynamoDB Best Practices
1. **Right partition key**: Distribute load
2. **Use indexes**: GSI, LSI
3. **Batch operations**: Reduce costs
4. **TTL**: Auto-delete old data
5. **On-Demand**: Cho unpredictable workloads
6. **Global Tables**: Cho global applications

### Security Best Practices
1. **Encryption**: At rest và in transit
2. **VPC**: Deploy trong private subnets
3. **Security Groups**: Restrict access
4. **IAM**: Fine-grained access control
5. **Secrets Manager**: Store credentials

### Cost Optimization
1. **Reserved Instances**: Cho predictable workloads
2. **Right sizing**: Chọn instance type phù hợp
3. **Delete unused**: Snapshots, instances
4. **Storage optimization**: Delete old backups
5. **Read Replicas**: Scale reads thay vì scale up

---

## Ví Dụ Thực Tế

### Case Study 1: E-commerce Database

**Yêu cầu**:
- High availability
- Read scaling
- Backup và recovery
- Encryption

**Kiến trúc**:
```
Application
  ↓
RDS Multi-AZ (Primary)
  ├─ Read Replica 1 (us-east-1b)
  ├─ Read Replica 2 (us-east-1c)
  └─ Automated Backups (S3)
```

**Cấu hình**:
- **Engine**: MySQL 8.0
- **Instance**: db.r5.xlarge
- **Multi-AZ**: Enabled
- **Read Replicas**: 2 replicas
- **Backup**: 7 days retention
- **Encryption**: Enabled (KMS)

### Case Study 2: Gaming Leaderboard

**Yêu cầu**:
- Low latency
- High throughput
- Global access
- Real-time updates

**Kiến trúc**:
```
Game Servers
  ↓
DynamoDB Table (Leaderboard)
  ├─ Global Tables (Multi-region)
  ├─ DAX (Caching)
  └─ DynamoDB Streams → Lambda → Analytics
```

**Cấu hình**:
- **Table**: Leaderboard (UserID partition key, Score sort key)
- **Capacity**: On-Demand
- **Global Tables**: us-east-1, eu-west-1, ap-southeast-1
- **DAX**: 3-node cluster
- **TTL**: Auto-delete old entries

### Case Study 3: Data Warehouse

**Yêu cầu**:
- Large-scale analytics
- Fast queries
- Integration với S3
- Cost-effective

**Kiến trúc**:
```
Data Sources
  ↓
S3 (Data Lake)
  ↓
Redshift Cluster
  ├─ Leader Node
  └─ Compute Nodes (ra3.xlplus)
  ↓
BI Tools (Tableau, QuickSight)
```

**Cấu hình**:
- **Cluster**: 2-node ra3.xlplus
- **Storage**: Managed storage (S3)
- **Backup**: Automated to S3
- **Integration**: S3, Glue, EMR

---

## 📝 Tóm Tắt

### Key Points
1. **RDS**: Managed relational databases
2. **Multi-AZ**: High availability (synchronous)
3. **Read Replicas**: Scale reads (asynchronous)
4. **Aurora**: AWS-built, high performance
5. **DynamoDB**: NoSQL database, serverless
6. **ElastiCache**: In-memory caching
7. **Redshift**: Data warehouse
8. **DMS**: Database migration

### Exam Tips
- **Multi-AZ**: Synchronous, automatic failover
- **Read Replicas**: Asynchronous, manual promote
- **Aurora**: 15 read replicas, auto-scaling storage
- **DynamoDB**: On-Demand vs Provisioned
- **Global Tables**: Multi-region replication
- **ElastiCache**: Redis (persistent) vs Memcached (simple)
- **Redshift**: Columnar storage, analytics
- **Backup**: Automated (0-35 days), Manual (until deleted)

---

**Chúc bạn học tốt! 🚀**

