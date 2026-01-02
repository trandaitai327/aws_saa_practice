# 🌍 CloudFront và CDN

## 📋 Mục Lục
1. [CloudFront Overview](#cloudfront-overview)
2. [CloudFront Features](#cloudfront-features)
3. [CloudFront Distributions](#cloudfront-distributions)
4. [CloudFront Behaviors](#cloudfront-behaviors)
5. [CloudFront Security](#cloudfront-security)
6. [CloudFront Pricing](#cloudfront-pricing)
7. [S3 Transfer Acceleration](#s3-transfer-acceleration)
8. [Best Practices](#best-practices)
9. [Ví Dụ Thực Tế](#ví-dụ-thực-tế)

---

## CloudFront Overview

### CloudFront là gì?
**Amazon CloudFront** là Content Delivery Network (CDN) service để deliver content globally với low latency và high transfer speeds.

### Key Concepts
- **Edge Locations**: Data centers globally (200+ locations)
- **Origin**: Source của content (S3, EC2, ALB, etc.)
- **Distribution**: CloudFront configuration
- **Cache**: Store content tại edge locations

### Benefits
- **Low latency**: Content gần users
- **High performance**: Fast content delivery
- **Cost reduction**: Reduce origin load
- **Global reach**: 200+ edge locations
- **DDoS protection**: AWS Shield Standard

---

## CloudFront Features

### 1. Content Delivery
- **Static content**: HTML, CSS, JavaScript, images
- **Dynamic content**: API responses, personalized content
- **Streaming**: Video streaming (VOD, live)
- **File downloads**: Large files

### 2. Edge Locations
- **200+ locations** globally
- **Cache content** tại edge
- **Reduce latency**: Content gần users
- **Reduce origin load**: Fewer requests to origin

### 3. Origin Types
- **S3 Bucket**: Static websites, files
- **EC2 Instance**: Custom origin
- **Application Load Balancer**: Dynamic content
- **MediaStore Container**: Media files
- **Custom Origin**: Any HTTP server

### 4. SSL/TLS
- **HTTPS**: Encrypted delivery
- **Custom SSL certificates**: ACM certificates
- **SNI**: Server Name Indication
- **Dedicated IP**: For legacy clients

---

## CloudFront Distributions

### Distribution Types

#### Web Distribution
- **HTTP/HTTPS** content
- **Static và dynamic** content
- **Use case**: Websites, APIs, files

#### RTMP Distribution
- **Adobe RTMP** streaming
- **Legacy**: Không còn recommended
- **Use case**: Legacy streaming (deprecated)

### Distribution Configuration

#### Origin
- **Origin Domain**: S3 bucket, ALB, custom domain
- **Origin Path**: Path prefix
- **Origin ID**: Unique identifier

#### Default Cache Behavior
- **Path Pattern**: `*` (all paths)
- **Viewer Protocol Policy**: HTTP/HTTPS
- **Allowed HTTP Methods**: GET, HEAD, OPTIONS, etc.
- **Cache Policy**: Caching behavior
- **Origin Request Policy**: Forward headers, cookies, query strings

#### Additional Behaviors
- **Path-based**: Different behavior cho different paths
- **Ví dụ**: `/api/*` → No cache, `/static/*` → Cache

---

## CloudFront Behaviors

### Cache Behaviors
- **Path Pattern**: Match paths
- **Origin**: Which origin to use
- **Viewer Protocol Policy**: HTTP/HTTPS
- **Cache Policy**: Caching rules
- **Origin Request Policy**: What to forward

### Cache Policies

#### CachingOptimized
- **Cache everything**: Static content
- **Long TTL**: Maximize cache hits
- **Use case**: Static websites, images

#### CachingDisabled
- **No caching**: Dynamic content
- **Always fetch from origin**
- **Use case**: APIs, personalized content

#### Elemental-MediaPackage
- **Media streaming**: Video content
- **Optimized for streaming**
- **Use case**: Video delivery

### Origin Request Policies

#### AllViewer
- **Forward all**: Headers, cookies, query strings
- **Use case**: Dynamic content

#### CORS-S3Origin
- **CORS headers**: Cross-origin requests
- **Use case**: S3 with CORS

#### UserAgentRefererHeaders
- **User-Agent, Referer**: Browser information
- **Use case**: Analytics, personalization

---

## CloudFront Security

### 1. Signed URLs và Signed Cookies
- **Restrict access**: Control who can access content
- **Time-limited**: Expire after time
- **IP restrictions**: Limit by IP address
- **Use case**: Private content, paid content

**Signed URL Example**:
```
https://d111111abcdef8.cloudfront.net/video.mp4
  ?Expires=1609459200
  &Signature=...
  &Key-Pair-Id=APKA...
```

### 2. Origin Access Identity (OAI) / Origin Access Control (OAC)
- **Restrict S3 access**: Chỉ CloudFront có thể access
- **OAC**: Newer (recommended)
- **OAI**: Legacy
- **Use case**: Private S3 buckets

**Setup**:
```
1. Create OAC
2. Attach to CloudFront distribution
3. Update S3 bucket policy (allow OAC only)
```

### 3. Field-Level Encryption
- **Encrypt sensitive fields**: Credit cards, PII
- **End-to-end encryption**: Client → CloudFront → Origin
- **Use case**: Payment processing, sensitive data

### 4. AWS WAF Integration
- **Web Application Firewall**: Protect against attacks
- **Rules**: SQL injection, XSS, rate limiting
- **Use case**: Security, DDoS protection

### 5. Geo-Restrictions
- **Allow/Block countries**: Geo-blocking
- **Whitelist**: Allow specific countries
- **Blacklist**: Block specific countries
- **Use case**: Content licensing, compliance

---

## CloudFront Pricing

### Data Transfer
- **Out to Internet**: Per GB
- **Regional pricing**: Different prices per region
- **Free tier**: 1 TB/month (first 12 months)

### Requests
- **HTTP/HTTPS requests**: Per 10,000 requests
- **Invalidation requests**: Per path (first 1,000 free/month)

### Features
- **Real-time logs**: Additional cost
- **Custom SSL certificates**: Free (ACM)
- **Dedicated IP**: Additional cost

### Cost Optimization
1. **Cache hit ratio**: Maximize cache hits
2. **Compression**: Enable compression
3. **Right TTL**: Balance freshness và cache hits
4. **Regional pricing**: Choose cheaper regions

---

## S3 Transfer Acceleration

### Transfer Acceleration Overview
**S3 Transfer Acceleration** sử dụng CloudFront Edge Locations để accelerate uploads đến S3.

### How It Works
```
Client (Vietnam)
  → CloudFront Edge (Singapore)
  → Optimized AWS Backbone
  → S3 Bucket (US East)
```

### Benefits
- **Faster uploads**: Optimized path
- **Global**: Works từ anywhere
- **Simple**: Chỉ cần enable

### Use Cases
- **Upload large files**: From remote locations
- **Global uploads**: Multiple locations
- **Backup**: Remote backups

### Enable
- **Enable** ở bucket level
- **URL format**: `bucket-name.s3-accelerate.amazonaws.com`
- **Cost**: Additional fee per GB

### Transfer Acceleration vs CloudFront

| Feature | Transfer Acceleration | CloudFront |
|---------|---------------------|------------|
| **Purpose** | Upload to S3 | Deliver content |
| **Direction** | Upload only | Download |
| **Use Case** | File uploads | Content delivery |

---

## Best Practices

### Performance
1. **Cache static content**: Maximize cache hits
2. **Compression**: Enable compression
3. **Right TTL**: Balance freshness
4. **Multiple origins**: Different origins cho different content
5. **HTTP/2**: Enable HTTP/2

### Security
1. **HTTPS**: Always use HTTPS
2. **Signed URLs**: Cho private content
3. **OAC**: Restrict S3 access
4. **WAF**: Protect against attacks
5. **Geo-restrictions**: Compliance

### Cost Optimization
1. **Cache hit ratio**: Maximize cache hits
2. **Regional pricing**: Choose cheaper regions
3. **Compression**: Reduce data transfer
4. **Right TTL**: Balance freshness và cost

### Monitoring
1. **CloudWatch**: Metrics và alarms
2. **Real-time logs**: Debug issues
3. **Cache statistics**: Monitor cache performance
4. **Origin metrics**: Monitor origin load

---

## Ví Dụ Thực Tế

### Case Study 1: Static Website

**Yêu cầu**:
- Global website
- Fast loading
- Cost-effective
- Secure

**Kiến trúc**:
```
Users
  ↓
CloudFront Distribution
  ↓
S3 Bucket (Origin)
  ├─ index.html
  ├─ CSS, JavaScript
  └─ Images
```

**Cấu hình**:
- **Origin**: S3 bucket (static website)
- **Cache Policy**: CachingOptimized
- **TTL**: 1 day (default)
- **HTTPS**: Enabled
- **Compression**: Enabled
- **OAC**: Restrict S3 access

### Case Study 2: API với Dynamic Content

**Yêu cầu**:
- REST API
- Low latency globally
- Dynamic content
- Authentication

**Kiến trúc**:
```
Users
  ↓
CloudFront Distribution
  ├─ /api/* → No Cache → ALB → Lambda
  └─ /static/* → Cache → S3
```

**Cấu hình**:
- **Origin**: Application Load Balancer
- **Behaviors**:
  - `/api/*`: CachingDisabled, forward all headers
  - `/static/*`: CachingOptimized
- **WAF**: Rate limiting, security rules
- **Signed URLs**: Cho private APIs

### Case Study 3: Video Streaming

**Yêu cầu**:
- Video on demand
- Global delivery
- Adaptive bitrate
- Secure

**Kiến trúc**:
```
Users
  ↓
CloudFront Distribution
  ↓
MediaPackage Origin
  ├─ HLS streams
  └─ DASH streams
```

**Cấu hình**:
- **Origin**: MediaPackage
- **Cache Policy**: Elemental-MediaPackage
- **Signed URLs**: Time-limited access
- **Geo-restrictions**: Content licensing
- **Compression**: Enabled

---

## 📝 Tóm Tắt

### Key Points
1. **CloudFront**: Global CDN, 200+ edge locations
2. **Origins**: S3, ALB, EC2, custom
3. **Behaviors**: Path-based routing, caching
4. **Cache Policies**: Control caching behavior
5. **Security**: Signed URLs, OAC, WAF, geo-restrictions
6. **Transfer Acceleration**: Accelerate S3 uploads
7. **Pricing**: Data transfer + requests

### Exam Tips
- **CloudFront**: CDN, global delivery
- **Edge Locations**: 200+ locations
- **OAC**: Restrict S3 access (newer, recommended)
- **Signed URLs**: Private content, time-limited
- **Cache Policies**: CachingOptimized (static), CachingDisabled (dynamic)
- **Transfer Acceleration**: Upload to S3 via CloudFront
- **WAF**: Protect against attacks
- **Geo-restrictions**: Allow/block countries

---

**Chúc bạn học tốt! 🚀**

