# 03. DevOps & Deployment

## 🎯 Mục tiêu học tập
- Hiểu quy trình CI/CD và tự động hóa deployment
- Thành thạo Docker và containerization
- Nắm vững kiến thức cơ bản về Kubernetes
- Làm việc được với Cloud Providers (AWS, Azure, GCP)
- Áp dụng Infrastructure as Code (IaC)

---

## 1. CI/CD (Continuous Integration / Continuous Deployment)

### 1.1. Khái niệm
- **Continuous Integration (CI)**: Tự động build và test code mỗi khi developer commit.
- **Continuous Delivery**: Tự động deploy đến môi trường staging/test.
- **Continuous Deployment**: Tự động deploy thẳng đến production (không cần manual approval).

### 1.2. Lợi ích
- Phát hiện bug sớm.
- Giảm rủi ro khi release (release nhỏ, thường xuyên).
- Tăng tốc độ đưa sản phẩm ra thị trường.
- Chuẩn hóa quy trình deployment.

### 1.3. Pipeline cơ bản
```text
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│   Code   │ -> │  Build   │ -> │   Test   │ -> │  Deploy  │ -> │ Monitor  │
│  Commit  │    │  & Pack  │    │ (Unit/   │    │ (Staging │    │          │
│          │    │          │    │  Integ)  │    │  Prod)   │    │          │
└──────────┘    └──────────┘    └──────────┘    └──────────┘    └──────────┘
```

### 1.4. Công cụ phổ biến
| Công cụ | Loại | Ưu điểm | Nhược điểm |
|---------|------|---------|------------|
| **Jenkins** | Self-hosted | Linh hoạt, plugin phong phú, miễn phí. | Tốn công setup, maintain. |
| **GitHub Actions** | SaaS | Tích hợp sẵn GitHub, dễ dùng, free tier tốt. | Phụ thuộc GitHub, giới hạn phút chạy. |
| **GitLab CI** | SaaS/Self-hosted | Tích hợp toàn diện với GitLab, YAML config. | Learning curve nếu chưa quen GitLab. |
| **CircleCI** | SaaS | Nhanh, dễ cấu hình, hỗ trợ Docker tốt. | Đắt khi scale. |
| **Azure DevOps** | SaaS | Tích hợp ecosystem Microsoft, mạnh mẽ. | Phức tạp cho người mới. |

### 1.5. Ví dụ GitHub Actions
```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Run tests
      run: npm test
    
    - name: Build
      run: npm run build
    
    - name: Upload artifact
      uses: actions/upload-artifact@v3
      with:
        name: dist
        path: dist/

  deploy:
    needs: build-and-test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
    - name: Download artifact
      uses: actions/download-artifact@v3
      with:
        name: dist
    
    - name: Deploy to production
      run: |
        echo "Deploying to production..."
        # Thêm lệnh deploy thực tế (scp, kubectl apply, v.v.)
```

---

## 2. Docker & Containerization

### 2.1. Tại sao dùng Docker?
- **Consistency**: Chạy giống nhau trên mọi môi trường (Dev, Test, Prod).
- **Isolation**: Mỗi app chạy trong container riêng, không conflict dependencies.
- **Lightweight**: Nhẹ hơn VM, khởi động nhanh (giây thay vì phút).
- **Portability**: Dễ dàng di chuyển giữa các cloud providers.

### 2.2. Các khái niệm cốt lõi
- **Image**: Template chỉ đọc chứa code, runtime, libraries, dependencies.
- **Container**: Instance đang chạy của Image.
- **Dockerfile**: Script hướng dẫn cách build Image.
- **Docker Compose**: Tool để define và run multi-container applications.
- **Registry**: Nơi lưu trữ Images (Docker Hub, AWS ECR, Google GCR).

### 2.3. Dockerfile best practices
```dockerfile
# Sử dụng base image nhỏ nhất có thể
FROM node:18-alpine

# Set working directory
WORKDIR /app

# Copy package files trước để tận dụng cache layer
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production

# Copy source code
COPY . .

# Tạo non-root user để tăng security
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001
USER nodejs

# Expose port
EXPOSE 3000

# Command để chạy app
CMD ["node", "server.js"]
```

### 2.4. Docker Compose ví dụ
```yaml
version: '3.8'

services:
  web:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DB_HOST=db
    depends_on:
      - db
    restart: unless-stopped

  db:
    image: postgres:15-alpine
    volumes:
      - postgres_data:/var/lib/postgresql/data
    environment:
      - POSTGRES_USER=myuser
      - POSTGRES_PASSWORD=mypassword
      - POSTGRES_DB=mydb
    restart: unless-stopped

volumes:
  postgres_data:
```

