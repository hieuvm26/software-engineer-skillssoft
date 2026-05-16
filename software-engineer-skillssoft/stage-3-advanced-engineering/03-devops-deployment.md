# 03. DevOps & Deployment

## 🎯 Mục tiêu
Xóa nhòa ranh giới giữa Development (Dev) và Operations (Ops). Tự động hóa quy trình xây dựng, kiểm thử và triển khai phần mềm để đưa sản phẩm đến tay người dùng nhanh chóng, an toàn và liên tục.

---

## 1. CI/CD (Continuous Integration & Continuous Deployment)

### 1.1. Khái niệm
*   **Continuous Integration (CI):** Tự động hóa việc gộp code từ nhiều developer vào repository chung, sau đó tự động build và chạy test.
    *   *Mục đích:* Phát hiện lỗi sớm (Early detection).
*   **Continuous Delivery/Deployment (CD):** Tự động hóa việc triển khai code đã pass test lên môi trường Staging/Production.
    *   *Delivery:* Cần người bấm duyệt để deploy.
    *   *Deployment:* Tự động hoàn toàn (Zero-touch).

### 1.2. Pipeline cơ bản
Một pipeline chuẩn thường gồm các bước:
1.  **Checkout:** Lấy code từ Git.
2.  **Install Dependencies:** `npm install`, `pip install`, `mvn dependency:resolve`.
3.  **Build/Lint:** Biên dịch code, kiểm tra style code.
4.  **Test:** Chạy Unit Test, Integration Test.
5.  **Build Artifact/Image:** Tạo Docker image hoặc file binary.
6.  **Push:** Đẩy image lên Registry (Docker Hub, ECR).
7.  **Deploy:** Cập nhật server production (K8s, EC2, Lambda).

### 1.3. Công cụ phổ biến
*   **GitHub Actions:** Tích hợp sẵn trong GitHub, dễ dùng, miễn phí cho repo public.
*   **GitLab CI:** Mạnh mẽ, cấu hình bằng `.gitlab-ci.yml`.
*   **Jenkins:** "Lão làng", cực kỳ linh hoạt với plugins, nhưng khó setup và bảo trì.
*   **CircleCI / Travis CI:** Các giải pháp cloud-native phổ biến.

---

## 2. Containerization (Docker)

### 2.1. Tại sao cần Docker?
Giải quyết vấn đề "It works on my machine". Đóng gói ứng dụng cùng với mọi thứ nó cần (thư viện, config, runtime) vào một "Container" chạy đồng nhất trên mọi môi trường.

### 2.2. Các khái niệm cốt lõi
*   **Dockerfile:** File văn bản chứa hướng dẫn để build image (FROM, RUN, COPY, CMD).
*   **Image:** Bản mẫu chỉ đọc (read-only template), giống như file cài đặt (.iso).
*   **Container:** Instance đang chạy của Image, có thể start/stop/delete.
*   **Volume:** Lưu trữ dữ liệu bền vững (persistent data) ngoài container.
*   **Network:** Kết nối các container với nhau hoặc với bên ngoài.

### 2.3. Best Practices khi viết Dockerfile
*   **Sử dụng Base Image nhỏ:** Dùng `alpine` thay vì `ubuntu` để giảm kích thước.
*   **Multi-stage builds:** Chỉ copy artifact cuối cùng vào image production, loại bỏ source code và công cụ build để giảm size và tăng bảo mật.
*   **Cache Layer:** Sắp xếp lệnh hợp lý (copy `package.json` trước khi `npm install`) để tận dụng cache.
*   **Không chạy root:** Tạo user riêng để chạy app trong container.

**Ví dụ Multi-stage build (Node.js):**
```dockerfile
# Stage 1: Build
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: Production
FROM node:18-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
USER node
CMD ["node", "dist/main.js"]
```

---

## 3. Orchestration (Kubernetes - K8s)

Khi có hàng trăm container, quản lý thủ công là bất khả thi. Kubernetes tự động hóa việc triển khai, mở rộng và quản lý container.

### 3.1. Kiến trúc cơ bản
*   **Cluster:** Tập hợp các máy (Nodes).
*   **Master Node:** Bộ não, điều khiển cluster (API Server, Scheduler, Controller Manager).
*   **Worker Node:** Nơi chạy ứng dụng thực tế.
*   **Pod:** Đơn vị nhỏ nhất trong K8s, chứa một hoặc nhiều container chia sẻ network/storage.

### 3.2. Các đối tượng quan trọng
*   **Deployment:** Quản lý vòng đời của Pods (scaling, updating, rollback). Đảm bảo số lượng replica mong muốn luôn chạy.
*   **Service:** Cung cấp địa chỉ IP/DNS ổn định để truy cập nhóm Pods (Load Balancing nội bộ).
    *   *ClusterIP:* Chỉ truy cập trong cluster.
    *   *NodePort:* Mở port ra ngoài node.
    *   *LoadBalancer:* Tích hợp với Cloud LB.
