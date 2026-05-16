# 🧪 Testing & Quality Assurance

## 📋 Mục tiêu học tập

Sau khi hoàn thành module này, bạn sẽ:
- Hiểu sâu về các loại testing và khi nào sử dụng
- Viết unit tests, integration tests, và E2E tests chuyên nghiệp
- Áp dụng TDD (Test-Driven Development) hiệu quả
- Sử dụng mocking và stubbing đúng cách
- Đo lường và cải thiện code coverage
- Thiết lập CI/CD pipeline với automated testing

---

## 1. Types of Testing

### 1.1. Testing Pyramid

```
        /\
       /  \
      / E2E \      ← Few tests (slow, expensive)
     /--------\
    /          \
   / Integration \  ← Some tests (medium speed)
  /----------------\
 /                  \
/     Unit Tests     \ ← Many tests (fast, cheap)
----------------------
```

### 1.2. Phân loại chi tiết

| Type | Scope | Speed | Cost | Purpose |
|------|-------|-------|------|---------|
| **Unit Test** | Single function/class | ⚡⚡⚡ Very Fast | 💰 Low | Verify individual components |
| **Integration Test** | Multiple components | ⚡⚡ Fast | 💰💰 Medium | Verify component interaction |
| **E2E Test** | Full application | ⚡ Slow | 💰💰💰 High | Verify user workflows |
| **Acceptance Test** | Business requirements | ⚡ Slow | 💰💰💰 High | Verify business value |
| **Performance Test** | System under load | ⚡ Slow | 💰💰 Medium | Verify scalability |
| **Security Test** | Vulnerabilities | ⚡⚡ Medium | 💰💰💰 High | Verify security |

---

## 2. Unit Testing

### 2.1. Jest Fundamentals (JavaScript)

```javascript
// sum.js
function sum(a, b) {
  return a + b;
}

module.exports = sum;

// sum.test.js
const sum = require('./sum');

test('adds 1 + 2 to equal 3', () => {
  expect(sum(1, 2)).toBe(3);
});

test('adds negative numbers', () => {
  expect(sum(-1, -2)).toBe(-3);
});

test('adds floating point numbers', () => {
  expect(sum(0.1, 0.2)).toBeCloseTo(0.3);
});
```

### 2.2. Common Matchers

```javascript
// Equality
expect(value).toBe(expected);           // === comparison
expect(value).toEqual(expected);        // Deep equality
expect(value).not.toBe(expected);

// Truthiness
expect(value).toBeTruthy();
expect(value).toBeFalsy();
expect(value).toBeNull();
expect(value).toBeUndefined();
expect(value).toBeDefined();

// Numbers
expect(value).toBeGreaterThan(3);
expect(value).toBeGreaterThanOrEqual(3.5);
expect(value).toBeLessThan(5);
expect(value).toBeLessThanOrEqual(4.5);
expect(value).toBeCloseTo(0.3, 2);

// Strings
expect('hello world').toMatch(/world/);
expect('hello world').toContain('world');

// Arrays & Objects
expect([1, 2, 3]).toContain(2);
expect([1, 2, 3]).toContainEqual(2);
expect({ name: 'John' }).toHaveProperty('name');
expect({ name: 'John' }).toHaveProperty('name', 'John');

// Errors
expect(() => throwFunction()).toThrow();
expect(() => throwFunction()).toThrow(Error);
expect(() => throwFunction()).toThrow('error message');
```

### 2.3. Testing Async Code

```javascript
// Callbacks
function fetchData(callback) {
  setTimeout(() => {
    callback(null, { data: 'test' });
  }, 100);
}

test('data returns with callback', (done) => {
  function callback(error, data) {
    expect(data).toEqual({ data: 'test' });
    done();
  }
  fetchData(callback);
});

// Promises
function fetchDataPromise() {
  return Promise.resolve({ data: 'test' });
}

test('data returns with promise', () => {
  return fetchDataPromise().then(data => {
    expect(data).toEqual({ data: 'test' });
  });
});

// Async/Await (recommended)
test('data returns with async/await', async () => {
  const data = await fetchDataPromise();
  expect(data).toEqual({ data: 'test' });
});

// Resolves/Rejects
await expect(fetchDataPromise()).resolves.toEqual({ data: 'test' });
await expect(fetchDataError()).rejects.toThrow('error');
```

### 2.4. PyTest Fundamentals (Python)

