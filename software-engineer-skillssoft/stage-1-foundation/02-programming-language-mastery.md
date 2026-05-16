# Programming Language Mastery

> **Mục tiêu:** Thành thạo ít nhất một ngôn ngữ lập trình chính, hiểu sâu các khái niệm cốt lõi có thể áp dụng đa ngôn ngữ.

---

## 1. Chọn Ngôn Ngữ Đầu Tiên

### So sánh các ngôn ngữ phổ biến

| Ngôn ngữ | Điểm mạnh | Điểm yếu | Use Cases | Độ khó |
|----------|-----------|----------|-----------|--------|
| **Python** | Cú pháp đơn giản, thư viện phong phú, AI/ML | Chậm hơn compiled languages | Data Science, Backend, Automation, Scripting | ⭐⭐ |
| **JavaScript/TypeScript** | Chạy mọi nơi (browser/server), ecosystem khổng lồ | Dynamic typing (JS), async complexity | Web Frontend/Backend, Mobile, Desktop | ⭐⭐⭐ |
| **Java** | Performance tốt, enterprise support, OOP mạnh | Verbose, learning curve cao | Enterprise Systems, Android, Big Data | ⭐⭐⭐⭐ |
| **C#** | .NET ecosystem, tooling tuyệt vời, game dev | Chủ yếu Windows (đang cải thiện) | Enterprise, Game Dev (Unity), Desktop | ⭐⭐⭐⭐ |
| **Go** | Simple, concurrent, fast compile | Thiếu generics (trước 1.18), ecosystem nhỏ hơn | Microservices, Cloud Native, CLI tools | ⭐⭐⭐ |
| **Rust** | Memory safety không cần GC, performance cực cao | Learning curve rất dốc | System Programming, Embedded, Performance-critical | ⭐⭐⭐⭐⭐ |

### 💡 Khuyến nghị
- **Beginner:** Python hoặc JavaScript
- **Enterprise Career:** Java hoặc C#
- **Startup/Web Focus:** JavaScript/TypeScript + Node.js
- **System/Performance:** Go hoặc Rust

---

## 2. Syntax & Semantics Cơ Bản

### 2.1 Variables & Data Types

#### Primitive Types
```python
# Python
integer_num = 42          # int
float_num = 3.14          # float
text = "Hello"            # str
is_active = True          # bool
none_value = None         # NoneType
```

```javascript
// JavaScript
let integerNum = 42;      // number
let floatNum = 3.14;      // number
let text = "Hello";       // string
let isActive = true;      // boolean
let nullValue = null;     // object (special)
let undefinedValue;       // undefined
```

```java
// Java
int integerNum = 42;              // int
double floatNum = 3.14;           // double
String text = "Hello";            // String (object)
boolean isActive = true;          // boolean
// null available for objects
```

#### Type Systems Comparison
| Feature | Static Typing | Dynamic Typing |
|---------|---------------|----------------|
| Check Time | Compile-time | Runtime |
| Examples | Java, C#, TypeScript, Go, Rust | Python, JavaScript, Ruby |
| Pros | Early error detection, better IDE support, performance | Flexibility, faster prototyping |
| Cons | More verbose, slower development initially | Runtime errors, harder to refactor |

### 2.2 Operators

```python
# Arithmetic
result = 10 + 5 * 2  # 20

# Comparison
is_equal = (10 == 10)  # True

# Logical
combined = (True and False) or True  # True

# Assignment
x = 5
x += 3  # x = 8

# Identity & Membership
is_same = (a is b)
exists = (item in list)
```

### 2.3 Control Flow

#### Conditional Statements
```python
# Python
age = 20

if age < 13:
    category = "child"
elif age < 20:
    category = "teenager"
else:
    category = "adult"

# Ternary operator
status = "active" if is_active else "inactive"
```

```javascript
// JavaScript
const age = 20;

let category;
if (age < 13) {
    category = "child";
} else if (age < 20) {
    category = "teenager";
} else {
    category = "adult";
}

// Ternary
const status = is_active ? "active" : "inactive";

// Switch statement
switch (day) {
    case "Monday":
        console.log("Start of week");
        break;
    default:
        console.log("Regular day");
}
```

#### Loops
```python
# For loop
for i in range(5):
    print(i)  # 0, 1, 2, 3, 4

# While loop
count = 0
while count < 5:
    print(count)
    count += 1

# Loop with enumerate
items = ["a", "b", "c"]
for index, item in enumerate(items):
    print(f"{index}: {item}")
```

