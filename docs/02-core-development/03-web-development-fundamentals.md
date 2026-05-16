# 🌐 Web Development Fundamentals

## 📋 Mục tiêu học tập

Sau khi hoàn thành module này, bạn sẽ:
- Hiểu rõ kiến trúc web và HTTP protocol
- Xây dựng được frontend responsive với modern JavaScript
- Phát triển backend RESTful APIs chuyên nghiệp
- Implement authentication & authorization systems
- Test APIs thành thạo với Postman/Insomnia
- Deploy full-stack application lên production

---

## 1. HTTP Protocol & Web Architecture

### 1.1. HTTP Basics

**HTTP (HyperText Transfer Protocol)** là giao thức foundation của web.

#### **HTTP Methods**

| Method | Idempotent | Safe | Description | Use Case |
|--------|-----------|------|-------------|----------|
| GET | ✅ | ✅ | Retrieve resource | Fetch data |
| POST | ❌ | ❌ | Create resource | Submit form, create entity |
| PUT | ✅ | ❌ | Replace resource | Full update |
| PATCH | ❌ | ❌ | Partial update | Partial update |
| DELETE | ✅ | ❌ | Delete resource | Remove entity |
| HEAD | ✅ | ✅ | Get headers only | Check if resource exists |
| OPTIONS | ✅ | ✅ | Get allowed methods | CORS preflight |

#### **HTTP Status Codes**

```
1xx - Informational
  101 Switching Protocols (WebSocket upgrade)

2xx - Success
  200 OK - Request succeeded
  201 Created - Resource created
  204 No Content - Success but no response body

3xx - Redirection
  301 Moved Permanently - Permanent redirect
  302 Found - Temporary redirect
  304 Not Modified - Use cached version

4xx - Client Errors
  400 Bad Request - Invalid request
  401 Unauthorized - Authentication required
  403 Forbidden - Access denied
  404 Not Found - Resource doesn't exist
  409 Conflict - Resource conflict
  422 Unprocessable Entity - Validation error
  429 Too Many Requests - Rate limited

5xx - Server Errors
  500 Internal Server Error - Generic server error
  502 Bad Gateway - Upstream server error
  503 Service Unavailable - Server overloaded
  504 Gateway Timeout - Upstream timeout
```

#### **HTTP Headers**

```http
# Request Headers
GET /api/users HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
Content-Type: application/json
Accept: application/json
User-Agent: Mozilla/5.0...
Origin: https://frontend.example.com

# Response Headers
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: max-age=3600
Set-Cookie: session=abc123; HttpOnly; Secure
X-Frame-Options: DENY
Access-Control-Allow-Origin: https://frontend.example.com
```

### 1.2. RESTful API Design

#### **Resource Naming Conventions**

```
✅ GOOD:
GET    /users           # List users
GET    /users/123       # Get user by ID
POST   /users           # Create user
PUT    /users/123       # Update user (full)
PATCH  /users/123       # Update user (partial)
DELETE /users/123       # Delete user

GET    /users/123/orders        # Get orders for user
GET    /orders?userId=123       # Alternative with query param
GET    /users/123/orders/456    # Get specific order

❌ BAD:
GET    /getUsers
POST   /createUser
GET    /delete_user?id=123
```

#### **Query Parameters**

```
# Filtering
GET /products?category=electronics&price_min=100&price_max=500

# Sorting
GET /products?sort=price&order=desc

# Pagination
GET /products?page=2&limit=20

# Field selection
GET /users/123?fields=id,name,email

# Search
GET /products?q=laptop&brand=dell
```

#### **Response Format**

```json
// Success Response
{
  "success": true,
  "data": {
    "id": 123,
    "name": "John Doe",
    "email": "john@example.com"
  },
  "meta": {
    "timestamp": "2024-01-15T10:30:00Z"
  }
}

// Error Response
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": [
      {
        "field": "email",
        "message": "Email is required"
      },
      {
        "field": "password",
        "message": "Password must be at least 8 characters"
      }
    ]
  },
  "meta": {
    "timestamp": "2024-01-15T10:30:00Z",
    "requestId": "req_abc123"
  }
}

// Paginated Response
{
  "success": true,
  "data": [...],
  "pagination": {
    "page": 2,
    "limit": 20,
    "total": 150,
    "totalPages": 8,
    "hasNext": true,
    "hasPrev": true
  }
}
```

---

## 2. Frontend Fundamentals

### 2.1. Modern JavaScript (ES6+)

