# 02. Database Management

## 🎯 Mục tiêu
Thành thạo việc thiết kế, truy vấn và tối ưu hóa cơ sở dữ liệu. Hiểu rõ khi nào dùng SQL, khi nào dùng NoSQL và cách scale database cho hệ thống lớn.

---

## 1. Relational Database (SQL)

### 1.1. Thiết kế Schema & Normalization
*   **Normalization (Chuẩn hóa):** Quá trình tổ chức dữ liệu để giảm thiểu trùng lặp và tăng tính nhất quán.
    *   **1NF:** Loại bỏ nhóm lặp, mỗi ô chứa 1 giá trị nguyên tử.
    *   **2NF:** Đạt 1NF + các cột không khóa phụ thuộc hoàn toàn vào khóa chính.
    *   **3NF:** Đạt 2NF + không có phụ thuộc bắc cầu (cột không khóa không phụ thuộc vào cột không khóa khác).
    *   *Lưu ý:* Đôi khi cần **Denormalization** (chấp nhận dư thừa) để tăng hiệu năng đọc (OLAP).

### 1.2. Complex Queries
*   **Joins:** INNER, LEFT, RIGHT, FULL OUTER, CROSS. Hiểu rõ execution plan để tránh Cartesian product.
*   **Subqueries:** Correlated vs Non-correlated.
*   **Aggregations:** GROUP BY, HAVING (lọc sau khi group), WINDOW FUNCTIONS (`ROW_NUMBER`, `RANK`, `LEAD`, `LAG`).
*   **CTE (Common Table Expressions):** Dùng `WITH` để query dễ đọc hơn, đặc biệt hữu ích cho Recursive queries (cây phân cấp).

### 1.3. Indexing (Chỉ mục)
*   **Tại sao cần:** Tăng tốc độ tìm kiếm từ O(n) xuống O(log n).
*   **Loại index:**
    *   **B-Tree:** Mặc định, tốt cho range queries, equality, sorting.
    *   **Hash:** Tốt cho equality (=) chính xác, không tốt cho range.
    *   **Bitmap:** Tốt cho cột có ít giá trị distinct (gender, status).
    *   **Composite Index:** Index trên nhiều cột. Quy tắc "Leftmost Prefix" (cột đầu tiên trong WHERE phải là cột đầu tiên của index).
*   **Trade-off:** Index làm tăng tốc độ ĐỌC nhưng làm chậm tốc độ GHI (INSERT/UPDATE/DELETE) vì phải update index tree.

### 1.4. Transactions & ACID
*   **Atomicity:** Tất cả hoặc không gì cả (All or Nothing).
*   **Consistency:** Dữ liệu luôn ở trạng thái hợp lệ sau transaction.
*   **Isolation:** Các transaction chạy song song không can thiệp nhau.
    *   **Levels:** Read Uncommitted -> Read Committed -> Repeatable Read -> Serializable (tăng dần độ chặt, giảm hiệu năng).
*   **Durability:** Khi đã commit thì không mất dù có lỗi phần cứng.

---

## 2. NoSQL Databases

Dùng khi dữ liệu phi cấu trúc, schema thay đổi thường xuyên, hoặc cần scale ngang cực lớn.

### 2.1. Document Stores (MongoDB, Couchbase)
*   **Cấu trúc:** JSON/BSON documents.
*   **Ưu điểm:** Schema linh hoạt, development nhanh, phù hợp data dạng cây/nested.
*   **Use case:** CMS, User profiles, Catalogs.
*   **Nhược điểm:** Giao dịch phức tạp (multi-document transaction hỗ trợ hạn chế), join khó.

### 2.2. Key-Value Stores (Redis, DynamoDB)
*   **Cấu trúc:** Cặp Key - Value đơn giản.
*   **Ưu điểm:** Tốc độ cực cao (in-memory), đơn giản.
*   **Use case:** Caching, Session storage, Shopping carts, Leaderboards.
*   **Nhược điểm:** Query phức tạp khó thực hiện.

### 2.3. Wide-Column Stores (Cassandra, HBase)
*   **Cấu trúc:** Rows và Columns nhưng column family linh hoạt.
*   **Ưu điểm:** Write cực nhanh, scale ngang vô hạn, không có SPOF.
*   **Use case:** IoT data, Time-series data, Logging systems.
*   **Nhược điểm:** Không hỗ trợ join, query bị giới hạn (phải biết key để query).

