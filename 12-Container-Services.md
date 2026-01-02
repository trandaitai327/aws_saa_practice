# 🐳 Container Services

## 📋 Mục Lục
1. [Container Overview](#container-overview)
2. [ECS (Elastic Container Service)](#ecs-elastic-container-service)
3. [EKS (Elastic Kubernetes Service)](#eks-elastic-kubernetes-service)
4. [Fargate](#fargate)
5. [Elastic Beanstalk](#elastic-beanstalk)
6. [ECR (Elastic Container Registry)](#ecr-elastic-container-registry)
7. [Best Practices](#best-practices)
8. [Ví Dụ Thực Tế](#ví-dụ-thực-tế)

---

## Container Overview

### Containers là gì?
**Containers** là lightweight, portable units chứa application và dependencies.

### Benefits
- **Consistency**: Same environment everywhere
- **Isolation**: Isolated từ host
- **Portability**: Run anywhere
- **Efficiency**: Share OS kernel
- **Scalability**: Easy to scale

### Docker
- **Container platform**: Most popular
- **Images**: Templates cho containers
- **Containers**: Running instances
- **Registry**: Store images (Docker Hub, ECR)

---

## ECS (Elastic Container Service)

### ECS Overview
**Amazon ECS** là fully managed container orchestration service.

### Key Concepts

#### Clusters
- **Group of resources**: EC2 instances hoặc Fargate
- **Region-specific**: Clusters trong regions
- **Use case**: Organize containers

#### Task Definitions
- **Blueprint**: Container configuration
- **Container definitions**: Image, CPU, memory, ports
- **Task role**: IAM role cho tasks
- **Use case**: Define containers

#### Tasks
- **Running containers**: Instances of task definitions
- **Task placement**: Where to run
- **Use case**: Run containers

#### Services
- **Maintain tasks**: Keep desired count
- **Load balancing**: Distribute traffic
- **Auto Scaling**: Scale tasks
- **Use case**: Long-running applications

### Launch Types

#### EC2 Launch Type
- **Manage EC2 instances**: You manage servers
- **More control**: Full control over instances
- **Cost**: Pay for EC2 instances
- **Use case**: Custom requirements

#### Fargate Launch Type
- **Serverless**: No servers to manage
- **Pay per task**: Pay for running tasks
- **Simpler**: Less management
- **Use case**: Simple deployments

### ECS Components

#### Container Agent
- **ECS Agent**: Runs on EC2 instances
- **Communicates**: With ECS service
- **Manages**: Containers on instance

#### Service Discovery
- **DNS-based**: Service discovery
- **Cloud Map**: AWS service discovery
- **Use case**: Service-to-service communication

### ECS Features
- **Auto Scaling**: Scale tasks based on metrics
- **Load Balancing**: ALB, NLB integration
- **IAM Roles**: Task roles cho permissions
- **Logging**: CloudWatch Logs integration
- **Networking**: VPC, security groups

---

## EKS (Elastic Kubernetes Service)

### EKS Overview
**Amazon EKS** là managed Kubernetes service.

### Key Concepts

#### Kubernetes
- **Container orchestration**: Open-source platform
- **Pods**: Smallest deployable units
- **Services**: Expose pods
- **Deployments**: Manage pods

#### EKS Clusters
- **Managed control plane**: AWS manages
- **Worker nodes**: EC2 instances hoặc Fargate
- **High availability**: Multi-AZ
- **Use case**: Kubernetes workloads

#### Node Groups
- **Group of nodes**: EC2 instances
- **Auto Scaling**: Scale nodes
- **Use case**: Manage worker nodes

### EKS Features
- **Kubernetes API**: Standard Kubernetes
- **High availability**: Multi-AZ control plane
- **Networking**: VPC CNI
- **IAM integration**: RBAC với IAM
- **Logging**: CloudWatch Logs

### EKS vs ECS

| Feature | EKS | ECS |
|---------|-----|-----|
| **Orchestration** | Kubernetes | AWS-native |
| **Complexity** | Higher | Lower |
| **Use Case** | Kubernetes workloads | AWS-native |
| **Management** | More control | Simpler |

---

## Fargate

### Fargate Overview
**AWS Fargate** là serverless compute engine cho containers.

### Key Features
- **Serverless**: No servers to manage
- **Pay per task**: Pay for running tasks
- **Auto-scaling**: Automatic scaling
- **Security**: Isolated tasks

### Fargate với ECS
- **Launch type**: Fargate launch type
- **Task definitions**: Define containers
- **Services**: Maintain tasks
- **Use case**: Serverless containers

### Fargate với EKS
- **Fargate profiles**: Run pods on Fargate
- **No node management**: Fully managed
- **Use case**: Serverless Kubernetes

### Fargate Pricing
- **vCPU**: Per vCPU-hour
- **Memory**: Per GB-hour
- **No idle costs**: Pay only when running

### Fargate vs EC2

| Feature | Fargate | EC2 |
|---------|---------|-----|
| **Management** | Serverless | Manual |
| **Cost** | Pay per task | Pay for instances |
| **Scaling** | Automatic | Manual |
| **Use Case** | Simple | Custom |

---

## Elastic Beanstalk

### Elastic Beanstalk Overview
**AWS Elastic Beanstalk** là Platform-as-a-Service (PaaS) để deploy applications.

### Key Features
- **Easy deployment**: Deploy code, not infrastructure
- **Auto-scaling**: Automatic scaling
- **Load balancing**: Automatic load balancing
- **Health monitoring**: CloudWatch integration

### Supported Platforms
- **Java**: Java applications
- **.NET**: .NET applications
- **Node.js**: Node.js applications
- **Python**: Python applications
- **Docker**: Containerized applications
- **Go, PHP, Ruby**: Other platforms

### Elastic Beanstalk Components

#### Application
- **Container**: Applications và versions
- **Use case**: Organize applications

#### Environment
- **Running application**: Application instance
- **Configuration**: Environment settings
- **Use case**: Deploy applications

#### Application Version
- **Deployable code**: Application code
- **S3 storage**: Store versions
- **Use case**: Version control

### Elastic Beanstalk Features
- **Auto-scaling**: Scale based on metrics
- **Load balancing**: ALB integration
- **Health monitoring**: CloudWatch
- **Rolling updates**: Zero-downtime updates
- **Configuration**: Environment variables

### Elastic Beanstalk vs ECS

| Feature | Elastic Beanstalk | ECS |
|---------|------------------|-----|
| **Complexity** | Simple | More complex |
| **Control** | Less control | More control |
| **Use Case** | Simple apps | Complex apps |
| **Platform** | PaaS | Container orchestration |

---

## ECR (Elastic Container Registry)

### ECR Overview
**Amazon ECR** là fully managed Docker container registry.

### Key Features
- **Docker images**: Store container images
- **Private registry**: Secure storage
- **Integration**: ECS, EKS integration
- **Lifecycle policies**: Auto-cleanup old images

### ECR Components

#### Repositories
- **Image storage**: Store Docker images
- **Private**: Private by default
- **Use case**: Store images

#### Images
- **Container images**: Docker images
- **Tags**: Version tags
- **Use case**: Deploy containers

### ECR Features
- **Image scanning**: Security scanning
- **Lifecycle policies**: Auto-delete old images
- **Encryption**: KMS encryption
- **IAM**: Fine-grained access control

### ECR Workflow
```
1. Build Docker image
2. Tag image
3. Push to ECR
4. ECS/EKS pull from ECR
5. Deploy containers
```

---

## Best Practices

### Container Best Practices
1. **Right image size**: Minimize image size
2. **Multi-stage builds**: Reduce image size
3. **Security scanning**: Scan images
4. **Tags**: Use semantic versioning
5. **Lifecycle policies**: Auto-cleanup

### ECS Best Practices
1. **Fargate**: Cho simple deployments
2. **EC2**: Cho custom requirements
3. **Auto Scaling**: Scale based on demand
4. **Load Balancing**: Distribute traffic
5. **Task placement**: Optimize placement

### EKS Best Practices
1. **Node groups**: Organize nodes
2. **Auto Scaling**: Scale nodes
3. **Networking**: VPC CNI
4. **Security**: RBAC, IAM
5. **Monitoring**: CloudWatch, Prometheus

### Cost Optimization
1. **Fargate**: Pay per task (no idle costs)
2. **EC2**: Reserved Instances cho predictable workloads
3. **Right-sizing**: Right CPU/memory
4. **Auto Scaling**: Scale down khi không cần
5. **Spot Instances**: Cho flexible workloads

---

## Ví Dụ Thực Tế

### Case Study 1: Web Application với ECS Fargate

**Yêu cầu**:
- Containerized web application
- Auto-scaling
- Load balancing
- Simple management

**Kiến trúc**:
```
Application Load Balancer
  ↓
ECS Service (Fargate)
  ├─ Task 1 (Container)
  ├─ Task 2 (Container)
  └─ Task 3 (Container)
  ↓
Auto Scaling: Scale based on CPU
  ↓
ECR: Store Docker images
```

**Cấu hình**:
- **Launch Type**: Fargate
- **Task Definition**: Web app container
- **Service**: Maintain 3 tasks
- **Auto Scaling**: CPU > 70% → Scale out
- **Load Balancer**: ALB
- **Registry**: ECR

### Case Study 2: Microservices với EKS

**Yêu cầu**:
- Multiple microservices
- Kubernetes orchestration
- Service discovery
- High availability

**Kiến trúc**:
```
EKS Cluster
  ├─ Node Group 1 (EC2)
  │   ├─ Service A (Pods)
  │   └─ Service B (Pods)
  └─ Node Group 2 (EC2)
      ├─ Service C (Pods)
      └─ Service D (Pods)
  ↓
Service Discovery: Cloud Map
  ↓
Load Balancing: ALB Ingress Controller
```

**Cấu hình**:
- **EKS Cluster**: Managed Kubernetes
- **Node Groups**: Auto-scaling EC2 instances
- **Services**: Kubernetes services
- **Service Discovery**: Cloud Map
- **Networking**: VPC CNI

### Case Study 3: Simple Application với Elastic Beanstalk

**Yêu cầu**:
- Simple web application
- Easy deployment
- Auto-scaling
- Minimal management

**Kiến trúc**:
```
Elastic Beanstalk Environment
  ├─ Application Load Balancer
  ├─ Auto Scaling Group
  │   ├─ EC2 Instance 1
  │   ├─ EC2 Instance 2
  │   └─ EC2 Instance 3
  └─ Application Code
```

**Cấu hình**:
- **Platform**: Node.js
- **Environment**: Production
- **Auto Scaling**: CPU-based
- **Load Balancing**: ALB
- **Deployment**: Rolling updates

---

## 📝 Tóm Tắt

### Key Points
1. **ECS**: AWS-native container orchestration
2. **EKS**: Managed Kubernetes
3. **Fargate**: Serverless containers
4. **Elastic Beanstalk**: PaaS cho applications
5. **ECR**: Container registry
6. **Launch Types**: EC2 vs Fargate
7. **Services**: Long-running applications
8. **Tasks**: One-time executions

### Exam Tips
- **ECS Fargate**: Serverless, pay per task
- **ECS EC2**: More control, manage instances
- **EKS**: Kubernetes orchestration
- **Elastic Beanstalk**: PaaS, easy deployment
- **ECR**: Private Docker registry
- **Task Definitions**: Container blueprints
- **Services**: Maintain desired count
- **Auto Scaling**: Scale tasks/nodes

---

**Chúc bạn học tốt! 🚀**