```javascript
// For loop
for (let i = 0; i < 5; i++) {
    console.log(i);
}

// While loop
let count = 0;
while (count < 5) {
    console.log(count);
    count++;
}

// For...of (arrays)
const items = ["a", "b", "c"];
for (const item of items) {
    console.log(item);
}

// For...in (objects)
const obj = { a: 1, b: 2 };
for (const key in obj) {
    console.log(`${key}: ${obj[key]}`);
}
```

---

## 3. Functions & Scope

### 3.1 Function Declaration

```python
# Regular function
def greet(name, greeting="Hello"):
    return f"{greeting}, {name}!"

# Lambda (anonymous)
add = lambda x, y: x + y

# Variable arguments
def sum_all(*args):
    return sum(args)

# Keyword arguments
def create_user(**kwargs):
    return kwargs
```

```javascript
// Function declaration
function greet(name, greeting = "Hello") {
    return `${greeting}, ${name}!`;
}

// Arrow function (ES6+)
const add = (x, y) => x + y;

// Rest parameters
function sumAll(...args) {
    return args.reduce((sum, num) => sum + num, 0);
}

// Destructuring parameters
function createUser({ name, age, email }) {
    return { name, age, email };
}
```

### 3.2 Scope & Closures

```python
# Global scope
global_var = "I'm global"

def outer_function():
    # Enclosing scope
    outer_var = "I'm outer"
    
    def inner_function():
        # Local scope
        local_var = "I'm local"
        print(global_var)  # Accessible
        print(outer_var)   # Accessible (closure)
        print(local_var)   # Accessible
    
    return inner_function

closure = outer_function()
closure()  # Still can access outer_var
```

```javascript
// Global scope
let globalVar = "I'm global";

function outerFunction() {
    // Enclosing scope
    let outerVar = "I'm outer";
    
    function innerFunction() {
        // Local scope
        let localVar = "I'm local";
        console.log(globalVar);  // Accessible
        console.log(outerVar);   // Accessible (closure)
        console.log(localVar);   // Accessible
    }
    
    return innerFunction;
}

const closure = outerFunction();
closure();  // Still can access outerVar

// Block scope (let/const)
if (true) {
    let blockVar = "Only in this block";
    const blockConst = "Also block scoped";
}
// console.log(blockVar); // ReferenceError
```

### 3.3 Recursion

```python
def factorial(n):
    if n <= 1:
        return 1
    return n * factorial(n - 1)

def fibonacci(n):
    if n <= 1:
        return n
    return fibonacci(n-1) + fibonacci(n-2)

# Tail recursion optimization (manual)
def factorial_tail(n, acc=1):
    if n <= 1:
        return acc
    return factorial_tail(n-1, n*acc)
```

```javascript
function factorial(n) {
    if (n <= 1) return 1;
    return n * factorial(n - 1);
}

function fibonacci(n) {
    if (n <= 1) return n;
    return fibonacci(n-1) + fibonacci(n-2);
}

// Memoization for performance
function fibonacciMemo(n, memo = {}) {
    if (n in memo) return memo[n];
    if (n <= 1) return n;
    
    memo[n] = fibonacciMemo(n-1, memo) + fibonacciMemo(n-2, memo);
    return memo[n];
}
```

---

## 4. Data Structures Built-in

### 4.1 Arrays/Lists

```python
# List operations
numbers = [1, 2, 3, 4, 5]

# Access
first = numbers[0]
last = numbers[-1]

# Slicing
subset = numbers[1:4]  # [2, 3, 4]

# Methods
numbers.append(6)
numbers.insert(0, 0)
numbers.remove(3)
popped = numbers.pop()

# List comprehension
squares = [x**2 for x in range(10)]
evens = [x for x in range(20) if x % 2 == 0]

# Map/Filter/Reduce
doubled = list(map(lambda x: x*2, numbers))
filtered = list(filter(lambda x: x > 5, numbers))
```

```javascript
// Array operations
const numbers = [1, 2, 3, 4, 5];

// Access
const first = numbers[0];
const last = numbers[numbers.length - 1];

// Slicing
const subset = numbers.slice(1, 4);

// Methods
numbers.push(6);
numbers.unshift(0);
numbers.splice(numbers.indexOf(3), 1);
const popped = numbers.pop();

// Array methods (functional)
const squares = numbers.map(x => x**2);
const evens = numbers.filter(x => x % 2 === 0);
const sum = numbers.reduce((acc, curr) => acc + curr, 0);

// Spread operator
const combined = [...numbers, 7, 8, 9];
const copied = [...numbers];
```

### 4.2 Hash Maps / Dictionaries / Objects

