# 04. Security Best Practices

## 🎯 Mục tiêu
Bảo vệ ứng dụng và dữ liệu người dùng khỏi các cuộc tấn công mạng. Bảo mật không phải là tính năng, mà là **yêu cầu bắt buộc** trong mọi giai đoạn phát triển phần mềm (Security by Design).

---

## 1. OWASP Top 10 (10 Lỗ hổng bảo mật nguy hiểm nhất)

Hiểu rõ và biết cách phòng chống 10 lỗ hổng phổ biến này là yêu cầu tối thiểu.

### 1.1. Injection (SQL Injection, Command Injection)
*   **Mô tả:** Kẻ tấn công chèn mã độc vào câu truy vấn SQL hoặc lệnh hệ thống thông qua input người dùng.
*   **Hậu quả:** Mất dữ liệu, chiếm quyền điều khiển server.
*   **Phòng chống:**
    *   **LUÔN** sử dụng **Prepared Statements** (Parameterized Queries).
    *   Không bao giờ nối chuỗi (string concatenation) để tạo câu query SQL.
    *   Validate input chặt chẽ.
    *   **Ví dụ sai (Node.js):** `db.query("SELECT * FROM users WHERE id = " + userId)`
    *   **Ví dụ đúng:** `db.query("SELECT * FROM users WHERE id = ?", [userId])`

### 1.2. Broken Authentication (Xác thực bị lỗi)
*   **Mô tả:** Quản lý session/token kém, cho phép hacker chiếm đoạt tài khoản.
*   **Phòng chống:**
    *   Sử dụng thư viện xác thực uy tín (Passport.js, Spring Security).
    *   Bắt buộc HTTPS.
    *   Implement Multi-Factor Authentication (MFA/2FA).
    *   Giới hạn số lần đăng nhập sai (Rate limiting).
    *   Token (JWT) phải có thời gian hết hạn ngắn, dùng Refresh Token.

### 1.3. Sensitive Data Exposure (Lộ lọt dữ liệu nhạy cảm)
*   **Mô tả:** Lưu trữ hoặc truyền tải dữ liệu (password, thẻ tín dụng) dưới dạng plain text.
*   **Phòng chống:**
    *   **Mã hóa khi lưu (Encryption at rest):** AES-256 cho DB.
    *   **Mã hóa khi truyền (Encryption in transit):** TLS/SSL (HTTPS).
    *   **Password:** KHÔNG BAO GIỜ lưu password gốc. Chỉ lưu hash dùng thuật toán mạnh như **bcrypt**, **argon2**, **scrypt** (có salt).

### 1.4. XML External Entities (XXE)
*   **Mô tả:** Parser XML cấu hình kém cho phép đọc file nội bộ server.
*   **Phòng chống:** Vô hiệu hóa DTD (Document Type Definition) trong parser XML, dùng JSON thay thế nếu có thể.

### 1.5. Broken Access Control (Phân quyền bị lỗi)
*   **Mô tả:** User thường truy cập được trang admin, hoặc xem được data của user khác (IDOR - Insecure Direct Object References).
*   **Phòng chống:**
    *   Kiểm tra quyền (Authorization) ở **mọi** request phía server (không tin tưởng frontend).
    *   Nguyên tắc "Deny by default" (Mặc định là từ chối, chỉ mở những gì cần thiết).
    *   Dùng UUID thay vì ID tuần tự (1, 2, 3...) cho resource public.

### 1.6. Security Misconfiguration (Cấu hình sai bảo mật)
*   **Mô tả:** Để lộ thông tin lỗi chi tiết, dùng tài khoản mặc định, mở port không cần thiết.
*   **Phòng chống:**
    *   Tắt stack trace trong production.
    *   Xóa tài khoản/sample code mặc định của framework.
    *   Scan cấu hình định kỳ.

### 1.7. Cross-Site Scripting (XSS)
*   **Mô tả:** Chèn script độc hại (JavaScript) vào trang web để đánh cắp cookie/session của người dùng khác.
*   **Phòng chống:**
    *   **Escape/Encode** mọi output hiển thị ra HTML.
    *   Sử dụng Content Security Policy (CSP) header.
    *   Framework hiện đại (React, Vue) đã tự động escape, cẩn thận khi dùng `dangerouslySetInnerHTML`.

### 1.8. Insecure Deserialization (Giải mã hóa không an toàn)
*   **Mô tả:** Giải mã hóa object từ nguồn không tin cậy dẫn đến thực thi code từ xa (RCE).
*   **Phòng chống:** Không giải mã hóa dữ liệu từ nguồn không tin cậy, dùng chữ ký số (digital signature) để kiểm tra tính toàn vẹn.

### 1.9. Using Components with Known Vulnerabilities
*   **Mô tả:** Sử dụng thư viện/framework cũ có lỗ hổng đã biết.
*   **Phòng chống:**
    *   Cập nhật dependencies thường xuyên.
    *   Dùng công cụ quét: `npm audit`, `Snyk`, `Dependabot`.

