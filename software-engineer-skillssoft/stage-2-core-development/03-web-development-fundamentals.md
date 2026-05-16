# 03. Web Development Fundamentals

## 🎯 Mục tiêu
Hiểu rõ cách web hoạt động từ đầu đến cuối (End-to-End). Nắm vững cả Frontend, Backend, HTTP protocol và bảo mật cơ bản để xây dựng ứng dụng web hoàn chỉnh.

---

## 1. HTTP & Networking Basics

### 1.1. HTTP Protocol
*   **Mô hình Request/Response:** Client gửi yêu cầu, Server trả lời.
*   **Methods:**
    *   `GET`: Lấy dữ liệu (an toàn, idempotent).
    *   `POST`: Tạo mới.
    *   `PUT`: Cập nhật toàn bộ (idempotent).
    *   `PATCH`: Cập nhật một phần.
    *   `DELETE`: Xóa (idempotent).
*   **Status Codes:**
    *   `2xx`: Thành công (200 OK, 201 Created).
    *   `3xx`: Redirect (301 Moved Permanently, 304 Not Modified - dùng cho cache).
    *   `4xx`: Lỗi Client (400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found).
    *   `5xx`: Lỗi Server (500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable).
*   **Headers:** Quan trọng như `Content-Type`, `Authorization`, `Cookie`, `User-Agent`, `CORS`.

### 1.2. RESTful API Design
*   **Resource-based URLs:** `/users`, `/articles/123/comments`.
*   **Stateless:** Server không lưu trạng thái client giữa các request.
*   **HATEOAS (Hypermedia as the Engine of Application State):** Response chứa link điều hướng (ít dùng trong thực tế nhưng là nguyên lý REST thuần túy).
*   **Versioning:** `/api/v1/users` hoặc Header `Accept: application/vnd.myapp.v1+json`.

### 1.3. CORS (Cross-Origin Resource Sharing)
*   Cơ chế bảo mật của trình duyệt chặn request từ domain khác.
*   **Fix:** Server phải gửi header `Access-Control-Allow-Origin: https://frontend-domain.com`.

---

## 2. Frontend Essentials

Dù bạn làm Backend, hiểu Frontend giúp giao tiếp tốt hơn và thiết kế API hợp lý.

### 2.1. Core Technologies
*   **HTML5:** Semantic tags (`<header>`, `<article>`, `<nav>`), Forms, Accessibility (ARIA).
*   **CSS3:** Flexbox, Grid, Responsive Design (Media Queries), CSS Variables.
*   **JavaScript (ES6+):**
    *   `let` vs `const` vs `var`.
    *   Arrow functions, Template literals.
    *   Destructuring, Spread/Rest operators.
    *   Promises, Async/Await (Xử lý bất đồng bộ).
    *   Modules (Import/Export).
    *   Event Loop, Closures, `this` keyword.

### 2.2. Modern Frameworks
*   **React:** Component-based, Virtual DOM, Hooks (`useState`, `useEffect`), State Management (Redux, Context API).
*   **Vue:** Dễ học, Two-way binding, Composition API.
*   **Angular:** Full-featured, TypeScript-based, Dependency Injection mạnh.
*   **Khái niệm quan trọng:**
    *   **SPA (Single Page Application):** Load 1 lần, render JS phía client.
    *   **SSR (Server-Side Rendering):** Render HTML trên server (Next.js, Nuxt) -> Tốt cho SEO.
    *   **Static Site Generation (SSG):** Build thời gian compile (Gatsby).

### 2.3. Build Tools
*   **Package Managers:** npm, yarn, pnpm.
*   **Bundlers:** Webpack, Vite (nhanh hơn), Parcel.
*   **Transpilers:** Babel (biến đổi JS mới thành JS cũ cho browser cũ).

---

## 3. Backend Development

### 3.1. Server-side Languages & Frameworks
*   **Node.js:** Express, NestJS, Fastify. (JavaScript everywhere).
*   **Python:** Django (batteries-included), Flask/FastAPI (lightweight).
*   **Java:** Spring Boot (Enterprise standard).
*   **Go:** Gin, Echo (High performance).
*   **C#:** ASP.NET Core.