```python
# Dictionary
user = {
    "name": "John",
    "age": 30,
    "email": "john@example.com"
}

# Access
name = user["name"]
age = user.get("age", 0)  # Safe access with default

# Operations
user["city"] = "New York"  # Add/Update
del user["email"]  # Delete

# Iteration
for key, value in user.items():
    print(f"{key}: {value}")

# Dictionary comprehension
squares = {x: x**2 for x in range(5)}
```

```javascript
// Object
const user = {
    name: "John",
    age: 30,
    email: "john@example.com"
};

// Access
const name = user.name;
const age = user["age"];
const city = user.city || "Unknown";  // Safe access

// Operations
user.city = "New York";  // Add/Update
delete user.email;  // Delete

// Iteration
Object.keys(user).forEach(key => {
    console.log(`${key}: ${user[key]}`);
});

// Object.entries
for (const [key, value] of Object.entries(user)) {
    console.log(`${key}: ${value}`);
}

// Map (ordered key-value)
const map = new Map();
map.set("name", "John");
map.set("age", 30);
```

### 4.3 Sets

```python
# Set operations
unique_numbers = {1, 2, 3, 3, 4}  # {1, 2, 3, 4}

# Operations
unique_numbers.add(5)
unique_numbers.remove(2)

# Set operations
set_a = {1, 2, 3}
set_b = {3, 4, 5}

union = set_a | set_b  # {1, 2, 3, 4, 5}
intersection = set_a & set_b  # {3}
difference = set_a - set_b  # {1, 2}
```

```javascript
// Set
const uniqueNumbers = new Set([1, 2, 3, 3, 4]);  // Set(4) {1, 2, 3, 4}

// Operations
uniqueNumbers.add(5);
uniqueNumbers.delete(2);
uniqueNumbers.has(3);  // true

// Set operations
const setA = new Set([1, 2, 3]);
const setB = new Set([3, 4, 5]);

const union = new Set([...setA, ...setB]);
const intersection = new Set([...setA].filter(x => setB.has(x)));
const difference = new Set([...setA].filter(x => !setB.has(x)));
```

### 4.4 Stacks & Queues

```python
# Stack (LIFO) using list
stack = []
stack.append(1)  # Push
stack.append(2)
top = stack.pop()  # Pop -> 2

# Queue (FIFO) using deque
from collections import deque
queue = deque()
queue.append(1)  # Enqueue
queue.append(2)
front = queue.popleft()  # Dequeue -> 1
```

```javascript
// Stack (LIFO) using array
const stack = [];
stack.push(1);
stack.push(2);
const top = stack.pop();  // 2

// Queue (FIFO) using array (inefficient for large queues)
const queue = [];
queue.push(1);
queue.push(2);
const front = queue.shift();  // 1

// Better: Use linked list implementation or library
```

---

## 5. Object-Oriented Programming (OOP)

### 5.1 Classes & Objects

```python
class Animal:
    # Class variable
    kingdom = "Animalia"
    
    def __init__(self, name, age):
        # Instance variables
        self.name = name
        self.age = age
    
    # Instance method
    def speak(self):
        return f"{self.name} makes a sound"
    
    # Class method
    @classmethod
    def get_kingdom(cls):
        return cls.kingdom
    
    # Static method
    @staticmethod
    def is_valid_age(age):
        return age > 0
    
    # String representation
    def __str__(self):
        return f"{self.name} ({self.age} years)"

# Inheritance
class Dog(Animal):
    def __init__(self, name, age, breed):
        super().__init__(name, age)
        self.breed = breed
    
    # Method overriding
    def speak(self):
        return f"{self.name} barks"
    
    # Polymorphism
    def fetch(self):
        return f"{self.name} fetches the ball"

# Usage
dog = Dog("Buddy", 3, "Golden Retriever")
print(dog.speak())  # Buddy barks
print(Dog.get_kingdom())  # Animalia
```

```javascript
// ES6 Classes
class Animal {
    // Class variable
    static kingdom = "Animalia";
    
    constructor(name, age) {
        // Instance variables
        this.name = name;
        this.age = age;
    }
    
    // Instance method
    speak() {
        return `${this.name} makes a sound`;
    }
    
    // Class method
    static getKingdom() {
        return this.kingdom;
    }
    
    // Static method
    static isValidAge(age) {
        return age > 0;
    }
    
    // String representation
    toString() {
        return `${this.name} (${this.age} years)`;
    }
}

// Inheritance
class Dog extends Animal {
    constructor(name, age, breed) {
        super(name, age);
        this.breed = breed;
    }
    
    // Method overriding
    speak() {
        return `${this.name} barks`;
    }
    
    // Additional method
    fetch() {
        return `${this.name} fetches the ball`;
    }
}

// Usage
const dog = new Dog("Buddy", 3, "Golden Retriever");
console.log(dog.speak());  // Buddy barks
console.log(Dog.getKingdom());  // Animalia
```

