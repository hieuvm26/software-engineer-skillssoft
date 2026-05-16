# 02. System Design Fundamentals

## 🎯 Mục tiêu
Hiểu cách thiết kế các hệ thống phần mềm có khả năng **mở rộng (scalable)**, **chịu lỗi (fault-tolerant)** và **hiệu năng cao (high performance)**. Đây là kỹ năng phân biệt giữa Junior và Senior Engineer.

---

## 1. Các khái niệm cốt lõi

### 1.1. Scalability (Khả năng mở rộng)
Khả năng hệ thống xử lý tăng trưởng về lượng tải (traffic, data) mà không giảm hiệu năng.

*   **Vertical Scaling (Scale Up):** Tăng tài nguyên cho server hiện tại (thêm RAM, CPU mạnh hơn).
    *   *Ưu điểm:* Dễ thực hiện, không cần sửa code.
    *   *Nhược điểm:* Giới hạn phần cứng, chi phí tăng theo hàm mũ, Single Point of Failure (SPOF).
*   **Horizontal Scaling (Scale Out):** Thêm nhiều server mới vào cụm.
    *   *Ưu điểm:* Vô hạn về lý thuyết, chi phí tuyến tính, tăng độ sẵn sàng.
    *   *Nhược điểm:* Phức tạp về kiến trúc (cần Load Balancer, quản lý stateless).

### 1.2. Availability vs Consistency (CAP Theorem)
Định lý CAP khẳng định một hệ thống phân tán chỉ có thể đảm bảo tối đa 2 trong 3 yếu tố:
1.  **Consistency (C):** Mọi node đều thấy cùng một dữ liệu tại cùng một thời điểm.
2.  **Availability (A):** Mọi request đều nhận được phản hồi (thành công hoặc thất bại), không bị treo.
3.  **Partition Tolerance (P):** Hệ thống vẫn hoạt động dù có mất kết nối mạng giữa các node.

*   **Thực tế:** P là bắt buộc trong môi trường network không ổn định. Ta chỉ chọn giữa **CP** hay **AP**.
    *   **CP (Consistency + Partition Tolerance):** Chọn đúng dữ liệu hơn là phản hồi nhanh. Dùng cho: Ngân hàng, giao dịch tài chính (PostgreSQL, MongoDB ở chế độ strict).
    *   **AP (Availability + Partition Tolerance):** Chấp nhận dữ liệu cũ (eventual consistency) để luôn phản hồi. Dùng cho: Mạng xã hội, like/share, news feed (Cassandra, DynamoDB).

### 1.3. Latency vs Throughput
*   **Latency:** Thời gian để thực hiện một request (ms).
*   **Throughput:** Số lượng request xử lý được trong một giây (req/s).
*   *Mục tiêu:* Giảm Latency, Tăng Throughput.

---

## 2. Kiến trúc cơ bản của hệ thống Scale

### 2.1. Load Balancing (Cân bằng tải)
Phân phối traffic đến nhiều server để tránh quá tải cho một server duy nhất.
*   **Vị trí:** Giữa Client và Server (Layer 7 - HTTP) hoặc giữa Server và DB (Layer 4 - TCP).
*   **Công cụ:** Nginx, HAProxy, AWS ELB/ALB.
*   **Thuật toán:**
    *   *Round Robin:* Luân phiên đều.
    *   *Least Connection:* Gửi đến server đang ít kết nối nhất.
    *   *IP Hash:* Dựa trên IP client để luôn gửi về cùng một server (cần cho session sticky).

### 2.2. Database Replication & Sharding
Khi một DB không chịu nổi tải đọc/ghi.

*   **Replication (Sao chép):**
    *   **Master-Slave:** Master ghi, Slaves đọc. Dữ liệu từ Master đồng bộ sang Slaves.
    *   *Lợi ích:* Tăng khả năng đọc (Read Scaling), dự phòng (Failover).
    *   *Vấn đề:* Độ trễ đồng bộ (Replication Lag).
*   **Sharding (Phân mảnh):**
    *   Chia dữ liệu thành các phần nhỏ (shards) nằm trên các DB server khác nhau dựa trên **Shard Key** (ví dụ: `user_id % 10`).
    *   *Lợi ích:* Tăng khả năng ghi (Write Scaling), giảm kích thước mỗi DB.
    *   *Vấn đề:* Khó query chéo shards, phức tạp khi rebalance dữ liệu.

### 2.3. Caching (Bộ nhớ đệm)
Lưu trữ dữ liệu thường xuyên truy cập vào nơi truy xuất nhanh (RAM) để giảm tải cho DB.

*   **Chiến lược:**
    1.  **Cache-Aside (Lazy Loading):** App check cache trước, nếu không có thì query DB rồi lưu vào cache. (Phổ biến nhất).
    2.  **Write-Through:** Ghi dữ liệu vào Cache và DB cùng lúc. Đảm bảo tính nhất quán cao.
    3.  **Write-Behind:** Ghi vào Cache trước, sau đó mới ghi bất đồng bộ vào DB. Hiệu năng ghi cao nhất.
