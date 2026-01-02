# 🌐 Route 53 và DNS

## 📋 Mục Lục
1. [Route 53 Overview](#route-53-overview)
2. [DNS Concepts](#dns-concepts)
3. [Route 53 Record Types](#route-53-record-types)
4. [Route 53 Routing Policies](#route-53-routing-policies)
5. [Route 53 Health Checks](#route-53-health-checks)
6. [Route 53 Features](#route-53-features)
7. [Best Practices](#best-practices)
8. [Ví Dụ Thực Tế](#ví-dụ-thực-tế)

---

## Route 53 Overview

### Route 53 là gì?
**Amazon Route 53** là highly available và scalable Domain Name System (DNS) web service.

### Key Features
- **DNS service**: Translate domain names to IP addresses
- **Domain registration**: Register domains
- **Health checks**: Monitor endpoints
- **Traffic routing**: Route traffic based on policies
- **High availability**: 100% SLA

### Use Cases
- **DNS resolution**: Domain → IP
- **Load balancing**: Distribute traffic
- **Failover**: Automatic failover
- **Geolocation routing**: Route based on location
- **Domain registration**: Buy domains

---

## DNS Concepts

### DNS Hierarchy
```
Root (.)
  ↓
.com
  ↓
example.com
  ↓
www.example.com
```

### DNS Record Types

#### A Record
- **IPv4 address**: `example.com → 192.0.2.1`
- **Use case**: Point domain to IPv4

#### AAAA Record
- **IPv6 address**: `example.com → 2001:0db8::1`
- **Use case**: Point domain to IPv6

#### CNAME Record
- **Canonical name**: `www.example.com → example.com`
- **Use case**: Alias to another domain
- **Cannot use**: Root domain (apex domain)

#### MX Record
- **Mail exchange**: `example.com → mail.example.com`
- **Priority**: Lower number = higher priority
- **Use case**: Email routing

#### TXT Record
- **Text data**: SPF, DKIM, verification
- **Use case**: Email authentication, domain verification

#### NS Record
- **Name servers**: Authoritative name servers
- **Use case**: Delegate subdomain

#### SOA Record
- **Start of Authority**: Zone information
- **Use case**: Zone metadata

### DNS Resolution Process
```
1. User types: www.example.com
2. Query local DNS cache
3. Query root DNS servers
4. Query .com DNS servers
5. Query example.com DNS servers
6. Return IP address
7. Browser connects to IP
```

---

## Route 53 Record Types

### Standard Records
- **A/AAAA**: IPv4/IPv6 addresses
- **CNAME**: Alias to another domain
- **MX**: Mail exchange
- **TXT**: Text records
- **NS**: Name servers
- **PTR**: Reverse DNS
- **SRV**: Service records

### Alias Records
- **AWS-specific**: Route 53 feature
- **Point to AWS resources**: ALB, CloudFront, S3, etc.
- **Free**: No charge for queries
- **Native health checks**: Automatic health checking
- **Use case**: Point to AWS resources

**Alias vs CNAME**:
- **Alias**: Can use for root domain, free, health checks
- **CNAME**: Cannot use for root domain, charged, no health checks

---

## Route 53 Routing Policies

### 1. Simple Routing
- **Single record**: One value
- **No health checks**: Always return value
- **Use case**: Single resource

**Example**:
```
www.example.com → 192.0.2.1
```

### 2. Weighted Routing
- **Distribute traffic**: Based on weights
- **Weights**: 0-255
- **Use case**: A/B testing, gradual migration

**Example**:
```
www.example.com
  - 70% → 192.0.2.1 (Weight: 70)
  - 30% → 192.0.2.2 (Weight: 30)
```

### 3. Latency-Based Routing
- **Route based on latency**: Lowest latency
- **Latency measurements**: From Route 53 to regions
- **Use case**: Global applications, low latency

**Example**:
```
api.example.com
  - US East → 192.0.2.1 (Lowest latency from US)
  - EU West → 192.0.2.2 (Lowest latency from EU)
  - AP Southeast → 192.0.2.3 (Lowest latency from Asia)
```

### 4. Failover Routing
- **Active-Passive**: Primary và secondary
- **Health checks**: Monitor primary
- **Automatic failover**: Switch to secondary if primary fails
- **Use case**: Disaster recovery, high availability

**Example**:
```
www.example.com
  - Primary: 192.0.2.1 (Health check enabled)
  - Secondary: 192.0.2.2 (Failover)
```

### 5. Geolocation Routing
- **Route based on location**: User's geographic location
- **Continents/Countries**: Route to specific locations
- **Default**: Catch-all for other locations
- **Use case**: Content localization, compliance

**Example**:
```
www.example.com
  - US → 192.0.2.1
  - EU → 192.0.2.2
  - Asia → 192.0.2.3
  - Default → 192.0.2.4
```

### 6. Geoproximity Routing
- **Route based on proximity**: Geographic proximity
- **Bias**: Adjust traffic distribution
- **Use case**: Route to nearest resources

### 7. Multivalue Answer Routing
- **Multiple healthy records**: Return multiple IPs
- **Health checks**: Only return healthy records
- **Random selection**: Client picks one
- **Use case**: Simple load balancing, high availability

**Example**:
```
www.example.com
  - 192.0.2.1 (Healthy)
  - 192.0.2.2 (Healthy)
  - 192.0.2.3 (Unhealthy) → Not returned
```

---

## Route 53 Health Checks

### Health Check Overview
**Health Checks** monitor endpoints và automatically route traffic away from unhealthy endpoints.

### Health Check Types

#### 1. Endpoint Health Checks
- **Monitor endpoints**: HTTP, HTTPS, TCP
- **Interval**: 30 seconds (standard), 10 seconds (fast)
- **Failure threshold**: Number of failures before unhealthy
- **Use case**: Monitor application endpoints

#### 2. CloudWatch Alarm Health Checks
- **Monitor CloudWatch alarms**: Use existing alarms
- **Integration**: CloudWatch metrics
- **Use case**: Monitor application metrics

#### 3. Calculated Health Checks
- **Combine multiple health checks**: AND/OR logic
- **Child health checks**: Multiple checks
- **Use case**: Complex health monitoring

### Health Check Configuration
- **Protocol**: HTTP, HTTPS, TCP
- **Path**: Health check path (e.g., `/health`)
- **Port**: Health check port
- **Interval**: 30s (standard), 10s (fast)
- **Failure threshold**: 3 (default)
- **Request string**: Custom request

### Health Check Status
- **Healthy**: Endpoint responding
- **Unhealthy**: Endpoint not responding
- **Unknown**: Health check not configured

---

## Route 53 Features

### 1. Domain Registration
- **Register domains**: Buy domains through Route 53
- **Auto-renew**: Automatic renewal
- **Privacy protection**: Hide contact information
- **Use case**: New domains, domain management

### 2. Hosted Zones
- **DNS zone**: Collection of records
- **Public hosted zone**: Internet-accessible
- **Private hosted zone**: VPC-only
- **Use case**: DNS management

### 3. Private Hosted Zones
- **VPC-only**: Resolve within VPC
- **Multiple VPCs**: Associate với multiple VPCs
- **Use case**: Internal services, private DNS

**Example**:
```
VPC: 10.0.0.0/16
Private Zone: internal.example.com
  - db.internal.example.com → 10.0.1.100
  - api.internal.example.com → 10.0.2.50
```

### 4. Traffic Flow
- **Visual editor**: Create routing policies
- **Complex routing**: Multiple policies
- **Use case**: Complex routing scenarios

### 5. Resolver
- **DNS resolver**: Resolve DNS queries
- **Inbound endpoints**: Resolve from on-premises
- **Outbound endpoints**: Resolve to on-premises
- **Use case**: Hybrid DNS

### 6. DNSSEC
- **DNS Security Extensions**: Sign DNS records
- **Prevent spoofing**: Authenticate DNS responses
- **Use case**: Security, compliance

---

## Best Practices

### DNS Best Practices
1. **Use Alias records**: Cho AWS resources (free, health checks)
2. **Health checks**: Monitor endpoints
3. **TTL**: Balance freshness và performance
4. **Multiple records**: High availability
5. **Private hosted zones**: Internal DNS

### High Availability
1. **Failover routing**: Active-passive setup
2. **Health checks**: Monitor endpoints
3. **Multiple regions**: Deploy in multiple regions
4. **Weighted routing**: Distribute traffic

### Security
1. **DNSSEC**: Sign DNS records
2. **Private hosted zones**: Internal DNS
3. **Access control**: IAM policies
4. **Monitoring**: CloudWatch alarms

### Cost Optimization
1. **Alias records**: Free queries
2. **Health checks**: Only when needed
3. **TTL**: Longer TTL = fewer queries
4. **Traffic Flow**: Simplify routing

---

## Ví Dụ Thực Tế

### Case Study 1: Multi-Region Application

**Yêu cầu**:
- Global application
- Low latency
- High availability
- Automatic failover

**Kiến trúc**:
```
Route 53 (Latency-Based Routing)
  ├─ US East → ALB (us-east-1)
  ├─ EU West → ALB (eu-west-1)
  └─ AP Southeast → ALB (ap-southeast-1)
```

**Cấu hình**:
- **Routing Policy**: Latency-based
- **Health Checks**: Enabled cho mỗi region
- **Failover**: Automatic nếu region fails
- **TTL**: 60 seconds

### Case Study 2: Blue/Green Deployment

**Yêu cầu**:
- Zero-downtime deployment
- Gradual migration
- Rollback capability

**Kiến trúc**:
```
Route 53 (Weighted Routing)
  ├─ Blue (90%) → Old Version
  └─ Green (10%) → New Version
```

**Cấu hình**:
- **Routing Policy**: Weighted
- **Weights**: 
  - Blue: 90 (gradually decrease)
  - Green: 10 (gradually increase)
- **Health Checks**: Monitor both versions
- **Migration**: Gradually shift weights

### Case Study 3: Disaster Recovery

**Yêu cầu**:
- Primary và secondary sites
- Automatic failover
- Health monitoring

**Kiến trúc**:
```
Route 53 (Failover Routing)
  ├─ Primary: us-east-1 (Health check enabled)
  └─ Secondary: us-west-2 (Failover)
```

**Cấu hình**:
- **Routing Policy**: Failover
- **Primary**: Active site với health check
- **Secondary**: Passive site (failover)
- **Health Check**: Monitor primary
- **Failover**: Automatic nếu primary fails

### Case Study 4: Content Localization

**Yêu cầu**:
- Different content per region
- Compliance requirements
- Geolocation routing

**Kiến trúc**:
```
Route 53 (Geolocation Routing)
  ├─ US → US Content (ALB)
  ├─ EU → EU Content (ALB)
  ├─ Asia → Asia Content (ALB)
  └─ Default → Global Content (ALB)
```

**Cấu hình**:
- **Routing Policy**: Geolocation
- **Continents/Countries**: Route to specific content
- **Default**: Catch-all
- **Health Checks**: Monitor all endpoints

---

## 📝 Tóm Tắt

### Key Points
1. **Route 53**: DNS service, domain registration
2. **Record Types**: A, AAAA, CNAME, MX, TXT, Alias
3. **Routing Policies**: Simple, Weighted, Latency, Failover, Geolocation, Multivalue
4. **Health Checks**: Monitor endpoints, automatic failover
5. **Alias Records**: Point to AWS resources (free, health checks)
6. **Private Hosted Zones**: VPC-only DNS
7. **Domain Registration**: Buy domains

### Exam Tips
- **Alias records**: Free, can use for root domain, health checks
- **CNAME**: Cannot use for root domain, charged
- **Failover routing**: Active-passive với health checks
- **Latency-based**: Route to lowest latency
- **Geolocation**: Route based on user location
- **Health checks**: Monitor endpoints, automatic failover
- **Private hosted zones**: VPC-only DNS
- **TTL**: Balance freshness và performance

---

**Chúc bạn học tốt! 🚀**