```javascript
// Variables
const PI = 3.14159;  // Block-scoped, immutable reference
let count = 0;       // Block-scoped, mutable
var old = 'avoid';   // Function-scoped, don't use

// Arrow Functions
const add = (a, b) => a + b;
const multiply = (a, b) => {
  const result = a * b;
  return result;
};

// Template Literals
const name = 'John';
const greeting = `Hello, ${name}!`;

// Destructuring
const user = { id: 1, name: 'John', email: 'john@example.com' };
const { name, email } = user;

const numbers = [1, 2, 3];
const [first, second] = numbers;

// Spread/Rest Operators
const arr1 = [1, 2];
const arr2 = [...arr1, 3, 4];  // [1, 2, 3, 4]

const obj1 = { a: 1 };
const obj2 = { ...obj1, b: 2 };

function sum(...args) {
  return args.reduce((acc, val) => acc + val, 0);
}

// Async/Await
async function fetchData() {
  try {
    const response = await fetch('/api/data');
    const data = await response.json();
    return data;
  } catch (error) {
    console.error('Error:', error);
    throw error;
  }
}

// Promises
const promise = new Promise((resolve, reject) => {
  setTimeout(() => resolve('Done!'), 1000);
});

promise.then(result => console.log(result));

// Modules
// math.js
export const add = (a, b) => a + b;
export default function subtract(a, b) { return a - b; }

// main.js
import subtract, { add } from './math.js';
```

### 2.2. DOM Manipulation

```javascript
// Selecting Elements
const element = document.getElementById('myId');
const elements = document.querySelectorAll('.myClass');
const first = document.querySelector('.myClass');

// Creating Elements
const div = document.createElement('div');
div.className = 'container';
div.textContent = 'Hello World';
document.body.appendChild(div);

// Event Listeners
button.addEventListener('click', (event) => {
  event.preventDefault();
  console.log('Clicked!', event.target);
});

// Form Handling
form.addEventListener('submit', async (e) => {
  e.preventDefault();
  const formData = new FormData(form);
  const data = Object.fromEntries(formData);
  
  const response = await fetch('/api/submit', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(data)
  });
});
```

### 2.3. React Fundamentals

```jsx
import React, { useState, useEffect, useCallback, useMemo } from 'react';

// Functional Component with Hooks
function UserList() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [filter, setFilter] = useState('');

  // Fetch data on mount
  useEffect(() => {
    const fetchUsers = async () => {
      try {
        const response = await fetch('/api/users');
        const data = await response.json();
        setUsers(data);
      } catch (error) {
        console.error(error);
      } finally {
        setLoading(false);
      }
    };
    
    fetchUsers();
  }, []);

  // Memoized filtered users
  const filteredUsers = useMemo(() => {
    return users.filter(user => 
      user.name.toLowerCase().includes(filter.toLowerCase())
    );
  }, [users, filter]);

  // Callback for child components
  const handleDelete = useCallback(async (userId) => {
    await fetch(`/api/users/${userId}`, { method: 'DELETE' });
    setUsers(prev => prev.filter(u => u.id !== userId));
  }, []);

  if (loading) return <div>Loading...</div>;

  return (
    <div className="user-list">
      <input
        type="text"
        placeholder="Search users..."
        value={filter}
        onChange={(e) => setFilter(e.target.value)}
      />
      
      {filteredUsers.map(user => (
        <UserCard
          key={user.id}
          user={user}
          onDelete={handleDelete}
        />
      ))}
    </div>
  );
}

// Custom Hook
function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const fetchData = async () => {
      try {
        const response = await fetch(url);
        if (!response.ok) throw new Error('Request failed');
        const json = await response.json();
        setData(json);
      } catch (err) {
        setError(err);
      } finally {
        setLoading(false);
      }
    };

    fetchData();
  }, [url]);

  return { data, loading, error };
}

// Usage
function UserProfile({ userId }) {
  const { data: user, loading, error } = useFetch(`/api/users/${userId}`);
  
  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error: {error.message}</div>;
  
  return <div>{user.name}</div>;
}
```

---

## 3. Backend Development

### 3.1. Node.js + Express Example

