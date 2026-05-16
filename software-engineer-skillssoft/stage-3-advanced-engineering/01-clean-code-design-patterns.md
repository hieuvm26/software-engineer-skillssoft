# 01. Clean Code & Design Patterns

## 🎯 Mục tiêu
Viết code không chỉ chạy được mà còn phải **sạch**, **dễ đọc**, **dễ bảo trì** và **có khả năng mở rộng**. Áp dụng các nguyên lý thiết kế (Design Principles) và mẫu thiết kế (Design Patterns) để giải quyết các vấn đề phổ biến một cách tối ưu.

---

## 1. Clean Code Principles (Nguyên lý Code sạch)

Code sạch là code mà người khác (và chính bạn trong tương lai) có thể đọc hiểu và sửa đổi dễ dàng.

### 1.1. Naming Conventions (Đặt tên)
Tên biến, hàm, class phải thể hiện rõ ý định sử dụng.
*   **Bad:** `int d; // số ngày đã trôi qua`
*   **Good:** `int daysSinceCreation;`
*   **Bad:** `function getData(uId)`
*   **Good:** `function getUserById(userId)`

**Quy tắc:**
*   Sử dụng tên có nghĩa, tránh viết tắt trừ khi quá phổ biến (như `id`, `url`).
*   Tên biến: `camelCase` (JavaScript/Java), `snake_case` (Python).
*   Tên Class: `PascalCase`.
*   Tên hằng số: `UPPER_SNAKE_CASE`.

### 1.2. Functions (Hàm)
*   **Single Responsibility Principle (SRP):** Một hàm chỉ nên làm **một việc**.
*   **Size:** Hàm nên ngắn gọn (dưới 20 dòng là lý tưởng).
*   **Arguments:** Số lượng tham số càng ít càng tốt (0-2 là tốt nhất, tránh >3).
    *   *Bad:* `function createUser(name, email, age, address, phone, role, isActive, createdAt...)`
    *   *Good:* `function createUser(userData)` (truyền object).

### 1.3. Comments (Chú thích)
*   Code nên tự giải thích (Self-documenting).
*   Chỉ dùng comment để giải thích **TẠI SAO** (Why), không giải thích **CÁI GÌ** (What).
*   **Bad:** `// Tăng i lên 1 \n i++;`
*   **Good:** `// Bỏ qua các ngày cuối tuần để tính đúng ngày làm việc \n if (isWeekend(date)) continue;`

