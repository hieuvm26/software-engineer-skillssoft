# 02. Performance Optimization

Tối ưu hóa hiệu năng là kỹ năng phân biệt giữa một Senior Engineer và một Hero/Principal Engineer. Mục tiêu không chỉ là làm cho code chạy nhanh hơn, mà là sử dụng tài nguyên hiệu quả nhất, giảm chi phí hạ tầng và cải thiện trải nghiệm người dùng.

## 1. Tư duy tối ưu hóa (Optimization Mindset)

> **"Premature optimization is the root of all evil"** - Donald Knuth

- **Đo lường trước khi tối ưu:** Đừng đoán mò. Sử dụng profiling tools để tìm ra nút thắt cổ chai (bottleneck).
- **Quy tắc 80/20:** 80% thời gian thực thi thường nằm ở 20% đoạn code. Tập trung vào phần đó.
- **Trade-off:** Tối ưu thường đánh đổi bằng độ phức tạp code, khả năng bảo trì hoặc bộ nhớ. Cần cân nhắc kỹ.

## 2. Profiling & Monitoring

### 2.1. Các loại Profiling
- **CPU Profiling:** Xác định hàm nào đang tốn nhiều thời gian xử lý nhất.
- **Memory Profiling:** Tìm memory leaks, allocation quá mức gây áp lực lên Garbage Collector.
- **I/O Profiling:** Kiểm tra thời gian chờ đọc/ghi disk, network latency.
- **Concurrency Profiling:** Phát hiện race conditions, deadlocks, lock contention.

### 2.2. Tools phổ biến
| Ngôn ngữ | CPU Profiler | Memory Profiler | APM Tools |
|----------|--------------|-----------------|-----------|
| **Go** | pprof (built-in) | pprof, go tool trace | Datadog, New Relic |
| **Java** | VisualVM, JProfiler | Eclipse MAT, Heap Dump | AppDynamics, Dynatrace |
| **Python** | cProfile, py-spy | memory_profiler, tracemalloc | Sentry, Scout APM |
| **Node.js** | Chrome DevTools, clinic.js | heapdump | PM2, Raygun |
| **.NET** | dotTrace, PerfView | dotMemory | Application Insights |

## 3. Database Optimization (Chiến lược sâu)

Database thường là bottleneck lớn nhất trong các ứng dụng web.

### 3.1. Query Optimization
- **Execution Plans:** Luôn dùng `EXPLAIN` (PostgreSQL/MySQL) để xem DB thực thi query như thế nào.
    - Tìm **Sequential Scan** trên bảng lớn -> Dấu hiệu thiếu Index.
    - Tìm **Nested Loop** không mong muốn -> Có thể cần tune join strategy.
- **Index Tuning:**
    - **Composite Indexes:** Thứ tự cột trong index rất quan trọng (Leftmost prefix rule).
    - **Covering Index:** Index chứa tất cả các cột cần thiết cho query -> DB không cần truy cập table data (Index Only Scan).
    - **Partial Index:** Index chỉ cho một tập con dữ liệu (ví dụ: `WHERE status = 'active'`) để giảm kích thước index.
- **Tránh N+1 Query:** Vấn đề kinh điển khi ORM fetch từng record riêng lẻ trong vòng lặp. Giải pháp: Eager Loading (`JOIN` hoặc `IN`).

### 3.2. Schema & Architecture Scaling
- **Partitioning/Sharding:**
    - **Vertical Partitioning:** Tách các cột ít dùng sang bảng khác.
    - **Horizontal Partitioning (Sharding):** Chia bảng theo hàng (ví dụ: User ID chẵn/lẻ, hoặc theo Region).
    - **Lưu ý:** Sharding làm phức tạp việc query cross-shard và transactions.
- **Read Replicas:** Tách luồng Đọc (gửi đến Replica) và Ghi (gửi đến Master). Lưu ý độ trễ replication (replication lag).
- **Connection Pooling:** Tái sử dụng kết nối DB thay vì mở/đóng liên tục. Tune kích thước pool dựa trên số core CPU và workload.

## 4. Caching Strategies (Chuyên sâu)

Caching là vũ khí mạnh nhất để giảm tải cho DB và tăng tốc độ phản hồi.

### 4.1. Các vấn đề thường gặp và giải pháp
| Vấn đề | Mô tả | Giải pháp |
|--------|-------|-----------|
| **Cache Penetration** | Query key không tồn tại, request xuyên qua cache xuống DB liên tục. | Lưu giá trị null/rỗng vào cache với TTL ngắn. Dùng Bloom Filter để check trước. |
| **Cache Breakdown** | Một hot key hết hạn (expire), hàng ngàn request cùng lúc xuống DB. | Dùng Mutual Exclusion Lock (Mutex) khi rebuild cache. Hoặc làm "Soft expiration" (rebuild async trước khi hết hạn). |
| **Cache Stampede** | Nhiều node cache cùng hết hạn một lúc. | Randomize TTL (thêm thời gian ngẫu nhiên) để tránh đồng loạt expire. |

