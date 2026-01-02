# 📝 Đề Mẫu Ôn Tập AWS SAA-C03

## 📋 Hướng Dẫn
- Mỗi câu hỏi có 4 lựa chọn (A, B, C, D)
- Chọn 1 đáp án đúng nhất
- Thời gian đề xuất: 65 câu trong 130 phút (2 phút/câu)
- Điểm đậu: 720/1000

---

## Đề 1: EC2 và Compute

### Câu 1
Một công ty muốn chạy batch processing jobs vào ban đêm. Jobs có thể bị gián đoạn và không cần high availability. Giải pháp cost-effective nhất là gì?

A. On-Demand Instances
B. Reserved Instances
C. Spot Instances
D. Dedicated Instances

**Đáp án: C**
**Giải thích**: Spot Instances giảm 70-90% so với On-Demand, phù hợp cho flexible workloads có thể bị gián đoạn như batch processing.

---

### Câu 2
Bạn cần đảm bảo EC2 instance có thể access S3 bucket một cách an toàn mà không cần access keys. Giải pháp tốt nhất là gì?

A. Tạo IAM user và lưu access keys trong instance
B. Attach IAM role vào EC2 instance
C. Sử dụng Security Groups
D. Sử dụng VPC Endpoints

**Đáp án: B**
**Giải thích**: IAM roles cho EC2 instances cung cấp temporary credentials, an toàn hơn access keys. VPC Endpoints cũng có thể dùng nhưng IAM role là best practice.

---

### Câu 3
Một Auto Scaling Group có min=2, desired=4, max=10. Hiện tại có 6 instances đang chạy. Nếu 1 instance bị terminate, điều gì sẽ xảy ra?

A. ASG sẽ tạo 1 instance mới để đạt desired capacity
B. ASG sẽ không làm gì vì vẫn trên min
C. ASG sẽ scale down về 4 instances
D. ASG sẽ scale up đến 10 instances

**Đáp án: A**
**Giải thích**: ASG luôn duy trì desired capacity. Khi instance bị terminate, ASG sẽ launch instance mới để đạt desired=4.

---

### Câu 4
Bạn muốn phân phối traffic đến nhiều EC2 instances dựa trên path. Ví dụ `/api/*` đến API servers, `/web/*` đến web servers. Load balancer nào phù hợp nhất?

A. Classic Load Balancer
B. Network Load Balancer
C. Application Load Balancer
D. Gateway Load Balancer

**Đáp án: C**
**Giải thích**: Application Load Balancer (ALB) hỗ trợ path-based routing ở Layer 7, phù hợp cho routing dựa trên path.

---

## Đề 2: S3 và Storage

### Câu 5
Bạn có 100 GB data trong S3 Standard. 20 GB được access hàng ngày, 30 GB được access hàng tuần, 50 GB không được access trong 6 tháng. Giải pháp cost-optimization tốt nhất là gì?

A. Chuyển tất cả sang S3 Glacier
B. Sử dụng S3 Lifecycle Policy để auto-transition
C. Xóa 50 GB không được access
D. Giữ nguyên S3 Standard

**Đáp án: B**
**Giải thích**: S3 Lifecycle Policy tự động chuyển data đến storage class phù hợp dựa trên age, giảm cost mà không cần manual intervention.

---

### Câu 6
Bạn cần đảm bảo S3 bucket chỉ có thể access từ CloudFront, không thể access trực tiếp. Giải pháp là gì?

A. Sử dụng Security Groups
B. Sử dụng Origin Access Control (OAC)
C. Sử dụng IAM policies
D. Sử dụng VPC Endpoints

**Đáp án: B**
**Giải thích**: Origin Access Control (OAC) - newer version của OAI - cho phép chỉ CloudFront có thể access S3 bucket, block direct access.

---

### Câu 7
Bạn muốn lưu trữ backups lâu dài (7 năm) với cost thấp nhất. Storage class nào phù hợp?

A. S3 Standard
B. S3 Standard-IA
C. S3 Glacier Deep Archive
D. S3 Intelligent-Tiering

