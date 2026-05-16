# 01. Advanced System Design

## 🎯 Mục tiêu học tập
- Thiết kế các hệ thống phân tán phức tạp, quy mô lớn
- Hiểu sâu về Consistency, Availability, Partition Tolerance trade-offs
- Áp dụng các patterns: CQRS, Event Sourcing, Saga
- Thiết kế hệ thống High Availability và Fault Tolerant
- Giải quyết các bài toán system design interview

---

## 1. Distributed Systems Fundamentals

### 1.1. Fallacies of Distributed Computing
8 giả định sai lầm thường gặp:
1. The network is reliable. ❌
2. Latency is zero. ❌
3. Bandwidth is infinite. ❌
4. The network is secure. ❌
5. Topology doesn't change. ❌
6. There is one administrator. ❌
7. Transport cost is zero. ❌
8. The network is homogeneous. ❌

**Bài học**: Luôn thiết kế với assumption rằng network sẽ fail, latency sẽ cao, và mọi thứ có thể xảy ra.

### 1.2. Consistency Models Deep Dive

#### **Strong Consistency**
- Mọi read nhận được giá trị mới nhất từ write gần nhất.
- **Use cases**: Banking transactions, Inventory management.
- **Trade-off**: Higher latency, lower availability during partitions.

#### **Eventual Consistency**
- Nếu không có updates mới, eventually all reads will return the same value.
- **Use cases**: Social media feeds, DNS, Comments.
- **Trade-off**: Có thể đọc stale data trong thời gian ngắn.

#### **Causal Consistency**
- Các operations có quan hệ nhân-quả được thấy theo đúng thứ tự.
- **Use cases**: Chat systems, Collaborative editing.

#### **Read-Your-Writes Consistency**
- User luôn thấy updates của chính mình ngay lập tức.
- **Implementation**: Route user's writes và reads đến cùng một node, hoặc use version vectors.

```python
# Read-Your-Writes implementation với session sticky
class SessionAwareRouter:
    def __init__(self):
        self.user_last_write = {}  # user_id -> (node_id, timestamp)
    
    def route_read(self, user_id):
        if user_id in self.user_last_write:
            # Route to node where last write happened
            node_id, _ = self.user_last_write[user_id]
            return get_node(node_id)
        return get_any_replica()
    
    def route_write(self, user_id, data):
        node = get_primary_node()
        node.write(data)
        self.user_last_write[user_id] = (node.id, time.time())
```

---

## 2. Advanced Patterns

### 2.1. CQRS (Command Query Responsibility Segregation)

**Khái niệm**: Tách biệt read operations (Queries) và write operations (Commands).

**Kiến trúc**:
```text
┌─────────────┐      ┌──────────────┐      ┌─────────────┐
│   Command   │ ---> │ Write Model  │ ---> │   Event     │
│   (Write)   │      │   (DB)       │      │   Store     │
└─────────────┘      └──────────────┘      └──────┬──────┘
                                                   │
                                                   ▼
┌─────────────┐      ┌──────────────┐      ┌─────────────┐
│    Query    │ <--- │  Read Model  │ <--- │  Projector  │
│    (Read)   │      │   (DB)       │      │             │
└─────────────┘      └──────────────┘      └─────────────┘
```

**Khi nào dùng?**:
- ✅ Workload có tỉ lệ read/write chênh lệch lớn (ví dụ: 1000:1).
- ✅ Complex queries cần optimized read models.
- ✅ Team cần scale read và write độc lập.
- ❌ Don't use cho simple CRUD applications (thêm complexity không cần thiết).

**Lợi ích**:
- Independent scaling (read replicas vs write master).
- Optimized data models cho reads và writes.
- Better separation of concerns.

**Thách thức**:
- Data consistency lag (eventual consistency).
- Complexity trong codebase và deployment.
- Need event sourcing hoặc messaging infrastructure.

### 2.2. Event Sourcing

**Khái niệm**: Lưu trữ state của hệ thống như một sequence of events thay vì chỉ lưu current state.

**Traditional vs Event Sourcing**:
```text
# Traditional (Current State Only)
User Table:
| id | name  | balance |
| 1  | Alice | 100     |

# Event Sourcing (Full History)
Events Table:
| id | user_id | event_type      | data                  | timestamp          |
| 1  | 1       | AccountCreated  | {name: "Alice"}       | 2024-01-01 10:00   |
| 2  | 1       | MoneyDeposited  | {amount: 200}         | 2024-01-02 11:00   |
| 3  | 1       | MoneyWithdrawn  | {amount: 100}         | 2024-01-03 12:00   |

# Current state = Replay all events
Balance = 0 + 200 - 100 = 100
```

