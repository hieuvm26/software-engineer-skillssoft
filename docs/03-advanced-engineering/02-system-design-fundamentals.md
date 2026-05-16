# 02. System Design Fundamentals

## 🎯 Mục tiêu học tập
- Hiểu các nguyên lý cơ bản của thiết kế hệ thống phân tán
- Nắm vững các khái niệm về Scalability, Availability, Reliability
- Biết cách thiết kế các thành phần cốt lõi: Load Balancer, Cache, Database, Message Queue
- Áp dụng vào các bài toán thực tế

---

## 1. Scalability (Khả năng mở rộng)

### 1.1. Vertical vs Horizontal Scaling

#### **Vertical Scaling (Scale Up)**
- **Định nghĩa**: Tăng tài nguyên cho một máy chủ duy nhất (CPU, RAM, Storage).
- **Ưu điểm**:
  - Đơn giản, không cần thay đổi kiến trúc ứng dụng.
  - Không có vấn đề về consistency dữ liệu phức tạp.
- **Nhược điểm**:
  - Giới hạn phần cứng (có trần tối đa).
  - Single Point of Failure (SPOF).
  - Chi phí tăng theo cấp số nhân.
- **Khi nào dùng**: Ứng dụng nhỏ, traffic thấp, ngân sách hạn chế, legacy systems.

#### **Horizontal Scaling (Scale Out)**
- **Định nghĩa**: Thêm nhiều máy chủ vào hệ thống.
- **Ưu điểm**:
  - Khả năng mở rộng gần như vô hạn.
  - Tăng độ sẵn sàng (High Availability).
  - Chi phí tuyến tính.
- **Nhược điểm**:
  - Phức tạp trong kiến trúc (cần Load Balancer, Session management).
  - Vấn đề về Data Consistency trong distributed systems.
- **Khi nào dùng**: Hệ thống lớn, yêu cầu high availability, cloud-native apps.

```text
┌─────────────┐      ┌─────────────┐
│   Client    │      │   Client    │
└──────┬──────┘      └──────┬──────┘
       │                    │
       ▼                    ▼
┌───────────────────────────────────┐
│        Load Balancer              │
└───────┬───────┬───────┬───────────┘
        │       │       │
   ┌────▼───┐ ┌▼──────┐ ┌▼──────┐
   │ Server │ │ Server│ │ Server│
   │   1    │ │   2   │ │   3   │
   └────────┘ └───────┘ └───────┘
```

### 1.2. Metrics quan trọng
- **Throughput**: Số lượng request xử lý được mỗi giây (RPS/QPS).
- **Latency**: Thời gian phản hồi (ms).
- **Availability**: Tỷ lệ thời gian hệ thống hoạt động (99.9%, 99.99%).
- **Capacity**: Tài nguyên tối đa hệ thống có thể chịu tải.

---

## 2. Load Balancing (Cân bằng tải)

### 2.1. Vai trò
- Phân phối traffic đều giữa các server.
- Ngăn chặn quá tải cho một server duy nhất.
- Health checking: Tự động loại bỏ server lỗi khỏi pool.

### 2.2. Các thuật toán Load Balancing

| Thuật toán | Mô tả | Ưu điểm | Nhược điểm | Use Case |
|------------|-------|---------|------------|----------|
| **Round Robin** | Luân phiên chuyển request đến server tiếp theo. | Đơn giản, dễ cài đặt. | Không quan tâm đến tải thực tế của server. | Các server có cấu hình giống nhau. |
| **Least Connection** | Gửi request đến server có ít kết nối đang hoạt động nhất. | Tối ưu cho traffic dài hạn (long-lived connections). | Phức tạp hơn Round Robin. | API servers, Database proxies. |
| **IP Hash** | Dùng IP client để hash và chọn server. | Đảm bảo session persistence (sticky session). | Có thể gây mất cân bằng nếu IP phân bố không đều. | Shopping carts, User sessions. |
| **Weighted Round Robin** | Gán trọng số cho server dựa trên cấu hình. | Tận dụng tốt server mạnh hơn. | Cần cấu hình thủ công. | Mixed hardware environments. |

### 2.3. Công cụ phổ biến
- **Nginx**: Reverse proxy + Load Balancer phổ biến nhất.
- **HAProxy**: Chuyên dụng cho load balancing, hiệu năng cao.
- **AWS ALB/NLB**: Application/Network Load Balancer trên AWS.
- **Envoy**: Proxy hiện đại cho microservices (dùng trong Istio).