### 3.2. Authentication & Authorization
*   **Session-based:** Server lưu session ID trong RAM/DB, gửi Cookie cho client. (Truyền thống, dễ quản lý).
*   **Token-based (JWT):** Client lưu token, gửi qua Header `Authorization: Bearer <token>`. (Stateless, phù hợp Mobile/Microservices).
*   **OAuth2 / OpenID Connect:** Đăng nhập qua Google, Facebook, GitHub.
    *   Flow: User click -> Redirect to Provider -> User login -> Provider redirect back với Code -> Server đổi Code lấy Token.

### 3.3. Middleware
*   Hàm chạy trước khi vào route chính.
*   **Công dụng:** Logging, Authentication check, Error handling, Parsing body.
*   **Ví dụ (Express):**
    ```javascript
    app.use((req, res, next) => {
      console.log(`${req.method} ${req.path}`);
      next(); // Bắt buộc gọi để chuyển sang middleware tiếp theo
    });
    ```

### 3.4. File Upload & Storage
*   **Direct Upload:** Client gửi file lên Server -> Server lưu vào disk/DB. (Tốn băng thông server).
*   **Presigned URL (Best Practice):** Client xin server URL upload -> Client upload trực tiếp lên Cloud Storage (S3). Server không chịu tải file.

---

## 4. Real-time Communication

### 4.1. WebSockets
*   Giao thức 2 chiều (Full-duplex) trên một kết nối TCP duy nhất.
*   **Use case:** Chat apps, Live notifications, Collaborative editing, Stock tickers.
*   **Library:** Socket.io (Node.js), Channels (Django).

### 4.2. Server-Sent Events (SSE)
*   Server đẩy dữ liệu xuống Client (1 chiều).
*   **Use case:** News feed, Stock prices (chỉ cần server push).
*   **Ưu điểm:** Đơn giản hơn WebSocket, dùng HTTP thường.

### 4.3. Long Polling
*   Client gửi request, server giữ kết nối đến khi có dữ liệu mới thì trả về. Client nhận xong lại gửi request ngay.
*   Giải pháp thay thế khi không hỗ trợ WebSocket.

---

## ✅ Checklist: Web Development Fundamentals

| Kỹ năng | Mức độ | Cách kiểm tra |
| :--- | :--- | :--- |
| Hiểu HTTP sâu | ⬜⬜⬜⬜⬜ | Phân biệt được PUT/PATCH, giải thích CORS? |
| RESTful API Design | ⬜⬜⬜⬜⬜ | Thiết kế API chuẩn, dùng đúng status code? |
| JavaScript ES6+ | ⬜⬜⬜⬜⬜ | Thành thạo Async/Await, Closures, Event Loop? |
| Framework Frontend | ⬜⬜⬜⬜⬜ | Xây dựng được SPA với React/Vue? |
| Authentication | ⬜⬜⬜⬜⬜ | Implement JWT hoặc OAuth2 flow? |
| Real-time Comm | ⬜⬜⬜⬜⬜ | Làm được app chat đơn giản với WebSocket? |
| File Upload | ⬜⬜⬜⬜⬜ | Upload file lên AWS S3 thành công? |

---

## 📚 Tài nguyên học tập

*   **Website:**
    *   [MDN Web Docs](https://developer.mozilla.org/) (Kinh thánh Web Dev).
    *   [Roadmap.sh](https://roadmap.sh/) (Lộ trình chi tiết).
*   **Sách:**
    *   *"Eloquent JavaScript"* (Miễn phí online).
    *   *"You Don't Know JS"* (Series sách sâu về JS).
*   **Thực hành:**
    *   Xây dựng Blog cá nhân (Fullstack: React + Node + SQL).
    *   Clone tính năng Real-time Chat.
    *   Tích hợp đăng nhập Google/Facebook.

---
*Tiếp theo: [04-testing-quality-assurance.md](./04-testing-quality-assurance.md)*