**Đáp án: C**
**Giải thích**: S3 Glacier Deep Archive là storage class rẻ nhất, phù hợp cho long-term archive với retrieval time 12 hours.

---

### Câu 8
Bạn cần upload files lớn (10 GB) từ Vietnam đến S3 bucket ở US East. Làm sao để tăng tốc upload?

A. Sử dụng S3 Transfer Acceleration
B. Sử dụng CloudFront
C. Sử dụng Direct Connect
D. Tăng bandwidth Internet

**Đáp án: A**
**Giải thích**: S3 Transfer Acceleration sử dụng CloudFront Edge Locations để optimize path, tăng tốc upload từ xa.

---

## Đề 3: VPC và Networking

### Câu 9
Bạn có private subnet cần access Internet để download updates, nhưng không muốn Internet access vào instances. Giải pháp là gì?

A. Internet Gateway
B. NAT Gateway
C. VPC Peering
D. VPN

**Đáp án: B**
**Giải thích**: NAT Gateway cho phép private subnet access Internet (outbound) nhưng block inbound traffic từ Internet.

---

### Câu 10
Bạn muốn connect 3 VPCs với nhau. Giải pháp tốt nhất là gì?

A. VPC Peering (3 peering connections)
B. Transit Gateway
C. VPN
D. Direct Connect

**Đáp án: B**
**Giải thích**: Transit Gateway là hub kết nối multiple VPCs, đơn giản hơn nhiều VPC peering connections và hỗ trợ transitive routing.

---

### Câu 11
Bạn cần private access từ EC2 instances trong VPC đến S3 mà không qua Internet. Giải pháp là gì?

A. NAT Gateway
B. Internet Gateway
C. VPC Endpoint (Gateway)
D. VPN

**Đáp án: C**
**Giải thích**: VPC Endpoint (Gateway) cho S3 cung cấp private connectivity, không cần Internet Gateway hoặc NAT Gateway, và free.

---

### Câu 12
Security Groups và Network ACLs khác nhau như thế nào?

A. Security Groups là stateless, NACLs là stateful
B. Security Groups là stateful, NACLs là stateless
C. Cả hai đều stateful
D. Cả hai đều stateless

**Đáp án: B**
**Giải thích**: Security Groups là stateful (nếu allow inbound, outbound tự động allow), NACLs là stateless (phải configure cả inbound và outbound).

---

## Đề 4: IAM và Security

### Câu 13
Bạn muốn EC2 instance access DynamoDB mà không dùng access keys. Giải pháp tốt nhất là gì?

A. Tạo IAM user và lưu keys trong instance
B. Attach IAM role vào EC2 instance
C. Sử dụng Security Groups
D. Sử dụng VPC Endpoints

**Đáp án: B**
**Giải thích**: IAM roles cho EC2 instances cung cấp temporary credentials tự động, an toàn và best practice.

---

### Câu 14
Bạn muốn rotate database password tự động mỗi 30 ngày. Dịch vụ nào phù hợp?

A. AWS KMS
B. AWS Secrets Manager
C. Systems Manager Parameter Store
D. CloudWatch

**Đáp án: B**
**Giải thích**: AWS Secrets Manager hỗ trợ automatic rotation cho secrets như database passwords, RDS credentials.

---

### Câu 15
Bạn cần audit tất cả API calls trong AWS account. Dịch vụ nào phù hợp?

A. CloudWatch
B. CloudTrail
C. Config
D. X-Ray

**Đáp án: B**
**Giải thích**: CloudTrail ghi lại tất cả API calls, cung cấp audit trail cho compliance và security.

---

## Đề 5: RDS và Databases

### Câu 16
Bạn cần high availability cho production database với automatic failover. Giải pháp là gì?

A. Read Replicas
B. Multi-AZ
C. Snapshots
D. Automated Backups

**Đáp án: B**
**Giải thích**: RDS Multi-AZ cung cấp synchronous replication và automatic failover (< 60 seconds), phù hợp cho high availability.

---

### Câu 17
Bạn có read-heavy workload và muốn scale read performance. Giải pháp là gì?

A. Scale up instance
B. Multi-AZ
C. Read Replicas
D. Increase storage

