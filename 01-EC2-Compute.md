# 💻 EC2 và Compute Services

## 📋 Mục Lục
1. [EC2 Overview](#ec2-overview)
2. [EC2 Instance Types](#ec2-instance-types)
3. [EC2 Pricing Models](#ec2-pricing-models)
4. [EBS (Elastic Block Store)](#ebs-elastic-block-store)
5. [Auto Scaling](#auto-scaling)
6. [Elastic Load Balancer (ELB)](#elastic-load-balancer-elb)
7. [Placement Groups](#placement-groups)
8. [Best Practices](#best-practices)
9. [Ví Dụ Thực Tế](#ví-dụ-thực-tế)

---

## EC2 Overview

### EC2 là gì?
**Amazon Elastic Compute Cloud (EC2)** là dịch vụ web cung cấp khả năng tính toán có thể mở rộng trong cloud. EC2 cho phép bạn:
- Khởi chạy virtual servers (instances)
- Cấu hình security và networking
- Quản lý storage
- Scale up/down theo nhu cầu

### Các Thành Phần Chính của EC2

#### 1. AMI (Amazon Machine Image)
- **Định nghĩa**: Template chứa OS, application server, và applications
- **Loại AMI**:
  - **Amazon Linux AMI**: Tối ưu cho AWS
  - **Ubuntu, Windows Server, RHEL**: Các OS phổ biến
  - **Custom AMI**: Tự tạo từ instance hiện có
- **Ví dụ**: Bạn có thể tạo AMI từ instance đã cấu hình sẵn WordPress để tái sử dụng

#### 2. Instance Types
EC2 cung cấp nhiều loại instance phù hợp với các use case khác nhau:
- **General Purpose**: T2, T3, T4g, M5, M6i
- **Compute Optimized**: C5, C6i (cho CPU-intensive)
- **Memory Optimized**: R5, R6i (cho memory-intensive)
- **Storage Optimized**: I3, I4i (cho database)
- **Accelerated Computing**: P3, P4 (cho GPU)

#### 3. Security Groups
- **Virtual firewall** cho EC2 instances
- **Stateful**: Nếu allow inbound, outbound tự động allow
- **Chỉ có ALLOW rules**, không có DENY rules
- **Default**: Deny all inbound, Allow all outbound

**Ví dụ Security Group Rule**:
```
Inbound Rule:
- Type: SSH
- Port: 22
- Source: 10.0.0.0/16 (chỉ cho phép từ VPC)
```

---

## EC2 Instance Types

### Naming Convention
Format: `[Family][Generation][Additional Capabilities].[Size]`

**Ví dụ**: `t3.micro`
- `t` = Family (General Purpose)
- `3` = Generation
- `micro` = Size

### Các Instance Families Phổ Biến

#### T3/T4g - Burstable Performance
- **Use case**: Web servers, small databases, development
- **Đặc điểm**: 
  - CPU Credits system
  - Baseline performance + burst capability
  - T4g dùng ARM-based Graviton2 (rẻ hơn 20%)
- **Ví dụ**: Website nhỏ, blog cá nhân

#### M5/M6i - General Purpose
- **Use case**: Application servers, gaming servers
- **Đặc điểm**: Balance giữa compute, memory, network
- **Ví dụ**: E-commerce application, API servers

#### C5/C6i - Compute Optimized
- **Use case**: High-performance web servers, batch processing
- **Đặc điểm**: High CPU-to-memory ratio
- **Ví dụ**: Video encoding, scientific modeling

#### R5/R6i - Memory Optimized
- **Use case**: In-memory databases, big data processing
- **Đặc điểm**: High memory-to-CPU ratio
- **Ví dụ**: Redis, Memcached, SAP HANA

---

## EC2 Pricing Models

### 1. On-Demand Instances
- **Trả tiền theo giờ/giây sử dụng**
- **Không có commitment**
- **Phù hợp**: Short-term, unpredictable workloads
- **Ví dụ**: Testing, development, applications với traffic không ổn định

### 2. Reserved Instances (RI)
- **Giảm 30-75% so với On-Demand**
- **Commitment**: 1 hoặc 3 năm
- **Loại**:
  - **Standard RI**: Giảm giá cao nhất, không thể đổi
  - **Convertible RI**: Có thể đổi instance type, giảm giá ít hơn
  - **Scheduled RI**: Chạy theo lịch định kỳ
- **Payment Options**:
  - All Upfront: Giảm giá cao nhất
  - Partial Upfront: Giảm giá trung bình
  - No Upfront: Giảm giá ít nhất
- **Ví dụ**: Production database chạy 24/7

### 3. Spot Instances
- **Giảm 90% so với On-Demand**
- **AWS có thể terminate bất cứ lúc nào** (với 2 phút notice)
- **Phù hợp**: 
  - Batch processing
  - Big data analysis
  - CI/CD workloads
  - Flexible start/end times
- **Spot Fleet**: Tự động launch mix của Spot và On-Demand
- **Ví dụ**: Video rendering, data processing jobs

### 4. Dedicated Instances
- **Chạy trên hardware dành riêng**
- **Giá cao hơn**
- **Phù hợp**: Compliance requirements, licensing

### 5. Dedicated Hosts
- **Physical server dành riêng**
- **Bạn có thể sử dụng existing licenses** (BYOL)
- **Phù hợp**: Software licensing requirements

---

## EBS (Elastic Block Store)

### EBS là gì?
**EBS** là persistent block storage cho EC2 instances. Dữ liệu vẫn tồn tại khi instance stop/terminate.

### EBS Volume Types

#### 1. gp3 (General Purpose SSD)
- **Default và recommended**
- **IOPS**: 3,000 baseline, có thể tăng đến 16,000
- **Throughput**: 125 MB/s baseline, có thể tăng đến 1,000 MB/s
- **Use case**: Boot volumes, development, testing
- **Giá**: Rẻ nhất trong các SSD types

#### 2. gp2 (General Purpose SSD - Legacy)
- **IOPS**: 3 IOPS/GB, burst đến 3,000 IOPS
- **Max size**: 16 TiB
- **Use case**: Tương tự gp3 nhưng đang được thay thế

#### 3. io2 Block Express (Provisioned IOPS SSD)
- **IOPS**: 4,000 - 256,000 IOPS
- **Latency**: < 1ms
- **Use case**: Critical applications, databases
- **Giá**: Đắt nhất

#### 4. st1 (Throughput Optimized HDD)
- **Throughput**: 500 MB/s
- **Use case**: Big data, data warehouses, log processing
- **Không dùng cho boot volumes**

#### 5. sc1 (Cold HDD)
- **Giá rẻ nhất**
- **Use case**: Infrequently accessed data
- **Không dùng cho boot volumes**

### EBS Features

#### Snapshots
- **Point-in-time backup** của EBS volume
- **Incremental**: Chỉ lưu thay đổi so với snapshot trước
- **Có thể copy giữa regions**
- **Có thể tạo AMI từ snapshot**

**Ví dụ Workflow**:
```
1. Tạo snapshot của production database mỗi ngày
2. Copy snapshot sang region khác (disaster recovery)
3. Restore volume từ snapshot khi cần
```

#### Encryption
- **Encryption at rest** với AWS KMS
- **Encryption in transit** giữa instance và volume
- **Không có performance impact**
- **Snapshots của encrypted volume cũng được encrypt**

#### Multi-Attach (io2 Block Express)
- **Một volume có thể attach đến nhiều instances** (tối đa 16)
- **Phù hợp**: Clustered applications (Oracle RAC)

---

## Auto Scaling

### Auto Scaling là gì?
Tự động scale số lượng EC2 instances dựa trên demand.

### Các Loại Auto Scaling

#### 1. Manual Scaling
- Bạn tự set desired capacity
- **Use case**: Testing, predictable workloads

#### 2. Scheduled Scaling
- Scale theo lịch định kỳ
- **Ví dụ**: Scale up vào 9AM, scale down vào 6PM

#### 3. Dynamic Scaling
- Scale dựa trên CloudWatch metrics
- **Policies**:
  - **Target Tracking**: Maintain metric ở target value
  - **Step Scaling**: Scale theo steps
  - **Simple Scaling**: Scale khi threshold đạt

**Ví dụ Target Tracking**:
```
Target: Average CPU utilization = 50%
- Nếu CPU > 50% → Scale out
- Nếu CPU < 50% → Scale in
```

### Auto Scaling Components

#### Launch Template / Launch Configuration
- **Định nghĩa**: Cấu hình instance (AMI, instance type, security groups, user data)
- **Launch Template**: Recommended (newer, more features)
- **Launch Configuration**: Legacy

#### Auto Scaling Group (ASG)
- **Min Size**: Số instance tối thiểu
- **Desired Capacity**: Số instance mong muốn
- **Max Size**: Số instance tối đa
- **Health Checks**: 
  - EC2 health checks
  - ELB health checks (recommended)

#### Scaling Policies
```
Scale Out:
- CPU > 70% → Add 2 instances
- CPU > 85% → Add 4 instances

Scale In:
- CPU < 25% → Remove 1 instance
```

### Auto Scaling Best Practices
1. **Sử dụng ELB health checks** thay vì chỉ EC2
2. **Cooldown periods**: Tránh scale quá nhanh
3. **Lifecycle Hooks**: Thực hiện actions trước khi instance launch/terminate
4. **Predictive Scaling**: Dùng ML để predict demand

---

## Elastic Load Balancer (ELB)

### ELB là gì?
Phân phối traffic đến nhiều targets (EC2 instances, containers, IP addresses).

### Các Loại Load Balancer

#### 1. Application Load Balancer (ALB)
- **Layer 7** (HTTP/HTTPS)
- **Features**:
  - Path-based routing: `/api/*` → API servers, `/web/*` → Web servers
  - Host-based routing: `api.example.com` → API servers
  - Query string routing
  - IP-based routing
- **Use case**: Web applications, microservices
- **Targets**: EC2, ECS, Lambda, IP addresses

**Ví dụ Path-based Routing**:
```
/api/users → Target Group: API Servers
/static/* → Target Group: Static Content Servers
/* → Target Group: Web Servers
```

#### 2. Network Load Balancer (NLB)
- **Layer 4** (TCP/UDP)
- **Features**:
  - Ultra-low latency
  - Handle millions of requests/second
  - Static IP addresses
  - Preserve source IP
- **Use case**: High-performance applications, gaming
- **Targets**: EC2, IP addresses, ALB

#### 3. Classic Load Balancer (CLB)
- **Legacy**, không nên dùng mới
- **Layer 4 và Layer 7**
- **Use case**: Legacy applications

#### 4. Gateway Load Balancer (GWLB)
- **Layer 3** (IP)
- **Use case**: Deploy third-party virtual appliances (firewalls, intrusion detection)

### Load Balancer Features

#### Health Checks
- **Protocol**: HTTP, HTTPS, TCP
- **Path**: `/health` hoặc custom path
- **Interval**: Thời gian giữa các checks
- **Timeout**: Thời gian chờ response
- **Healthy threshold**: Số lần success để mark healthy
- **Unhealthy threshold**: Số lần fail để mark unhealthy

#### Sticky Sessions (Session Affinity)
- **ALB**: Cookie-based
- **CLB**: Cookie-based hoặc duration-based
- **Use case**: Shopping cart, user sessions

#### Connection Draining (Deregistration Delay)
- **Thời gian chờ** trước khi remove instance khỏi LB
- **Cho phép** existing connections hoàn thành
- **Default**: 300 seconds

---

## Placement Groups

### Placement Groups là gì?
Kiểm soát vị trí vật lý của EC2 instances.

### Các Loại Placement Groups

#### 1. Cluster Placement Group
- **Instances trong cùng AZ, cùng rack**
- **Low latency, high throughput**
- **Use case**: HPC, applications cần low latency
- **Lưu ý**: Nếu một instance fail, tất cả có thể fail

#### 2. Spread Placement Group
- **Instances trên hardware riêng biệt**
- **Giảm risk của simultaneous failure**
- **Max 7 instances per AZ**
- **Use case**: Critical applications

#### 3. Partition Placement Group
- **Instances trong partitions riêng biệt**
- **Mỗi partition có hardware riêng**
- **Use case**: Large distributed systems (Hadoop, Cassandra)

---

## Best Practices

### Security
1. **Sử dụng Security Groups** thay vì NACLs khi có thể
2. **Principle of Least Privilege**: Chỉ mở ports cần thiết
3. **SSH Key Pairs**: Không share private keys
4. **IAM Roles**: Dùng roles thay vì access keys khi có thể

### Cost Optimization
1. **Right-sizing**: Chọn instance type phù hợp
2. **Reserved Instances**: Cho workloads ổn định
3. **Spot Instances**: Cho flexible workloads
4. **Terminate unused instances**
5. **Use Auto Scaling**: Tránh over-provisioning

### High Availability
1. **Multi-AZ deployment**: Deploy instances ở nhiều AZ
2. **Auto Scaling**: Tự động replace failed instances
3. **ELB**: Distribute traffic
4. **Health Checks**: Monitor và replace unhealthy instances

### Performance
1. **Enhanced Networking**: Sử dụng SR-IOV
2. **Placement Groups**: Cho low latency requirements
3. **EBS Optimization**: Enable cho I/O-intensive workloads
4. **Instance Store**: Cho temporary data cần high I/O

---

## Ví Dụ Thực Tế

### Case Study 1: E-commerce Website

**Yêu cầu**:
- Website bán hàng online
- Traffic cao vào giờ cao điểm (Black Friday)
- Cần high availability
- Database riêng biệt

**Kiến trúc**:
```
Internet
    ↓
Route 53 (DNS)
    ↓
CloudFront (CDN)
    ↓
Application Load Balancer (Multi-AZ)
    ↓
Auto Scaling Group (Web Servers)
    - Min: 2 instances
    - Desired: 4 instances
    - Max: 10 instances
    - Scaling Policy: CPU > 70% → Scale out
    
RDS Multi-AZ (Database)
```

**Cấu hình**:
- **Web Servers**: t3.medium instances
- **Auto Scaling**: Target tracking 50% CPU
- **ELB**: ALB với health checks
- **Storage**: gp3 volumes cho web servers

### Case Study 2: Batch Processing

**Yêu cầu**:
- Process video files mỗi đêm
- Cần nhiều CPU
- Cost-effective
- Không cần high availability

**Kiến trúc**:
```
S3 Bucket (Input Videos)
    ↓
Event → Lambda Trigger
    ↓
Spot Fleet (C5 instances)
    - Spot Instances: 80%
    - On-Demand: 20% (fallback)
    - Auto Scaling: Scale based on queue length
    ↓
Process Videos
    ↓
S3 Bucket (Output Videos)
```

**Cấu hình**:
- **Instance Type**: c5.2xlarge (compute optimized)
- **Pricing**: Spot Instances (giảm 70-90%)
- **Storage**: Instance Store (temporary, high I/O)

### Case Study 3: High-Performance Computing

**Yêu cầu**:
- Scientific simulations
- Cần low latency giữa nodes
- High network throughput

**Kiến trúc**:
```
Cluster Placement Group
    - 10x c5n.18xlarge instances
    - Same AZ, same rack
    - Enhanced Networking enabled
    - 100 Gbps network performance
```

**Cấu hình**:
- **Placement Group**: Cluster (low latency)
- **Instance Type**: c5n.18xlarge (compute optimized, enhanced networking)
- **Network**: 100 Gbps

---

## 📝 Tóm Tắt

### Key Points
1. **EC2** là core compute service của AWS
2. **Instance Types**: Chọn phù hợp với workload
3. **Pricing**: On-Demand, Reserved, Spot - chọn theo use case
4. **EBS**: Persistent storage với nhiều loại volumes
5. **Auto Scaling**: Tự động scale theo demand
6. **ELB**: Distribute traffic, improve availability
7. **Placement Groups**: Control physical placement

### Exam Tips
- **ALB** cho web applications (Layer 7)
- **NLB** cho high performance (Layer 4)
- **Spot Instances** có thể bị terminate (2 phút notice)
- **Security Groups** là stateful, chỉ có ALLOW rules
- **EBS Snapshots** là incremental
- **Auto Scaling** dùng ELB health checks (recommended)

---

**Chúc bạn học tốt! 🚀**