### 1.4. DRY vs KISS
*   **DRY (Don't Repeat Yourself):** Tránh lặp lại logic. Nếu thấy copy-paste code > 2 lần, hãy refactor thành hàm chung.
*   **KISS (Keep It Simple, Stupid):** Giải pháp đơn giản nhất thường là giải pháp tốt nhất. Đừng over-engineer (làm phức tạp hóa vấn đề).

---

## 2. SOLID Principles (5 Nguyên lý vàng của OOP)

Đây là nền tảng của thiết kế phần mềm hướng đối tượng hiện đại.

### 2.1. S - Single Responsibility Principle (SRP)
Một class chỉ nên có **một lý do để thay đổi**.
*   **Ví dụ sai:** Class `User` vừa lưu thông tin user, vừa gửi email, vừa lưu vào DB.
*   **Sửa:** Tách thành `User` (data), `UserRepository` (DB operations), `EmailService` (gửi mail).

### 2.2. O - Open/Closed Principle (OCP)
Các thực thể (class, module, function) nên **mở để mở rộng** (open for extension) nhưng **đóng để sửa đổi** (closed for modification).
*   **Cách áp dụng:** Sử dụng Interface/Abstract Class. Khi cần thêm tính năng mới, tạo class mới implement interface đó thay vì sửa code cũ.

### 2.3. L - Liskov Substitution Principle (LSP)
Các class con phải có thể thay thế cho class cha mà không làm hỏng chương trình.
*   **Ví dụ kinh điển:** Class `Ostrich` kế thừa `Bird` nhưng không bay được. Nếu code gọi `bird.fly()` trên một danh sách `Bird` chứa `Ostrich`, nó sẽ lỗi. -> `Ostrich` không nên kế thừa `Bird` nếu `Bird` yêu cầu method `fly()`.

### 2.4. I - Interface Segregation Principle (ISP)
Khách hàng không nên phụ thuộc vào các interface mà chúng không sử dụng.
*   **Thay vì:** Một interface `Worker` lớn chứa `work()`, `eat()`, `sleep()`.
*   **Nên:** Tách thành `Workable` (`work()`) và `Eatable` (`eat()`). Robot chỉ implement `Workable`, Người implement cả hai.

### 2.5. D - Dependency Inversion Principle (DIP)
Các module cấp cao không nên phụ thuộc vào module cấp thấp. Cả hai nên phụ thuộc vào abstraction (interface).
*   **Lợi ích:** Dễ dàng thay đổi implementation (ví dụ: đổi từ MySQL sang PostgreSQL) mà không cần sửa code nghiệp vụ.
*   **Kỹ thuật:** Dependency Injection (DI).

---

## 3. Design Patterns (Mẫu thiết kế)

Chia làm 3 nhóm chính: Creational, Structural, Behavioral.

### 3.1. Creational Patterns (Khởi tạo)
Giải quyết vấn đề khởi tạo object linh hoạt.

#### a. Singleton
Đảm bảo một class chỉ có **một instance** duy nhất trong toàn bộ ứng dụng.
*   **Use case:** Database connection, Logger, Configuration settings.
*   **Code (Python):**
    ```python
    class Singleton:
        _instance = None
        def __new__(cls):
            if cls._instance is None:
                cls._instance = super().__new__(cls)
            return cls._instance
    ```
*   **Lưu ý:** Cẩn thận với đa luồng (thread-safety).

#### b. Factory Method
Cung cấp interface để tạo object, nhưng để subclass quyết định class nào được khởi tạo.
*   **Use case:** Hệ thống notification (gửi Email, SMS, Push Notification tùy config).
*   **Code (JavaScript):**
    ```javascript
    class NotificationFactory {
      createNotification(type) {
        if (type === 'email') return new EmailNotification();
        if (type === 'sms') return new SMSNotification();
        throw new Error('Invalid type');
      }
    }
    ```

#### c. Builder
Xây dựng các object phức tạp từng bước một.
*   **Use case:** Tạo object HTTP Request với nhiều optional parameters, xây dựng câu query SQL động.

### 3.2. Structural Patterns (Cấu trúc)
Giúp ghép các class/object lại với nhau tạo thành cấu trúc lớn hơn.

#### a. Adapter
Cho phép các interface không tương thích làm việc cùng nhau.
*   **Ví dụ:** Wrapper để biến API cũ (XML) thành API mới (JSON) cho client dùng.

#### b. Decorator
Thêm chức năng mới cho object động mà không thay đổi cấu trúc của nó.
*   **Use case:** Thêm tính năng logging, caching, hoặc compression vào stream dữ liệu.
*   **Code (TypeScript):**
    ```typescript
    interface Coffee { cost(): number; }
    class SimpleCoffee implements Coffee { cost() { return 5; } }
    class MilkDecorator implements Coffee {
      constructor(private coffee: Coffee) {}
      cost() { return this.coffee.cost() + 2; }
    }
    // Usage: new MilkDecorator(new SimpleCoffee()).cost() -> 7
    ```

#### c. Facade
Cung cấp một interface đơn giản cho một hệ thống phức tạp gồm nhiều class.
*   **Use case:** `HomeTheaterFacade` với method `watchMovie()` tự động bật đèn, hạ màn hình, bật loa, chạy projector.

### 3.3. Behavioral Patterns (Hành vi)
Quản lý cách các object giao tiếp và phân phối trách nhiệm.

#### a. Observer
Một object (Subject) quản lý một danh sách các object phụ thuộc (Observers) và thông báo khi trạng thái thay đổi.
*   **Use case:** Event emitters, React state changes, Pub/Sub systems.

#### b. Strategy
Định nghĩa một họ các thuật toán, đóng gói từng cái lại và làm cho chúng hoán đổi cho nhau được.
*   **Use case:** Các phương thức thanh toán (CreditCard, PayPal, Crypto), các thuật toán sorting khác nhau tùy ngữ cảnh.
*   **Code (Java):**
    ```java
    interface PaymentStrategy { void pay(int amount); }
    class CreditCardPayment implements PaymentStrategy { ... }
    class PayPalPayment implements PaymentStrategy { ... }
    
    class ShoppingCart {
      private PaymentStrategy strategy;
      public void setStrategy(PaymentStrategy s) { this.strategy = s; }
      public void checkout(int amount) { strategy.pay(amount); }
    }
    ```

#### c. Command
Đóng gói một request như một object, cho phép tham số hóa clients với các queue, requests và operations.
*   **Use case:** Undo/Redo functionality, Macro recording, Job queues.

---

## 4. Refactoring Techniques (Kỹ thuật tái cấu trúc)

Khi nào cần Refactor?
*   Khi thêm tính năng mới thấy khó khăn.
*   Khi sửa bug ở chỗ này lại gây lỗi ở chỗ khác (Spaghetti code).
*   Khi thấy "Code Smells" (Dấu hiệu xấu).

### Các Code Smells phổ biến:
1.  **Long Method:** Hàm quá dài (> 20 dòng). -> *Giải pháp:* Extract Method.
2.  **Large Class:** Class làm quá nhiều việc. -> *Giải pháp:* Extract Class.
3.  **Duplicate Code:** Code lặp lại. -> *Giải pháp:* Pull Up Method / Form Template Method.
4.  **Feature Envy:** Một method trong class A lại truy cập dữ liệu của class B nhiều hơn class A. -> *Giải pháp:* Move Method.
5.  **Data Clumps:** Các biến thường xuyên xuất hiện cùng nhau (ví dụ: latitude, longitude). -> *Giải pháp:* Replace Data Value with Object.

---

## ✅ Checklist: Clean Code & Patterns

| Kỹ năng | Mức độ | Cách kiểm tra |
| :--- | :--- | :--- |
| Đặt tên biến/hàm rõ nghĩa | ⬜⬜⬜⬜⬜ | Đọc code không cần comment vẫn hiểu? |
| Hàm ngắn gọn, 1 nhiệm vụ | ⬜⬜⬜⬜⬜ | Hàm có < 20 dòng? |
| Hiểu và áp dụng SOLID | ⬜⬜⬜⬜⬜ | Có thể giải thích 5 nguyên lý? |
| Biết 5+ Design Patterns | ⬜⬜⬜⬜⬜ | Đã dùng Factory, Strategy, Observer...? |
| Nhận biết Code Smells | ⬜⬜⬜⬜⬜ | Phát hiện được code xấu trong PR? |
| Refactoring an toàn | ⬜⬜⬜⬜⬜ | Refactor mà không phá vỡ test? |

---

## 📚 Tài nguyên học tập

*   **Sách bắt buộc:**
    *   "Clean Code" - Robert C. Martin (Uncle Bob).
    *   "Head First Design Patterns" - Eric Freeman.
    *   "Refactoring" - Martin Fowler.
*   **Website:**
    *   [Refactoring.guru](https://refactoring.guru/) (Minh họa patterns cực hay).
    *   [SourceMaking](https://sourcemaking.com/).
*   **Thực hành:**
    *   Tìm một project cũ của mình, áp dụng SOLID để refactor.
    *   Đọc source code của các library nổi tiếng (Lodash, Spring Framework) để học cách họ tổ chức code.

---
*Tiếp theo: [02-system-design-fundamentals.md](./02-system-design-fundamentals.md)*
