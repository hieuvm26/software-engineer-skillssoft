# 🗄️ Database Management

## 📋 Mục tiêu học tập

Sau khi hoàn thành module này, bạn sẽ:
- Thiết kế được database schema chuẩn hóa cho ứng dụng thực tế
- Viết thành thạo complex SQL queries với multiple joins
- Hiểu sâu về indexing, transactions và optimization
- Phân biệt được khi nào dùng SQL vs NoSQL
- Áp dụng được CAP Theorem trong thiết kế hệ thống
- Sử dụng thành thạo ORM frameworks

---

## 1. Relational Databases (SQL)

### 1.1. Khái niệm cơ bản

**Relational Database** là hệ quản trị cơ sở dữ liệu dựa trên mô hình quan hệ, sử dụng các bảng (tables) để lưu trữ dữ liệu có cấu trúc.

**Popular RDBMS**: PostgreSQL, MySQL, MariaDB, SQLite, Oracle, SQL Server

### 1.2. Database Design & Normalization

#### **Entity-Relationship Diagram (ERD)**

Các thành phần chính:
- **Entity**: Đối tượng cần lưu trữ (User, Product, Order)
- **Attribute**: Thuộc tính của entity (id, name, email)
- **Relationship**: Mối quan hệ giữa các entities
  - One-to-One (1:1)
  - One-to-Many (1:N)
  - Many-to-Many (N:M)

#### **Normalization (Chuẩn hóa)**

Mục đích: Giảm redundancy, cải thiện data integrity

| Normal Form | Yêu cầu | Ví dụ vi phạm | Cách sửa |
|-------------|---------|---------------|----------|
| **1NF** | Atomic values, no repeating groups | Column chứa nhiều giá trị (comma-separated) | Tách thành nhiều rows |
| **2NF** | 1NF + No partial dependency | Non-key column phụ thuộc vào part of composite key | Tách thành bảng riêng |
| **3NF** | 2NF + No transitive dependency | Non-key column phụ thuộc vào non-key column | Tách thành bảng riêng |
| **BCNF** | 3NF + Every determinant is candidate key | Overlapping candidate keys | Further decomposition |

**Ví dụ thực tế:**

```sql
-- ❌ BEFORE (Unnormalized - violates 1NF)
CREATE TABLE orders_unnormalized (
    order_id INT,
    customer_name VARCHAR(100),
    customer_email VARCHAR(100),
    products TEXT,  -- "Product1,Product2,Product3" - VIOLATES 1NF
    product_prices TEXT  -- "10.00,20.00,15.00"
);

-- ✅ AFTER (Normalized to 3NF)
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    customer_name VARCHAR(100),
    customer_email VARCHAR(100) UNIQUE
);

CREATE TABLE products (
    product_id INT PRIMARY KEY,
    product_name VARCHAR(100),
    price DECIMAL(10, 2)
);

CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT,
    order_date TIMESTAMP,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

CREATE TABLE order_items (
    order_item_id INT PRIMARY KEY,
    order_id INT,
    product_id INT,
    quantity INT,
    unit_price DECIMAL(10, 2),
    FOREIGN KEY (order_id) REFERENCES orders(order_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id)
);
```

### 1.3. SQL Queries Chi Tiết

#### **CRUD Operations**

```sql
-- CREATE (Insert)
INSERT INTO customers (customer_id, customer_name, customer_email)
VALUES (1, 'John Doe', 'john@example.com'),
       (2, 'Jane Smith', 'jane@example.com');

-- READ (Select)
SELECT * FROM customers;
SELECT customer_name, customer_email FROM customers WHERE customer_id = 1;

-- UPDATE
UPDATE customers 
SET customer_email = 'newemail@example.com' 
WHERE customer_id = 1;

-- DELETE
DELETE FROM customers WHERE customer_id = 1;
```

#### **Complex Joins**

