# 💰 Cost Optimization

## 📋 Mục Lục
1. [Cost Optimization Overview](#cost-optimization-overview)
2. [EC2 Cost Optimization](#ec2-cost-optimization)
3. [Storage Cost Optimization](#storage-cost-optimization)
4. [Database Cost Optimization](#database-cost-optimization)
5. [Network Cost Optimization](#network-cost-optimization)
6. [Reserved Instances và Savings Plans](#reserved-instances-và-savings-plans)
7. [Cost Monitoring](#cost-monitoring)
8. [Best Practices](#best-practices)
9. [Ví Dụ Thực Tế](#ví-dụ-thực-tế)

---

## Cost Optimization Overview

### Cost Optimization là gì?
**Cost Optimization** là process để minimize AWS costs while maintaining performance và functionality.

### AWS Pricing Model
- **Pay-as-you-go**: Pay only for what you use
- **No upfront costs**: No long-term commitments
- **Volume discounts**: Lower prices for higher usage
- **Reserved capacity**: Discounts for commitments

### Cost Optimization Pillars
1. **Right-sizing**: Chọn đúng size/resources
2. **Reserved capacity**: Commitments cho discounts
3. **Eliminate waste**: Remove unused resources
4. **Optimize storage**: Use appropriate storage classes
5. **Monitor costs**: Track và analyze costs

---

## EC2 Cost Optimization

### 1. Right-Sizing
- **Chọn instance type phù hợp**: Không over-provision
- **Monitor metrics**: CPU, memory, network
- **Use CloudWatch**: Identify underutilized instances
- **Downsize**: Move to smaller instances khi có thể

**Example**:
```
Current: t3.xlarge (4 vCPU, 16 GB RAM)
Usage: 20% CPU, 30% memory
Right-size: t3.medium (2 vCPU, 4 GB RAM)
Savings: 75% cost reduction
```

### 2. Reserved Instances
- **1-3 year commitment**: 30-75% discount
- **Types**: Standard, Convertible, Scheduled
- **Payment**: All Upfront, Partial Upfront, No Upfront
- **Use case**: Predictable workloads

### 3. Spot Instances
- **Up to 90% discount**: So với On-Demand
- **Use case**: Flexible, fault-tolerant workloads
- **Examples**: Batch processing, CI/CD, big data

### 4. Auto Scaling
- **Scale based on demand**: Tránh over-provisioning
- **Scale down**: Reduce instances khi không cần
- **Use case**: Variable workloads

### 5. Terminate Unused Instances
- **Identify**: Unused instances
- **Stop/Terminate**: Khi không cần
- **Schedule**: Auto-stop instances

### 6. Savings Plans
- **Flexible pricing**: 1-3 year commitment
- **Compute Savings Plans**: EC2, Lambda, Fargate
- **EC2 Instance Savings Plans**: Specific instance families
- **Discount**: Up to 72%

---

## Storage Cost Optimization

### S3 Cost Optimization

#### 1. Right Storage Class
- **Standard**: Frequently accessed
- **Standard-IA**: Infrequently accessed
- **Glacier**: Archive
- **Intelligent-Tiering**: Unknown access patterns

**Example**:
```
Current: All data in Standard
Optimization:
  - Frequently accessed (30 days): Standard
  - Infrequently accessed (90 days): Standard-IA
  - Archive (1 year): Glacier
Savings: 50-70% cost reduction
```

#### 2. Lifecycle Policies
- **Auto-transition**: Move to cheaper storage
- **Auto-delete**: Delete old data
- **Use case**: Automated cost optimization

**Example Policy**:
```
0-30 days: Standard
30-90 days: Standard-IA
90-365 days: Glacier
365+ days: Delete
```

#### 3. Delete Old Versions
- **Versioning costs**: Old versions cost money
- **Lifecycle policy**: Delete old versions
- **Use case**: Reduce versioning costs

#### 4. Compress Data
- **Reduce size**: Compress before upload
- **Savings**: Storage và transfer costs
- **Use case**: Large files, logs

#### 5. S3 Intelligent-Tiering
- **Auto-move**: Between access tiers
- **Monitoring fee**: $0.0025 per 1,000 objects
- **Use case**: Unknown access patterns

### EBS Cost Optimization

#### 1. Right Volume Type
- **gp3**: General purpose (cheapest SSD)
- **io2**: High IOPS (expensive)
- **st1**: Throughput optimized (cheap HDD)
- **sc1**: Cold HDD (cheapest)

#### 2. Delete Unused Volumes
- **Unattached volumes**: Still cost money
- **Delete**: Khi không cần
- **Snapshot**: Backup trước khi delete

#### 3. Right Size Volumes
- **Over-provisioning**: Waste money
- **Monitor usage**: CloudWatch metrics
- **Resize**: Downsize khi có thể

---

## Database Cost Optimization

### RDS Cost Optimization

#### 1. Right Instance Type
- **Monitor**: CPU, memory, connections
- **Downsize**: Move to smaller instances
- **Use case**: Right-sizing

#### 2. Reserved Instances
- **1-3 year commitment**: 30-75% discount
- **Use case**: Production databases

#### 3. Delete Unused Instances
- **Development/Test**: Stop khi không dùng
- **Snapshots**: Backup trước khi delete
- **Use case**: Non-production

#### 4. Storage Optimization
- **Right size**: Chọn đúng storage size
- **Delete old backups**: Lifecycle policies
- **Use case**: Storage costs

### DynamoDB Cost Optimization

#### 1. On-Demand vs Provisioned
- **On-Demand**: Unpredictable workloads
- **Provisioned**: Predictable workloads
- **Auto Scaling**: Scale based on demand

#### 2. Right Capacity
- **Monitor**: Read/write capacity
- **Auto Scaling**: Scale based on usage
- **Use case**: Avoid over-provisioning

#### 3. TTL
- **Auto-delete**: Old data
- **Reduce storage**: Lower costs
- **Use case**: Temporary data

---

## Network Cost Optimization

### 1. Data Transfer Costs
- **Outbound**: Charge per GB
- **Inbound**: Free
- **Optimize**: Reduce outbound data

### 2. CloudFront
- **Cache content**: Reduce origin requests
- **Regional pricing**: Choose cheaper regions
- **Use case**: Reduce data transfer costs

### 3. VPC Endpoints
- **Private connectivity**: Không qua Internet
- **Reduce NAT Gateway**: Lower costs
- **Use case**: Access AWS services privately

### 4. Direct Connect
- **Dedicated connection**: Lower data transfer costs
- **Use case**: High data transfer volumes

---

## Reserved Instances và Savings Plans

### Reserved Instances

#### Types
- **Standard RI**: Highest discount, không thể đổi
- **Convertible RI**: Có thể đổi instance type, ít discount hơn
- **Scheduled RI**: Chạy theo lịch

#### Payment Options
- **All Upfront**: Highest discount
- **Partial Upfront**: Medium discount
- **No Upfront**: Lowest discount

#### Use Cases
- **Predictable workloads**: 24/7 applications
- **Production**: Critical applications
- **Long-term**: 1-3 year commitments

### Savings Plans

#### Types
- **Compute Savings Plans**: EC2, Lambda, Fargate (flexible)
- **EC2 Instance Savings Plans**: Specific instance families

#### Benefits
- **Flexibility**: Change instance types
- **Discount**: Up to 72%
- **Commitment**: 1-3 years

### RI vs Savings Plans

| Feature | Reserved Instances | Savings Plans |
|---------|-------------------|---------------|
| **Flexibility** | Limited | High |
| **Discount** | 30-75% | Up to 72% |
| **Scope** | Specific instance | Compute services |
| **Use Case** | Predictable | Flexible |

---

## Cost Monitoring

### Cost Explorer
- **Visualize costs**: Charts và graphs
- **Forecast**: Predict future costs
- **Filters**: By service, region, tag
- **Use case**: Cost analysis

### AWS Budgets
- **Set budgets**: Cost và usage budgets
- **Alerts**: Email/SNS khi exceed
- **Actions**: Auto-stop instances
- **Use case**: Cost control

### Cost Allocation Tags
- **Tag resources**: Track costs by tag
- **Cost reports**: By tag
- **Use case**: Cost attribution

### Billing Alarms
- **CloudWatch alarms**: Based on billing metrics
- **SNS notifications**: Alert khi exceed
- **Use case**: Cost monitoring

---

## Best Practices

### General Best Practices
1. **Right-sizing**: Chọn đúng size/resources
2. **Reserved capacity**: Commitments cho discounts
3. **Eliminate waste**: Remove unused resources
4. **Monitor costs**: Track và analyze
5. **Use tags**: Cost attribution

### EC2 Best Practices
1. **Right instance type**: Match workload
2. **Reserved Instances**: Cho predictable workloads
3. **Spot Instances**: Cho flexible workloads
4. **Auto Scaling**: Scale based on demand
5. **Terminate unused**: Stop/terminate khi không cần

### Storage Best Practices
1. **Right storage class**: Match access patterns
2. **Lifecycle policies**: Auto-transition
3. **Delete old data**: Lifecycle policies
4. **Compress data**: Reduce size
5. **Intelligent-Tiering**: Unknown patterns

### Database Best Practices
1. **Right instance type**: Match workload
2. **Reserved Instances**: Production databases
3. **Delete unused**: Development/test
4. **Storage optimization**: Right size
5. **Backup retention**: Appropriate retention

---

## Ví Dụ Thực Tế

### Case Study 1: EC2 Cost Optimization

**Tình huống**:
- 10x t3.xlarge instances running 24/7
- Usage: 30% CPU, 40% memory
- Cost: $1,500/month

**Optimization**:
```
1. Right-size: t3.medium (75% cost reduction)
   - 10x t3.medium = $375/month
   - Savings: $1,125/month

2. Reserved Instances: 1-year All Upfront
   - 30% discount
   - Cost: $262/month
   - Savings: $1,238/month (82%)
```

### Case Study 2: S3 Cost Optimization

**Tình huống**:
- 10 TB data trong S3 Standard
- Access pattern: 20% frequent, 30% infrequent, 50% archive
- Cost: $230/month

**Optimization**:
```
Lifecycle Policy:
  - 2 TB (frequent): Standard = $46/month
  - 3 TB (infrequent): Standard-IA = $69/month
  - 5 TB (archive): Glacier = $20/month
  - Total: $135/month
  - Savings: $95/month (41%)
```

### Case Study 3: Database Cost Optimization

**Tình huống**:
- RDS db.r5.xlarge running 24/7
- Production database
- Cost: $500/month

**Optimization**:
```
1. Reserved Instance: 1-year All Upfront
   - 40% discount
   - Cost: $300/month
   - Savings: $200/month (40%)

2. Right-size: Monitor và downsize nếu có thể
   - Potential: Additional 20% savings
```

---

## 📝 Tóm Tắt

### Key Points
1. **Right-sizing**: Chọn đúng size/resources
2. **Reserved Instances**: 30-75% discount
3. **Spot Instances**: Up to 90% discount
4. **Storage classes**: Match access patterns
5. **Lifecycle policies**: Auto-transition
6. **Savings Plans**: Flexible pricing
7. **Cost monitoring**: Track và analyze
8. **Eliminate waste**: Remove unused resources

### Exam Tips
- **Reserved Instances**: 1-3 year commitment, 30-75% discount
- **Spot Instances**: Up to 90% discount, có thể bị terminate
- **S3 Lifecycle**: Auto-transition đến cheaper storage
- **Intelligent-Tiering**: Unknown access patterns
- **Right-sizing**: Monitor metrics, downsize khi có thể
- **Savings Plans**: Flexible, up to 72% discount
- **Cost Explorer**: Visualize costs
- **AWS Budgets**: Set budgets và alerts

---

**Chúc bạn học tốt! 🚀**