### 5.2 Four Pillars of OOP

#### 1. Encapsulation
```python
class BankAccount:
    def __init__(self, balance):
        self.__balance = balance  # Private attribute
    
    def deposit(self, amount):
        if amount > 0:
            self.__balance += amount
    
    def withdraw(self, amount):
        if 0 < amount <= self.__balance:
            self.__balance -= amount
            return amount
        return 0
    
    def get_balance(self):  # Public getter
        return self.__balance
```

```javascript
class BankAccount {
    #balance;  // Private field (ES2022+)
    
    constructor(balance) {
        this.#balance = balance;
    }
    
    deposit(amount) {
        if (amount > 0) {
            this.#balance += amount;
        }
    }
    
    withdraw(amount) {
        if (amount > 0 && amount <= this.#balance) {
            this.#balance -= amount;
            return amount;
        }
        return 0;
    }
    
    getBalance() {  // Public getter
        return this.#balance;
    }
}
```

#### 2. Inheritance
```python
class Vehicle:
    def __init__(self, brand, model):
        self.brand = brand
        self.model = model
    
    def start(self):
        return "Vehicle starting"

class Car(Vehicle):
    def __init__(self, brand, model, doors):
        super().__init__(brand, model)
        self.doors = doors
    
    def start(self):  # Override
        return f"{self.brand} {self.model} car starting"

class Motorcycle(Vehicle):
    def start(self):  # Override
        return "Motorcycle roaring to life"
```

#### 3. Polymorphism
```python
animals = [Dog("Buddy", 3), Cat("Whiskers", 2), Bird("Tweety", 1)]

for animal in animals:
    print(animal.speak())  # Different behavior for same method
```

#### 4. Abstraction
```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self):
        pass
    
    @abstractmethod
    def perimeter(self):
        pass

class Rectangle(Shape):
    def __init__(self, width, height):
        self.width = width
        self.height = height
    
    def area(self):
        return self.width * self.height
    
    def perimeter(self):
        return 2 * (self.width + self.height)
```

---

## 6. Error Handling

### 6.1 Exception Handling

```python
try:
    result = 10 / 0
except ZeroDivisionError as e:
    print(f"Error: {e}")
except (TypeError, ValueError) as e:
    print(f"Type or Value error: {e}")
except Exception as e:
    print(f"General error: {e}")
else:
    print(f"Result: {result}")  # Runs if no exception
finally:
    print("Cleanup code")  # Always runs
```

```javascript
try {
    const result = 10 / 0;
    if (isNaN(result)) {
        throw new Error("Invalid calculation");
    }
} catch (error) {
    if (error instanceof TypeError) {
        console.log(`Type error: ${error.message}`);
    } else if (error instanceof RangeError) {
        console.log(`Range error: ${error.message}`);
    } else {
        console.log(`General error: ${error.message}`);
    }
} finally {
    console.log("Cleanup code");  // Always runs
}
```

### 6.2 Custom Exceptions

```python
class InsufficientFundsError(Exception):
    def __init__(self, balance, amount):
        super().__init__(f"Insufficient funds: {balance} < {amount}")
        self.balance = balance
        self.amount = amount

def withdraw(account, amount):
    if amount > account.balance:
        raise InsufficientFundsError(account.balance, amount)
    account.balance -= amount
```

```javascript
class InsufficientFundsError extends Error {
    constructor(balance, amount) {
        super(`Insufficient funds: ${balance} < ${amount}`);
        this.name = "InsufficientFundsError";
        this.balance = balance;
        this.amount = amount;
    }
}

function withdraw(account, amount) {
    if (amount > account.balance) {
        throw new InsufficientFundsError(account.balance, amount);
    }
    account.balance -= amount;
}
```

---

## 7. Package Management

### Popular Package Managers

| Language | Package Manager | Config File | Registry |
|----------|----------------|-------------|----------|
| JavaScript | npm, yarn, pnpm | package.json | npmjs.com |
| Python | pip, poetry | requirements.txt, pyproject.toml | pypi.org |
| Java | Maven, Gradle | pom.xml, build.gradle | Maven Central |
| C# | NuGet | .csproj, packages.config | nuget.org |
| Go | go modules | go.mod | proxy.golang.org |
| Rust | Cargo | Cargo.toml | crates.io |

