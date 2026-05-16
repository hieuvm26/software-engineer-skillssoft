# 02. Performance Optimization

## 🎯 Mục tiêu học tập
- Phân tích và xác định performance bottlenecks
- Tối ưu hóa database queries và indexing
- Tối ưu hóa code (CPU, Memory, I/O)
- Áp dụng caching strategies hiệu quả
- Tối ưu hóa network và frontend performance

---

## 1. Profiling & Bottleneck Analysis

### 1.1. Phương pháp luận
**"Premature optimization is the root of all evil" - Donald Knuth**

Quy trình tối ưu hóa đúng đắn:
1. **Measure**: Thu thập metrics, xác định vấn đề.
2. **Profile**: Tìm bottleneck chính (80/20 rule).
3. **Hypothesize**: Đề xuất giải pháp.
4. **Implement**: Áp dụng thay đổi.
5. **Verify**: Đo lại để confirm improvement.
6. **Repeat**: Lặp lại cho bottleneck tiếp theo.

### 1.2. Types of Bottlenecks
- **CPU-bound**: Code thực hiện nhiều tính toán.
- **Memory-bound**: Thiếu RAM, garbage collection overhead.
- **I/O-bound**: Đợi disk, network, database.
- **Lock contention**: Threads waiting for locks.

### 1.3. Profiling Tools

#### **Python**
```bash
# cProfile - Built-in profiler
python -m cProfile -o output.prof my_script.py
python -m snakeviz output.prof  # Visualize

# line_profiler - Line-by-line analysis
kernprof -l -v my_script.py

# memory_profiler - Memory usage per line
python -m memory_profiler my_script.py
```

```python
import cProfile
import pstats

def expensive_function():
    total = 0
    for i in range(1000000):
        total += i * i
    return total

# Profile specific function
profiler = cProfile.Profile()
profiler.enable()
expensive_function()
profiler.disable()

# Print stats
stats = pstats.Stats(profiler)
stats.sort_stats('cumulative').print_stats(10)
```

#### **Node.js**
```bash
# Built-in profiler
node --prof app.js
node --prof-process isolate-*.log

# Chrome DevTools for Node
node --inspect app.js

# clinic.js suite
npm install -g clinic
clinic doctor -- node app.js
clinic flame -- node app.js
```

#### **Java**
```bash
# VisualVM - GUI profiler
jvisualvm

# async-profiler - Low overhead
./profiler.sh -d 30 -f profile.html <pid>

# JFR (Java Flight Recorder)
java -XX:StartFlightRecording=duration=60s,filename=recording.jfr MyApp
```

---

## 2. Database Optimization

### 2.1. Query Optimization

#### **Analyze Execution Plans**
```sql
-- PostgreSQL
EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'test@example.com';

-- MySQL
EXPLAIN FORMAT=JSON SELECT * FROM orders WHERE user_id = 123;

-- SQL Server
SET STATISTICS IO ON;
SET STATISTICS TIME ON;
SELECT * FROM products WHERE category_id = 5;
```

**Đọc Execution Plan**:
- **Seq Scan / Table Scan**: Quét toàn bộ table (chậm với large tables).
- **Index Scan / Seek**: Sử dụng index (nhanh).
- **Cost**: Estimated execution cost.
- **Rows**: Estimated number of rows returned.
- **Actual Rows vs Estimated Rows**: Chênh lệch lớn => Statistics outdated.

#### **Common Query Anti-patterns**

❌ **BAD: SELECT ***
```sql
SELECT * FROM users;  -- Fetch unnecessary columns
```

✅ **GOOD: Select only needed columns**
```sql
SELECT id, name, email FROM users;
```

❌ **BAD: Function on indexed column**
```sql
SELECT * FROM orders WHERE DATE(created_at) = '2024-01-15';
-- Index on created_at không được sử dụng
```

✅ **GOOD: Range query**
```sql
SELECT * FROM orders 
WHERE created_at >= '2024-01-15 00:00:00' 
  AND created_at < '2024-01-16 00:00:00';
```

❌ **BAD: N+1 Query Problem**
```python
# Fetch 100 posts
posts = db.query("SELECT * FROM posts LIMIT 100")

# Execute 100 additional queries for authors
for post in posts:
    author = db.query("SELECT * FROM authors WHERE id = ?", post.author_id)
```

✅ **GOOD: Eager Loading with JOIN**
```python
posts = db.query("""
    SELECT p.*, a.name as author_name 
    FROM posts p 
    JOIN authors a ON p.author_id = a.id 
    LIMIT 100
""")
```

### 2.2. Indexing Strategies

#### **Types of Indexes**
- **B-Tree**: Default, good for equality and range queries.
- **Hash**: O(1) lookups, chỉ cho equality.
- **GiST/GiN**: Full-text search, geospatial data.
- **Covering Index**: Include all columns needed for query.