```sql
-- INNER JOIN (chỉ lấy matching records)
SELECT 
    o.order_id,
    c.customer_name,
    p.product_name,
    oi.quantity,
    oi.unit_price,
    (oi.quantity * oi.unit_price) AS total
FROM orders o
INNER JOIN customers c ON o.customer_id = c.customer_id
INNER JOIN order_items oi ON o.order_id = oi.order_id
INNER JOIN products p ON oi.product_id = p.product_id
WHERE o.order_date >= '2024-01-01';

-- LEFT JOIN (tất cả từ left table + matching từ right)
SELECT 
    c.customer_name,
    COUNT(o.order_id) AS total_orders
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.customer_name;

-- RIGHT JOIN (tất cả từ right table + matching từ left)
SELECT 
    p.product_name,
    SUM(oi.quantity) AS total_sold
FROM order_items oi
RIGHT JOIN products p ON oi.product_id = p.product_id
GROUP BY p.product_id, p.product_name;

-- FULL OUTER JOIN (tất cả từ cả 2 tables)
-- MySQL không hỗ trợ trực tiếp, dùng UNION
SELECT * FROM table1
LEFT JOIN table2 ON table1.id = table2.id
UNION
SELECT * FROM table1
RIGHT JOIN table2 ON table1.id = table2.id;

-- SELF JOIN (join table với chính nó)
SELECT 
    e.employee_name,
    m.employee_name AS manager_name
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.employee_id;
```

#### **Subqueries & CTEs**

```sql
-- Subquery trong WHERE
SELECT customer_name, email
FROM customers
WHERE customer_id IN (
    SELECT customer_id 
    FROM orders 
    WHERE order_date >= '2024-01-01'
);

-- Subquery trong SELECT
SELECT 
    c.customer_name,
    (SELECT COUNT(*) FROM orders o WHERE o.customer_id = c.customer_id) AS order_count
FROM customers c;

-- Common Table Expression (CTE) - WITH clause
WITH customer_orders AS (
    SELECT 
        c.customer_id,
        c.customer_name,
        COUNT(o.order_id) AS order_count,
        SUM(oi.quantity * oi.unit_price) AS total_spent
    FROM customers c
    LEFT JOIN orders o ON c.customer_id = o.customer_id
    LEFT JOIN order_items oi ON o.order_id = oi.order_id
    GROUP BY c.customer_id, c.customer_name
),
vip_customers AS (
    SELECT * FROM customer_orders
    WHERE total_spent > 1000
)
SELECT * FROM vip_customers
ORDER BY total_spent DESC;

-- Recursive CTE (for hierarchical data)
WITH RECURSIVE employee_hierarchy AS (
    -- Base case: CEO (no manager)
    SELECT employee_id, employee_name, manager_id, 1 AS level
    FROM employees
    WHERE manager_id IS NULL
    
    UNION ALL
    
    -- Recursive case
    SELECT e.employee_id, e.employee_name, e.manager_id, eh.level + 1
    FROM employees e
    INNER JOIN employee_hierarchy eh ON e.manager_id = eh.employee_id
)
SELECT * FROM employee_hierarchy
ORDER BY level, employee_name;
```

#### **Aggregations & Window Functions**

```sql
-- Basic Aggregations
SELECT 
    DATE(order_date) AS order_day,
    COUNT(*) AS total_orders,
    SUM(quantity * unit_price) AS total_revenue,
    AVG(quantity * unit_price) AS avg_order_value,
    MIN(order_date) AS first_order,
    MAX(order_date) AS last_order
FROM orders o
JOIN order_items oi ON o.order_id = oi.order_id
GROUP BY DATE(order_date)
HAVING COUNT(*) > 5  -- Filter after grouping
ORDER BY total_revenue DESC;

-- Window Functions
SELECT 
    customer_name,
    order_date,
    total_amount,
    -- Running total
    SUM(total_amount) OVER (
        PARTITION BY customer_id 
        ORDER BY order_date
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_total,
    -- Rank within customer
    RANK() OVER (
        PARTITION BY customer_id 
        ORDER BY total_amount DESC
    ) AS rank_by_amount,
    -- Row number
    ROW_NUMBER() OVER (
        ORDER BY order_date
    ) AS row_num,
    -- Compare with previous order
    LAG(total_amount, 1) OVER (
        PARTITION BY customer_id 
        ORDER BY order_date
    ) AS previous_order_amount,
    -- Moving average (last 3 orders)
    AVG(total_amount) OVER (
        PARTITION BY customer_id 
        ORDER BY order_date
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
    ) AS moving_avg_3
FROM customer_orders;

-- NTILE for quartiles/percentiles
SELECT 
    customer_name,
    total_spent,
    NTILE(4) OVER (ORDER BY total_spent DESC) AS spending_quartile
FROM customer_orders;
```