### 2.5. Commands quan trọng
```bash
# Build image
docker build -t my-app:latest .

# Run container
docker run -d -p 3000:3000 --name my-app my-app:latest

# Xem logs
docker logs -f my-app

# Vào container để debug
docker exec -it my-app sh

# Dừng và xóa
docker stop my-app
docker rm my-app

# Cleanup
docker system prune -a  # Xóa tất cả unused images, containers, volumes
```

---

## 3. Kubernetes (K8s) Cơ bản

### 3.1. Tại sao cần Kubernetes?
- **Orchestration**: Quản lý hàng trăm/thousands containers.
- **Auto-scaling**: Tự động tăng/giảm số lượng pods dựa trên tải.
- **Self-healing**: Tự động restart failed containers, replace nodes.
- **Load balancing**: Phân phối traffic giữa các pods.
- **Rolling updates**: Update app không downtime.

### 3.2. Kiến trúc K8s
```text
┌─────────────────────────────────────────────┐
│           Control Plane                     │
│  ┌─────────┐  ┌─────────┐  ┌─────────────┐ │
│  │ API     │  │ Scheduler│  │ Controller  │ │
│  │ Server  │  │         │  │ Manager     │ │
│  └─────────┘  └─────────┘  └─────────────┘ │
│            ┌─────────────┐                 │
│            │   etcd      │                 │
│            └─────────────┘                 │
└─────────────────────────────────────────────┘
                      │
       ┌──────────────┼──────────────┐
       ▼              ▼              ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│ Worker Node │ │ Worker Node │ │ Worker Node │
│ ┌─────────┐ │ │ ┌─────────┐ │ │ ┌─────────┐ │
│ │ kubelet │ │ │ │ kubelet │ │ │ │ kubelet │ │
│ └─────────┘ │ │ └─────────┘ │ │ └─────────┘ │
│ ┌─────────┐ │ │ ┌─────────┐ │ │ ┌─────────┐ │
│ │ Pods    │ │ │ │ Pods    │ │ │ │ Pods    │ │
│ │ [App]   │ │ │ │ [App]   │ │ │ │ [App]   │ │
│ └─────────┘ │ │ └─────────┘ │ │ └─────────┘ │
└─────────────┘ └─────────────┘ └─────────────┘
```

### 3.3. Các đối tượng chính
- **Pod**: Đơn vị nhỏ nhất, chứa 1 hoặc nhiều containers chia sẻ network/storage.
- **Deployment**: Quản lý stateless applications, handling rolling updates.
- **Service**: Abstract để expose ứng dụng ra ngoài (ClusterIP, NodePort, LoadBalancer).
- **ConfigMap/Secret**: Lưu trữ configuration và sensitive data.
- **Ingress**: Quản lý external access (HTTP/HTTPS routing).
- **Namespace**: Phân chia cluster thành các virtual clusters.

### 3.4. Deployment Manifest ví dụ
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: my-app
        image: myregistry/my-app:latest
        ports:
        - containerPort: 3000
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: my-app-service
spec:
  selector:
    app: my-app
  ports:
    - protocol: TCP
      port: 80
      targetPort: 3000
  type: LoadBalancer
```

### 3.5. Commands quan trọng
```bash
# Xem pods
kubectl get pods

# Xem deployments
kubectl get deployments

# Logs
kubectl logs <pod-name>

# Exec vào pod
kubectl exec -it <pod-name> -- sh

# Apply manifest
kubectl apply -f deployment.yaml

# Scale
kubectl scale deployment my-app --replicas=5

