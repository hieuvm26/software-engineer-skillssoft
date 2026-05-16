# 04. Security Best Practices

## 🎯 Mục tiêu học tập
- Hiểu các nguyên lý bảo mật cơ bản trong software development
- Nắm vững OWASP Top 10 và cách phòng chống
- Áp dụng secure coding practices
- Implement authentication & authorization đúng cách
- Bảo vệ dữ liệu nhạy cảm (encryption, hashing)

---

## 1. Security Fundamentals

### 1.1. CIA Triad (Tam giác bảo mật)
- **Confidentiality (Tính bí mật)**: Chỉ người có quyền mới truy cập được dữ liệu.
  - *Biện pháp*: Encryption, Access Control, Authentication.
- **Integrity (Tính toàn vẹn)**: Dữ liệu không bị thay đổi trái phép.
  - *Biện pháp*: Hashing, Digital Signatures, Checksums.
- **Availability (Tính sẵn sàng)**: Hệ thống luôn sẵn sàng phục vụ.
  - *Biện pháp*: Redundancy, Backups, DDoS protection.

### 1.2. Defense in Depth (Bảo mật nhiều lớp)
Không dựa vào một lớp bảo mật duy nhất. Áp dụng nhiều lớp:
```text
┌─────────────────────────────────────┐
│   Physical Security                 │
├─────────────────────────────────────┤
│   Network Security (Firewall, VPC)  │
├─────────────────────────────────────┤
│   Application Security (WAF, Auth)  │
├─────────────────────────────────────┤
│   Data Security (Encryption)        │
├─────────────────────────────────────┤
│   User Education & Policies         │
└─────────────────────────────────────┘
```

### 1.3. Principle of Least Privilege
- Người dùng/process chỉ nên có quyền tối thiểu cần thiết để thực hiện công việc.
- Giảm thiệt hại nếu tài khoản bị compromise.

---

## 2. OWASP Top 10 (2021)

### 2.1. A01: Broken Access Control
**Mô tả**: Người dùng có thể truy cập tài nguyên/không gian chức năng ngoài quyền hạn.
**Ví dụ**: 
- Truy cập `/admin` mà không có quyền admin.
- Xem thông tin user khác bằng cách thay đổi ID trong URL.

**Phòng chống**:
```javascript
// ❌ BAD: Không check permission
app.get('/user/:id', (req, res) => {
    const user = db.getUser(req.params.id);
    res.json(user);
});

// ✅ GOOD: Check ownership/permission
app.get('/user/:id', (req, res) => {
    const user = db.getUser(req.params.id);
    if (!user || user.id !== req.user.id && !req.user.isAdmin) {
        return res.status(403).json({ error: 'Forbidden' });
    }
    res.json(user);
});
```

### 2.2. A02: Cryptographic Failures
**Mô tả**: Không bảo vệ dữ liệu nhạy cảm đúng cách (password, credit card, health data).
**Phòng chống**:
- Luôn dùng HTTPS (TLS 1.2+).
- Hash passwords với algorithm mạnh (bcrypt, argon2).
- Encrypt sensitive data at rest và in transit.
- Không tự implement crypto algorithms, dùng thư viện chuẩn.

```python
# ❌ BAD: Lưu password plain text hoặc MD5
user.password = "mysecret123"
user.password = md5("mysecret123")

# ✅ GOOD: Dùng bcrypt với salt
import bcrypt
hashed = bcrypt.hashpw("mysecret123".encode(), bcrypt.gensalt(rounds=12))

# Verify
bcrypt.checkpw("mysecret123".encode(), hashed)
```

### 2.3. A03: Injection
**Mô tả**: attacker gửi dữ liệu malicious để trick interpreter thực thi lệnh không mong muốn.
**Các loại**: SQL Injection, NoSQL Injection, OS Command Injection, LDAP Injection.

**SQL Injection Prevention**:
```java
// ❌ BAD: String concatenation
String query = "SELECT * FROM users WHERE username = '" + username + "'";
statement.executeQuery(query);

// ✅ GOOD: Prepared Statements (Parameterized Queries)
PreparedStatement stmt = conn.prepareStatement(
    "SELECT * FROM users WHERE username = ?"
);
stmt.setString(1, username);
ResultSet rs = stmt.executeQuery();
```

**NoSQL Injection Prevention** (MongoDB):
```javascript
// ❌ BAD
db.users.find({ username: req.body.username });

// ✅ GOOD: Sử dụng $eq operator hoặc validate input type
db.users.find({ username: { $eq: req.body.username } });
```

### 2.4. A04: Insecure Design
**Mô tả**: Lỗi trong thiết kế kiến trúc, thiếu controls bảo mật.
**Phòng chống**:
- Threat modeling trong giai đoạn design.
- Secure design patterns.
- Write unit tests for security controls.
- Reference architectures cho secure systems.