### 4.2. Multi-level Caching
- **L1 (Local Cache):** Trong RAM của ứng dụng (ví dụ: Guava Cache, Caffeine). Cực nhanh nhưng dữ liệu không chia sẻ giữa các instance.
- **L2 (Distributed Cache):** Redis/Memcached. Chậm hơn L1 một chút nhưng chia sẻ được.
- **Chiến lược:** Check L1 trước -> Nếu miss thì check L2 -> Nếu miss thì query DB rồi populate cả L1 và L2.

### 4.3. CDN Optimization
- Sử dụng CDN cho static assets (JS, CSS, Images).
- Tune **Cache-Control headers**: `max-age`, `immutable`, `stale-while-revalidate`.
- Sử dụng **Edge Computing** (Cloudflare Workers, AWS Lambda@Edge) để chạy logic gần user hơn.

## 5. Code & Concurrency Optimization

### 5.1. Algorithmic Efficiency
- Đảm bảo độ phức tạp thời gian/không gian tối ưu (Big O).
- Tránh nested loops không cần thiết trên tập dữ liệu lớn.
- Sử dụng cấu trúc dữ liệu phù hợp (HashMap cho search O(1), TreeSet cho sorted data).

### 5.2. Concurrency Patterns
- **Lock-free Programming:** Sử dụng atomic operations (CAS - Compare And Swap) thay vì locks để giảm contention.
- **Actor Model:** Mỗi actor xử lý message tuần tự, không cần lock (dùng trong Akka, Erlang/Elixir).
- **Async/Await:** Giải phóng thread trong khi chờ I/O, tăng throughput cho server.
- **Batch Processing:** Gom nhiều request nhỏ thành một batch lớn để gửi DB hoặc gọi API bên ngoài (giảm overhead network).

### 5.3. Memory Management
- **Object Reuse:** Tái sử dụng object thay vì tạo mới liên tục (đặc biệt trong vòng loop).
- **Stream Processing:** Xử lý dữ liệu lớn dưới dạng stream thay vì load hết vào RAM.
- **Garbage Collection Tuning:** (Với Java/Go/.NET) Chọn GC algorithm phù hợp (G1GC, ZGC) và tune parameters để giảm stop-the-world time.

## 6. Network Optimization

- **HTTP/2 & HTTP/3 (QUIC):** Multiplexing requests trên cùng một connection, giảm latency đáng kể so với HTTP/1.1.
- **Compression:** Gzip, Brotli cho text responses.
- **Protocol Buffers / gRPC:** Nhỏ gọn và nhanh hơn JSON/REST rất nhiều cho communication nội bộ giữa các microservices.
- **Keep-Alive:** Duy trì kết nối TCP để tránh overhead của 3-way handshake.

## 7. Quy trình tối ưu hóa thực tế

1.  **Baseline:** Đo hiệu năng hiện tại (RPS, Latency p95/p99, CPU/Mem usage).
2.  **Identify:** Dùng Profiler tìm bottleneck (thường là DB query chậm, lock contention, hoặc thuật toán kém).
3.  **Hypothesize:** Đưa ra giả thuyết nguyên nhân và giải pháp.
4.  **Implement:** Áp dụng thay đổi (nhớ viết test!).
5.  **Measure:** Đo lại xem có cải thiện không. Nếu không, revert và thử hướng khác.
6.  **Automate:** Thêm monitoring/alerting để phát hiện sớm nếu hiệu năng giảm trong tương lai.

## ✅ Checklist kỹ năng
- [ ] Thành thạo ít nhất một công cụ Profiler cho ngôn ngữ chính.
- [ ] Đọc hiểu và tối ưu được Execution Plan của SQL.
- [ ] Triển khai được chiến lược caching giải quyết được Cache Stampede.
- [ ] Hiểu và áp dụng được Async I/O để tăng throughput.
- [ ] Biết cách tune Connection Pool và Garbage Collector.
- [ ] Sử dụng được gRPC/Protobuf thay cho JSON trong internal services.

## 📚 Tài liệu tham khảo
- [High Performance MySQL](https://www.oreilly.com/library/view/high-performance-mysql/9781492080503/)
- [Systems Performance: Enterprise and the Cloud](https://www.brendangregg.com/books/systems-performance-enterprise-and-the-cloud.html) - Brendan Gregg
- [The Art of Computer Programming](https://www-cs-faculty.stanford.edu/~knuth/taocp.html) - Donald Knuth
