# 🚀 Giai đoạn 3: Advanced Engineering

*Mục tiêu: Viết code sạch, hiệu năng cao, dễ bảo trì và làm việc trong môi trường quy mô.*

## 📚 Nội dung chính

### 1. [Clean Code & Design Patterns](01-clean-code-design-patterns.md)
- **Clean Code Principles**: Naming, Single Responsibility, DRY, KISS
- **SOLID Principles**: 5 nguyên lý thiết kế hướng đối tượng
- **Design Patterns (GoF)**:
  - Creational: Singleton, Factory, Builder, Prototype
  - Structural: Adapter, Decorator, Facade, Proxy, Composite
  - Behavioral: Observer, Strategy, Command, Iterator, Template Method
- **Code Smells & Refactoring**: Nhận diện và cải thiện code xấu

### 2. [System Design Fundamentals](02-system-design-fundamentals.md)
- **Scalability**: Vertical vs Horizontal Scaling
- **Load Balancing**: Nginx, HAProxy, Algorithms
- **Caching Strategies**: CDN, Redis, Cache Invalidation
- **Database Scaling**: Replication, Sharding, Read/Write Splitting
- **Message Queues**: Kafka, RabbitMQ, AWS SQS
- **API Gateway Pattern**

### 3. [DevOps & Deployment](03-devops-deployment.md)
- **CI/CD**: Jenkins, GitHub Actions, GitLab CI
- **Containerization**: Docker, Docker Compose
- **Orchestration**: Kubernetes (Pods, Services, Deployments)
- **Cloud Providers**: AWS, Azure, GCP
- **Infrastructure as Code**: Terraform, Ansible
- **Monitoring & Logging**: Prometheus, Grafana, ELK Stack

### 4. [Security Best Practices](04-security-best-practices.md)
- **OWASP Top 10**: SQL Injection, XSS, CSRF, Broken Auth
- **Encryption**: Symmetric, Asymmetric, Hashing
- **Secure Coding**: Input Validation, Sanitization
- **Authentication & Authorization**: OAuth2, OIDC, SAML
- **Security Testing**: SAST, DAST, Penetration Testing

## ✅ Checklist đánh giá

Sau khi hoàn thành giai đoạn này, bạn nên có thể:

- [ ] Áp dụng SOLID principles trong mọi project
- [ ] Sử dụng thành thạo 10+ design patterns
- [ ] Refactor code smells thành clean code
- [ ] Thiết kế hệ thống scalable cho 1M+ users
- [ ] Implement caching strategy phù hợp
- [ ] Setup message queue cho async processing
- [ ] Build CI/CD pipeline tự động
- [ ] Containerize application với Docker
- [ ] Deploy lên Kubernetes cluster
- [ ] Implement security best practices
- [ ] Pass OWASP Top 10 security audit

## 💡 Project thực hành gợi ý

1. **Microservices E-commerce Platform**
   - Separate services: User, Product, Order, Payment, Notification
   - API Gateway pattern
   - Event-driven communication with Kafka
   - CQRS pattern for read/write optimization

2. **Real-time Analytics Dashboard**
   - WebSocket for real-time updates
   - Time-series database (InfluxDB/TimescaleDB)
   - Data aggregation pipelines
   - Caching layer with Redis

3. **Multi-tenant SaaS Application**
   - Tenant isolation strategies
   - Subscription billing system
   - Role-based access control (RBAC)
   - Audit logging

4. **High-performance Image Processing Service**
   - Async processing with worker queues
   - CDN integration
   - Auto-scaling based on queue depth
   - Rate limiting and throttling

## 📖 Tài liệu học tập

### Sách bắt buộc đọc
- "Clean Code" - Robert C. Martin
- "Clean Architecture" - Robert C. Martin
- "Design Patterns: Elements of Reusable Object-Oriented Software" - Gang of Four
- "Refactoring: Improving the Design of Existing Code" - Martin Fowler
- "Designing Data-Intensive Applications" - Martin Kleppmann
- "Building Microservices" - Sam Newman

### Khóa học online
- Coursera: Software Design and Architecture Specialization
- Udemy: Design Patterns in Practice
- AWS Certified Solutions Architect
- Kubernetes Certification (CKA/CKAD)

### Resources
- Refactoring Guru: https://refactoring.guru
- System Design Primer: https://github.com/donnemartin/system-design-primer
- OWASP: https://owasp.org
- 12 Factor App: https://12factor.net

---

**Previous Stage**: [← Giai đoạn 2: Core Development](../02-core-development/README.md) | **Next Stage**: [Giai đoạn 4: Hero Level →](../04-hero-level/README.md)
