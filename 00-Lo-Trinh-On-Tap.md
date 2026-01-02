# 🗓️ Lộ Trình Ôn Tập AWS SAA-C03

Lộ trình này được thiết kế cho người mới bắt đầu, thời gian học tập khoảng **8-12 tuần** (tùy vào thời gian bạn có mỗi ngày).

## 📅 Tổng Quan Lộ Trình

### Tuần 1-2: Nền Tảng AWS
**Mục tiêu**: Hiểu tổng quan về AWS và các dịch vụ cơ bản

#### Tuần 1: AWS Fundamentals
- [ ] Đọc hiểu về AWS Global Infrastructure (Regions, Availability Zones, Edge Locations)
- [ ] Tìm hiểu về AWS Pricing Model và Free Tier
- [ ] Học về IAM (Identity and Access Management) - File: `04-IAM-Security.md`
- [ ] Thực hành: Tạo AWS account, tạo IAM user, group, role
- [ ] Làm quiz về IAM

**Thời gian**: 10-15 giờ

#### Tuần 2: Compute & Storage Cơ Bản
- [ ] Học về EC2 - File: `01-EC2-Compute.md`
- [ ] Học về S3 - File: `02-S3-Storage.md`
- [ ] Thực hành: Launch EC2 instance, tạo S3 bucket
- [ ] Hiểu về EBS volumes và instance types
- [ ] Làm quiz về EC2 và S3

**Thời gian**: 12-18 giờ

### Tuần 3-4: Networking & Security
**Mục tiêu**: Nắm vững VPC và các khái niệm networking

#### Tuần 3: VPC và Networking
- [ ] Học về VPC - File: `03-VPC-Networking.md`
- [ ] Hiểu về Subnets, Route Tables, Internet Gateway
- [ ] Tìm hiểu NAT Gateway, VPC Peering, VPC Endpoints
- [ ] Thực hành: Tạo VPC, subnets, configure routing
- [ ] Làm quiz về VPC

**Thời gian**: 15-20 giờ

#### Tuần 4: Security Deep Dive
- [ ] Ôn lại IAM nâng cao - File: `04-IAM-Security.md`
- [ ] Học về Security Groups và NACLs
- [ ] Tìm hiểu KMS, Secrets Manager
- [ ] Học về CloudTrail và CloudWatch
- [ ] Thực hành: Setup security groups, IAM policies
- [ ] Làm quiz về Security

**Thời gian**: 12-15 giờ

### Tuần 5-6: Databases & Serverless
**Mục tiêu**: Hiểu về các dịch vụ database và serverless

#### Tuần 5: Databases
- [ ] Học về RDS - File: `05-RDS-Databases.md`
- [ ] Tìm hiểu DynamoDB
- [ ] Học về ElastiCache và Redshift
- [ ] So sánh SQL vs NoSQL databases
- [ ] Thực hành: Tạo RDS instance, DynamoDB table
- [ ] Làm quiz về Databases

**Thời gian**: 12-18 giờ

#### Tuần 6: Serverless & API
- [ ] Học về Lambda - File: `06-Lambda-Serverless.md`
- [ ] Tìm hiểu API Gateway
- [ ] Học về Step Functions
- [ ] Thực hành: Tạo Lambda function, API Gateway
- [ ] Làm quiz về Serverless

**Thời gian**: 10-15 giờ

### Tuần 7-8: Advanced Services
**Mục tiêu**: Học các dịch vụ nâng cao và optimization

#### Tuần 7: CDN, DNS & Monitoring
- [ ] Học về CloudFront - File: `07-CloudFront-CDN.md`
- [ ] Học về Route 53 - File: `08-Route53-DNS.md`
- [ ] Học về CloudWatch - File: `09-Monitoring-Logging.md`
- [ ] Thực hành: Setup CloudFront distribution, Route 53 records
- [ ] Làm quiz về các dịch vụ này

**Thời gian**: 12-15 giờ

#### Tuần 8: High Availability & Cost Optimization
- [ ] Học về High Availability - File: `10-High-Availability-DR.md`
- [ ] Học về Cost Optimization - File: `11-Cost-Optimization.md`
- [ ] Tìm hiểu về Auto Scaling, Load Balancing
- [ ] Học về Disaster Recovery strategies
- [ ] Thực hành: Setup Auto Scaling group, ELB
- [ ] Làm quiz về HA và Cost