*   **Vấn đề cần giải quyết:**
    *   *Cache Invalidation:* Khi nào xóa cache? (TTL, hoặc xóa khi data update).
    *   *Cache Stampede:* Nhiều request cùng lúc vào một key hết hạn -> Dồn DB. Giải pháp: Dùng locking hoặc probabilistic early expiration.
*   **Công cụ:** Redis, Memcached, CDN (cho static assets).

### 2.4. Message Queues (Hàng đợi thông điệp)
Giải耦 (decouple) các thành phần hệ thống, xử lý bất đồng bộ.
*   **Luồng:** Producer gửi message -> Queue -> Consumer nhận và xử lý.
*   **Lợi ích:**
    *   **Smoothing traffic spikes:** Hấp thụ lượng request đột biến.
    *   **Async processing:** Gửi email, generate report mà không làm chặn luồng chính.
    *   **Reliability:** Nếu consumer chết, message vẫn nằm trong queue chờ xử lý lại.
*   **Công cụ:** Kafka (High throughput, streaming), RabbitMQ (Complex routing), AWS SQS.

---

## 3. Thiết kế API

### 3.1. RESTful API
*   **Resource-based:** `/users`, `/posts`.
*   **HTTP Verbs:** GET (lấy), POST (tạo), PUT/PATCH (sửa), DELETE (xóa).
*   **Stateless:** Server không lưu trạng thái client giữa các request (dùng JWT).
*   **Status Codes:** 200 (OK), 201 (Created), 400 (Bad Request), 401 (Unauthorized), 403 (Forbidden), 404 (Not Found), 500 (Server Error).

### 3.2. GraphQL
*   Cho phép client query chính xác dữ liệu cần, tránh over-fetching/under-fetching.
*   Phù hợp hệ thống phức tạp, nhiều loại client (Mobile, Web, IoT).

### 3.3. gRPC
*   Giao thức RPC hiệu năng cao của Google, dùng HTTP/2 và Protocol Buffers (binary).
*   Phù hợp cho giao tiếp **Microservices internal** (nhanh hơn REST JSON 10x).

---

## 4. Patterns quan trọng trong System Design

### 4.1. Circuit Breaker
Ngăn chặn việc gọi liên tục đến một service đang lỗi, tránh gây sập dây chuyền (cascade failure).
*   **Trạng thái:** Closed (bình thường) -> Open (lỗi, chặn request) -> Half-Open (thử lại 1 ít).
*   **Library:** Hystrix, Resilience4j.

### 4.2. Rate Limiting
Giới hạn số request từ một user/IP để chống spam/DDoS.
*   **Thuật toán:** Token Bucket, Leaky Bucket, Fixed Window Counter.
*   **Thực thi:** Tại API Gateway hoặc Load Balancer.

### 4.3. Idempotency
Đảm bảo việc thực hiện một operation nhiều lần cho cùng một kết quả như thực hiện 1 lần.
*   **Quan trọng với:** Payment APIs, Form submissions.
*   **Cách làm:** Client gửi `idempotency-key` (UUID), server lưu key này và check trước khi xử lý.

---

## ✅ Checklist: System Design Fundamentals

| Kỹ năng | Mức độ | Cách kiểm tra |
| :--- | :--- | :--- |
| Phân biệt Scale Up/Out | ⬜⬜⬜⬜⬜ | Giải thích được khi nào dùng cái nào? |
| Hiểu CAP Theorem | ⬜⬜⬜⬜⬜ | Chọn DB phù hợp cho use case? |
| Thiết kế Load Balancer | ⬜⬜⬜⬜⬜ | Biết config Nginx/HAProxy cơ bản? |
| Chiến lược Caching | ⬜⬜⬜⬜⬜ | Xử lý được vấn đề Cache Invalidation? |
| Message Queue | ⬜⬜⬜⬜⬜ | Dùng Kafka/RabbitMQ cho async task? |
| API Design | ⬜⬜⬜⬜⬜ | Thiết kế REST chuẩn, dùng đúng status code? |
| Circuit Breaker | ⬜⬜⬜⬜⬜ | Biết cách implement pattern này? |

---

## 📚 Tài nguyên học tập

*   **Sách "Gối đầu giường":**
    *   *"Designing Data-Intensive Applications"* - Martin Kleppmann (Bắt buộc phải đọc).
    *   *"System Design Interview"* - Alex Xu (Vol 1 & 2).
*   **Khoá học/Video:**
    *   *Grokking the System Design Interview* (DesignGurus).
    *   Kênh YouTube: *System Design Interview*, *Hussein Nasser*.
*   **Thực hành:**
    *   Thử thiết kế các hệ thống: URL Shortener, Chat App, News Feed, Rate Limiter.
    *   Vẽ kiến trúc hệ thống hiện tại của công ty bạn và tìm điểm nghẽn (bottleneck).

---
*Tiếp theo: [03-devops-deployment.md](./03-devops-deployment.md)*