### 2.4. Graph Databases (Neo4j)
*   **Cấu trúc:** Nodes, Edges, Properties.
*   **Ưu điểm:** Query quan hệ phức tạp cực nhanh.
*   **Use case:** Social networks, Fraud detection, Recommendation engines.

---

## 3. ORM (Object-Relational Mapping)

Công cụ map object code sang bảng database.
*   **Popular:** Hibernate (Java), Entity Framework (.NET), SQLAlchemy/Django ORM (Python), Prisma/Sequelize (Node.js).
*   **Lợi ích:** Code nhanh, an toàn kiểu dữ liệu, tránh SQL injection.
*   **Nguy hiểm:**
    *   **N+1 Problem:** Query 1 list objects, sau đó loop để query thêm thông tin liên quan -> sinh ra N+1 câu query SQL.
        *   *Khắc phục:* Dùng Eager Loading (`JOIN` hoặc `IN`).
    *   **Performance overhead:** ORM sinh SQL không tối ưu bằng tay.
*   **Lời khuyên:** Dùng ORM cho CRUD thông thường, dùng Raw SQL/Query Builder cho báo cáo phức tạp.

---

## 4. Database Scaling Strategies

### 4.1. Vertical Scaling (Scale Up)
*   Tăng RAM, CPU cho server DB.
*   **Giới hạn:** Phần cứng có giới hạn vật lý và chi phí tăng phi tuyến.

### 4.2. Horizontal Scaling (Scale Out)
*   **Replication (Master-Slave):**
    *   Master nhận ghi (Write), Slaves nhận đọc (Read).
    *   Giải quyết: Load đọc cao.
    *   Vấn đề: Replication lag (dữ liệu slave trễ hơn master).
*   **Sharding (Phân mảnh):**
    *   Chia bảng lớn thành nhiều bảng nhỏ dựa trên Shard Key (ví dụ: `user_id % 10`).
    *   Giải quyết: Load ghi cao, dung lượng lớn.
    *   Vấn đề: Khó query chéo shard, khó rebalance khi thêm node.

### 4.3. Connection Pooling
*   Tạo sẵn một pool kết nối DB để tái sử dụng, tránh chi phí thiết lập kết nối (handshake) cho mỗi request.
*   Công cụ: PgBouncer (PostgreSQL), HikariCP (Java).

---

## ✅ Checklist: Database Management

| Kỹ năng | Mức độ | Cách kiểm tra |
| :--- | :--- | :--- |
| Thiết kế Schema chuẩn 3NF | ⬜⬜⬜⬜⬜ | Vẽ ERD cho hệ thống e-commerce? |
| Viết Complex SQL | ⬜⬜⬜⬜⬜ | Dùng Window Functions, CTE thành thạo? |
| Tối ưu Index | ⬜⬜⬜⬜⬜ | Giải thích được Execution Plan? |
| Hiểu ACID & Isolation Levels | ⬜⬜⬜⬜⬜ | Phân biệt được Repeatable Read vs Read Committed? |
| Chọn đúng loại NoSQL | ⬜⬜⬜⬜⬜ | Khi nào dùng Redis vs MongoDB vs Cassandra? |
| Xử lý N+1 Problem | ⬜⬜⬜⬜⬜ | Phát hiện và fix lỗi này trong ORM? |
| Replication & Sharding | ⬜⬜⬜⬜⬜ | Hiểu cơ chế hoạt động và trade-off? |

---

## 📚 Tài nguyên học tập

*   **Sách:**
    *   *"Designing Data-Intensive Applications"* (Chương 1-5).
    *   *"SQL Performance Explained"* - Markus Winand.
*   **Thực hành:**
    *   Dùng `EXPLAIN ANALYZE` trong PostgreSQL để xem execution plan.
    *   Thử tạo dataset 1 triệu dòng và benchmark query có/không có index.
    *   Setup Master-Slave replication với Docker.

---
*Tiếp theo: [03-web-development-fundamentals.md](./03-web-development-fundamentals.md)*