```javascript
const express = require('express');
const jwt = require('jsonwebtoken');
const bcrypt = require('bcrypt');
const app = express();

// Middleware
app.use(express.json());

// CORS Middleware
app.use((req, res, next) => {
  res.header('Access-Control-Allow-Origin', 'https://frontend.example.com');
  res.header('Access-Control-Allow-Methods', 'GET, POST, PUT, DELETE');
  res.header('Access-Control-Allow-Headers', 'Content-Type, Authorization');
  next();
});

// Authentication Middleware
const authenticateToken = (req, res, next) => {
  const authHeader = req.headers['authorization'];
  const token = authHeader && authHeader.split(' ')[1];
  
  if (!token) return res.sendStatus(401);
  
  jwt.verify(token, process.env.JWT_SECRET, (err, user) => {
    if (err) return res.sendStatus(403);
    req.user = user;
    next();
  });
};

// Validation Middleware
const validateUser = (req, res, next) => {
  const { email, password, name } = req.body;
  const errors = [];
  
  if (!email || !/\S+@\S+\.\S+/.test(email)) {
    errors.push('Valid email is required');
  }
  if (!password || password.length < 8) {
    errors.push('Password must be at least 8 characters');
  }
  if (!name || name.length < 2) {
    errors.push('Name is required');
  }
  
  if (errors.length > 0) {
    return res.status(422).json({
      success: false,
      error: { code: 'VALIDATION_ERROR', details: errors }
    });
  }
  
  next();
};

// Routes

// Register
app.post('/api/auth/register', validateUser, async (req, res) => {
  try {
    const { email, password, name } = req.body;
    
    // Check if user exists
    const existingUser = await db.query(
      'SELECT * FROM users WHERE email = $1',
      [email]
    );
    
    if (existingUser.rows.length > 0) {
      return res.status(409).json({
        success: false,
        error: { code: 'USER_EXISTS', message: 'Email already registered' }
      });
    }
    
    // Hash password
    const hashedPassword = await bcrypt.hash(password, 10);
    
    // Create user
    const result = await db.query(
      'INSERT INTO users (email, password, name) VALUES ($1, $2, $3) RETURNING id, email, name',
      [email, hashedPassword, name]
    );
    
    const user = result.rows[0];
    
    // Generate JWT
    const token = jwt.sign(
      { userId: user.id, email: user.email },
      process.env.JWT_SECRET,
      { expiresIn: '7d' }
    );
    
    res.status(201).json({
      success: true,
      data: { user, token }
    });
  } catch (error) {
    console.error(error);
    res.status(500).json({
      success: false,
      error: { code: 'SERVER_ERROR', message: 'Internal server error' }
    });
  }
});

// Login
app.post('/api/auth/login', async (req, res) => {
  try {
    const { email, password } = req.body;
    
    const result = await db.query(
      'SELECT * FROM users WHERE email = $1',
      [email]
    );
    
    if (result.rows.length === 0) {
      return res.status(401).json({
        success: false,
        error: { code: 'INVALID_CREDENTIALS', message: 'Invalid email or password' }
      });
    }
    
    const user = result.rows[0];
    const validPassword = await bcrypt.compare(password, user.password);
    
    if (!validPassword) {
      return res.status(401).json({
        success: false,
        error: { code: 'INVALID_CREDENTIALS', message: 'Invalid email or password' }
      });
    }
    
    const token = jwt.sign(
      { userId: user.id, email: user.email },
      process.env.JWT_SECRET,
      { expiresIn: '7d' }
    );
    
    res.json({
      success: true,
      data: {
        user: { id: user.id, email: user.email, name: user.name },
        token
      }
    });
  } catch (error) {
    console.error(error);
    res.status(500).json({
      success: false,
      error: { code: 'SERVER_ERROR', message: 'Internal server error' }
    });
  }
});

// Get Users (Protected)
app.get('/api/users', authenticateToken, async (req, res) => {
  try {
    const { page = 1, limit = 20, sort = 'name' } = req.query;
    const offset = (page - 1) * limit;
    
    const usersResult = await db.query(
      'SELECT id, email, name, created_at FROM users ORDER BY $1 LIMIT $2 OFFSET $3',
      [sort, parseInt(limit), parseInt(offset)]
    );
    
    const countResult = await db.query('SELECT COUNT(*) FROM users');
    const total = parseInt(countResult.rows[0].count);
    
    res.json({
      success: true,
      data: usersResult.rows,
      pagination: {
        page: parseInt(page),
        limit: parseInt(limit),
        total,
        totalPages: Math.ceil(total / limit)
      }
    });
  } catch (error) {
    console.error(error);
    res.status(500).json({
      success: false,
      error: { code: 'SERVER_ERROR', message: 'Internal server error' }
    });
  }
});

// Error Handling Middleware
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).json({
    success: false,
    error: {
      code: 'SERVER_ERROR',
      message: process.env.NODE_ENV === 'production' 
        ? 'Something went wrong' 
        : err.message
    }
  });
});

// 404 Handler
app.use((req, res) => {
  res.status(404).json({
    success: false,
    error: { code: 'NOT_FOUND', message: 'Route not found' }
  });
});

app.listen(3000, () => {
  console.log('Server running on port 3000');
});
```

### 3.2. Authentication & Authorization

#### **JWT vs Session-based Auth**

| Aspect | JWT (Token-based) | Session-based |
|--------|------------------|---------------|
| State | Stateless | Stateful (server stores session) |
| Scalability | Easy to scale | Requires session store (Redis) |
| Size | Larger (contains data) | Smaller (just session ID) |
| Security | Store in httpOnly cookie | Store in httpOnly cookie |
| Use Case | APIs, microservices | Traditional web apps |