```python
# calculator.py
def add(a, b):
    return a + b

def divide(a, b):
    if b == 0:
        raise ValueError("Cannot divide by zero")
    return a / b

# test_calculator.py
import pytest
from calculator import add, divide

def test_add():
    assert add(1, 2) == 3
    assert add(-1, -2) == -3
    assert add(0.1, 0.2) == pytest.approx(0.3)

def test_divide():
    assert divide(10, 2) == 5
    assert divide(7, 2) == pytest.approx(3.5)

def test_divide_by_zero():
    with pytest.raises(ValueError, match="Cannot divide by zero"):
        divide(10, 0)

# Parametrized tests
@pytest.mark.parametrize("a,b,expected", [
    (1, 2, 3),
    (5, 5, 10),
    (-1, -1, -2),
    (0, 0, 0),
])
def test_add_multiple_cases(a, b, expected):
    assert add(a, b) == expected

# Fixtures
@pytest.fixture
def sample_data():
    return {"name": "John", "age": 30}

def test_with_fixture(sample_data):
    assert sample_data["name"] == "John"
    assert sample_data["age"] == 30
```

---

## 3. Integration Testing

### 3.1. Database Integration Tests

```javascript
// Jest + Supertest + PostgreSQL
const request = require('supertest');
const app = require('../app');
const db = require('../db');

describe('User API Integration', () => {
  // Setup: Run migrations before tests
  beforeAll(async () => {
    await db.migrate.up();
  });

  // Teardown: Cleanup after tests
  afterAll(async () => {
    await db.migrate.down();
    await db.close();
  });

  // Reset database between tests
  beforeEach(async () => {
    await db.truncate();
  });

  describe('POST /api/users', () => {
    it('creates a new user', async () => {
      const userData = {
        email: 'test@example.com',
        password: 'password123',
        name: 'Test User'
      };

      const response = await request(app)
        .post('/api/users')
        .send(userData)
        .expect(201);

      expect(response.body.data).toHaveProperty('id');
      expect(response.body.data.email).toBe(userData.email);
      expect(response.body.data.password).toBeUndefined();
    });

    it('fails with duplicate email', async () => {
      // Create first user
      await request(app)
        .post('/api/users')
        .send({ email: 'duplicate@example.com', password: 'pass123', name: 'User 1' });

      // Try to create duplicate
      const response = await request(app)
        .post('/api/users')
        .send({ email: 'duplicate@example.com', password: 'pass123', name: 'User 2' })
        .expect(409);

      expect(response.body.error.code).toBe('USER_EXISTS');
    });
  });
});
```

### 3.2. External Service Integration

```javascript
// Mocking external APIs
const axios = require('axios');
const WeatherService = require('../services/weather');

jest.mock('axios');

describe('WeatherService Integration', () => {
  beforeEach(() => {
    jest.clearAllMocks();
  });

  it('fetches weather data successfully', async () => {
    const mockData = { temp: 25, humidity: 60 };
    axios.get.mockResolvedValue({ data: mockData });

    const result = await WeatherService.getCurrent('London');

    expect(axios.get).toHaveBeenCalledWith(
      'https://api.weather.com/london',
      expect.any(Object)
    );
    expect(result).toEqual(mockData);
  });

  it('handles API errors gracefully', async () => {
    axios.get.mockRejectedValue(new Error('API Error'));

    await expect(WeatherService.getCurrent('London'))
      .rejects
      .toThrow('Failed to fetch weather data');
  });
});
```

---

## 4. End-to-End (E2E) Testing

### 4.1. Cypress (Modern E2E)

```javascript
// cypress/e2e/user-flow.cy.js

describe('User Registration Flow', () => {
  beforeEach(() => {
    // Visit the page before each test
    cy.visit('/register');
    
    // Clear database
    cy.task('db:truncate');
  });

  it('completes registration successfully', () => {
    // Fill form
    cy.get('[data-cy=email-input]')
      .type('test@example.com')
      .should('have.value', 'test@example.com');
    
    cy.get('[data-cy=password-input]')
      .type('SecurePassword123');
    
    cy.get('[data-cy=name-input]')
      .type('Test User');
    
    // Submit form
    cy.get('[data-cy=submit-button]')
      .click();
    
    // Verify redirect
    cy.url().should('include', '/dashboard');
    
    // Verify welcome message
    cy.get('[data-cy=welcome-message]')
      .should('contain', 'Welcome, Test User!');
    
    // Verify user in database
    cy.task('db:findUser', { email: 'test@example.com' })
      .should('exist');
  });

  it('shows validation errors', () => {
    // Submit empty form
    cy.get('[data-cy=submit-button]').click();
    
    // Check error messages
    cy.get('[data-cy=email-error]')
      .should('be.visible')
      .should('contain', 'Email is required');
    
    cy.get('[data-cy=password-error]')
      .should('be.visible');
  });

  it('handles server errors', () => {
    // Intercept API call
    cy.intercept('POST', '/api/auth/register', {
      statusCode: 409,
      body: { error: { message: 'Email already exists' } }
    }).as('registerRequest');
    
    cy.get('[data-cy=email-input]').type('existing@example.com');
    cy.get('[data-cy=password-input]').type('password123');
    cy.get('[data-cy=name-input]').type('Test User');
    cy.get('[data-cy=submit-button]').click();
    
    cy.wait('@registerRequest');
    
    cy.get('[data-cy=form-error]')
      .should('be.visible')
      .should('contain', 'Email already exists');
  });
});

// Custom commands
// cypress/support/commands.js
Cypress.Commands.add('login', (email, password) => {
  cy.request('POST', '/api/auth/login', { email, password })
    .then((response) => {
      window.localStorage.setItem('token', response.body.data.token);
    });
});

// Usage
cy.login('test@example.com', 'password123');
cy.visit('/protected-page');
```