### Common Commands

```bash
# npm (JavaScript)
npm init                    # Initialize project
npm install <package>       # Install package
npm install --save-dev <package>  # Dev dependency
npm uninstall <package>     # Remove package
npm update                  # Update packages
npm run <script>            # Run script

# pip (Python)
pip install <package>       # Install package
pip install -r requirements.txt  # Install from file
pip uninstall <package>     # Remove package
pip freeze > requirements.txt    # Export dependencies
pip list                    # List installed packages

# Maven (Java)
mvn clean install           # Build project
mvn dependency:tree         # Show dependency tree
mvn test                    # Run tests
```

---

## 8. Best Practices

### Code Style
- ✅ Follow language-specific style guides (PEP 8 for Python, Airbnb for JS)
- ✅ Use meaningful variable/function names
- ✅ Keep functions small and focused (Single Responsibility)
- ✅ Comment WHY, not WHAT
- ✅ Use consistent formatting (Prettier, Black, gofmt)

### Error Handling
- ✅ Handle specific exceptions first
- ✅ Log errors with context
- ✅ Don't swallow exceptions silently
- ✅ Use custom exceptions for domain-specific errors
- ✅ Clean up resources in finally blocks

### Performance
- ✅ Choose appropriate data structures
- ✅ Avoid unnecessary computations in loops
- ✅ Use built-in functions when possible
- ✅ Profile before optimizing
- ✅ Consider time/space complexity

---

## 9. Checklist: Programming Language Mastery

### Basic Level
- [ ] Understand variables and data types
- [ ] Write conditional statements and loops
- [ ] Create and call functions
- [ ] Use arrays/lists and dictionaries/objects
- [ ] Handle basic errors with try/catch
- [ ] Install and use packages

### Intermediate Level
- [ ] Implement classes and objects
- [ ] Apply OOP principles (encapsulation, inheritance, polymorphism)
- [ ] Use advanced data structures (sets, stacks, queues)
- [ ] Write recursive functions
- [ ] Understand scope and closures
- [ ] Create custom exceptions
- [ ] Use functional programming concepts (map, filter, reduce)

### Advanced Level
- [ ] Design complex class hierarchies
- [ ] Apply design patterns appropriately
- [ ] Optimize code for performance
- [ ] Write memory-efficient code
- [ ] Understand language internals (event loop, garbage collection)
- [ ] Contribute to open-source projects
- [ ] Mentor others in the language

---

## 10. Project Ideas by Level

### Beginner Projects
1. **Calculator** - Basic arithmetic operations
2. **To-Do List** - CRUD operations with file storage
3. **Number Guessing Game** - Random numbers, user input
4. **Simple Weather App** - API integration
5. **Password Generator** - String manipulation

### Intermediate Projects
1. **Blog Platform** - Full CRUD, authentication, database
2. **Chat Application** - Real-time communication (WebSockets)
3. **E-commerce Cart** - Session management, calculations
4. **Task Scheduler** - Background jobs, cron-like functionality
5. **File Organizer** - File system operations, automation

### Advanced Projects
1. **REST API Framework** - Routing, middleware, ORM
2. **Distributed Task Queue** - Message brokers, workers
3. **Custom ORM** - Database abstraction, query building
4. **Compiler/Interpreter** - Parsing, AST, code generation
5. **Microservices Architecture** - Service communication, resilience

---

## 11. Learning Resources

### Books
- "Clean Code" by Robert C. Martin
- "Effective [Language]" series (Effective Java, Effective Python, etc.)
- "Design Patterns: Elements of Reusable Object-Oriented Software"
- "The Pragmatic Programmer"

### Online Courses
- Coursera: "Programming Foundations"
- edX: "Introduction to Computer Science"
- Udemy: Language-specific masterclasses
- Pluralsight: Advanced topics

### Practice Platforms
- LeetCode (algorithms)
- HackerRank (language skills)
- Codewars (kata challenges)
- Exercism (mentored practice)

### Documentation
- Official language documentation
- MDN Web Docs (JavaScript)
- Python.org docs
- Oracle Java Docs

---

## 12. Next Steps

Sau khi thành thạo một ngôn ngữ:
1. Học thêm ngôn ngữ thứ 2 với paradigm khác (functional, logic)
2. Tìm hiểu về compilers/interpreters
3. Đóng góp vào open-source projects
4. Đọc source code của frameworks nổi tiếng
5. Bắt đầu học về algorithms và data structures chuyên sâu

> **Remember:** Mastery comes from practice, not just reading. Build projects, make mistakes, and learn from them!