### 1.10. Insufficient Logging & Monitoring
*   **Mô tả:** Không ghi log hoặc không giám sát, khiến hacker tự do tấn công mà không bị phát hiện.
*   **Phòng chống:** Ghi log các sự kiện bảo mật (đăng nhập thất bại, truy cập bị từ chối), tích hợp cảnh báo thời gian thực.

---

## 2. Authentication & Authorization Deep Dive

### 2.1. Hashing vs Encryption
*   **Hashing (Băm):** Một chiều. Dùng cho **Password**. Không thể đảo ngược. (bcrypt, argon2).
*   **Encryption (Mã hóa):** Hai chiều (có key để giải mã). Dùng cho **Dữ liệu nhạy cảm** (thẻ tín dụng, PII). (AES, RSA).

### 2.2. JWT (JSON Web Tokens)
*   Cấu trúc: `Header.Payload.Signature`.
*   **Lưu ý quan trọng:**
    *   Payload chỉ nên chứa thông tin không nhạy cảm (user_id, role), vì Payload chỉ được encode (base64) chứ không mã hóa, ai cũng đọc được.
    *   Lưu trữ JWT: Tránh lưu trong `localStorage` (dễ bị XSS). Nên lưu trong `HttpOnly Cookie` để tránh JS đọc được.

### 2.3. OAuth2 & OIDC
*   **OAuth2:** Chuẩn ủy quyền (Authorization). Cho phép app A truy cập data của user trên app B mà không cần biết password. (Đăng nhập bằng Google/Facebook).
*   **OIDC (OpenID Connect):** Lớp xác thực (Authentication) xây dựng trên OAuth2. Cung cấp thông tin định danh user (ID Token).

---

## 3. Secure Coding Practices

### 3.1. Input Validation (Kiểm tra đầu vào)
*   "Never trust user input".
*   Validate kiểu dữ liệu, độ dài, format (regex) ngay từ biên giới hệ thống (API Gateway/Controller).
*   Whitelist (chỉ chấp nhận cái đã định nghĩa) tốt hơn Blacklist (chặn cái đã biết).

### 3.2. Output Encoding
*   Mã hóa ký tự đặc biệt trước khi hiển thị ra trình duyệt để chống XSS (`<` thành `&lt;`).

### 3.3. Secret Management (Quản lý bí mật)
*   **TUYỆT ĐỐI KHÔNG** commit file `.env`, config chứa password/key lên Git.
*   Dùng `.gitignore` để loại trừ.
*   Sử dụng dịch vụ quản lý secret: AWS Secrets Manager, HashiCorp Vault, Azure Key Vault.

### 3.4. Security Headers
Cấu hình HTTP headers để tăng cường bảo mật trình duyệt:
*   `Strict-Transport-Security (HSTS)`: Ép buộc dùng HTTPS.
*   `Content-Security-Policy (CSP)`: Giới hạn nguồn script/style được phép tải.
*   `X-Frame-Options`: Chống clickjacking (không cho embed vào iframe).
*   `X-Content-Type-Options`: Ngăn browser tự đoán MIME type.

---

## ✅ Checklist: Security Best Practices

| Kỹ năng | Mức độ | Cách kiểm tra |
| :--- | :--- | :--- |
| Hiểu OWASP Top 10 | ⬜⬜⬜⬜⬜ | Giải thích và demo được 5 lỗ hổng chính? |
| Chống SQL Injection | ⬜⬜⬜⬜⬜ | Luôn dùng Prepared Statements? |
| Hashing Password | ⬜⬜⬜⬜⬜ | Dùng bcrypt/argon2, không lưu plain text? |
| JWT Security | ⬜⬜⬜⬜⬜ | Lưu JWT trong HttpOnly Cookie? |
| HTTPS/TLS | ⬜⬜⬜⬜⬜ | Mọi traffic đều qua HTTPS? |
| Dependency Scanning | ⬜⬜⬜⬜⬜ | Chạy `npm audit` trong CI pipeline? |
| Secret Management | ⬜⬜⬜⬜⬜ | Không commit file .env lên Git? |

---

## 📚 Tài nguyên học tập

*   **Website:**
    *   [OWASP.org](https://owasp.org/) (Kinh thánh về bảo mật web).
    *   [PortSwigger Web Security Academy](https://portswigger.net/web-security) (Học và thực hành lab miễn phí cực hay).
*   **Sách:**
    *   *"The Web Application Hacker's Handbook"*.
    *   *"Secure by Design"*.
*   **Công cụ thực hành:**
    *   **Burp Suite:** Công cụ số 1 để pentest web.
    *   **ZAP Proxy:** Alternatives miễn phí của Burp.
    *   **Snyk:** Quét lỗ hổng trong code và dependencies.

---
*Tiếp theo: Stage 4 - Hero Level*