### 1.4. Indexing & Performance Optimization

#### **Types of Indexes**

```sql
-- B-Tree Index (default, good for equality and range queries)
CREATE INDEX idx_customer_email ON customers(email);
CREATE INDEX idx_order_date ON orders(order_date);

-- Composite Index (multiple columns)
CREATE INDEX idx_orders_customer_date ON orders(customer_id, order_date);
-- Query phải match leftmost prefix
-- ✅ WHERE customer_id = 1 AND order_date = '2024-01-01'
-- ✅ WHERE customer_id = 1
-- ❌ WHERE order_date = '2024-01-01' (không dùng index)

-- Unique Index
CREATE UNIQUE INDEX idx_unique_email ON customers(email);

-- Partial Index (chỉ index một subset)
CREATE INDEX idx_active_users ON users(email) WHERE active = true;

-- Covering Index (include all columns needed by query)
CREATE INDEX idx_order_covering ON orders(customer_id, order_date) 
INCLUDE (total_amount);

-- Full-Text Index (for text search)
CREATE FULLTEXT INDEX idx_product_search ON products(product_name, description);
-- Usage:
SELECT * FROM products 
WHERE MATCH(product_name, description) AGAINST('laptop' IN NATURAL LANGUAGE MODE);
```

#### **Query Optimization Techniques**

```sql
-- ❌ BAD: SELECT * (fetches unnecessary columns)
SELECT * FROM orders WHERE customer_id = 1;

-- ✅ GOOD: Select only needed columns
SELECT order_id, order_date, total_amount 
FROM orders 
WHERE customer_id = 1;

-- ❌ BAD: Function on indexed column (prevents index usage)
SELECT * FROM orders WHERE DATE(order_date) = '2024-01-01';

-- ✅ GOOD: Use range query
SELECT * FROM orders 
WHERE order_date >= '2024-01-01' AND order_date < '2024-01-02';

-- ❌ BAD: Leading wildcard in LIKE
SELECT * FROM products WHERE product_name LIKE '%laptop%';

-- ✅ GOOD: Trailing wildcard (can use index)
SELECT * FROM products WHERE product_name LIKE 'laptop%';

-- ❌ BAD: OR conditions that can't use indexes
SELECT * FROM orders WHERE customer_id = 1 OR YEAR(order_date) = 2024;

-- ✅ GOOD: UNION ALL instead
SELECT * FROM orders WHERE customer_id = 1
UNION ALL
SELECT * FROM orders WHERE order_date >= '2024-01-01' AND order_date < '2025-01-01';

-- Use EXPLAIN to analyze query plan
EXPLAIN ANALYZE
SELECT o.order_id, c.customer_name
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
WHERE o.order_date >= '2024-01-01';
```

### 1.5. Transactions & ACID Properties

#### **ACID Properties**

- **Atomicity**: Tất cả hoặc không gì cả (all or nothing)
- **Consistency**: Database luôn ở trạng thái valid
- **Isolation**: Các transaction không ảnh hưởng lẫn nhau
- **Durability**: Một khi commit, data tồn tại vĩnh viễn

#### **Transaction Control**

```sql
-- Start transaction
BEGIN TRANSACTION; -- hoặc START TRANSACTION;

-- Multiple operations
UPDATE accounts SET balance = balance - 100 WHERE account_id = 1;
UPDATE accounts SET balance = balance + 100 WHERE account_id = 2;

-- Commit if everything OK
COMMIT;

-- Rollback if error
ROLLBACK;

-- Savepoint (partial rollback)
BEGIN TRANSACTION;

UPDATE accounts SET balance = balance - 100 WHERE account_id = 1;
SAVEPOINT step1;

UPDATE accounts SET balance = balance + 100 WHERE account_id = 2;
-- Oops, error detected
ROLLBACK TO step1; -- Only rollback to savepoint

COMMIT;
```

#### **Isolation Levels**

```sql
-- Read Uncommitted (lowest, allows dirty reads)
SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;

-- Read Committed (default in most DBs, prevents dirty reads)
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;

-- Repeatable Read (prevents non-repeatable reads)
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

-- Serializable (highest, full isolation)
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
```