### 2.4. Cấu hình Nginx ví dụ
```nginx
upstream backend_servers {
    least_conn;
    server 192.168.1.10 weight=3;
    server 192.168.1.11 weight=2;
    server 192.168.1.12 backup;
}

server {
    listen 80;
    location / {
        proxy_pass http://backend_servers;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

---

## 3. Caching (Bộ nhớ đệm)

### 3.1. Tại sao cần Caching?
- Giảm latency (đọc từ RAM nhanh hơn Disk/Network).
- Giảm tải cho Database.
- Tăng throughput của hệ thống.

### 3.2. Các chiến lược Caching

#### **A. Cache-Aside (Lazy Loading)**
- Ứng dụng kiểm tra cache trước.
- Nếu miss -> đọc từ DB -> ghi vào cache -> trả về kết quả.
- **Ưu điểm**: Chỉ lưu dữ liệu thực sự được yêu cầu.
- **Nhược điểm**:遭受 cache miss penalty lần đầu.

```python
def get_user(user_id):
    data = cache.get(f"user:{user_id}")
    if not data:
        data = db.query("SELECT * FROM users WHERE id = ?", user_id)
        cache.set(f"user:{user_id}", data, ttl=300)
    return data
```

#### **B. Write-Through**
- Ghi dữ liệu vào Cache và DB cùng lúc (đồng bộ).
- **Ưu điểm**: Dữ liệu trong cache luôn mới.
- **Nhược điểm**: Latency ghi cao hơn.

#### **C. Write-Behind (Write-Back)**
- Ghi vào Cache trước, sau đó ghi异步 vào DB.
- **Ưu điểm**: Tốc độ ghi cực nhanh.
- **Nhược điểm**: Rủi ro mất dữ liệu nếu cache crash trước khi flush.

#### **D. Refresh-Ahead**
- Tự động refresh dữ liệu trong cache trước khi hết hạn nếu nó hay được truy cập.
- **Ưu điểm**: Luôn có dữ liệu nóng (hot data) sẵn sàng.
- **Nhược điểm**: Tốn tài nguyên để dự đoán và refresh.

### 3.3. Cache Invalidation (Làm hỏng cache)
*Làm hỏng cache là bài toán khó nhất trong caching.*
1. **TTL (Time To Live)**: Hết hạn tự động. Đơn giản nhưng có thể trả về dữ liệu cũ trong khoảng thời gian ngắn.
2. **Explicit Invalidation**: Xóa cache ngay khi dữ liệu DB thay đổi. Phức tạp nhưng đảm bảo consistency.
3. **Cache Stampede (Dog-piling)**: Khi cache hết hạn, hàng nghìn request cùng lúc đập vào DB.
   - *Giải pháp*: Sử dụng Mutex locks hoặc Probabilistic early expiration.

### 3.4. Công cụ
- **Redis**: In-memory data structure store, hỗ trợ nhiều kiểu dữ liệu.
- **Memcached**: Đơn giản, chỉ hỗ trợ key-value, đa luồng tốt.
- **CDN (Cloudflare, Akamai)**: Cache static content (images, CSS, JS) ở edge locations.

---

## 4. Database Scaling

### 4.1. Replication (Sao chép)
- **Master-Slave (Primary-Secondary)**:
  - Master xử lý Write, Slaves xử lý Read.
  - Async replication (có độ trễ) hoặc Sync replication (chậm nhưng an toàn).
  - **Vấn đề**: Replication lag có thể khiến user đọc được dữ liệu cũ ngay sau khi ghi.
- **Master-Master**:
  - Cả hai node đều nhận Write.
  - Cần cơ chế giải quyết xung đột (Conflict Resolution).

### 4.2. Sharding (Phân mảnh)
- Chia database thành các phần nhỏ hơn (shards) dựa trên **Shard Key**.
- **Chiến lược chọn Shard Key**:
  - **Range-based**: Dựa trên khoảng giá trị (ví dụ: ID từ 1-1000 vào Shard A). *Nhược điểm*: Hotspots (mất cân bằng tải).
  - **Hash-based**: `shard = hash(key) % N`. Phân phối đều hơn nhưng khó mở rộng khi thêm shard (cần rebalancing).
  - **Directory-based**: Dùng lookup service để xác định shard. Linh hoạt nhưng thêm single point of failure.
- **Thách thức**:
  - Joins across shards rất chậm và phức tạp.
  - Distributed transactions khó khăn.
  - Rebalancing dữ liệu khi thêm/xóa node.

### 4.3. Federation (Liên bang)
- Chia DB theo chức năng nghiệp vụ (Microservices pattern).
- Ví dụ: DB Users, DB Orders, DB Products hoàn toàn tách biệt.

---

## 5. Message Queues & Async Processing

### 5.1. Vai trò
- **Decoupling**: Tách biệt producer và consumer.
- **Buffering**: Xử lý peak traffic bằng cách queue lại request.
- **Reliability**: Đảm bảo message không bị mất nếu consumer down.

### 5.2. Patterns
- **Point-to-Point**: Một message chỉ được xử lý bởi một consumer.
- **Pub/Sub**: Một message được gửi đến nhiều subscribers.

### 5.3. Công cụ so sánh

| Feature | Apache Kafka | RabbitMQ | AWS SQS |
|---------|--------------|----------|---------|
| **Model** | Log-based (Streaming) | Message Broker | Managed Queue |
| **Throughput** | Rất cao (hàng triệu msg/s) | Trung bình | Cao |
| **Latency** | Thấp (ms) | Rất thấp (<1ms) | Thấp |
| **Persistence** | Lưu trữ lâu dài (disk) | RAM/Disk (tùy config) | Disk |
| **Use Case** | Event sourcing, Log aggregation, Real-time analytics | Task queues, RPC, Complex routing | Decoupling microservices on AWS |

### 5.4. Ví dụ sử dụng Kafka
```java
// Producer
ProducerRecord<String, String> record = new ProducerRecord<>("orders", "order_123", "{...}");
producer.send(record);