### 2.5. A05: Security Misconfiguration
**Mô tả**: Cấu hình không an toàn (default passwords, verbose error messages, unnecessary services).
**Phòng chống**:
- Disable unused features, ports, services.
- Change default credentials ngay lập tức.
- Hide error details in production (không show stack traces).
- Automated scanning tools để detect misconfigurations.

```nginx
# ❌ BAD: Show server version
server_tokens on;

# ✅ GOOD: Hide version
server_tokens off;

# Custom error pages
error_page 500 502 503 504 /50x.html;
location = /50x.html {
    root /usr/share/nginx/html;
    internal;
}
```

### 2.6. A06: Vulnerable and Outdated Components
**Mô tả**: Sử dụng libraries/frameworks có known vulnerabilities.
**Phòng chống**:
- Regularly update dependencies.
- Use tools: `npm audit`, `OWASP Dependency-Check`, `Snyk`, `GitHub Dependabot`.
- Remove unused dependencies.
- Monitor CVE databases.

```bash
# Check npm vulnerabilities
npm audit

# Auto-fix
npm audit fix

# GitHub Actions với Dependabot
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
```

### 2.7. A07: Identification and Authentication Failures
**Mô tả**: Weak password policies, session management flaws, credential stuffing.
**Phòng chống**:
- Implement Multi-Factor Authentication (MFA).
- Strong password requirements (length > complexity).
- Rate limiting login attempts.
- Secure session management (HttpOnly, Secure cookies).
- Use established auth frameworks (OAuth2, OIDC).

```javascript
// ✅ Secure session config (Express.js)
app.use(session({
    secret: process.env.SESSION_SECRET,
    resave: false,
    saveUninitialized: false,
    cookie: {
        httpOnly: true,      // Prevent XSS access
        secure: true,        // Only send over HTTPS
        sameSite: 'strict',  // Prevent CSRF
        maxAge: 3600000      // 1 hour
    }
}));
```

### 2.8. A08: Software and Data Integrity Failures
**Mô tả**: Code/data từ untrusted sources without verification (CI/CD pipeline, auto-updates).
**Phòng chống**:
- Digital signatures cho code/packages.
- Verify integrity của downloads (checksums).
- Secure CI/CD pipeline (review changes, limit access).
- Content Security Policy (CSP) headers.

### 2.9. A09: Security Logging and Monitoring Failures
**Mô tả**: Không log đủ thông tin, không detect được attacks.
**Phòng chống**:
- Log all security-relevant events (login failures, access control failures, input validation failures).
- Include enough context (timestamp, user ID, IP, action).
- Real-time alerting cho suspicious activities.
- Protect logs khỏi tampering.

```python
import logging
from datetime import datetime

# Configure secure logging
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler('security.log'),
        logging.StreamHandler()
    ]
)

def log_security_event(event_type, user_id, ip_address, details):
    logging.warning(f"SECURITY_EVENT: {event_type} | User: {user_id} | IP: {ip_address} | Details: {details}")

# Usage
log_security_event("LOGIN_FAILURE", "user123", "192.168.1.100", "Invalid password attempt #3")
```

