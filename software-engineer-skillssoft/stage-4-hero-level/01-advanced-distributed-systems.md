# 01. Advanced Distributed Systems

Hệ thống phân tán (Distributed Systems) là nền tảng của các ứng dụng quy mô lớn hiện đại như Google, Amazon, Facebook. Tài liệu này đi sâu vào các khái niệm nâng cao để thiết kế hệ thống có tính sẵn sàng cao (High Availability), khả năng mở rộng (Scalability) và nhất quán dữ liệu (Consistency).

## 1. Consistency Models (Mô hình nhất quán)

Hiểu rõ các mức độ nhất quán là chìa khóa để đánh đổi giữa Performance và Data Integrity.

### 1.1. Linearizability (Nhất quán tuyến tính)
- **Định nghĩa:** Mạnh nhất. Mọi thao tác đọc/ghi xuất hiện như thể xảy ra ngay lập tức tại một thời điểm duy nhất giữa lúc bắt đầu và kết thúc.
- **Đặc điểm:** Đảm bảo người dùng luôn thấy dữ liệu mới nhất ngay sau khi ghi thành công.
- **Chi phí:** Cao về độ trễ (latency) do cần đồng bộ hóa chặt chẽ.
- **Use case:** Hệ thống ngân hàng, khóa phân tán (Distributed Locks).

### 1.2. Sequential Consistency
- **Định nghĩa:** Kết quả thực thi giống như các thao tác của tất cả các tiến trình được thực hiện theo một thứ tự tuần tự nào đó, và các thao tác của mỗi tiến trình xuất hiện theo đúng thứ tự trong chương trình.
- **So sánh:** Yếu hơn Linearizability một chút về mặt thời gian thực (real-time).

### 1.3. Causal Consistency (Nhất quán nhân quả)
- **Định nghĩa:** Các thao tác có quan hệ nhân quả (ví dụ: trả lời cho một bình luận) phải được nhìn thấy theo đúng thứ tự. Các thao tác không liên quan có thể thấy theo thứ tự khác nhau ở các node khác nhau.
- **Lợi ích:** Cân bằng tốt giữa performance và consistency.

### 1.4. Eventual Consistency (Nhất quán cuối cùng)
- **Định nghĩa:** Nếu không có cập nhật mới cho một mục dữ liệu, cuối cùng tất cả các truy cập sẽ trả về giá trị cập nhật cuối cùng.
- **Đặc điểm:** Trong khoảng thời gian ngắn, các node có thể trả về dữ liệu cũ (Stale data).
- **Use case:** Like counter trên Facebook, số lượng người xem video, DNS.

## 2. Distributed Transactions & Consensus

### 2.1. Two-Phase Commit (2PC)
- **Cơ chế:** Giao thức nguyên tử (Atomic) đảm bảo tất cả các node tham gia đều commit hoặc tất cả đều abort.
    - **Phase 1 (Prepare):** Coordinator hỏi các node "Bạn đã sẵn sàng commit chưa?".
    - **Phase 2 (Commit/Rollback):** Nếu tất cả nói "Yes", gửi lệnh Commit. Nếu có 1 node "No" hoặc timeout, gửi lệnh Rollback.
- **Nhược điểm:** Blocking protocol (nếu Coordinator chết, các node bị khóa), hiệu năng thấp.

### 2.2. Saga Pattern
Giải pháp thay thế 2PC cho kiến trúc Microservices để quản lý giao dịch dài hạn.
- **Choreography:** Các service tự giao tiếp qua events. Service A xong -> emit Event A -> Service B nghe và chạy. Nếu B lỗi -> emit Compensation Event để A hoàn tác.
- **Orchestration:** Có một service trung tâm (Orchestrator) điều phối luồng: gọi A, rồi gọi B, nếu lỗi thì gọi logic bù trừ.
- **Ưu điểm:** Không khóa tài nguyên lâu, hỗ trợ Eventual Consistency.

### 2.3. Consensus Algorithms (Thuật toán đồng thuận)
Làm thế nào để các node thống nhất một giá trị khi có thể có node bị lỗi?
- **Paxos:** Phức tạp để hiểu và triển khai, nhưng là nền tảng lý thuyết.
- **Raft:** Dễ hiểu hơn Paxos, được sử dụng rộng rãi (etcd, Consul).
    - **Roles:** Leader, Follower, Candidate.
    - **Cơ chế:** Leader nhận mọi ghi chép (log entries) và sao chép sang Followers. Nếu Leader chết, bầu cử Leader mới.