*   **Ingress:** Quản lý truy cập HTTP/HTTPS từ bên ngoài vào cluster (Routing dựa trên domain/path).
*   **ConfigMap & Secret:** Lưu trữ cấu hình và thông tin nhạy cảm (password, key) tách biệt khỏi code.

### 3.3. Khi nào cần K8s?
*   **Cần:** Hệ thống microservices phức tạp, yêu cầu high availability, auto-scaling mạnh mẽ.
*   **Chưa cần:** Dự án nhỏ, monolithic, team ít người. Lúc này dùng Docker Swarm, ECS, hoặc App Service (PaaS) sẽ đơn giản hơn.

---

## 4. Cloud Computing & IaC

### 4.1. Mô hình dịch vụ Cloud
*   **IaaS (Infrastructure as a Service):** Thuê máy ảo, tự cài đặt mọi thứ (AWS EC2, DigitalOcean Droplets).
*   **PaaS (Platform as a Service):** Thuê nền tảng, chỉ tập trung code (Heroku, AWS Elastic Beanstalk, Google App Engine).
*   **SaaS (Software as a Service):** Dùng phần mềm có sẵn (Gmail, Salesforce, Notion).
*   **FaaS/Serverless:** Chạy function không cần quan tâm server (AWS Lambda, Azure Functions).

### 4.2. Infrastructure as Code (IaC)
Quản lý hạ tầng bằng file code thay vì click chuột trên console.
*   **Lợi ích:** Version control hạ tầng, tái sử dụng, tránh sai sót con người, dễ dàng destroy/recreate.
*   **Công cụ:**
    *   **Terraform:** Phổ biến nhất, hỗ trợ đa cloud (AWS, Azure, GCP), ngôn ngữ HCL.
    *   **Ansible:** Thiên về configuration management (cài đặt phần mềm vào server).
    *   **CloudFormation:** Chỉ dành cho AWS.

**Ví dụ Terraform tạo EC2:**
```terraform
resource "aws_instance" "web_server" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"
  
  tags = {
    Name = "HelloWorld"
  }
}
```

---

## 5. Monitoring & Logging (Observability)

Hệ thống chạy rồi thì phải giám sát.

*   **Logging:** Ghi lại sự kiện xảy ra.
    *   *Stack:* ELK (Elasticsearch, Logstash, Kibana) hoặc EFK (Fluentd).
    *   *Best practice:* Log structured (JSON), log levels (INFO, WARN, ERROR).
*   **Monitoring:** Theo dõi metrics (CPU, RAM, Request rate, Error rate).
    *   *Stack:* Prometheus (thu thập) + Grafana (hiển thị dashboard).
*   **Tracing:** Theo dõi luồng request qua nhiều microservices.
    *   *Stack:* Jaeger, Zipkin.

---

## ✅ Checklist: DevOps & Deployment

| Kỹ năng | Mức độ | Cách kiểm tra |
| :--- | :--- | :--- |
| Viết CI/CD Pipeline | ⬜⬜⬜⬜⬜ | Đã từng setup GitHub Actions/GitLab CI? |
| Dockerize ứng dụng | ⬜⬜⬜⬜⬜ | Viết được Dockerfile tối ưu? |
| Hiểu Kubernetes cơ bản | ⬜⬜⬜⬜⬜ | Biết Deploy, Service, Ingress là gì? |
| Sử dụng Cloud (AWS/Azure) | ⬜⬜⬜⬜⬜ | Đã từng tạo EC2, S3, RDS? |
| Infrastructure as Code | ⬜⬜⬜⬜⬜ | Biết dùng Terraform để tạo resource? |
| Monitoring cơ bản | ⬜⬜⬜⬜⬜ | Biết xem log và metric khi hệ thống lỗi? |

---

## 📚 Tài nguyên học tập

*   **Sách:**
    *   *"The Phoenix Project"* (Tiểu thuyết về DevOps, rất dễ hiểu).
    *   *"Kubernetes Up and Running"*.
*   **Khóa học thực hành:**
    *   *Docker & Kubernetes: The Practical Guide* (Udemy).
    *   *AWS Certified Solutions Architect – Associate*.
*   **Thực hành:**
    *   Tự tạo một pipeline CI/CD cho project cá nhân deploy lên AWS Free Tier hoặc DigitalOcean.
    *   Thử chuyển đổi một dự án từ deploy thủ công sang dùng Terraform.

---
*Tiếp theo: [04-security-best-practices.md](./04-security-best-practices.md)*