**Concurrency Problems:**

| Problem | Description | Prevented by |
|---------|-------------|--------------|
| Dirty Read | Đọc uncommitted data | Read Committed+ |
| Non-repeatable Read | Same query returns different results | Repeatable Read+ |
| Phantom Read | New rows appear in repeated query | Serializable |
| Lost Update | Two updates overwrite each other | Proper locking |

---

## 2. NoSQL Databases

### 2.1. Khi nào dùng NoSQL?

| Tiêu chí | SQL (RDBMS) | NoSQL |
|----------|-------------|-------|
| **Data Structure** | Structured, fixed schema | Unstructured, flexible schema |
| **Scalability** | Vertical (scale up) | Horizontal (scale out) |
| **Transactions** | Multi-row ACID | Limited hoặc eventual consistency |
| **Query Complexity** | Complex joins, aggregations | Simple queries, denormalized |
| **Use Cases** | Financial systems, ERP | Real-time apps, IoT, content management |

### 2.2. CAP Theorem

Trong distributed systems, bạn chỉ có thể chọn 2 trong 3:

- **Consistency**: Mọi node thấy cùng data tại cùng thời điểm
- **Availability**: Mọi request nhận response (success/failure)
- **Partition Tolerance**: System hoạt động dù có network partitions

**Thực tế**: Partition tolerance là bắt buộc → Chọn giữa CP hoặc AP

| Type | Examples | Trade-off | Use Case |
|------|----------|-----------|----------|
| **CP** | MongoDB, HBase, Redis | Consistency + Partition Tolerance | Banking, inventory |
| **AP** | Cassandra, DynamoDB, CouchDB | Availability + Partition Tolerance | Social media, caching |

### 2.3. Document Databases (MongoDB)

```javascript
// Insert Document
db.users.insertOne({
    _id: ObjectId("..."),
    name: "John Doe",
    email: "john@example.com",
    age: 30,
    addresses: [  // Embedded document
        { type: "home", street: "123 Main St", city: "NYC" },
        { type: "work", street: "456 Business Ave", city: "LA" }
    ],
    orders: [  // References
        ObjectId("order1"),
        ObjectId("order2")
    ],
    createdAt: ISODate("2024-01-01T00:00:00Z")
});

// Query Documents
db.users.find({ age: { $gte: 25 } });
db.users.find({ "addresses.city": "NYC" });
db.users.find({ 
    $and: [
        { age: { $gte: 25 } },
        { "addresses.type": "home" }
    ]
});

// Aggregation Pipeline
db.orders.aggregate([
    { $match: { status: "completed", date: { $gte: ISODate("2024-01-01") } } },
    { $unwind: "$items" },
    { $group: {
        _id: "$items.productId",
        totalSold: { $sum: "$items.quantity" },
        revenue: { $sum: { $multiply: ["$items.quantity", "$items.price"] } }
    }},
    { $sort: { revenue: -1 } },
    { $limit: 10 }
]);

// Indexing
db.users.createIndex({ email: 1 }, { unique: true });
db.orders.createIndex({ customerId: 1, date: -1 });
db.products.createIndex({ tags: 1 });  // Multikey index
```

### 2.4. Key-Value Stores (Redis)

```bash
# String operations
SET user:1000:name "John Doe"
GET user:1000:name
MSET user:1000:email "john@example.com" user:1000:age "30"
MGET user:1000:name user:1000:email

# Hash (object-like)
HSET user:1000 name "John Doe" email "john@example.com" age 30
HGET user:1000 name
HGETALL user:1000
HINCRBY user:1000 age 1

# List (queue)
LPUSH tasks "task1" "task2" "task3"
RPOP tasks  # Process from end

# Set (unique items)
SADD tags:article:100 "tech" "programming" "python"
SMEMBERS tags:article:100
SINTER tags:article:100 tags:article:101  # Intersection

# Sorted Set (leaderboards)
ZADD leaderboard 1000 "player1" 950 "player2" 1100 "player3"
ZREVRANGE leaderboard 0 9 WITHSCORES  # Top 10
ZRANK leaderboard "player1"

# Expiration (caching)
SET cache:user:1000 "{...}" EX 3600  # Expire in 1 hour
TTL cache:user:1000

# Pub/Sub (real-time)
PUBLISH notifications "New message!"
SUBSCRIBE notifications
```

