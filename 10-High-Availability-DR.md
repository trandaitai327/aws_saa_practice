# 🛡️ High Availability và Disaster Recovery

## 📋 Mục Lục
1. [High Availability Overview](#high-availability-overview)
2. [Availability Zones](#availability-zones)
3. [Multi-AZ Deployments](#multi-az-deployments)
4. [Auto Scaling](#auto-scaling)
5. [Load Balancing](#load-balancing)
6. [Disaster Recovery Strategies](#disaster-recovery-strategies)
7. [Backup và Restore](#backup-và-restore)
8. [Best Practices](#best-practices)
9. [Ví Dụ Thực Tế](#ví-dụ-thực-tế)

---

## High Availability Overview

### High Availability là gì?
**High Availability (HA)** đảm bảo system có thể hoạt động liên tục ngay cả khi có failures.

### Key Concepts
- **Uptime**: Percentage of time system is available
- **Downtime**: Time system is unavailable
- **RTO**: Recovery Time Objective (thời gian phục hồi)
- **RPO**: Recovery Point Objective (data loss tolerance)

### Availability Targets
- **99%**: 3.65 days downtime/year
- **99.9%**: 8.76 hours downtime/year
- **99.99%**: 52.56 minutes downtime/year
- **99.999%**: 5.26 minutes downtime/year

---

## Availability Zones

### Availability Zones là gì?
**Availability Zones (AZs)** là isolated locations within a region, mỗi AZ có independent power, cooling, và networking.

### Key Features
- **Multiple AZs**: Mỗi region có 2+ AZs
- **Isolated**: Failures không ảnh hưởng AZs khác
- **Low latency**: < 10ms giữa AZs
- **High availability**: Deploy across AZs

### Best Practices
1. **Multi-AZ**: Deploy resources ở nhiều AZs
2. **Load balancing**: Distribute traffic across AZs
3. **Data replication**: Replicate data across AZs
4. **Failover**: Automatic failover giữa AZs

---

## Multi-AZ Deployments

### Multi-AZ là gì?
**Multi-AZ** deploy resources ở nhiều Availability Zones để đảm bảo high availability.

### RDS Multi-AZ
- **Synchronous replication**: Primary → Standby
- **Automatic failover**: < 60 seconds
- **High availability**: 99.95% SLA
- **Use case**: Production databases

**Architecture**:
```
Primary (us-east-1a)
  ↓ (Synchronous Replication)
Standby (us-east-1b)
  
Failover:
  Standby → Primary (automatic)
```

### ElastiCache Multi-AZ
- **Redis**: Multi-AZ với automatic failover
- **Memcached**: Multi-node, no failover
- **Use case**: High availability caching

### EFS Multi-AZ
- **Automatic**: EFS spans multiple AZs
- **High availability**: Built-in
- **Use case**: Shared file systems

---

## Auto Scaling

### Auto Scaling Overview
**Auto Scaling** tự động scale số lượng resources dựa trên demand.

### Auto Scaling Components

#### Launch Template / Launch Configuration
- **Instance configuration**: AMI, instance type, security groups
- **Launch Template**: Recommended (newer)
- **Launch Configuration**: Legacy

#### Auto Scaling Group (ASG)
- **Min Size**: Minimum instances
- **Desired Capacity**: Target instances
- **Max Size**: Maximum instances
- **Health Checks**: EC2 hoặc ELB health checks

#### Scaling Policies
- **Target Tracking**: Maintain metric at target
- **Step Scaling**: Scale in steps
- **Simple Scaling**: Scale when threshold reached

**Example**:
```
Target Tracking:
  Target: Average CPU = 50%
  - CPU > 50% → Scale out
  - CPU < 50% → Scale in
```

### Auto Scaling Best Practices
1. **Multi-AZ**: Distribute across AZs
2. **Health Checks**: Use ELB health checks
3. **Cooldown**: Prevent rapid scaling
4. **Lifecycle Hooks**: Actions before launch/terminate

---

## Load Balancing

### Load Balancing Overview
**Load Balancing** distribute traffic across multiple targets để improve availability và performance.

### Elastic Load Balancer Types

#### Application Load Balancer (ALB)
- **Layer 7**: HTTP/HTTPS
- **Features**: Path-based, host-based routing
- **Use case**: Web applications, microservices

#### Network Load Balancer (NLB)
- **Layer 4**: TCP/UDP
- **Features**: Ultra-low latency, static IPs
- **Use case**: High-performance applications

#### Classic Load Balancer (CLB)
- **Legacy**: Không nên dùng mới
- **Layer 4 và Layer 7**

### Load Balancer Features
- **Health Checks**: Monitor target health
- **Sticky Sessions**: Session affinity
- **Connection Draining**: Graceful shutdown
- **Multi-AZ**: High availability

### Load Balancing Best Practices
1. **Multi-AZ**: Deploy trong nhiều AZs
2. **Health Checks**: Monitor target health
3. **Sticky Sessions**: Khi cần session affinity
4. **Connection Draining**: Graceful shutdown

---

## Disaster Recovery Strategies

### Disaster Recovery là gì?
**Disaster Recovery (DR)** là process để recover từ disasters và restore operations.

### RTO và RPO

#### RTO (Recovery Time Objective)
- **Thời gian** để restore operations
- **Ví dụ**: 4 hours, 1 day
- **Lower = Better**: Faster recovery

#### RPO (Recovery Point Objective)
- **Data loss tolerance**: Maximum acceptable data loss
- **Ví dụ**: 1 hour, 1 day
- **Lower = Better**: Less data loss

### DR Strategies

#### 1. Backup and Restore (RPO: Hours, RTO: Hours)
- **Backup**: Regular backups
- **Restore**: Restore từ backups
- **Cost**: Lowest
- **Use case**: Non-critical applications

**Example**:
```
Daily Backups → S3
  ↓
Disaster
  ↓
Restore từ S3 → New Environment
```

#### 2. Pilot Light (RPO: Minutes, RTO: Minutes)
- **Minimal resources**: Core services running
- **Scale up**: Scale khi disaster
- **Cost**: Low
- **Use case**: Critical applications

**Example**:
```
Primary Region: Full deployment
Secondary Region: Core services (RDS, minimal EC2)
  ↓
Disaster
  ↓
Scale up secondary region
```

#### 3. Warm Standby (RPO: Minutes, RTO: Minutes)
- **Scaled-down environment**: Always running
- **Scale up**: Scale khi disaster
- **Cost**: Medium
- **Use case**: Critical applications

**Example**:
```
Primary Region: Full deployment
Secondary Region: Scaled-down (50% capacity)
  ↓
Disaster
  ↓
Scale to 100% capacity
```

#### 4. Multi-Site Active/Active (RPO: Zero, RTO: Zero)
- **Full deployment**: Both regions active
- **Load balancing**: Traffic across regions
- **Cost**: Highest
- **Use case**: Mission-critical applications

**Example**:
```
Route 53 (Geolocation/Latency)
  ├─ Region 1: Full deployment (50% traffic)
  └─ Region 2: Full deployment (50% traffic)
```

---

## Backup và Restore

### Backup Strategies

#### 1. Automated Backups
- **RDS**: Automated backups (0-35 days)
- **EBS**: Snapshots
- **S3**: Versioning, lifecycle policies
- **Use case**: Regular backups

#### 2. Manual Snapshots
- **User-initiated**: Before major changes
- **Retention**: Until deleted
- **Use case**: Point-in-time backups

#### 3. Cross-Region Backup
- **Replicate backups**: To other regions
- **Disaster recovery**: Restore từ other region
- **Use case**: Disaster recovery

### Restore Strategies

#### 1. Point-in-Time Recovery
- **RDS**: Restore đến bất kỳ thời điểm nào
- **EBS**: Restore từ snapshot
- **Use case**: Accidental deletion, corruption

#### 2. Full Restore
- **Restore entire environment**: From backups
- **Time**: Depends on data size
- **Use case**: Complete disaster recovery

---

## Best Practices

### High Availability Best Practices
1. **Multi-AZ**: Deploy across multiple AZs
2. **Load Balancing**: Distribute traffic
3. **Auto Scaling**: Handle traffic spikes
4. **Health Checks**: Monitor và replace unhealthy
5. **Redundancy**: Multiple instances, regions

### Disaster Recovery Best Practices
1. **Backup regularly**: Automated backups
2. **Test restore**: Regularly test restore process
3. **Cross-region**: Replicate backups
4. **Documentation**: DR procedures
5. **RTO/RPO**: Define và test

### Cost Optimization
1. **Right strategy**: Chọn DR strategy phù hợp
2. **Reserved Instances**: Cho standby environments
3. **Spot Instances**: Cho non-critical workloads
4. **Storage**: Use appropriate storage classes

---

## Ví Dụ Thực Tế

### Case Study 1: E-commerce Website

**Yêu cầu**:
- 99.9% availability
- Multi-AZ deployment
- Auto scaling
- Disaster recovery

**Kiến trúc**:
```
Route 53 (DNS)
  ↓
CloudFront (CDN)
  ↓
Application Load Balancer (Multi-AZ)
  ↓
Auto Scaling Group (Web Servers)
  - Min: 2 (Multi-AZ)
  - Desired: 4
  - Max: 10
  ↓
RDS Multi-AZ (Database)
  ↓
Backups: Automated + Cross-region
```

**Cấu hình**:
- **Multi-AZ**: All components
- **Auto Scaling**: CPU-based scaling
- **Load Balancer**: ALB với health checks
- **Backup**: Daily backups, cross-region
- **RTO**: 1 hour, RPO: 15 minutes

### Case Study 2: Critical Application

**Yêu cầu**:
- 99.99% availability
- Multi-region
- Zero RPO
- Fast RTO

**Kiến trúc**:
```
Route 53 (Latency-Based Routing)
  ├─ Region 1: Full deployment (50% traffic)
  └─ Region 2: Full deployment (50% traffic)
  
Each Region:
  - ALB (Multi-AZ)
  - Auto Scaling Group
  - RDS Multi-AZ
  - DynamoDB Global Tables
```

**Cấu hình**:
- **Multi-Region**: Active-Active
- **Global Tables**: DynamoDB replication
- **Route 53**: Latency-based routing
- **RTO**: < 5 minutes, RPO: Zero

### Case Study 3: Cost-Optimized DR

**Yêu cầu**:
- Disaster recovery
- Cost-effective
- RTO: 4 hours
- RPO: 1 hour

**Kiến trúc**:
```
Primary Region: Full deployment
  ↓
Backups: Daily to S3
  ↓
Cross-Region Replication: S3
  ↓
Secondary Region: Pilot Light
  - RDS: Minimal instance
  - EC2: T3.small (minimal)
  - S3: Replicated backups
```

**Cấu hình**:
- **Strategy**: Pilot Light
- **Backup**: Daily backups, cross-region
- **Standby**: Minimal resources
- **RTO**: 4 hours, RPO: 1 hour

---

## 📝 Tóm Tắt

### Key Points
1. **High Availability**: Multi-AZ deployments
2. **Auto Scaling**: Scale based on demand
3. **Load Balancing**: Distribute traffic
4. **Disaster Recovery**: Backup và restore strategies
5. **RTO/RPO**: Recovery objectives
6. **Multi-Region**: Highest availability
7. **Backup**: Automated và manual backups

### Exam Tips
- **Multi-AZ**: Synchronous replication, automatic failover
- **Auto Scaling**: Target tracking, step scaling
- **Load Balancer**: ALB (Layer 7), NLB (Layer 4)
- **DR Strategies**: Backup/Restore, Pilot Light, Warm Standby, Multi-Site
- **RTO**: Recovery time objective
- **RPO**: Recovery point objective
- **Availability**: 99.9% = 8.76 hours downtime/year
- **Health Checks**: ELB health checks (recommended)

---

**Chúc bạn học tốt! 🚀**