**Lợi ích**:
- Complete audit trail (biết chính xác chuyện gì xảy ra, khi nào, tại sao).
- Temporal query (có thể query state tại bất kỳ thời điểm nào trong quá khứ).
- Flexibility to add new read models sau này.
- Natural fit cho CQRS.

**Thách thức**:
- Event schema evolution (làm sao khi structure của event thay đổi?).
- Performance (cần snapshotting để tránh replay toàn bộ history).
- Learning curve cho developers.

**Snapshotting Strategy**:
```python
def get_user_state(user_id):
    # Load latest snapshot
    snapshot = db.get_snapshot(user_id)
    last_event_id = snapshot.event_id if snapshot else 0
    
    # Replay events after snapshot
    events = event_store.get_events(user_id, after_id=last_event_id)
    
    state = snapshot.state if snapshot else {}
    for event in events:
        state = apply_event(state, event)
    
    return state
```

### 2.3. Saga Pattern (Distributed Transactions)

**Vấn đề**: Làm sao để maintain data consistency across multiple microservices without 2PC (Two-Phase Commit)?

**Giải pháp**: Saga - Sequence of local transactions, mỗi transaction có compensating transaction để rollback nếu cần.

**Types of Sagas**:

#### **Choreography-based** (Decentralized)
- Mỗi service publish events, services khác listen và react.
- **Pros**: Simple, low coupling.
- **Cons**: Hard to follow flow, risk of cyclic dependencies.

```text
Order Service --[OrderCreated]--> Payment Service
Payment Service --[PaymentProcessed]--> Inventory Service
Inventory Service --[StockReserved]--> Shipping Service
Shipping Service --[OrderShipped]--> Order Service (complete)

# If failure at Inventory:
Inventory Service --[StockReservationFailed]--> Payment Service
Payment Service --[RefundIssued]--> Order Service (compensate)
```

#### **Orchestration-based** (Centralized)
- Central coordinator (Orchestrator) điều khiển flow.
- **Pros**: Clear flow, easier to manage complex workflows.
- **Cons**: Single point of failure, thêm complexity.

```python
class OrderSagaOrchestrator:
    def execute_order(self, order_data):
        try:
            # Step 1: Create order
            order = order_service.create_order(order_data)
            
            # Step 2: Process payment
            payment = payment_service.charge(order.total)
            
            # Step 3: Reserve inventory
            inventory_service.reserve(order.items)
            
            # Step 4: Ship order
            shipping_service.ship(order.address)
            
            order_service.complete(order.id)
            
        except PaymentFailed as e:
            # Compensate: Cancel order
            order_service.cancel(order.id)
            raise
            
        except InventoryUnavailable as e:
            # Compensate: Refund payment, cancel order
            payment_service.refund(payment.id)
            order_service.cancel(order.id)
            raise
            
        except ShippingFailed as e:
            # Compensate: Release inventory, refund, cancel
            inventory_service.release(order.items)
            payment_service.refund(payment.id)
            order_service.cancel(order.id)
            raise
```

**Khi nào dùng Saga?**:
- ✅ Long-running transactions (kéo dài giây/phút/giờ).
- ✅ Microservices architecture với databases riêng.
- ✅ Cần high availability (không lock resources như 2PC).
- ❌ Don't use cho simple single-database transactions.

---

## 3. High Availability & Fault Tolerance

### 3.1. Redundancy Strategies
- **Active-Active**: Tất cả nodes xử lý traffic simultaneously.
  - Pros: Max resource utilization, no failover delay.
  - Cons: Complex data synchronization.
- **Active-Passive**: Một node active, nodes khác standby.
  - Pros: Simpler, guaranteed consistency.
  - Cons: Wasted resources, failover delay.

### 3.2. Circuit Breaker Pattern

Ngăn chặn cascading failures khi service下游 bị lỗi.

**States**:
1. **Closed**: Normal operation, requests pass through.
2. **Open**: Failure threshold reached, requests fail immediately.
3. **Half-Open**: Testing if downstream recovered.

```python
from circuitbreaker import circuit

@circuit(failure_threshold=5, recovery_timeout=30, expected_exception=ServiceUnavailable)
def call_downstream_service():
    return downstream_api.request()

# Usage
try:
    result = call_downstream_service()
except CircuitBreakerOpenError:
    # Return cached data or graceful degradation
    return get_cached_response()
```