#### **Composite Indexes**
```sql
-- Index order matters!
CREATE INDEX idx_users_status_created ON users(status, created_at);

-- Query có thể sử dụng index:
SELECT * FROM users WHERE status = 'active' AND created_at > '2024-01-01';
SELECT * FROM users WHERE status = 'active';

-- Query KHÔNG thể sử dụng index efficiently:
SELECT * FROM users WHERE created_at > '2024-01-01';  -- Missing leading column
```

#### **Partial Indexes**
```sql
-- Index chỉ cho active users (smaller, faster)
CREATE INDEX idx_active_users_email ON users(email) WHERE status = 'active';
```

### 2.3. Connection Pooling

```python
# SQLAlchemy connection pool config
from sqlalchemy import create_engine

engine = create_engine(
    'postgresql://user:pass@localhost/db',
    pool_size=20,           # Number of connections to keep open
    max_overflow=10,        # Additional connections when pool exhausted
    pool_timeout=30,        # Seconds to wait for connection
    pool_recycle=3600,      # Recycle connections after 1 hour
    pool_pre_ping=True      # Verify connection before use
)
```

---

## 3. Code Optimization

### 3.1. Algorithmic Improvements

❌ **BAD: O(n²) complexity**
```python
def find_duplicates(items):
    duplicates = []
    for i in range(len(items)):
        for j in range(i + 1, len(items)):
            if items[i] == items[j]:
                duplicates.append(items[i])
    return duplicates
```

✅ **GOOD: O(n) với hash set**
```python
def find_duplicates(items):
    seen = set()
    duplicates = set()
    for item in items:
        if item in seen:
            duplicates.add(item)
        else:
            seen.add(item)
    return list(duplicates)
```

### 3.2. Memory Optimization

#### **Generators instead of Lists**
❌ **BAD: Load all into memory**
```python
def get_all_numbers():
    result = []
    for i in range(1000000):
        result.append(i * 2)
    return result

for num in get_all_numbers():  # 1M items in memory
    process(num)
```

✅ **GOOD: Generator (lazy evaluation)**
```python
def get_all_numbers():
    for i in range(1000000):
        yield i * 2

for num in get_all_numbers():  # One item at a time
    process(num)
```

#### **String Concatenation in Loops**
❌ **BAD: O(n²) string copies**
```python
result = ""
for i in range(10000):
    result += str(i)  # Creates new string each iteration
```

✅ **GOOD: Join list**
```python
result = "".join(str(i) for i in range(10000))
```

### 3.3. Async I/O for I/O-bound Tasks

```python
import asyncio
import aiohttp

# Synchronous (slow - sequential)
def fetch_urls_sync(urls):
    results = []
    for url in urls:
        response = requests.get(url)  # Blocking
        results.append(response.text)
    return results

# Asynchronous (fast - concurrent)
async def fetch_url(session, url):
    async with session.get(url) as response:
        return await response.text()

async def fetch_urls_async(urls):
    async with aiohttp.ClientSession() as session:
        tasks = [fetch_url(session, url) for url in urls]
        return await asyncio.gather(*tasks)

# Run
urls = ['http://example.com/1', 'http://example.com/2', ...]
results = asyncio.run(fetch_urls_async(urls))
```

---

## 4. Caching Deep Dive

### 4.1. Multi-level Caching Strategy

```text
┌─────────────────┐
│   Browser       │  Level 1: Browser Cache (Cache-Control, ETag)
│   Cache         │
└────────┬────────┘
         │
┌────────▼────────┐
│   CDN           │  Level 2: Edge Cache (Cloudflare, Akamai)
│   Cache         │
└────────┬────────┘
         │
┌────────▼────────┐
│   Application   │  Level 3: In-memory Cache (Redis, Memcached)
│   Cache         │
└────────┬────────┘
         │
┌────────▼────────┐
│   Database      │  Level 4: Query Cache, Buffer Pool
│   Cache         │
└─────────────────┘
```

### 4.2. Redis Advanced Patterns

#### **Cache-aside với Locking (Prevent Stampede)**
```python
import redis
import threading

redis_client = redis.Redis()

def get_user_with_lock(user_id):
    cache_key = f"user:{user_id}"
    
    # Try cache first
    cached = redis_client.get(cache_key)
    if cached:
        return json.loads(cached)
    
    # Acquire lock
    lock_key = f"lock:{cache_key}"
    lock_acquired = redis_client.set(lock_key, "1", nx=True, ex=10)
    
    if lock_acquired:
        try:
            # Double-check cache (another thread might have populated)
            cached = redis_client.get(cache_key)
            if cached:
                return json.loads(cached)
            
            # Fetch from DB
            user = db.get_user(user_id)
            
            # Populate cache
            redis_client.setex(cache_key, 300, json.dumps(user))
            
            return user
        finally:
            redis_client.delete(lock_key)
    else:
        # Wait and retry
        time.sleep(0.1)
        return get_user_with_lock(user_id)
```