- **ZAB (Zookeeper Atomic Broadcast):** Dùng trong Apache Zookeeper, tương tự Raft nhưng tối ưu cho high-write throughput.

## 3. Advanced Architecture Patterns

### 3.1. CQRS (Command Query Responsibility Segregation)
Tách biệt mô hình đọc (Query) và mô hình ghi (Command).
- **Tại sao?** Tần suất đọc thường gấp nhiều lần tần suất ghi. Tối ưu hóa riêng cho từng loại giúp tăng hiệu năng.
- **Kiến trúc:**
    - **Command Side:** Nhận yêu cầu ghi, validate, update Write Database.
    - **Query Side:** Listen events từ Command side, update Read Database (thường là denormalized để query nhanh).
- **Trade-off:** Độ phức tạp tăng cao (data synchronization, eventual consistency).

### 3.2. Event Sourcing
Lưu trữ trạng thái của hệ thống dưới dạng chuỗi các sự kiện (Events) thay vì chỉ lưu trạng thái hiện tại.
- **Cách hoạt động:** Thay vì `UPDATE users SET balance = 100`, ta lưu `Event: MoneyDeposited(amount=100)`.
- **Lợi ích:**
    - Audit log tự nhiên (biết chính xác lịch sử thay đổi).
    - Có thể "time travel" để khôi phục trạng thái quá khứ.
    - Dễ dàng xây dựng các read model mới từ lại events cũ.
- **Kết hợp:** Thường đi kèm với CQRS.

## 4. Resilience Patterns (Mẫu thiết kế chịu lỗi)

Khi làm việc với mạng và các service bên ngoài, lỗi là điều chắc chắn xảy ra.

| Pattern | Mục đích | Cơ chế hoạt động |
|---------|----------|------------------|
| **Circuit Breaker** | Ngăn lỗi lan truyền (Cascading failure) | Theo dõi số lần lỗi. Nếu vượt ngưỡng -> "Open" (chặn yêu cầu ngay lập tức). Sau thời gian chờ -> "Half-Open" (thử 1 yêu cầu). Nếu thành công -> "Close". |
| **Retry** | Xử lý lỗi tạm thời | Thử lại yêu cầu khi gặp lỗi network/timeout. Cần có **Exponential Backoff** (chờ 1s, 2s, 4s...) để tránh đè nặng hệ thống đang yếu. |
| **Fallback** | Cung cấp giải pháp dự phòng | Khi service chính lỗi, trả về dữ liệu cached, giá trị mặc định, hoặc thông báo thân thiện thay vì crash. |
| **Bulkhead** | Cô lập lỗi | Phân chia resource pool (thread pool, connection pool) cho từng service. Nếu service A chết, nó chỉ chiếm pool của A, không ảnh hưởng đến B. |
| **Timeout** | Tránh treo vô tận | Đặt giới hạn thời gian chờ phản hồi. Luôn luôn set timeout cho mọi call ra ngoài. |

## 5. Case Studies: Thiết kế hệ thống thực tế

### 5.1. Design Twitter Newsfeed
- **Thách thức:** Hàng triệu user follow nhau, cần hiển thị feed realtime.
- **Giải pháp Hybrid:**
    - **User ít follower:** Push model (khi tweet, push vào feed cache của followers).
    - **User nhiều follower (Celeb):** Pull model (khi fan load feed, mới query tweet của celeb).
    - **Storage:** Cassandra/HBase cho tweets, Redis cho feed cache.

### 5.2. Design Uber/Grab (Location Tracking)
- **Thách thức:** Cập nhật vị trí hàng triệu xe mỗi vài giây, độ trễ thấp.
- **Giải pháp:**
    - **Geohashing:** Chia bản đồ thành các ô lưới mã hóa string để query vùng lân cận nhanh.
    - **WebSocket/gRPC:** Kết nối persistent giữa app và server để push location.
    - **Database:** Redis Geo commands hoặc Elasticsearch Geo-types.

## 6. Checklist kỹ năng
- [ ] Giải thích được CAP Theorem và áp dụng vào chọn DB.
- [ ] Hiểu và triển khai được Circuit Breaker pattern.
- [ ] Phân biệt được Choreography và Orchestration trong Saga.
- [ ] Biết cách thiết kế schema cho CQRS.
- [ ] Hiểu cơ chế bầu cử Leader trong Raft.
- [ ] Giải quyết được vấn đề "Cache Stampede".

## 📚 Tài liệu tham khảo
- [Martin Kleppmann - Designing Data-Intensive Applications](https://dataintensive.net/)
- [Microservices.io - Pattern Catalog](https://microservices.io/patterns/)
- [AWS Architecture Center - Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