### 4.2. Playwright (Cross-browser)

```typescript
import { test, expect } from '@playwright/test';

test.describe('Checkout Flow', () => {
  test('completes purchase', async ({ page }) => {
    // Navigate to product page
    await page.goto('/products/123');
    
    // Add to cart
    await page.click('[data-testid="add-to-cart"]');
    await expect(page.locator('[data-testid="cart-count"]'))
      .toHaveText('1');
    
    // Go to checkout
    await page.click('[data-testid="checkout-button"]');
    await expect(page).toHaveURL('/checkout');
    
    // Fill shipping info
    await page.fill('[name="address"]', '123 Main St');
    await page.fill('[name="city"]', 'New York');
    await page.fill('[name="zip"]', '10001');
    
    // Fill payment info
    await page.fill('[name="card-number"]', '4242424242424242');
    await page.fill('[name="expiry"]', '12/25');
    await page.fill('[name="cvv"]', '123');
    
    // Place order
    await page.click('[data-testid="place-order"]');
    
    // Verify success
    await expect(page.locator('[data-testid="order-confirmation"]'))
      .toBeVisible();
    
    const orderId = await page.locator('[data-testid="order-id"]').textContent();
    expect(orderId).toMatch(/^ORD-\d+$/);
  });

  test('handles out of stock items', async ({ page }) => {
    await page.goto('/products/out-of-stock');
    
    await expect(page.locator('[data-testid="add-to-cart"]'))
      .toBeDisabled();
    
    await expect(page.locator('[data-testid="out-of-stock-message"]'))
      .toHaveText('Out of Stock');
  });
});
```

---

## 5. Test-Driven Development (TDD)

### 5.1. Red-Green-Refactor Cycle

```
┌─────────────┐
│   RED       │ ← Write a failing test
│  (Write     │
│   Test)     │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   GREEN     │ ← Write minimal code to pass
│  (Implement │
│   Code)     │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  REFACTOR   │ ← Improve code while keeping tests green
│  (Clean Up) │
└──────┬──────┘
       │
       └──────→ Repeat
```

### 5.2. TDD Example: String Calculator

```javascript
// Step 1: RED - Write failing test
// stringCalculator.test.js
const { add } = require('./stringCalculator');

describe('String Calculator', () => {
  test('empty string returns 0', () => {
    expect(add('')).toBe(0);
  });
  
  test('single number returns itself', () => {
    expect(add('5')).toBe(5);
  });
  
  test('two numbers separated by comma', () => {
    expect(add('1,2')).toBe(3);
  });
  
  test('multiple numbers', () => {
    expect(add('1,2,3,4,5')).toBe(15);
  });
  
  test('handles newlines', () => {
    expect(add('1\n2,3')).toBe(6);
  });
  
  test('custom delimiter', () => {
    expect(add('//;\n1;2')).toBe(3);
  });
  
  test('rejects negative numbers', () => {
    expect(() => add('1,-2,3'))
      .toThrow('Negative numbers not allowed: -2');
  });
});

// Step 2: GREEN - Implement minimal code
// stringCalculator.js
function add(numbers) {
  if (!numbers) return 0;
  
  const delimiter = numbers.startsWith('//') 
    ? numbers[2] 
    : ',|\n';
  
  const nums = numbers.startsWith('//')
    ? numbers.slice(4).split(new RegExp(`[${delimiter}]`))
    : numbers.split(new RegExp(`[${delimiter}]`));
  
  const parsed = nums.map(n => parseInt(n));
  
  const negatives = parsed.filter(n => n < 0);
  if (negatives.length > 0) {
    throw new Error(`Negative numbers not allowed: ${negatives.join(', ')}`);
  }
  
  return parsed.reduce((sum, n) => sum + n, 0);
}

module.exports = { add };

// Step 3: REFACTOR - Clean up code
// (Code is already clean, but we could add input validation, etc.)
```

---

## 6. Mocking & Stubbing

### 6.1. Jest Mocking Techniques