#### **OAuth 2.0 Flow**

```
1. User clicks "Login with Google"
2. Redirect to Google authorization page
3. User grants permission
4. Google redirects back with authorization code
5. Backend exchanges code for access token
6. Backend fetches user info from Google
7. Backend creates/jwt token for user
8. User logged in
```

---

## 4. API Testing

### 4.1. Postman Collections

```json
{
  "info": {
    "name": "My API",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
  },
  "variable": [
    {
      "key": "baseUrl",
      "value": "http://localhost:3000/api"
    },
    {
      "key": "token",
      "value": ""
    }
  ],
  "item": [
    {
      "name": "Auth",
      "item": [
        {
          "name": "Register",
          "request": {
            "method": "POST",
            "header": [{ "key": "Content-Type", "value": "application/json" }],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"email\": \"test@example.com\",\n  \"password\": \"password123\",\n  \"name\": \"Test User\"\n}"
            },
            "url": {
              "raw": "{{baseUrl}}/auth/register",
              "host": ["{{baseUrl}}"],
              "path": ["auth", "register"]
            }
          },
          "event": [
            {
              "listen": "test",
              "script": {
                "exec": [
                  "const jsonData = pm.response.json();",
                  "if (jsonData.data && jsonData.data.token) {",
                  "  pm.collectionVariables.set('token', jsonData.data.token);",
                  "}"
                ]
              }
            }
          ]
        },
        {
          "name": "Login",
          "request": {
            "method": "POST",
            "header": [{ "key": "Content-Type", "value": "application/json" }],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"email\": \"test@example.com\",\n  \"password\": \"password123\"\n}"
            },
            "url": "{{baseUrl}}/auth/login"
          }
        }
      ]
    },
    {
      "name": "Users",
      "item": [
        {
          "name": "Get All Users",
          "request": {
            "method": "GET",
            "header": [
              { "key": "Authorization", "value": "Bearer {{token}}" }
            ],
            "url": {
              "raw": "{{baseUrl}}/users?page=1&limit=10",
              "host": ["{{baseUrl}}"],
              "path": ["users"],
              "query": [
                { "key": "page", "value": "1" },
                { "key": "limit", "value": "10" }
              ]
            }
          }
        }
      ]
    }
  ]
}
```

### 4.2. Automated API Tests (Jest + Supertest)

```javascript
const request = require('supertest');
const app = require('../app');

describe('Auth API', () => {
  let authToken;

  describe('POST /api/auth/register', () => {
    it('should register a new user', async () => {
      const response = await request(app)
        .post('/api/auth/register')
        .send({
          email: 'test@example.com',
          password: 'password123',
          name: 'Test User'
        });

      expect(response.status).toBe(201);
      expect(response.body.success).toBe(true);
      expect(response.body.data.token).toBeDefined();
      authToken = response.body.data.token;
    });

    it('should fail with invalid email', async () => {
      const response = await request(app)
        .post('/api/auth/register')
        .send({
          email: 'invalid-email',
          password: 'password123',
          name: 'Test User'
        });

      expect(response.status).toBe(422);
      expect(response.body.success).toBe(false);
    });
  });

  describe('GET /api/users', () => {
    it('should get users with valid token', async () => {
      const response = await request(app)
        .get('/api/users')
        .set('Authorization', `Bearer ${authToken}`);

      expect(response.status).toBe(200);
      expect(response.body.success).toBe(true);
      expect(Array.isArray(response.body.data)).toBe(true);
    });

    it('should fail without token', async () => {
      const response = await request(app)
        .get('/api/users');

      expect(response.status).toBe(401);
    });
  });
});
```

---

## ✅ Checklist hoàn thành

- [ ] Hiểu rõ HTTP methods và status codes
- [ ] Thiết kế RESTful API đúng chuẩn
- [ ] Sử dụng thành thạo ES6+ features
- [ ] Build responsive UI với modern CSS
- [ ] Tạo React components với hooks
- [ ] Implement JWT authentication
- [ ] Handle authorization với roles/permissions
- [ ] Viết API tests với Postman
- [ ] Automated testing với Jest/Supertest
- [ ] Deploy full-stack app lên production

---

## 📖 Tài liệu học tập

### Documentation
- MDN Web Docs: https://developer.mozilla.org
- HTTP Specification: https://httpwg.org
- REST API Guidelines: https://restfulapi.net

### Courses
- Full Stack Open (University of Helsinki): https://fullstackopen.com
- The Odin Project: https://theodinproject.com

### Tools
- Postman: https://postman.com
- Insomnia: https://insomnia.rest
- Swagger/OpenAPI: https://swagger.io

---

**Previous Topic**: [Database Management](02-database-management.md) | **Next Topic**: [Testing & Quality Assurance →](04-testing-quality-assurance.md)