### 2.5. Wide-Column Stores (Cassandra)

```cql
-- Create Keyspace
CREATE KEYSPACE IF NOT EXISTS myapp
WITH replication = {
    'class': 'NetworkTopologyStrategy',
    'datacenter1': 3
};

USE myapp;

-- Create Table (denormalized by design)
CREATE TABLE user_activity (
    user_id UUID,
    activity_date DATE,
    activity_time TIME,
    activity_type TEXT,
    details TEXT,
    PRIMARY KEY ((user_id, activity_date), activity_time)
) WITH CLUSTERING ORDER BY (activity_time DESC);

-- Query patterns (must include partition key)
SELECT * FROM user_activity 
WHERE user_id = 123e4567-e89b-12d3-a456-426614174000 
AND activity_date = '2024-01-15';

-- Materialized View (automatic denormalization)
CREATE MATERIALIZED VIEW activity_by_type AS
SELECT user_id, activity_date, activity_type, activity_time, details
FROM user_activity
WHERE activity_type IS NOT NULL
PRIMARY KEY (activity_type, user_id, activity_date, activity_time);
```

---

## 3. ORM (Object-Relational Mapping)

### 3.1. SQLAlchemy (Python)

```python
from sqlalchemy import create_engine, Column, Integer, String, ForeignKey, DateTime
from sqlalchemy.orm import declarative_base, relationship, sessionmaker
from datetime import datetime

Base = declarative_base()

# Define Models
class Customer(Base):
    __tablename__ = 'customers'
    
    id = Column(Integer, primary_key=True)
    name = Column(String(100), nullable=False)
    email = Column(String(100), unique=True, nullable=False)
    created_at = Column(DateTime, default=datetime.utcnow)
    
    orders = relationship('Order', back_populates='customer', lazy='dynamic')
    
    def __repr__(self):
        return f"<Customer(name='{self.name}', email='{self.email}')>"

class Order(Base):
    __tablename__ = 'orders'
    
    id = Column(Integer, primary_key=True)
    customer_id = Column(Integer, ForeignKey('customers.id'), nullable=False)
    order_date = Column(DateTime, default=datetime.utcnow)
    total_amount = Column(Integer, default=0)
    
    customer = relationship('Customer', back_populates='orders')
    items = relationship('OrderItem', back_populates='order', cascade='all, delete-orphan')

class OrderItem(Base):
    __tablename__ = 'order_items'
    
    id = Column(Integer, primary_key=True)
    order_id = Column(Integer, ForeignKey('orders.id'), nullable=False)
    product_id = Column(Integer, nullable=False)
    quantity = Column(Integer, nullable=False)
    unit_price = Column(Integer, nullable=False)
    
    order = relationship('Order', back_populates='items')

# Setup
engine = create_engine('postgresql://user:pass@localhost/mydb')
Base.metadata.create_all(engine)
Session = sessionmaker(bind=engine)
session = Session()

# CRUD Operations
# Create
new_customer = Customer(name='John Doe', email='john@example.com')
session.add(new_customer)
session.commit()

# Read
customer = session.query(Customer).filter_by(email='john@example.com').first()
all_customers = session.query(Customer).all()

# Update
customer.name = 'John Smith'
session.commit()

# Delete
session.delete(customer)
session.commit()

# Complex Query
results = session.query(
    Customer.name,
    func.count(Order.id).label('order_count'),
    func.sum(Order.total_amount).label('total_spent')
).join(Order).group_by(Customer.id).having(func.sum(Order.total_amount) > 1000).all()

# Eager Loading (avoid N+1 problem)
customers = session.query(Customer).options(
    joinedload(Customer.orders).joinedload(Order.items)
).all()
```

### 3.2. Prisma (TypeScript/Node.js)