### 2.10. A10: Server-Side Request Forgery (SSRF)
**Mô tả**: Attacker khiến server gửi requests đến unintended destinations.
**Phòng chống**:
- Validate và sanitize tất cả user-supplied URLs.
- Use allowlist cho permitted domains/IPs.
- Block requests to internal networks (10.0.0.0/8, 192.168.0.0/16, localhost).
- Disable unused URL schemes (file://, gopher://).

```python
import socket
from urllib.parse import urlparse
import ipaddress

def is_safe_url(url):
    parsed = urlparse(url)
    
    # Chỉ cho phép http/https
    if parsed.scheme not in ['http', 'https']:
        return False
    
    # Resolve hostname và check IP
    try:
        ip = socket.gethostbyname(parsed.hostname)
        ip_obj = ipaddress.ip_address(ip)
        
        # Block private IPs
        if ip_obj.is_private or ip_obj.is_loopback:
            return False
        
        return True
    except:
        return False
```

---

## 3. Authentication & Authorization

### 3.1. Authentication (Xác thực) - "Bạn là ai?"
**Methods**:
- **Password-based**: Traditional username/password.
- **Multi-Factor Authentication (MFA)**: Password + OTP/SMS/Biometric.
- **OAuth2/OIDC**: Delegated authentication (Login with Google/Facebook).
- **JWT (JSON Web Tokens)**: Stateless authentication.

**JWT Structure**:
```
Header.Payload.Signature
{
  "alg": "HS256",
  "typ": "JWT"
}
{
  "sub": "1234567890",
  "name": "John Doe",
  "iat": 1516239022,
  "exp": 1516242622
}
```

**JWT Best Practices**:
- Short expiration time (15-30 minutes).
- Use Refresh Tokens cho long-lived sessions.
- Never store sensitive data in JWT payload (có thể decode).
- Verify signature server-side.
- Use HTTPS always.

### 3.2. Authorization (Phân quyền) - "Bạn được làm gì?"
**Models**:
- **RBAC (Role-Based Access Control)**: Permissions gắn với Roles, Users gán Roles.
  - Ví dụ: Admin, Editor, Viewer.
- **ABAC (Attribute-Based Access Control)**: Quyết định dựa trên attributes (user, resource, environment).
  - Ví dụ: "User có thể edit document nếu user.department == document.department".
- **PBAC (Policy-Based Access Control)**: Flexible policies kết hợp RBAC + ABAC.

**Implementation Example (RBAC)**:
```javascript
const roles = {
    admin: ['read', 'write', 'delete'],
    editor: ['read', 'write'],
    viewer: ['read']
};

function hasPermission(user, action, resource) {
    const userPermissions = roles[user.role];
    return userPermissions.includes(action);
}

// Middleware
function authorize(action) {
    return (req, res, next) => {
        if (!hasPermission(req.user, action)) {
            return res.status(403).json({ error: 'Forbidden' });
        }
        next();
    };
}

// Usage
app.delete('/post/:id', authorize('delete'), deletePost);
```

---

## 4. Data Protection

### 4.1. Encryption
**Symmetric Encryption** (AES):
- Cùng key để encrypt và decrypt.
- Nhanh, phù hợp encrypt large data.
- Vấn đề: Key distribution.

**Asymmetric Encryption** (RSA, ECC):
- Public key để encrypt, Private key để decrypt.
- Chậm hơn, dùng cho key exchange, digital signatures.

**Khi nào dùng?**:
- **In Transit**: TLS/SSL cho mọi network communication.
- **At Rest**: Encrypt databases, file storage, backups.
- **In Use**: Homomorphic encryption (advanced), secure enclaves.

### 4.2. Hashing
- One-way function, không thể reverse.
- Dùng cho passwords, data integrity verification.
- **Algorithms**: bcrypt, argon2, scrypt (cho passwords). SHA-256, SHA-3 (cho integrity).

### 4.3. Secrets Management
- **Never** hardcode secrets trong source code.
- Use Environment Variables (với caution).
- Use dedicated tools: AWS Secrets Manager, HashiCorp Vault, Azure Key Vault.
- Rotate secrets regularly.

---

## 5. Security Headers (HTTP)

```nginx
# Content Security Policy - Prevent XSS
add_header Content-Security-Policy "default-src 'self'; script-src 'self' https://trusted.cdn.com;" always;

# Prevent clickjacking
add_header X-Frame-Options "DENY" always;

# Prevent MIME type sniffing
add_header X-Content-Type-Options "nosniff" always;

# Enable HSTS (force HTTPS)
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

# Referrer Policy
add_header Referrer-Policy "strict-origin-when-cross-origin" always;

# Permissions Policy (formerly Feature-Policy)
add_header Permissions-Policy "geolocation=(), microphone=(), camera=()" always;
```

---

## 6. Checklist đánh giá kỹ năng

- [ ] Giải thích được CIA Triad và áp dụng vào thiết kế hệ thống.
- [ ] Hiểu và phòng chống được OWASP Top 10 vulnerabilities.
- [ ] Implement secure authentication (JWT, OAuth2, MFA).
- [ ] Áp dụng RBAC/ABAC cho authorization.
- [ ] Hash passwords đúng cách (bcrypt/argon2).
- [ ] Encrypt sensitive data at rest và in transit.
- [ ] Config security headers cho web application.
- [ ] Setup logging và monitoring cho security events.
- [ ] Sử dụng tools để scan vulnerabilities (npm audit, Snyk, OWASP ZAP).
- [ ] Understand và prevent SSRF, CSRF, XSS attacks.

---

## 7. Bài tập thực hành

### Level 1: Basic
- Implement login system với password hashing (bcrypt).
- Config HTTPS cho local development (mkcert).
- Add security headers cho web server (Nginx/Apache).

### Level 2: Intermediate
- Build authentication system với JWT + Refresh Tokens.
- Implement RBAC middleware cho API endpoints.
- Setup OWASP ZAP để scan ứng dụng web.
- Fix các vulnerabilities trong intentionally vulnerable app (OWASP Juice Shop).

### Level 3: Advanced
- Implement OAuth2/OIDC flow (Login with Google/GitHub).
- Build rate limiter để prevent brute-force attacks.
- Setup WAF (Web Application Firewall) rules.
- Conduct penetration testing cho ứng dụng của mình.
- Design secure CI/CD pipeline với secret management (Vault).

---

## 8. Tài nguyên học tập
- **OWASP**: owasp.org (Top 10, Cheat Sheets, Testing Guide).
- **Books**: "The Web Application Hacker's Handbook", "Secure by Design".
- **Courses**: OWASP Security Training, PortSwigger Web Security Academy (free).
- **Tools**: OWASP ZAP, Burp Suite, Snyk, npm audit, GitHub Dependabot.
- **Practice**: OWASP Juice Shop, HackTheBox, TryHackMe.
- **News**: The Hacker News, Krebs on Security, OWASP Blog.
