# 🧹 Clean Code & Design Patterns

*Mục tiêu: Viết code sạch, dễ đọc, dễ bảo trì và áp dụng thành thạo các design patterns.*

## 📋 Mục lục

1. [Clean Code Principles](#clean-code-principles)
2. [SOLID Principles](#solid-principles)
3. [Design Patterns](#design-patterns)
4. [Code Smells & Refactoring](#code-smells--refactoring)
5. [Best Practices](#best-practices)
6. [Checklist](#checklist)

---

## Clean Code Principles

### 1. Naming Conventions

#### Quy tắc đặt tên tốt
```javascript
// ❌ BAD
let d = 10; // What is d?
const usrLst = []; // Abbreviation confusion
function proc() { } // Unclear purpose

// ✅ GOOD
let daysUntilExpiration = 10;
const userList = [];
function processOrder() { }
```

#### Nguyên tắc vàng
- **Biến**: Danh từ, mô tả rõ nội dung (`userAge`, `totalPrice`)
- **Hàm**: Động từ + danh từ, mô tả hành động (`calculateTotal`, `getUserById`)
- **Class**: Danh từ, viết hoa chữ cái đầu (`UserService`, `OrderProcessor`)
- **Boolean**: Thêm prefix (`isValid`, `hasPermission`, `canEdit`)
- **Hằng số**: Viết hoa toàn bộ với underscore (`MAX_RETRY_COUNT`, `API_BASE_URL`)

### 2. Single Responsibility Principle (SRP)

```javascript
// ❌ BAD - Multiple responsibilities
class UserService {
  async getUser(id) { }
  async saveToDatabase(user) { }
  async sendEmail(user) { }
  async validateUser(user) { }
  async generateReport(users) { }
}

// ✅ GOOD - Separated responsibilities
class UserRepository {
  async getUser(id) { }
  async save(user) { }
}

class EmailService {
  async sendWelcomeEmail(user) { }
}

class UserValidator {
  validate(user) { }
}

class UserService {
  constructor(userRepository, emailService, validator) {
    this.userRepository = userRepository;
    this.emailService = emailService;
    this.validator = validator;
  }
  
  async createUser(userData) {
    this.validator.validate(userData);
    const user = await this.userRepository.save(userData);
    await this.emailService.sendWelcomeEmail(user);
    return user;
  }
}
```

### 3. DRY (Don't Repeat Yourself)

```javascript
// ❌ BAD - Code duplication
function calculateAreaOfCircle(radius) {
  return Math.PI * radius * radius;
}

function calculateCircumference(radius) {
  return 2 * Math.PI * radius;
}

function calculateVolumeOfSphere(radius) {
  return (4/3) * Math.PI * radius * radius * radius;
}

// ✅ GOOD - Extract common logic
const MathUtils = {
  PI: Math.PI,
  
  square(value) {
    return value * value;
  },
  
  cube(value) {
    return value * value * value;
  }
};

function calculateAreaOfCircle(radius) {
  return MathUtils.PI * MathUtils.square(radius);
}
```

### 4. KISS (Keep It Simple, Stupid)

```javascript
// ❌ BAD - Over-engineered
const processData = (data) => {
  return data
    .filter(item => item !== null && item !== undefined)
    .map(item => ({ ...item }))
    .reduce((acc, item) => {
      acc.push(item);
      return acc;
    }, []);
};

// ✅ GOOD - Simple and clear
const processData = (data) => {
  return data.filter(item => item != null);
};
```

### 5. Function Size

**Quy tắc**: 
- Hàm không nên vượt quá 20 dòng
- Mỗi hàm chỉ làm MỘT việc
- Nếu cần comment để giải thích → refactor ngay

```javascript
// ❌ BAD - Too long, too many responsibilities
async function handleUserRegistration(req, res) {
  // Validate input
  if (!req.body.email || !req.body.password) {
    return res.status(400).json({ error: 'Missing fields' });
  }
  
  // Check if user exists
  const existingUser = await db.query('SELECT * FROM users WHERE email = ?', [req.body.email]);
  if (existingUser.length > 0) {
    return res.status(409).json({ error: 'User already exists' });
  }
  
  // Hash password
  const salt = await bcrypt.genSalt(10);
  const hashedPassword = await bcrypt.hash(req.body.password, salt);
  
  // Save to database
  const result = await db.query('INSERT INTO users (email, password) VALUES (?, ?)', 
    [req.body.email, hashedPassword]);
  
  // Generate JWT
  const token = jwt.sign({ id: result.insertId }, process.env.JWT_SECRET, { expiresIn: '1h' });
  
  // Send welcome email
  await mailer.send({
    to: req.body.email,
    subject: 'Welcome!',
    body: 'Thanks for registering...'
  });
  
  // Log analytics
  analytics.track('user_registered', { userId: result.insertId });
  
  // Return response
  res.status(201).json({ token, userId: result.insertId });
}

// ✅ GOOD - Separated into small functions
async function handleUserRegistration(req, res) {
  try {
    validateRegistrationInput(req.body);
    await checkUserExists(req.body.email);
    const hashedPassword = await hashPassword(req.body.password);
    const userId = await saveUser(req.body.email, hashedPassword);
    const token = generateAuthToken(userId);
    await sendWelcomeEmail(req.body.email);
    trackAnalytics('user_registered', { userId });
    
    res.status(201).json({ token, userId });
  } catch (error) {
    handleRegistrationError(error, res);
  }
}
```

---

## SOLID Principles

### S - Single Responsibility Principle

**Định nghĩa**: Một class chỉ nên có một lý do để thay đổi.

```typescript
// ❌ BAD
class Report {
  data: any[];
  
  loadData() { }
  calculateTotals() { }
  formatAsPDF() { }
  sendByEmail() { }
  saveToDatabase() { }
}

// ✅ GOOD
class Report {
  data: any[];
  
  loadData() { }
  calculateTotals() { }
  getData() { }
}

class PDFFormatter {
  format(report: Report): Buffer { }
}

class EmailSender {
  send(report: Report, recipient: string) { }
}

class ReportRepository {
  save(report: Report) { }
}
```

### O - Open/Closed Principle

**Định nghĩa**: Entities should be open for extension but closed for modification.

```typescript
// ❌ BAD - Need to modify class for new payment methods
class PaymentProcessor {
  process(paymentType: string, amount: number) {
    if (paymentType === 'credit_card') {
      // Process credit card
    } else if (paymentType === 'paypal') {
      // Process PayPal
    } else if (paymentType === 'bitcoin') {
      // Process Bitcoin - Need to modify existing class!
    }
  }
}

// ✅ GOOD - Easy to extend without modification
interface PaymentMethod {
  process(amount: number): Promise<void>;
}

class CreditCardPayment implements PaymentMethod {
  process(amount: number) { }
}

class PayPalPayment implements PaymentMethod {
  process(amount: number) { }
}

class BitcoinPayment implements PaymentMethod {
  process(amount: number) { }
}

class PaymentProcessor {
  process(method: PaymentMethod, amount: number) {
    return method.process(amount);
  }
}
```

### L - Liskov Substitution Principle

**Định nghĩa**: Objects of a superclass should be replaceable with objects of its subclasses.

```typescript
// ❌ BAD - Violates LSP
class Bird {
  fly() { }
}

class Penguin extends Bird {
  fly() {
    throw new Error("Penguins can't fly!");
  }
}

// ✅ GOOD - Proper hierarchy
class Bird {
  move() { }
}

class FlyingBird extends Bird {
  fly() { }
}

class SwimmingBird extends Bird {
  swim() { }
}

class Penguin extends SwimmingBird {
  swim() { }
}

class Eagle extends FlyingBird {
  fly() { }
}
```

### I - Interface Segregation Principle

**Định nghĩa**: Clients should not be forced to depend on interfaces they don't use.

```typescript
// ❌ BAD - Fat interface
interface Worker {
  work(): void;
  eat(): void;
  sleep(): void;
  attendMeeting(): void;
  writeDocumentation(): void;
}

class Robot implements Worker {
  work() { }
  eat() { /* Robots don't eat! */ }
  sleep() { /* Robots don't sleep! */ }
  attendMeeting() { }
  writeDocumentation() { }
}

// ✅ GOOD - Segregated interfaces
interface Workable {
  work(): void;
}

interface Feedable {
  eat(): void;
}

interface Sleepable {
  sleep(): void;
}

interface Meetable {
  attendMeeting(): void;
}

class HumanWorker implements Workable, Feedable, Sleepable, Meetable {
  work() { }
  eat() { }
  sleep() { }
  attendMeeting() { }
}

class RobotWorker implements Workable, Meetable {
  work() { }
  attendMeeting() { }
}
```

### D - Dependency Inversion Principle

**Định nghĩa**: High-level modules should not depend on low-level modules. Both should depend on abstractions.

```typescript
// ❌ BAD - High-level depends on low-level
class MySQLDatabase {
  connect() { }
  query(sql: string) { }
}

class UserService {
  private db: MySQLDatabase;
  
  constructor() {
    this.db = new MySQLDatabase(); // Direct dependency
  }
  
  getUser(id: number) {
    return this.db.query(`SELECT * FROM users WHERE id = ${id}`);
  }
}

// ✅ GOOD - Depend on abstraction
interface Database {
  connect(): void;
  query(sql: string): any;
}

class MySQLDatabase implements Database {
  connect() { }
  query(sql: string) { }
}

class PostgreSQLDatabase implements Database {
  connect() { }
  query(sql: string) { }
}

class UserService {
  private db: Database;
  
  constructor(db: Database) { // Injected dependency
    this.db = db;
  }
  
  getUser(id: number) {
    return this.db.query('SELECT * FROM users WHERE id = $1', [id]);
  }
}

// Usage
const mysqlDB = new MySQLDatabase();
const userService = new UserService(mysqlDB);

// Easy to switch to PostgreSQL
const postgresDB = new PostgreSQLDatabase();
const userService2 = new UserService(postgresDB);
```

---

## Design Patterns

### Creational Patterns

#### 1. Singleton Pattern

**Mục đích**: Đảm bảo một class chỉ có một instance duy nhất.

```typescript
class DatabaseConnection {
  private static instance: DatabaseConnection;
  private connection: any;
  
  private constructor() {
    this.connection = this.createConnection();
  }
  
  static getInstance(): DatabaseConnection {
    if (!DatabaseConnection.instance) {
      DatabaseConnection.instance = new DatabaseConnection();
    }
    return DatabaseConnection.instance;
  }
  
  private createConnection() {
    // Create DB connection
    return {};
  }
  
  query(sql: string) {
    return this.connection.query(sql);
  }
}

// Usage
const db1 = DatabaseConnection.getInstance();
const db2 = DatabaseConnection.getInstance();
console.log(db1 === db2); // true
```

#### 2. Factory Pattern

**Mục đích**: Tạo objects mà không cần chỉ định class cụ thể.

```typescript
interface Notification {
  send(message: string): void;
}

class EmailNotification implements Notification {
  send(message: string) {
    console.log(`Sending email: ${message}`);
  }
}

class SMSNotification implements Notification {
  send(message: string) {
    console.log(`Sending SMS: ${message}`);
  }
}

class PushNotification implements Notification {
  send(message: string) {
    console.log(`Sending push: ${message}`);
  }
}

class NotificationFactory {
  static create(type: string): Notification {
    switch (type) {
      case 'email':
        return new EmailNotification();
      case 'sms':
        return new SMSNotification();
      case 'push':
        return new PushNotification();
      default:
        throw new Error(`Unknown notification type: ${type}`);
    }
  }
}

// Usage
const email = NotificationFactory.create('email');
email.send('Hello!');
```

#### 3. Builder Pattern

**Mục đích**: Xây dựng complex objects step by step.

```typescript
class House {
  foundation: string;
  walls: string;
  roof: string;
  interior: string;
  
  describe() {
    return `House with ${this.foundation}, ${this.walls}, ${this.roof}, ${this.interior}`;
  }
}

class HouseBuilder {
  private house = new House();
  
  setFoundation(type: string): HouseBuilder {
    this.house.foundation = type;
    return this;
  }
  
  setWalls(type: string): HouseBuilder {
    this.house.walls = type;
    return this;
  }
  
  setRoof(type: string): HouseBuilder {
    this.house.roof = type;
    return this;
  }
  
  setInterior(type: string): HouseBuilder {
    this.house.interior = type;
    return this;
  }
  
  build(): House {
    return this.house;
  }
}

// Usage
const house = new HouseBuilder()
  .setFoundation('Concrete')
  .setWalls('Brick')
  .setRoof('Tile')
  .setInterior('Modern')
  .build();
```

### Structural Patterns

#### 4. Adapter Pattern

**Mục đích**: Cho phép các incompatible interfaces làm việc cùng nhau.

```typescript
// Legacy payment system
interface LegacyPayment {
  makePayment(amount: number): boolean;
}

// New payment system
interface ModernPayment {
  pay(amount: number, currency: string): Promise<void>;
}

// Adapter
class PaymentAdapter implements ModernPayment {
  constructor(private legacyPayment: LegacyPayment) {}
  
  async pay(amount: number, currency: string): Promise<void> {
    const convertedAmount = this.convertCurrency(amount, currency);
    const success = this.legacyPayment.makePayment(convertedAmount);
    
    if (!success) {
      throw new Error('Payment failed');
    }
  }
  
  private convertCurrency(amount: number, currency: string): number {
    // Conversion logic
    return amount;
  }
}
```

#### 5. Decorator Pattern

**Mục đích**: Thêm behavior cho objects dynamically.

```typescript
interface Coffee {
  getDescription(): string;
  getCost(): number;
}

class SimpleCoffee implements Coffee {
  getDescription() {
    return 'Simple coffee';
  }
  
  getCost() {
    return 5;
  }
}

abstract class CoffeeDecorator implements Coffee {
  protected coffee: Coffee;
  
  constructor(coffee: Coffee) {
    this.coffee = coffee;
  }
  
  getDescription() {
    return this.coffee.getDescription();
  }
  
  getCost() {
    return this.coffee.getCost();
  }
}

class MilkDecorator extends CoffeeDecorator {
  getDescription() {
    return this.coffee.getDescription() + ', milk';
  }
  
  getCost() {
    return this.coffee.getCost() + 2;
  }
}

class SugarDecorator extends CoffeeDecorator {
  getDescription() {
    return this.coffee.getDescription() + ', sugar';
  }
  
  getCost() {
    return this.coffee.getCost() + 1;
  }
}

// Usage
let coffee: Coffee = new SimpleCoffee();
coffee = new MilkDecorator(coffee);
coffee = new SugarDecorator(coffee);

console.log(coffee.getDescription()); // "Simple coffee, milk, sugar"
console.log(coffee.getCost()); // 8
```

#### 6. Facade Pattern

**Mục đích**: Provide a simplified interface to a complex subsystem.

```typescript
class VideoConverter {
  convert(video: string, format: string) { }
}

class AudioExtractor {
  extract(video: string) { }
}

class ThumbnailGenerator {
  generate(video: string) { }
}

class VideoFacade {
  private converter = new VideoConverter();
  private extractor = new AudioExtractor();
  private thumbnail = new ThumbnailGenerator();
  
  processVideo(videoPath: string, outputFormat: string) {
    console.log('Starting video processing...');
    this.converter.convert(videoPath, outputFormat);
    this.extractor.extract(videoPath);
    this.thumbnail.generate(videoPath);
    console.log('Processing complete!');
  }
}

// Usage
const facade = new VideoFacade();
facade.processVideo('video.mp4', 'avi');
```

### Behavioral Patterns

#### 7. Observer Pattern

**Mục đích**: Define a subscription mechanism to notify multiple objects.

```typescript
interface Observer {
  update(data: any): void;
}

interface Subject {
  subscribe(observer: Observer): void;
  unsubscribe(observer: Observer): void;
  notify(data: any): void;
}

class NewsAgency implements Subject {
  private observers: Observer[] = [];
  private news: string = '';
  
  subscribe(observer: Observer) {
    this.observers.push(observer);
  }
  
  unsubscribe(observer: Observer) {
    this.observers = this.observers.filter(o => o !== observer);
  }
  
  notify(data: any) {
    this.observers.forEach(observer => observer.update(data));
  }
  
  setNews(news: string) {
    this.news = news;
    this.notify(news);
  }
}

class NewsChannel implements Observer {
  constructor(private name: string) {}
  
  update(data: any) {
    console.log(`${this.name} received news: ${data}`);
  }
}

// Usage
const agency = new NewsAgency();
const channel1 = new NewsChannel('CNN');
const channel2 = new NewsChannel('BBC');

agency.subscribe(channel1);
agency.subscribe(channel2);

agency.setNews('Breaking: Major event happened!');
```

#### 8. Strategy Pattern

**Mục đích**: Define a family of algorithms and make them interchangeable.

```typescript
interface PaymentStrategy {
  pay(amount: number): void;
}

class CreditCardStrategy implements PaymentStrategy {
  constructor(private cardNumber: string) {}
  
  pay(amount: number) {
    console.log(`Paid ${amount} using Credit Card ${this.cardNumber}`);
  }
}

class PayPalStrategy implements PaymentStrategy {
  constructor(private email: string) {}
  
  pay(amount: number) {
    console.log(`Paid ${amount} using PayPal ${this.email}`);
  }
}

class BitcoinStrategy implements PaymentStrategy {
  constructor(private walletAddress: string) {}
  
  pay(amount: number) {
    console.log(`Paid ${amount} using Bitcoin ${this.walletAddress}`);
  }
}

class ShoppingCart {
  private paymentStrategy: PaymentStrategy;
  
  setPaymentStrategy(strategy: PaymentStrategy) {
    this.paymentStrategy = strategy;
  }
  
  checkout(amount: number) {
    this.paymentStrategy.pay(amount);
  }
}

// Usage
const cart = new ShoppingCart();
cart.setPaymentStrategy(new CreditCardStrategy('1234-5678'));
cart.checkout(100);

cart.setPaymentStrategy(new PayPalStrategy('user@email.com'));
cart.checkout(200);
```

#### 9. Command Pattern

**Mục đích**: Encapsulate a request as an object.

```typescript
interface Command {
  execute(): void;
  undo(): void;
}

class Light {
  turnOn() { console.log('Light ON'); }
  turnOff() { console.log('Light OFF'); }
}

class LightOnCommand implements Command {
  constructor(private light: Light) {}
  
  execute() {
    this.light.turnOn();
  }
  
  undo() {
    this.light.turnOff();
  }
}

class LightOffCommand implements Command {
  constructor(private light: Light) {}
  
  execute() {
    this.light.turnOff();
  }
  
  undo() {
    this.light.turnOn();
  }
}

class RemoteControl {
  private command: Command;
  
  setCommand(command: Command) {
    this.command = command;
  }
  
  pressButton() {
    this.command.execute();
  }
  
  pressUndo() {
    this.command.undo();
  }
}

// Usage
const light = new Light();
const onCommand = new LightOnCommand(light);
const remote = new RemoteControl();

remote.setCommand(onCommand);
remote.pressButton(); // Light ON
remote.pressUndo();   // Light OFF
```

---

## Code Smells & Refactoring

### Common Code Smells

#### 1. Long Method
**Dấu hiệu**: Method > 20 dòng
**Giải pháp**: Extract Method

#### 2. Large Class
**Dấu hiệu**: Class có quá nhiều responsibilities
**Giải pháp**: Extract Class, Apply SRP

#### 3. Feature Envy
**Dấu hiệu**: Method sử dụng nhiều data từ class khác hơn chính class của nó
**Giải pháp**: Move Method

#### 4. Data Clumps
**Dấu hiệu**: Nhóm variables luôn xuất hiện cùng nhau
**Giải pháp**: Extract Class/Record

```typescript
// ❌ BAD - Data clumps
function createUser(name: string, email: string, age: number, 
                   street: string, city: string, zip: string, country: string) { }

// ✅ GOOD - Extract to Address class
interface Address {
  street: string;
  city: string;
  zip: string;
  country: string;
}

function createUser(name: string, email: string, age: number, address: Address) { }
```

#### 5. Primitive Obsession
**Dấu hiệu**: Sử dụng primitives thay vì small objects
**Giải pháp**: Replace Data Value with Object

```typescript
// ❌ BAD
type PhoneNumber = string;
const phone: PhoneNumber = "123-456-7890";

// ✅ GOOD
class PhoneNumber {
  constructor(private value: string) {
    if (!this.isValid(value)) {
      throw new Error('Invalid phone number');
    }
    this.value = value;
  }
  
  private isValid(phone: string): boolean {
    return /^\d{3}-\d{3}-\d{4}$/.test(phone);
  }
  
  toString(): string {
    return this.value;
  }
}
```

#### 6. Switch Statements
**Dấu hiệu**: Switch/else-if chains lặp lại
**Giải pháp**: Replace with Polymorphism/Strategy Pattern

#### 7. Temporary Field
**Dấu hiệu**: Instance variables chỉ được set trong certain circumstances
**Giải pháp**: Extract Class

#### 8. Message Chains
**Dấu hiệu**: `a.getB().getC().getD().doSomething()`
**Giải pháp**: Hide Delegate, Law of Demeter

---

## Best Practices

### 1. Comment Guidelines

```javascript
// ❌ BAD - What the code does
// Increment i by 1
i++;

// ✅ GOOD - Why we do this
// Compensate for off-by-one error in legacy API
i++;

// ❌ BAD - Obvious comment
// Return true if user is active
return user.isActive;

// ✅ GOOD - Explain business rule
// Only admins can delete users during trial period
if (user.isTrial && !currentUser.isAdmin) {
  throw new Error('Cannot delete trial users');
}
```

### 2. Error Handling

```typescript
// ❌ BAD - Silent failure
try {
  await deleteUser(id);
} catch (error) {
  // Do nothing
}

// ❌ BAD - Generic error
try {
  await processPayment(order);
} catch (error) {
  throw new Error('Something went wrong');
}

// ✅ GOOD - Specific error handling
class InsufficientFundsError extends Error {
  constructor(public amount: number, public balance: number) {
    super(`Insufficient funds: ${amount} requested, ${balance} available`);
  }
}

async function processPayment(order: Order) {
  if (order.total > order.user.balance) {
    throw new InsufficientFundsError(order.total, order.user.balance);
  }
  // Process payment
}
```

### 3. Immutable Data

```typescript
// ❌ BAD - Mutating state
const updateUser = (users: User[], id: number, updates: Partial<User>) => {
  const user = users.find(u => u.id === id);
  if (user) {
    user.name = updates.name;
    user.email = updates.email;
  }
  return users;
};

// ✅ GOOD - Immutable update
const updateUser = (users: User[], id: number, updates: Partial<User>) => {
  return users.map(user => 
    user.id === id ? { ...user, ...updates } : user
  );
};
```

### 4. Guard Clauses

```typescript
// ❌ BAD - Deep nesting
function processOrder(order: Order) {
  if (order) {
    if (order.items.length > 0) {
      if (order.payment) {
        if (order.payment.isValid) {
          // Process order
        }
      }
    }
  }
}

// ✅ GOOD - Guard clauses
function processOrder(order: Order) {
  if (!order) return;
  if (order.items.length === 0) return;
  if (!order.payment) return;
  if (!order.payment.isValid) return;
  
  // Process order
}
```

---

## Checklist

Sau khi hoàn thành module này, bạn nên có thể:

- [ ] Đặt tên biến/hàm/class rõ ràng, có ý nghĩa
- [ ] Viết functions < 20 dòng, single responsibility
- [ ] Áp dụng đúng 5 SOLID principles
- [ ] Nhận diện được 10+ code smells
- [ ] Refactor code xấu thành clean code
- [ ] Sử dụng thành thạo 9 design patterns cơ bản
- [ ] Viết comments giải thích "why" thay vì "what"
- [ ] Handle errors một cách cụ thể và rõ ràng
- [ ] Ưu tiên immutable data structures
- [ ] Sử dụng guard clauses thay vì nested if-else

---

**Previous**: [Giai đoạn 3 Overview](README.md) | **Next**: [System Design Fundamentals](02-system-design-fundamentals.md)