# Rollback
kubectl rollout undo deployment/my-app
```

---

## 4. Cloud Providers

### 4.1. AWS (Amazon Web Services)
| Service | Category | Mô tả |
|---------|----------|-------|
| **EC2** | Compute | Virtual servers. |
| **Lambda** | Serverless | Run code without provisioning servers. |
| **S3** | Storage | Object storage. |
| **RDS** | Database | Managed relational databases. |
| **DynamoDB** | Database | Managed NoSQL database. |
| **EKS** | Container | Managed Kubernetes. |
| **ALB/NLB** | Networking | Load balancers. |
| **CloudWatch** | Monitoring | Monitoring & logging. |

### 4.2. Azure (Microsoft)
| Service | Category | Mô tả |
|---------|----------|-------|
| **Virtual Machines** | Compute | Virtual servers. |
| **Azure Functions** | Serverless | Event-driven serverless compute. |
| **Blob Storage** | Storage | Object storage. |
| **Azure SQL** | Database | Managed SQL database. |
| **Cosmos DB** | Database | Globally distributed NoSQL. |
| **AKS** | Container | Managed Kubernetes. |

### 4.3. Google Cloud Platform (GCP)
| Service | Category | Mô tả |
|---------|----------|-------|
| **Compute Engine** | Compute | Virtual servers. |
| **Cloud Functions** | Serverless | Event-driven serverless. |
| **Cloud Storage** | Storage | Object storage. |
| **Cloud SQL** | Database | Managed SQL. |
| **Firestore** | Database | NoSQL document database. |
| **GKE** | Container | Managed Kubernetes (originated by Google). |

### 4.4. Best Practices khi làm việc với Cloud
- **Use Managed Services**: Giảm overhead vận hành (RDS thay vì self-hosted DB).
- **Right-sizing**: Chọn instance phù hợp, tránh over-provisioning.
- **Auto-scaling**: Tự động điều chỉnh tài nguyên theo demand.
- **Multi-AZ/Region**: Deploy across multiple Availability Zones cho HA.
- **Cost Optimization**: Dùng Spot Instances, Reserved Instances, tắt resources không dùng.
- **Security**: IAM roles, Security Groups, VPC, Encryption at rest & in transit.

---

## 5. Infrastructure as Code (IaC)

### 5.1. Tại sao dùng IaC?
- **Version Control**: Infrastructure được quản lý như code (git).
- **Reproducibility**: Tạo lại môi trường giống hệt bất cứ lúc nào.
- **Automation**: Không cần click tay trên console.
- **Documentation**: Code là documentation.
- **Collaboration**: Team cùng review infrastructure changes qua PR.

### 5.2. Terraform (Popular choice)
```hcl
# provider.tf
provider "aws" {
  region = "us-east-1"
}

# vpc.tf
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
  
  tags = {
    Name = "main-vpc"
  }
}

# ec2.tf
resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"
  
  tags = {
    Name = "web-server"
  }
}

# s3.tf
resource "aws_s3_bucket" "assets" {
  bucket = "my-app-assets-bucket"
}
```

**Commands:**
```bash
terraform init      # Initialize providers
terraform plan      # Xem preview changes
terraform apply     # Apply changes
terraform destroy   # Xóa tất cả resources
```

### 5.3. Ansible (Configuration Management)
```yaml
# playbook.yml
- hosts: webservers
  become: yes
  tasks:
    - name: Install nginx
      apt:
        name: nginx
        state: present
    
    - name: Start nginx
      service:
        name: nginx
        state: started
        enabled: yes
    
    - name: Copy config file
      copy:
        src: nginx.conf
        dest: /etc/nginx/nginx.conf
      notify: Restart nginx
  
  handlers:
    - name: Restart nginx
      service:
        name: nginx
        state: restarted
```

---

## 6. Checklist đánh giá kỹ năng

- [ ] Thiết lập được CI/CD pipeline cơ bản (GitHub Actions/Jenkins).
- [ ] Viết được Dockerfile tối ưu, secure.
- [ ] Sử dụng Docker Compose để chạy multi-services locally.
- [ ] Hiểu kiến trúc Kubernetes và các đối tượng chính (Pod, Deployment, Service).
- [ ] Deploy được ứng dụng lên K8s cluster (minikube hoặc cloud).
- [ ] Làm việc được với ít nhất 1 Cloud Provider (AWS/Azure/GCP).
- [ ] Viết được Terraform script để provision infrastructure cơ bản.
- [ ] Hiểu và áp dụng được các best practices về security và cost optimization.
- [ ] Config được monitoring và alerting cơ bản.

---

## 7. Bài tập thực hành

### Level 1: Basic
- Dockerize một ứng dụng Node.js/Python đơn giản.
- Tạo GitHub Actions pipeline để build và test tự động.
- Chạy multi-services (app + database) bằng Docker Compose.

### Level 2: Intermediate
- Deploy ứng dụng lên AWS EC2 sử dụng Terraform.
- Setup Kubernetes cluster với minikube hoặc kind.
- Deploy ứng dụng lên K8s với Deployment và Service.
- Config Auto-scaling cho EC2 hoặc K8s HPA.

### Level 3: Advanced
- Xây dựng full CI/CD pipeline: Build -> Test -> Deploy to Staging -> Manual Approval -> Deploy to Prod.
- Implement Blue-Green hoặc Canary deployment strategy trên K8s.
- Setup monitoring stack: Prometheus + Grafana + AlertManager.
- Multi-region deployment với disaster recovery plan.

---

## 8. Tài nguyên học tập
- **Docs**: Docker Docs, Kubernetes Docs, Terraform Docs, AWS Docs.
- **Courses**: "Docker and Kubernetes: The Complete Guide" (Udemy), AWS Certified Solutions Architect.
- **Labs**: Katacoda (interactive scenarios), Play with Docker/Kubernetes.
- **Books**: "Kubernetes Up and Running", "Terraform: Up and Running".
- **Tools**: Minikube, Kind, Docker Desktop, AWS CLI, kubectl.