```javascript
// Manual mock
const mockDatabase = {
  query: jest.fn(),
  connect: jest.fn(),
  close: jest.fn()
};

// Mock implementation
mockDatabase.query.mockResolvedValue({ rows: [{ id: 1, name: 'John' }] });
mockDatabase.query.mockRejectedValue(new Error('DB Error'));

// Mock modules
jest.mock('../database', () => ({
  query: jest.fn(),
  connect: jest.fn()
}));

// Partial mock (spy on existing function)
const math = require('../math');
const spy = jest.spyOn(math, 'multiply');

spy.mockImplementation((a, b) => a * b * 2); // Override
spy.mockRestore(); // Restore original

// Timer mocks
jest.useFakeTimers();

setTimeout(() => {
  console.log('This will be logged immediately');
}, 5000);

jest.runAllTimers(); // Fast-forward all timers
jest.runOnlyPendingTimers(); // Run only pending timers
jest.advanceTimersByTime(1000); // Advance by specific time

// Module factory mock
jest.mock('axios', () => ({
  get: jest.fn(() => Promise.resolve({ data: {} })),
  post: jest.fn(() => Promise.resolve({ data: {} }))
}));
```

### 6.2. Dependency Injection for Testing

```javascript
// Without DI (hard to test)
class UserService {
  constructor() {
    this.db = new Database();
    this.emailService = new EmailService();
  }
  
  async registerUser(userData) {
    const user = await this.db.insert('users', userData);
    await this.emailService.sendWelcome(user.email);
    return user;
  }
}

// With DI (easy to test)
class UserService {
  constructor(db, emailService) {
    this.db = db;
    this.emailService = emailService;
  }
  
  async registerUser(userData) {
    const user = await this.db.insert('users', userData);
    await this.emailService.sendWelcome(user.email);
    return user;
  }
}

// Test with mocks
const mockDb = { insert: jest.fn() };
const mockEmail = { sendWelcome: jest.fn() };
const userService = new UserService(mockDb, mockEmail);

test('registers user and sends email', async () => {
  mockDb.insert.mockResolvedValue({ id: 1, email: 'test@example.com' });
  
  const result = await userService.registerUser({ email: 'test@example.com' });
  
  expect(mockDb.insert).toHaveBeenCalledWith('users', { email: 'test@example.com' });
  expect(mockEmail.sendWelcome).toHaveBeenCalledWith('test@example.com');
  expect(result.id).toBe(1);
});
```

---

## 7. Code Coverage

### 7.1. Coverage Metrics

| Metric | Description | Target |
|--------|-------------|--------|
| **Statement Coverage** | % of statements executed | 80%+ |
| **Branch Coverage** | % of branches (if/else) tested | 80%+ |
| **Function Coverage** | % of functions called | 90%+ |
| **Line Coverage** | % of lines executed | 80%+ |

### 7.2. Jest Coverage Configuration

```javascript
// jest.config.js
module.exports = {
  collectCoverage: true,
  coverageDirectory: 'coverage',
  coverageReporters: ['text', 'lcov', 'html'],
  coverageThreshold: {
    global: {
      branches: 80,
      functions: 80,
      lines: 80,
      statements: 80
    },
    './src/services/': {
      branches: 90,
      lines: 90
    }
  },
  coveragePathIgnorePatterns: ['/node_modules/', '/test/']
};
```

### 7.3. Running Coverage Reports

```bash
# Run tests with coverage
npm test -- --coverage

# Open HTML report
open coverage/lcov-report/index.html

# Check coverage threshold
npm test -- --coverage --coverageThreshold='{"global":{"branches":80}}'
```

---

## ✅ Checklist hoàn thành

- [ ] Hiểu rõ testing pyramid
- [ ] Viết unit tests cho tất cả critical functions
- [ ] Tạo integration tests cho APIs
- [ ] Implement E2E tests cho key user flows
- [ ] Áp dụng TDD trong development
- [ ] Sử dụng mocking/stubbing hiệu quả
- [ ] Đạt code coverage > 80%
- [ ] Setup CI/CD với automated tests
- [ ] Review code coverage reports regularly
- [ ] Maintain test documentation

---

## 📖 Tài liệu học tập

### Books
- "Test-Driven Development: By Example" - Kent Beck
- "Growing Object-Oriented Software, Guided by Tests" - Steve Freeman
- "The Art of Unit Testing" - Roy Osherove

### Documentation
- Jest: https://jestjs.io
- PyTest: https://docs.pytest.org
- Cypress: https://docs.cypress.io
- Playwright: https://playwright.dev

### Best Practices
- Arrange-Act-Assert pattern
- Test one thing per test
- Use descriptive test names
- Keep tests independent
- Test behavior, not implementation

---

**Previous Topic**: [Web Development Fundamentals](03-web-development-fundamentals.md) | **Next Stage**: [Giai đoạn 3: Advanced Engineering →](../03-advanced-engineering/README.md)