**Đáp án: C**
**Giải thích**: Read Replicas cho phép scale read performance bằng cách distribute read traffic đến multiple replicas.

---

### Câu 18
Bạn cần NoSQL database với single-digit millisecond latency và auto-scaling. Dịch vụ nào phù hợp?

A. RDS
B. DynamoDB
C. Redshift
D. ElastiCache

**Đáp án: B**
**Giải thích**: DynamoDB là fully managed NoSQL database với low latency và auto-scaling, phù hợp cho high-performance applications.

---

## Đề 6: Lambda và Serverless

### Câu 19
Lambda function timeout tối đa là bao nhiêu?

A. 5 minutes
B. 15 minutes
C. 30 minutes
D. 1 hour

**Đáp án: B**
**Giải thích**: Lambda functions có timeout tối đa 15 minutes (900 seconds). Nếu cần longer, dùng Step Functions.

---

### Câu 20
Bạn muốn tạo REST API với Lambda backend. Dịch vụ nào phù hợp?

A. CloudFront
B. API Gateway
C. Application Load Balancer
D. Route 53

**Đáp án: B**
**Giải thích**: API Gateway là managed service để tạo REST APIs, tích hợp tốt với Lambda.

---

### Câu 21
Bạn cần orchestrate workflow với multiple Lambda functions và error handling. Dịch vụ nào phù hợp?

A. API Gateway
B. EventBridge
C. Step Functions
D. CloudWatch Events

**Đáp án: C**
**Giải thích**: Step Functions là serverless orchestration service cho workflows với error handling, retry logic.

---

## Đề 7: CloudFront và CDN

### Câu 22
Bạn muốn deliver static website globally với low latency. Giải pháp là gì?

A. S3 only
B. CloudFront + S3
C. EC2 instances
D. Application Load Balancer

**Đáp án: B**
**Giải thích**: CloudFront CDN với S3 origin cung cấp global delivery với low latency từ 200+ edge locations.

---

### Câu 23
Bạn muốn restrict CloudFront distribution chỉ cho phép access từ specific countries. Tính năng nào?

A. Signed URLs
B. WAF
C. Geo-restrictions
D. Origin Access Control

**Đáp án: C**
**Giải thích**: CloudFront Geo-restrictions cho phép allow/block access dựa trên geographic location.

---

## Đề 8: Route 53 và DNS

### Câu 24
Bạn muốn route traffic đến region có latency thấp nhất. Routing policy nào?

A. Simple
B. Weighted
C. Latency-based
D. Failover

**Đáp án: C**
**Giải thích**: Latency-based routing route traffic đến region có latency thấp nhất từ user's location.

---

### Câu 25
Bạn muốn automatic failover từ primary site sang secondary site nếu primary fails. Routing policy nào?

A. Simple
B. Weighted
C. Latency-based
D. Failover

**Đáp án: D**
**Giải thích**: Failover routing policy với health checks cho phép automatic failover khi primary site fails.

---

### Câu 26
Alias records và CNAME records khác nhau như thế nào?

A. Alias chỉ dùng cho root domain
B. CNAME có thể dùng cho root domain
C. Alias free, CNAME có phí
D. Cả A và C đúng

**Đáp án: D**
**Giải thích**: Alias records có thể dùng cho root domain và free, CNAME không thể dùng cho root domain và có phí.

---

## Đề 9: High Availability

### Câu 27
Bạn muốn đảm bảo application có 99.9% availability. Điều gì quan trọng nhất?

A. Single Availability Zone
B. Multi-AZ deployment
C. Single region
D. Single instance

**Đáp án: B**
**Giải thích**: Multi-AZ deployment là essential cho high availability, đảm bảo resilience khi 1 AZ fails.

---

### Câu 28
RTO (Recovery Time Objective) là gì?

A. Maximum acceptable data loss
B. Time to restore operations
C. Backup frequency
D. Disaster recovery cost

**Đáp án: B**
**Giải thích**: RTO là thời gian để restore operations sau disaster, lower RTO = faster recovery.

---

## Đề 10: Cost Optimization