#### **Probabilistic Early Expiration**
```python
import random

def get_user_early_expire(user_id):
    cache_key = f"user:{user_id}"
    cached = redis_client.get(cache_key)
    
    if cached:
        data = json.loads(cached)
        ttl = redis_client.ttl(cache_key)
        
        # If TTL < 20% of original, refresh asynchronously
        if ttl < 60:  # Original TTL was 300
            # Fire-and-forget refresh
            threading.Thread(target=refresh_cache, args=(user_id,)).start()
        
        return data
    
    # Cache miss - fetch normally
    return fetch_and_cache(user_id)
```

---

## 5. Network Optimization

### 5.1. HTTP/2 và HTTP/3

**HTTP/2 Benefits**:
- Multiplexing (multiple requests on single connection).
- Header compression (HPACK).
- Server push.
- Binary protocol (more efficient parsing).

**HTTP/3 (QUIC)**:
- Built on UDP instead of TCP.
- Faster connection establishment (0-RTT handshakes).
- Better handling of packet loss.

### 5.2. Compression

```nginx
# Enable Gzip compression
gzip on;
gzip_vary on;
gzip_min_length 1024;
gzip_proxied any;
gzip_types text/plain text/css text/xml text/javascript 
           application/javascript application/xml+rss application/json;
gzip_comp_level 6;

# Brotli (better than Gzip)
brotli on;
brotli_comp_level 6;
brotli_types text/plain text/css application/javascript application/json;
```

### 5.3. Connection Keep-Alive

```python
# ❌ BAD: New connection per request
for url in urls:
    response = requests.get(url)  # TCP handshake each time

# ✅ GOOD: Reuse connections
session = requests.Session()
for url in urls:
    response = session.get(url)  # Reuse TCP connection
```

---

## 6. Frontend Performance

### 6.1. Core Web Vitals

1. **LCP (Largest Contentful Paint)**: < 2.5s
   - Optimize: Server response time, resource load time, render blocking.

2. **FID (First Input Delay)**: < 100ms
   - Optimize: Reduce JavaScript execution time, break up long tasks.

3. **CLS (Cumulative Layout Shift)**: < 0.1
   - Optimize: Include size attributes for images/videos, reserve space for ads.

### 6.2. Code Splitting

```javascript
// React lazy loading
const Dashboard = lazy(() => import('./Dashboard'));
const Settings = lazy(() => import('./Settings'));

function App() {
  return (
    <Suspense fallback={<Loading />}>
      <Dashboard />
    </Suspense>
  );
}
```

### 6.3. Image Optimization

- Use modern formats: WebP, AVIF.
- Responsive images with `srcset`.
- Lazy loading: `<img loading="lazy">`.
- CDN with automatic optimization.

```html
<picture>
  <source srcset="image.avif" type="image/avif">
  <source srcset="image.webp" type="image/webp">
  <img src="image.jpg" alt="Description" loading="lazy" width="800" height="600">
</picture>
```

---

## 7. Checklist đánh giá kỹ năng

- [ ] Sử dụng thành thạo profiling tools cho ngôn ngữ chính.
- [ ] Đọc và hiểu database execution plans.
- [ ] Thiết kế indexes hiệu quả cho queries.
- [ ] Eliminate N+1 query problems.
- [ ] Implement connection pooling đúng cách.
- [ ] Tối ưu hóa algorithms (giảm Big O complexity).
- [ ] Áp dụng generators/streaming cho large datasets.
- [ ] Implement multi-level caching strategy.
- [ ] Prevent cache stampede với locking/early expiration.
- [ ] Configure HTTP/2, compression, keep-alive.
- [ ] Optimize Core Web Vitals cho frontend.

---

## 8. Bài tập thực hành

### Level 1: Basic
- Profile một ứng dụng và xác định top 3 slowest functions.
- Add indexes cho queries chậm trong database.
- Implement caching đơn giản với Redis.

### Level 2: Intermediate
- Fix N+1 query problem trong ORM-based application.
- Implement connection pooling và tune settings.
- Optimize images và enable compression trên web server.
- Refactor code để giảm memory allocation.

### Level 3: Advanced
- Design và implement multi-level caching system.
- Migrate từ HTTP/1.1 sang HTTP/2 hoặc HTTP/3.
- Perform load testing và identify breaking points.
- Optimize database cho 10x traffic increase (sharding, read replicas).
- Implement real-time performance monitoring dashboard.

---

## 9. Tài nguyên học tập
- **Books**: "High Performance MySQL", "Database Internals", "Systems Performance" (Brendan Gregg).
- **Tools**: Prometheus, Grafana, New Relic, Datadog, Blackfire, YourKit.
- **Guides**: Google Web Fundamentals (Performance), AWS Well-Architected Framework.
- **Practice**: Use production-like datasets cho testing, simulate high load với Apache JMeter/k6.