### 3.3. Retry Pattern with Exponential Backoff

```python
import time
import random

def retry_with_backoff(func, max_retries=5, base_delay=1, max_delay=60):
    for attempt in range(max_retries):
        try:
            return func()
        except TemporaryError as e:
            if attempt == max_retries - 1:
                raise
            
            # Exponential backoff với jitter
            delay = min(base_delay * (2 ** attempt), max_delay)
            jitter = random.uniform(0, delay * 0.1)
            time.sleep(delay + jitter)
    
    raise MaxRetriesExceeded()
```

### 3.4. Bulkhead Pattern

Isolate resources để failure của một component không ảnh hưởng toàn hệ thống.

```python
from concurrent.futures import ThreadPoolExecutor

# Separate thread pools cho different services
payment_executor = ThreadPoolExecutor(max_workers=10)
inventory_executor = ThreadPoolExecutor(max_workers=5)
notification_executor = ThreadPoolExecutor(max_workers=3)

# Nếu payment service chậm, nó chỉ ảnh hưởng payment thread pool
# Inventory và notification vẫn hoạt động bình thường
```

---

## 4. Observability

### 4.1. Three Pillars of Observability

1. **Logging**: Ghi lại discrete events.
   - Tools: ELK Stack (Elasticsearch, Logstash, Kibana), Splunk, Datadog.
   - Best practices: Structured logging (JSON), correlation IDs.

2. **Metrics**: Numerical measurements over time.
   - Tools: Prometheus, Grafana, CloudWatch.
   - Types: Counter, Gauge, Histogram, Summary.
   - RED Method: Rate, Errors, Duration.

3. **Tracing**: Track requests across services.
   - Tools: Jaeger, Zipkin, AWS X-Ray.
   - Standards: OpenTelemetry.
   - Key concepts: Trace ID, Span ID, Parent Span.

### 4.2. Distributed Tracing Example

```python
from opentelemetry import trace

tracer = trace.get_tracer(__name__)

def process_order(order_id):
    with tracer.start_as_current_span("process_order") as span:
        span.set_attribute("order.id", order_id)
        
        # Child span 1
        with tracer.start_as_current_span("validate_payment") as payment_span:
            validate_payment(order_id)
        
        # Child span 2
        with tracer.start_as_current_span("reserve_inventory") as inv_span:
            reserve_inventory(order_id)
        
        # Child span 3
        with tracer.start_as_current_span("ship_order") as ship_span:
            ship_order(order_id)
```

---

## 5. Checklist đánh giá kỹ năng

- [ ] Giải thích được 8 Fallacies of Distributed Computing.
- [ ] So sánh được các consistency models và chọn phù hợp cho use case.
- [ ] Thiết kế được hệ thống với CQRS pattern.
- [ ] Implement Event Sourcing với snapshotting.
- [ ] Áp dụng Saga pattern cho distributed transactions.
- [ ] Implement Circuit Breaker, Retry, Bulkhead patterns.
- [ ] Setup observability stack (Logging, Metrics, Tracing).
- [ ] Design hệ thống chịu được region failure (Multi-region deployment).
- [ ] Giải được các bài toán system design interview (Design Twitter, Uber, etc.).

---

## 6. Bài tập thực hành

### Level 1: Basic
- Implement Circuit Breaker pattern cho HTTP client.
- Setup Prometheus + Grafana để monitor ứng dụng đơn giản.
- Viết code retry với exponential backoff.

### Level 2: Intermediate
- Build hệ thống CQRS đơn giản với separate read/write databases.
- Implement Event Sourcing cho banking application (transfer money).
- Design và implement Saga orchestrator cho e-commerce order flow.

### Level 3: Advanced
- Design hệ thống chat real-time chịu tải 1M concurrent users.
- Build multi-region active-active deployment với conflict resolution.
- Implement distributed tracing end-to-end cho microservices architecture.
- Design rate limiter phân tán cho API gateway (sử dụng Redis + Lua).

---

## 7. Tài nguyên học tập
- **Sách**: "Designing Data-Intensive Applications" (Martin Kleppmann), "Building Microservices" (Sam Newman).
- **Papers**: Google File System, MapReduce, BigTable, Dynamo, Spanner.
- **Blogs**: Netflix Tech Blog, Uber Engineering, AWS Architecture Blog.
- **Courses**: "System Design Interview" (Alex Xu), "Grokking the System Design Interview".
- **Practice**: leetcode.com/discuss/system-design, github.com/donnemartin/system-design-primer.