### Câu 29
Bạn có predictable workload chạy 24/7. Giải pháp cost-optimization tốt nhất là gì?

A. On-Demand Instances
B. Reserved Instances
C. Spot Instances
D. Dedicated Instances

**Đáp án: B**
**Giải thích**: Reserved Instances giảm 30-75% so với On-Demand, phù hợp cho predictable workloads.

---

### Câu 30
Bạn có data không được access trong 1 năm. Storage class nào cost-effective nhất?

A. S3 Standard
B. S3 Standard-IA
C. S3 Glacier
D. S3 Intelligent-Tiering

**Đáp án: C**
**Giải thích**: S3 Glacier là archive storage class với cost thấp, phù hợp cho data không được access thường xuyên.

---

## Đề 11: Monitoring

### Câu 31
Bạn muốn monitor CPU utilization của EC2 instance và nhận alert khi > 80%. Dịch vụ nào?

A. CloudTrail
B. CloudWatch
C. Config
D. X-Ray

**Đáp án: B**
**Giải thích**: CloudWatch cung cấp metrics và alarms, có thể set alarm khi CPU > 80% và trigger SNS notification.

---

### Câu 32
Bạn muốn trace requests qua multiple services để debug performance issues. Dịch vụ nào?

A. CloudWatch
B. CloudTrail
C. X-Ray
D. Config

**Đáp án: C**
**Giải thích**: X-Ray cung cấp distributed tracing, giúp visualize requests qua multiple services và identify bottlenecks.

---

## Đề 12: Container Services

### Câu 33
Bạn muốn run containers mà không cần quản lý servers. Giải pháp là gì?

A. ECS với EC2 launch type
B. ECS với Fargate launch type
C. EKS với EC2 nodes
D. Elastic Beanstalk

**Đáp án: B**
**Giải thích**: ECS Fargate là serverless compute engine, không cần quản lý EC2 instances, chỉ pay per task.

---

### Câu 34
Bạn muốn store Docker images privately. Dịch vụ nào?

A. S3
B. ECR
C. ECS
D. EKS

**Đáp án: B**
**Giải thích**: Amazon ECR (Elastic Container Registry) là fully managed Docker container registry để store images.

---

## 📊 Đáp Án Tổng Hợp

| Câu | Đáp Án | Chủ Đề |
|-----|--------|--------|
| 1 | C | EC2 |
| 2 | B | IAM/EC2 |
| 3 | A | Auto Scaling |
| 4 | C | Load Balancing |
| 5 | B | S3 |
| 6 | B | S3/CloudFront |
| 7 | C | S3 |
| 8 | A | S3 |
| 9 | B | VPC |
| 10 | B | VPC |
| 11 | C | VPC |
| 12 | B | Security |
| 13 | B | IAM |
| 14 | B | Security |
| 15 | B | Security |
| 16 | B | RDS |
| 17 | C | RDS |
| 18 | B | DynamoDB |
| 19 | B | Lambda |
| 20 | B | API Gateway |
| 21 | C | Step Functions |
| 22 | B | CloudFront |
| 23 | C | CloudFront |
| 24 | C | Route 53 |
| 25 | D | Route 53 |
| 26 | D | Route 53 |
| 27 | B | HA |
| 28 | B | DR |
| 29 | B | Cost |
| 30 | C | Cost |
| 31 | B | Monitoring |
| 32 | C | Monitoring |
| 33 | B | Containers |
| 34 | B | Containers |

---

## 💡 Tips Làm Bài

1. **Đọc kỹ câu hỏi**: Xác định requirements và constraints
2. **Loại trừ**: Loại bỏ các đáp án rõ ràng sai
3. **Best practice**: Chọn giải pháp theo AWS best practices
4. **Cost-effective**: Khi hỏi về cost, chọn giải pháp cost-effective
5. **Security**: Khi hỏi về security, chọn giải pháp an toàn nhất
6. **High availability**: Khi hỏi về HA, chọn Multi-AZ
7. **Time management**: 2 phút/câu, không dừng quá lâu ở 1 câu

---

**Chúc bạn ôn tập hiệu quả! 🚀**