// Consumer
KafkaConsumer<String, String> consumer = new KafkaConsumer<>(props);
consumer.subscribe(Collections.singletonList("orders"));
while (true) {
    ConsumerRecords<String, String> records = consumer.poll(100);
    for (ConsumerRecord<String, String> record : records) {
        processOrder(record.value());
    }
    consumer.commitSync(); // Commit offset sau khi xử lý xong
}
```

---

## 6. Consistency Models (Mô hình nhất quán)

### 6.1. CAP Theorem
Trong distributed systems, bạn chỉ có thể chọn 2 trong 3 yếu tố:
- **Consistency (C)**: Mọi node đều thấy cùng một dữ liệu tại cùng một thời điểm.
- **Availability (A)**: Mọi request đều nhận được phản hồi (thành công hoặc thất bại), không bị treo.
- **Partition Tolerance (P)**: Hệ thống vẫn hoạt động dù có mất kết nối giữa các node.

*Thực tế*: P là bắt buộc trong mạng lưới phân tán (network sẽ có lúc lỗi). Vậy ta chọn **CP** hay **AP**?
- **CP (Consistency + Partition Tolerance)**: Từ chối request nếu không đồng bộ được (ví dụ: Ngân hàng, Zookeeper).
- **AP (Availability + Partition Tolerance)**: Trả về dữ liệu cũ nhất có thể để đảm bảo phản hồi (ví dụ: Social media feeds, Comments).

### 6.2. BASE Model (Alternatives to ACID)
- **Basically Available**: Hệ thống luôn sẵn sàng trả lời.
- **Soft State**: Trạng thái có thể thay đổi theo thời gian (do eventual consistency).
- **Eventual Consistency**: Dữ liệu sẽ nhất quán sau một khoảng thời gian nào đó.

---

## 7. Checklist đánh giá kỹ năng

- [ ] Giải thích được sự khác nhau giữa Vertical và Horizontal Scaling.
- [ ] Thiết kế được sơ đồ kiến trúc có Load Balancer và nhiều tầng server.
- [ ] Lựa chọn được thuật toán Load Balancing phù hợp cho từng use case.
- [ ] Triển khai được chiến lược Caching (Cache-Aside, Write-Through).
- [ ] Xử lý được vấn đề Cache Invalidation và Cache Stampede.
- [ ] Hiểu rõ cơ chế Replication và Sharding của Database.
- [ ] Giải thích được CAP Theorem và đánh đổi giữa CP/AP.
- [ ] Sử dụng thành thạo Message Queue (Kafka/RabbitMQ) để decouple services.
- [ ] Thiết kế được hệ thống chịu lỗi (Fault-tolerant).

---

## 8. Bài tập thực hành

### Level 1: Basic
- Cài đặt Nginx làm Reverse Proxy và Load Balancer cho 2 ứng dụng Node.js đơn giản.
- Tích hợp Redis vào ứng dụng Python/Java để cache kết quả query database.

### Level 2: Intermediate
- Thiết kế hệ thống URL Shortener (như bit.ly):
  - Yêu cầu: Chịu tải cao, redirect nhanh.
  - Focus: Database sharding strategy, Caching layer.
- Xây dựng hệ thống Notification Service sử dụng RabbitMQ/Kafka.

### Level 3: Advanced
- Mô phỏng Replication Lag và cách xử lý Read-Your-Writes consistency.
- Thiết kế hệ thống Rate Limiter phân tán (sử dụng Redis + Lua script).

---

## 9. Tài nguyên học tập
- **Sách**: "Designing Data-Intensive Applications" (Martin Kleppmann) - Chương 5, 6, 7.
- **Blog**: High Scalability (highscalability.com), Uber Engineering Blog.
- **Video**: System Design Interview channel (YouTube).
- **Tool**: Apache JMeter (Load testing), Redis Benchmark.