```typescript
// schema.prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
}

model Customer {
  id        Int      @id @default(autoincrement())
  name      String
  email     String   @unique
  createdAt DateTime @default(now())
  orders    Order[]
}

model Order {
  id          Int         @id @default(autoincrement())
  customerId  Int
  customer    Customer    @relation(fields: [customerId], references: [id])
  orderDate   DateTime    @default(now())
  totalAmount Int         @default(0)
  items       OrderItem[]
}

model OrderItem {
  id        Int     @id @default(autoincrement())
  orderId   Int
  order     Order   @relation(fields: [orderId], references: [id])
  productId Int
  quantity  Int
  unitPrice Int
}

// Usage in code
import { PrismaClient } from '@prisma/client'
const prisma = new PrismaClient()

// Create
const customer = await prisma.customer.create({
  data: {
    name: 'John Doe',
    email: 'john@example.com',
    orders: {
      create: {
        totalAmount: 100,
        items: {
          create: { productId: 1, quantity: 2, unitPrice: 50 }
        }
      }
    }
  }
})

// Read with relations
const customers = await prisma.customer.findMany({
  include: {
    orders: {
      include: { items: true }
    }
  },
  where: {
    email: { contains: '@example.com' }
  },
  orderBy: { createdAt: 'desc' },
  take: 10
})

// Update
await prisma.customer.update({
  where: { id: 1 },
  data: { name: 'John Smith' }
})

// Transaction
await prisma.$transaction(async (tx) => {
  const order = await tx.order.create({ data: {...} })
  await tx.orderItem.createMany({ data: [...] })
  await tx.customer.update({
    where: { id: customerId },
    data: { /* update stats */ }
  })
})
```

---

## 4. Database Scaling Strategies

### 4.1. Replication

```
Master-Slave Architecture:
┌─────────────┐
│   Master    │ ← Writes only
│  (Read-Write)│
└──────┬──────┘
       │
       ├──────────────┐
       ▼              ▼
┌─────────────┐ ┌─────────────┐
│   Slave 1   │ │   Slave 2   │ ← Reads only
│  (Read-Only)│ │  (Read-Only)│
└─────────────┘ └─────────────┘
```

**Types**:
- **Synchronous**: Data written to master and slave before ack (strong consistency)
- **Asynchronous**: Data written to master first, replicated later (eventual consistency)

### 4.2. Sharding/Partitioning

```
Horizontal Partitioning (Sharding):
┌─────────────────────────────────────────┐
│         Shard 1 (users A-M)             │
│  id | name | email | ...                │
├─────────────────────────────────────────┤
│         Shard 2 (users N-Z)             │
│  id | name | email | ...                │
└─────────────────────────────────────────┘
```

**Sharding Strategies**:
- **Range-based**: Shard by range of key (A-M, N-Z)
- **Hash-based**: shard_id = hash(key) % num_shards
- **Directory-based**: Lookup table maps key to shard

### 4.3. Connection Pooling

```python
# SQLAlchemy connection pool
engine = create_engine(
    'postgresql://user:pass@localhost/mydb',
    pool_size=10,           # Number of connections to keep open
    max_overflow=20,        # Extra connections when pool exhausted
    pool_timeout=30,        # Seconds to wait for connection
    pool_recycle=1800,      # Recycle connections after 30 min
    pool_pre_ping=True      # Verify connection before use
)
```

---

## ✅ Checklist hoàn thành

- [ ] Thiết kế được ERD cho hệ thống phức tạp
- [ ] Chuẩn hóa database đến 3NF
- [ ] Viết complex queries với 5+ joins
- [ ] Sử dụng thành thạo window functions
- [ ] Tạo và optimize indexes
- [ ] Đọc hiểu EXPLAIN plans
- [ ] Implement transactions với proper isolation levels
- [ ] Giải thích được CAP Theorem
- [ ] Chọn đúng database type cho use case
- [ ] Sử dụng thành thạo ít nhất 1 ORM
- [ ] Implement connection pooling
- [ ] Hiểu replication và sharding strategies

---

## 📖 Tài liệu học tập

### Sách
- "Database System Concepts" - Abraham Silberschatz
- "SQL Performance Explained" - Markus Winand
- "Designing Data-Intensive Applications" - Martin Kleppmann (Chapters 2-3)

### Thực hành
- PostgreSQL Tutorial: https://www.postgresqltutorial.com
- LeetCode Database Problems: https://leetcode.com/problemset/database
- HackerRank SQL Track: https://hackerrank.com/domains/sql

---

**Previous Topic**: [Algorithms & Problem Solving](01-algorithms-problem-solving.md) | **Next Topic**: [Web Development Fundamentals →](03-web-development-fundamentals.md)