**Thời gian**: 12-18 giờ

### Tuần 9-10: Container & Review
**Mục tiêu**: Học container services và tổng ôn

#### Tuần 9: Container Services
- [ ] Học về ECS, EKS - File: `12-Container-Services.md`
- [ ] Tìm hiểu Fargate và Elastic Beanstalk
- [ ] So sánh các container services
- [ ] Thực hành: Deploy ứng dụng trên ECS
- [ ] Làm quiz về Containers

**Thời gian**: 10-15 giờ

#### Tuần 10: Tổng Ôn
- [ ] Ôn lại tất cả các chủ đề
- [ ] Làm đề mẫu - File: `13-De-Mau-On-Tap.md`
- [ ] Xem tips - File: `14-Tips-Best-Practices.md`
- [ ] Làm các đề thi thử online
- [ ] Xác định điểm yếu và ôn lại

**Thời gian**: 20-30 giờ

### Tuần 11-12: Luyện Đề & Chuẩn Bị Thi
**Mục tiêu**: Luyện đề và chuẩn bị tâm lý

#### Tuần 11: Luyện Đề Chuyên Sâu
- [ ] Làm ít nhất 5-10 đề thi thử đầy đủ
- [ ] Phân tích các câu sai
- [ ] Ôn lại các chủ đề còn yếu
- [ ] Thực hành với AWS Console
- [ ] Đọc lại AWS Whitepapers quan trọng

**Thời gian**: 25-35 giờ

#### Tuần 12: Chuẩn Bị Thi
- [ ] Làm đề thi thử cuối cùng
- [ ] Xem lại tất cả tips
- [ ] Chuẩn bị tâm lý
- [ ] Đăng ký thi (nếu chưa)
- [ ] Nghỉ ngơi trước ngày thi

**Thời gian**: 10-15 giờ

## 📊 Kế Hoạch Học Tập Hàng Ngày

### Nếu bạn có 2-3 giờ/ngày (Lộ trình 12 tuần)
- **Sáng**: Đọc lý thuyết (1 giờ)
- **Chiều/Tối**: Thực hành và làm quiz (1-2 giờ)

### Nếu bạn có 4-5 giờ/ngày (Lộ trình 8 tuần)
- **Sáng**: Đọc lý thuyết (2 giờ)
- **Chiều**: Thực hành (2 giờ)
- **Tối**: Làm quiz và review (1 giờ)

## ✅ Checklist Trước Khi Thi

- [ ] Đã đọc hết 12 file chủ đề
- [ ] Đã làm ít nhất 5 đề thi thử đầy đủ
- [ ] Đã thực hành trên AWS Console
- [ ] Đã hiểu rõ về:
  - [ ] EC2, S3, VPC, IAM, RDS
  - [ ] Security best practices
  - [ ] Cost optimization
  - [ ] High availability
- [ ] Đã xem file tips và best practices
- [ ] Đã đăng ký thi và biết địa điểm thi

## 🎯 Mục Tiêu Điểm Số

- **Mục tiêu tối thiểu**: 720/1000 (điểm đậu)
- **Mục tiêu tốt**: 800-850/1000
- **Mục tiêu xuất sắc**: 900+/1000

## 📝 Ghi Chú Quan Trọng

1. **Thực hành là chìa khóa**: Đọc lý thuyết phải kèm thực hành
2. **Làm nhiều đề**: Đề thi thử giúp bạn quen với format
3. **Hiểu sâu, không học vẹt**: AWS thi về hiểu biết, không phải thuộc lòng
4. **Tập trung vào core services**: 70% đề thi về EC2, S3, VPC, IAM, RDS
5. **Theo dõi AWS updates**: AWS thường xuyên cập nhật dịch vụ

## 🔗 Tài Nguyên Bổ Sung

- AWS Free Tier: https://aws.amazon.com/free/
- AWS Documentation: https://docs.aws.amazon.com/
- AWS Well-Architected Framework: https://aws.amazon.com/architecture/well-architected/
- AWS Training: https://aws.amazon.com/training/
- Practice Exams: AWS Official Practice Tests, Tutorials Dojo, A Cloud Guru

---

**Lưu ý**: Lộ trình này có thể điều chỉnh tùy theo nền tảng và thời gian của bạn. Quan trọng là học đều đặn và thực hành nhiều!

