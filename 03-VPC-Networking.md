# 🌐 VPC và Networking

## 📋 Mục Lục
1. [VPC Overview](#vpc-overview)
2. [VPC Components](#vpc-components)
3. [Subnets](#subnets)
4. [Internet Gateway và NAT](#internet-gateway-và-nat)
5. [Route Tables](#route-tables)
6. [Security Groups và NACLs](#security-groups-và-nacls)
7. [VPC Peering](#vpc-peering)
8. [VPC Endpoints](#vpc-endpoints)
9. [VPN và Direct Connect](#vpn-và-direct-connect)
10. [Transit Gateway](#transit-gateway)
11. [Best Practices](#best-practices)
12. [Ví Dụ Thực Tế](#ví-dụ-thực-tế)

---

## VPC Overview

### VPC là gì?
**Amazon Virtual Private Cloud (VPC)** là isolated virtual network trong AWS cloud. Mỗi VPC là logically isolated từ các VPC khác.

### Key Concepts

#### Default VPC
- **Tự động tạo** khi tạo AWS account
- **Mỗi region** có 1 default VPC
- **Features**:
  - Internet Gateway attached
  - Public subnets trong mỗi AZ
  - Main route table với route đến Internet Gateway
  - Default Security Group
  - Default Network ACL (allow all)

#### Custom VPC
- **Tự tạo** theo nhu cầu
- **Full control** over networking
- **Isolated** từ default VPC

### VPC Limits
- **5 VPCs per region** (có thể tăng)
- **5 Internet Gateways per region**
- **50 VPC Peering connections per VPC**

---

## VPC Components

### 1. CIDR Blocks
- **IP address range** cho VPC
- **Format**: CIDR notation (ví dụ: `10.0.0.0/16`)
- **Private IP ranges**:
  - `10.0.0.0/8` (10.0.0.0 - 10.255.255.255)
  - `172.16.0.0/12` (172.16.0.0 - 172.31.255.255)
  - `192.168.0.0/16` (192.168.0.0 - 192.168.255.255)
- **VPC CIDR**: `/16` đến `/28`
- **Subnet CIDR**: Phải nằm trong VPC CIDR

**Ví dụ**:
```
VPC: 10.0.0.0/16 (65,536 IPs)
Subnet 1: 10.0.1.0/24 (256 IPs)
Subnet 2: 10.0.2.0/24 (256 IPs)
```

### 2. Availability Zones (AZs)
- **VPC spans multiple AZs** trong region
- **Subnets** nằm trong 1 AZ
- **High Availability**: Deploy resources ở nhiều AZs

### 3. IP Addresses
- **Private IP**: Chỉ dùng trong VPC
- **Public IP**: Có thể access từ Internet
- **Elastic IP**: Static public IP có thể reassign

---

## Subnets

### Subnet là gì?
**Subnet** là range of IP addresses trong VPC. Subnets nằm trong 1 Availability Zone.

### Public vs Private Subnets

#### Public Subnet
- **Route table** có route đến Internet Gateway
- **Resources** có thể access Internet
- **Internet** có thể access resources (nếu có public IP)
- **Use case**: Web servers, load balancers

#### Private Subnet
- **Route table** không có route đến Internet Gateway
- **Resources** không thể access Internet trực tiếp
- **Internet** không thể access resources
- **Use case**: Databases, application servers

### Subnet Sizing
- **Min size**: `/28` (16 IPs, 5 usable)
- **Max size**: `/16` (65,536 IPs)
- **Reserved IPs**:
  - `.0`: Network address
  - `.1`: VPC router
  - `.2`: DNS server
  - `.3`: Reserved for future use
  - Last IP: Broadcast address

**Ví dụ**:
```
Subnet: 10.0.1.0/24
- Total IPs: 256
- Usable: 251 (5 reserved)
- Range: 10.0.1.4 - 10.0.1.254
```

---

## Internet Gateway và NAT

### Internet Gateway (IGW)
- **Horizontally scaled, redundant**
- **1 IGW per VPC**
- **Allows**:
  - Resources trong public subnets access Internet
  - Internet access resources với public IPs
- **Attach** IGW vào VPC
- **Add route** trong route table: `0.0.0.0/0 → IGW`

### NAT Gateway
- **Allows** private subnets access Internet
- **Blocks** Internet access vào private subnets
- **Types**:
  - **NAT Gateway**: Managed service (recommended)
  - **NAT Instance**: EC2 instance (legacy)

#### NAT Gateway
- **Managed service** bởi AWS
- **High availability**: Deploy trong mỗi AZ
- **Elastic IP**: Required
- **Bandwidth**: Up to 45 Gbps
- **Pricing**: Per hour + per GB data processed

**Setup**:
```
1. Create NAT Gateway trong public subnet
2. Allocate Elastic IP
3. Create route trong private subnet route table:
   0.0.0.0/0 → NAT Gateway
```

#### NAT Instance
- **EC2 instance** chạy NAT software
- **Manual management**: Scale, patch, monitor
- **Single point of failure** (trừ khi dùng Auto Scaling)
- **Not recommended** (dùng NAT Gateway)

### NAT Gateway vs NAT Instance

| Feature | NAT Gateway | NAT Instance |
|---------|-------------|--------------|
| **Availability** | High (managed) | Depends on instance |
| **Maintenance** | AWS managed | Manual |
| **Bandwidth** | Up to 45 Gbps | Depends on instance type |
| **Cost** | Per hour + data | Instance cost |
| **Source IP** | Preserved | Preserved |
| **Security Groups** | No | Yes |

---

## Route Tables

### Route Table là gì?
**Route Table** định nghĩa routes cho traffic trong VPC.

### Main Route Table
- **Default route table** cho VPC
- **Tự động apply** cho subnets không có explicit route table
- **Có thể modify** nhưng không thể delete

### Custom Route Tables
- **Tạo riêng** cho specific subnets
- **1 subnet** có thể chỉ có 1 route table
- **1 route table** có thể associate với nhiều subnets

### Routes
- **Local route**: Tự động có (traffic trong VPC)
- **Internet Gateway route**: `0.0.0.0/0 → igw-xxx`
- **NAT Gateway route**: `0.0.0.0/0 → nat-xxx`
- **VPC Peering route**: `10.1.0.0/16 → pcx-xxx`
- **Transit Gateway route**: `0.0.0.0/0 → tgw-xxx`

**Ví dụ Route Table (Public Subnet)**:
```
Destination        Target
10.0.0.0/16       local
0.0.0.0/0         igw-12345678
```

**Ví dụ Route Table (Private Subnet)**:
```
Destination        Target
10.0.0.0/16       local
0.0.0.0/0         nat-12345678
```

---

## Security Groups và NACLs

### Security Groups (SGs)

#### Overview
- **Stateful firewall** cho EC2 instances
- **Chỉ có ALLOW rules**, không có DENY
- **Default**: Deny all inbound, Allow all outbound
- **1 instance** có thể có nhiều security groups

#### Rules
- **Inbound Rules**: Control incoming traffic
- **Outbound Rules**: Control outgoing traffic
- **Stateful**: Nếu allow inbound, outbound tự động allow (cho response)

**Ví dụ Security Group**:
```
Inbound:
- SSH (22) from 10.0.0.0/16
- HTTP (80) from 0.0.0.0/0
- HTTPS (443) from 0.0.0.0/0

Outbound:
- All traffic (default)
```

### Network ACLs (NACLs)

#### Overview
- **Stateless firewall** cho subnets
- **Có cả ALLOW và DENY rules**
- **Default**: Allow all traffic
- **Evaluate rules** theo thứ tự (số thấp nhất trước)
- **1 subnet** có thể chỉ có 1 NACL

#### Rules
- **Rule Number**: Thứ tự evaluate (1-32766)
- **Type**: Custom TCP, SSH, HTTP, etc.
- **Protocol**: TCP, UDP, ICMP, etc.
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

### Security Groups vs NACLs

| Feature | Security Groups | NACLs |
|---------|----------------|-------|
| **Level** | Instance level | Subnet level |
| **Stateful** | Yes | No |
| **Rules** | Allow only | Allow + Deny |
| **Default** | Deny inbound | Allow all |
| **Evaluation** | All rules | In order |
| **Use Case** | Instance protection | Subnet-level filtering |

### Best Practice
- **Security Groups**: Primary defense (recommended)
- **NACLs**: Additional layer, subnet-level rules

---

## VPC Peering

### VPC Peering là gì?
**VPC Peering** kết nối 2 VPCs để communicate với nhau bằng private IPs.

### Features
- **1-to-1 connection** giữa 2 VPCs
- **Non-transitive**: VPC A ↔ VPC B, VPC B ↔ VPC C không có nghĩa VPC A ↔ VPC C
- **Same region hoặc cross-region**
- **CIDR blocks** không được overlap

### Setup
```
1. Create peering connection
2. Accept peering (nếu cross-account)
3. Update route tables:
   - VPC A: 10.1.0.0/16 → pcx-xxx
   - VPC B: 10.0.0.0/16 → pcx-xxx
4. Update security groups (allow traffic)
```

### Use Cases
- **Connect VPCs** trong cùng account
- **Cross-account** VPC connection
- **Hub-and-spoke** architecture (với Transit Gateway tốt hơn)

### Limitations
- **Non-transitive**: Không route qua peered VPC
- **No overlapping CIDRs**
- **1 peering connection** per VPC pair

---

## VPC Endpoints

### VPC Endpoints là gì?
**VPC Endpoints** cho phép private connectivity từ VPC đến AWS services mà không cần Internet Gateway, NAT Gateway, VPN, hoặc AWS Direct Connect.

### Types

#### 1. Gateway Endpoints
- **Free**
- **Services**: S3, DynamoDB
- **Route table**: Add route đến endpoint
- **Regional**: Available trong tất cả AZs

**Setup**:
```
1. Create Gateway Endpoint (S3)
2. Select route tables (private subnets)
3. Policy: Allow/Deny access
```

**Route Table Update**:
```
Destination        Target
10.0.0.0/16       local
0.0.0.0/0         nat-xxx
pl-xxx (S3)       vpce-xxx
```

#### 2. Interface Endpoints (PrivateLink)
- **Powered by AWS PrivateLink**
- **Services**: CloudWatch, KMS, SNS, SQS, etc.
- **Elastic Network Interface (ENI)** trong subnet
- **Cost**: Per hour + per GB data processed
- **DNS**: Private DNS names

**Setup**:
```
1. Create Interface Endpoint
2. Select subnets (private)
3. Select security groups
4. Enable private DNS
```

### Use Cases
- **Access AWS services** từ private subnets
- **Không expose** traffic ra Internet
- **Compliance**: Keep data trong AWS network

### Gateway vs Interface Endpoints

| Feature | Gateway Endpoint | Interface Endpoint |
|---------|------------------|-------------------|
| **Services** | S3, DynamoDB | Most AWS services |
| **Cost** | Free | Per hour + data |
| **Setup** | Route table | ENI in subnet |
| **DNS** | No | Yes (optional) |
| **Security** | Endpoint policy | Security groups |

---

## VPN và Direct Connect

### VPN (Virtual Private Network)

#### Site-to-Site VPN
- **Connect on-premises** network với VPC
- **IPSec VPN connection**
- **Virtual Private Gateway (VGW)** trong VPC
- **Customer Gateway (CGW)** on-premises
- **2 tunnels** (for redundancy)

**Setup**:
```
On-Premises
  → Customer Gateway
  → Internet
  → Virtual Private Gateway
  → VPC
```

#### Client VPN
- **Connect individual users** đến VPC
- **OpenVPN-based**
- **Users** có thể access resources trong VPC
- **Use case**: Remote access

### AWS Direct Connect
- **Dedicated network connection** từ on-premises đến AWS
- **Private connectivity**
- **Higher bandwidth**: 1 Gbps, 10 Gbps
- **Lower latency**: Consistent
- **Cost**: Monthly fee + data transfer

**Types**:
- **Dedicated Connection**: Physical connection
- **Hosted Connection**: Through partner

**Locations**: Direct Connect locations (data centers)

### VPN vs Direct Connect

| Feature | VPN | Direct Connect |
|---------|-----|----------------|
| **Connection** | Internet | Dedicated |
| **Bandwidth** | Depends on Internet | 1-100 Gbps |
| **Latency** | Variable | Consistent |
| **Cost** | Low | High |
| **Setup Time** | Minutes | Weeks |
| **Use Case** | Small/medium | Enterprise |

---

## Transit Gateway

### Transit Gateway là gì?
**Transit Gateway** là network transit hub kết nối VPCs và on-premises networks.

### Features
- **Centralized hub** cho multiple VPCs
- **Transitive routing**: VPC A → TGW → VPC B
- **Support**: VPCs, VPNs, Direct Connect
- **Route tables**: Control routing
- **Cross-region peering**: Connect TGWs giữa regions

### Use Cases
- **Hub-and-spoke** architecture
- **Multiple VPCs** connection
- **Centralized** network management
- **Replace** multiple VPC peering connections

**Ví dụ Architecture**:
```
VPC A (10.0.0.0/16)
    ↓
VPC B (10.1.0.0/16) → Transit Gateway → VPN → On-Premises
    ↓
VPC C (10.2.0.0/16)
```

### Benefits
- **Simplify** network architecture
- **Reduce** number of connections
- **Centralized** management
- **Transitive routing**

---

## Best Practices

### Security
1. **Use private subnets** cho databases và application servers
2. **Security Groups**: Primary defense
3. **NACLs**: Additional layer (subnet-level)
4. **VPC Endpoints**: Access AWS services privately
5. **Separate subnets** cho different tiers (web, app, DB)
6. **Least privilege**: Chỉ mở ports cần thiết

### High Availability
1. **Multi-AZ deployment**: Subnets trong nhiều AZs
2. **NAT Gateway**: Deploy trong mỗi AZ
3. **Load Balancers**: Cross-AZ
4. **Route tables**: Separate cho public/private subnets

### Cost Optimization
1. **NAT Gateway**: Chỉ deploy khi cần
2. **VPC Endpoints**: Giảm NAT Gateway costs
3. **Right sizing**: Subnet sizes
4. **Reuse**: VPCs và subnets khi có thể

### Network Design
1. **CIDR planning**: Tránh overlap
2. **Subnet sizing**: Đủ cho future growth
3. **Route table organization**: Clear và maintainable
4. **Documentation**: Document network architecture

---

## Ví Dụ Thực Tế

### Case Study 1: Three-Tier Architecture

**Yêu cầu**:
- Web tier (public)
- Application tier (private)
- Database tier (private)
- High availability

**Kiến trúc**:
```
Internet
  ↓
Internet Gateway
  ↓
Public Subnets (2 AZs)
  - Web Servers (ALB)
  ↓
NAT Gateway (2 AZs)
  ↓
Private Subnets - App (2 AZs)
  - Application Servers
  ↓
Private Subnets - DB (2 AZs)
  - RDS Multi-AZ
```

**Cấu hình**:
- **VPC**: 10.0.0.0/16
- **Public Subnets**: 10.0.1.0/24, 10.0.2.0/24
- **Private App Subnets**: 10.0.11.0/24, 10.0.12.0/24
- **Private DB Subnets**: 10.0.21.0/24, 10.0.22.0/24
- **Route Tables**: 
  - Public: 0.0.0.0/0 → IGW
  - Private App: 0.0.0.0/0 → NAT Gateway
  - Private DB: Local only

### Case Study 2: Multi-VPC Architecture

**Yêu cầu**:
- Development VPC
- Production VPC
- Shared services VPC
- Connect tất cả

**Kiến trúc**:
```
Transit Gateway
  ├─ VPC Dev (10.0.0.0/16)
  ├─ VPC Prod (10.1.0.0/16)
  ├─ VPC Shared (10.2.0.0/16)
  └─ VPN → On-Premises
```

**Cấu hình**:
- **Transit Gateway**: Central hub
- **Route Tables**: 
  - Dev: Access Dev + Shared
  - Prod: Access Prod + Shared
  - Shared: Access all
- **Security**: Route table policies

### Case Study 3: Hybrid Cloud

**Yêu cầu**:
- On-premises data center
- AWS VPC
- Private connectivity
- Backup to S3

**Kiến trúc**:
```
On-Premises
  ↓
Direct Connect (Primary)
  ↓
Virtual Private Gateway
  ↓
VPC (10.0.0.0/16)
  ├─ Private Subnets
  │   └─ EC2 Instances
  └─ VPC Endpoint (S3)
      └─ S3 Bucket
```

**Cấu hình**:
- **Direct Connect**: 10 Gbps connection
- **VPN**: Backup connection
- **VPC Endpoint**: Access S3 privately
- **Route Tables**: Route on-premises traffic

---

## 📝 Tóm Tắt

### Key Points
1. **VPC** là isolated virtual network
2. **Subnets**: Public (IGW) vs Private (NAT)
3. **Security Groups**: Stateful, instance-level
4. **NACLs**: Stateless, subnet-level
5. **NAT Gateway**: Private subnet Internet access
6. **VPC Peering**: Connect 2 VPCs
7. **VPC Endpoints**: Private access to AWS services
8. **Transit Gateway**: Hub cho multiple VPCs

### Exam Tips
- **Security Groups** là stateful, chỉ có ALLOW
- **NACLs** là stateless, có ALLOW và DENY
- **NAT Gateway** cho private subnet Internet access
- **VPC Peering** là non-transitive
- **Gateway Endpoints** free (S3, DynamoDB)
- **Interface Endpoints** cost money (most services)
- **Transit Gateway** cho hub-and-spoke architecture
- **Default VPC** có Internet Gateway attached

---

**Chúc bạn học tốt! 🚀**

