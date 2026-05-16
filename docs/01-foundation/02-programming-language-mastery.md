# 🔤 Programming Language Mastery

*Chọn MỘT ngôn ngữ để bắt đầu, sau đó học sâu trước khi mở rộng.*

## 🎯 Chọn ngôn ngữ đầu tiên

### Python
**Phù hợp cho**: Beginners, Data Science, AI/ML, Automation, Backend
```python
# Pros: Dễ học, cú pháp sạch, thư viện phong phú
# Cons: Chậm hơn compiled languages, GIL limit concurrency
print("Hello, World!")
```

### JavaScript/TypeScript
**Phù hợp cho**: Web Development (Frontend + Backend với Node.js)
```javascript
// Pros: Chạy trên browser, ecosystem lớn, full-stack
// Cons: Type system lỏng lẻo (JS), async complexity
console.log("Hello, World!");
```

### Java
**Phù hợp cho**: Enterprise Applications, Android, Large Systems
```java
// Pros: Strong typing, performance cao, enterprise-ready
// Cons: Verbose, learning curve dốc hơn
System.out.println("Hello, World!");
```

### C#
**Phù hợp cho**: Enterprise, .NET Ecosystem, Game Dev (Unity)
```csharp
// Pros: Modern features, great tooling (Visual Studio)
// Cons: Chủ yếu trong Microsoft ecosystem
Console.WriteLine("Hello, World!");
```

### Go
**Phù hợp cho**: Backend, Microservices, Cloud-Native, CLI Tools
```go
// Pros: Đơn giản, fast compilation, built-in concurrency
// Cons: Ít features hơn, error handling verbose
fmt.Println("Hello, World!")
```

---

## 📚 Core Concepts (Áp dụng cho mọi ngôn ngữ)

### 1. Syntax & Semantics

#### Variables & Data Types
```python
# Python example
# Primitive types
name = "John"          # String
age = 25               # Integer
height = 1.75          # Float
is_student = True      # Boolean

# Collection types
fruits = ["apple", "banana"]           # List
person = {"name": "John", "age": 25}   # Dictionary
unique_numbers = {1, 2, 3, 3}          # Set (={1, 2, 3})
coordinates = (10, 20)                 # Tuple (immutable)
```

#### Operators
```python
# Arithmetic
+  -  *  /  // (floor division)  % (modulo)  ** (exponent)

# Comparison
==  !=  >  <  >=  <=

# Logical
and  or  not

# Bitwise
&  |  ^  ~  <<  >>
```

#### Control Flow
```python
# Conditional
if age < 18:
    print("Minor")
elif age < 65:
    print("Adult")
else:
    print("Senior")

# Loops
for i in range(5):
    print(i)

while count < 10:
    count += 1
    if count == 5:
        continue  # Skip iteration
    if count == 8:
        break     # Exit loop
```

---

### 2. Functions & Scope

#### Function Basics
```python
# Definition
def greet(name, greeting="Hello"):
    """Docstring: Mô tả function"""
    return f"{greeting}, {name}!"

# Calling
result = greet("Alice")
result = greet("Bob", greeting="Hi")

# Lambda (anonymous function)
square = lambda x: x ** 2
```

#### Scope Rules
```python
global_var = "I'm global"

def my_function():
    local_var = "I'm local"
    print(global_var)  # Accessible
    
    def nested_function():
        # Enclosing scope
        nonlocal local_var  # Modify from outer (non-global) scope
        local_var = "Modified"
    
    nested_function()
    print(local_var)  # "Modified"
```

#### Recursion
```python
def factorial(n):
    """Tính giai thừa bằng recursion"""
    if n <= 1:
        return 1  # Base case
    return n * factorial(n - 1)  # Recursive case

# Closure example
def make_multiplier(factor):
    def multiply(x):
        return x * factor
    return multiply

double = make_multiplier(2)
print(double(5))  # 10
```

---

### 3. Data Structures

#### Arrays/Lists
```python
numbers = [1, 2, 3, 4, 5]

# Operations
numbers.append(6)           # Add to end
numbers.insert(0, 0)        # Insert at index
numbers.remove(3)           # Remove by value
last = numbers.pop()        # Remove and return last
slice = numbers[1:4]        # Slicing [start:end]
reversed = numbers[::-1]    # Reverse

# List comprehension
squares = [x**2 for x in range(10) if x % 2 == 0]
```

#### Stacks & Queues
```python
# Stack (LIFO) - dùng list
stack = []
stack.append(1)      # Push
stack.append(2)
top = stack.pop()    # Pop (returns 2)

# Queue (FIFO) - dùng collections.deque
from collections import deque
queue = deque()
queue.append(1)      # Enqueue
queue.append(2)
first = queue.popleft()  # Dequeue (returns 1)
```

#### Hash Maps/Dictionaries
```python
person = {
    "name": "John",
    "age": 30,
    "city": "NYC"
}

# Operations
name = person["name"]           # Access
person["age"] = 31              # Update
person["job"] = "Engineer"      # Add new key
age = person.get("age", 0)      # Get with default
keys = person.keys()            # All keys
values = person.values()        # All values
items = person.items()          # Key-value pairs

# Dict comprehension
squares = {x: x**2 for x in range(5)}
```

#### Sets
```python
unique_numbers = {1, 2, 3, 3, 3}  # {1, 2, 3}

# Operations
unique_numbers.add(4)
unique_numbers.remove(2)
is_present = 3 in unique_numbers

# Set operations
a = {1, 2, 3}
b = {3, 4, 5}
union = a | b           # {1, 2, 3, 4, 5}
intersection = a & b    # {3}
difference = a - b      # {1, 2}
symmetric_diff = a ^ b  # {1, 2, 4, 5}
```

---

### 4. Object-Oriented Programming (OOP)

#### Classes & Objects
```python
class Person:
    # Class variable (shared by all instances)
    species = "Homo sapiens"
    
    def __init__(self, name, age):
        # Instance variables
        self.name = name
        self.age = age
    
    # Instance method
    def greet(self):
        return f"Hello, I'm {self.name}"
    
    # Class method
    @classmethod
    def get_species(cls):
        return cls.species
    
    # Static method
    @staticmethod
    def is_adult(age):
        return age >= 18
    
    # Special method (dunder)
    def __str__(self):
        return f"Person({self.name}, {self.age})"

# Usage
person = Person("Alice", 25)
print(person.greet())
print(Person.is_adult(20))
```

#### Inheritance
```python
class Employee(Person):
    def __init__(self, name, age, employee_id):
        super().__init__(name, age)  # Call parent constructor
        self.employee_id = employee_id
    
    # Method overriding
    def greet(self):
        return f"Hi, I'm {self.name}, Employee #{self.employee_id}"

class Manager(Employee):
    def __init__(self, name, age, employee_id, department):
        super().__init__(name, age, employee_id)
        self.department = department
    
    def manage_team(self):
        return f"{self.name} manages {self.department}"
```

#### Polymorphism
```python
class Dog:
    def speak(self):
        return "Woof!"

class Cat:
    def speak(self):
        return "Meow!"

def make_animal_speak(animal):
    print(animal.speak())

make_animal_speak(Dog())  # Woof!
make_animal_speak(Cat())  # Meow!
```

#### Encapsulation
```python
class BankAccount:
    def __init__(self, balance):
        self.__balance = balance  # Private variable (name mangling)
    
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

#### Abstraction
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

### 5. Error Handling

```python
# Try-Except-Finally
def divide(a, b):
    try:
        result = a / b
    except ZeroDivisionError as e:
        print(f"Cannot divide by zero: {e}")
        return None
    except TypeError as e:
        print(f"Invalid types: {e}")
        return None
    except Exception as e:
        # Catch-all (use sparingly)
        print(f"Unexpected error: {e}")
        return None
    else:
        # Executes if no exception
        print("Division successful")
        return result
    finally:
        # Always executes
        print("Cleanup complete")

# Custom exceptions
class InsufficientFundsError(Exception):
    def __init__(self, balance, amount):
        super().__init__(f"Balance ${balance}, attempted to withdraw ${amount}")
        self.balance = balance
        self.amount = amount

def withdraw(balance, amount):
    if amount > balance:
        raise InsufficientFundsError(balance, amount)
    return balance - amount
```

---

### 6. Package Management

#### Python (pip)
```bash
# Install package
pip install requests

# Install specific version
pip install requests==2.28.0

# Install from requirements.txt
pip install -r requirements.txt

# List installed packages
pip list

# Uninstall
pip uninstall package_name

# Virtual environment
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows
```

#### Node.js (npm)
```bash
# Initialize project
npm init -y

# Install package
npm install express
npm install --save-dev jest

# Install specific version
npm install lodash@4.17.21

# From package.json
npm install

# Global install
npm install -g typescript

# Run script
npm run build
```

#### Java (Maven)
```xml
<!-- pom.xml -->
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter</artifactId>
        <version>3.0.0</version>
    </dependency>
</dependencies>
```
```bash
mvn clean install
mvn dependency:tree
```

---

## ✅ Checklist Mastery

Sau khi hoàn thành chapter này:

- [ ] Hiểu sự khác nhau giữa các kiểu dữ liệu cơ bản
- [ ] Viết được functions với parameters, return values
- [ ] Hiểu và áp dụng được closure và recursion
- [ ] Sử dụng thành thạo Array/List, Hash Map, Set
- [ ] Implement được Stack và Queue
- [ ] Hiểu và áp dụng 4 nguyên lý OOP
- [ ] Xử lý exceptions đúng cách
- [ ] Tạo và quản lý virtual environment/project dependencies
- [ ] Đọc hiểu documentation của ngôn ngữ
- [ ] Giải được 50+ problems trên Codewars/LeetCode Easy

---

## 💡 Project thực hành

1. **CLI Calculator**: Implement calculator với các phép toán cơ bản
2. **To-Do List App**: CRUD operations, lưu vào file
3. **Weather App**: Gọi API, parse JSON, display data
4. **Simple Blog Engine**: OOP design, file storage
5. **Data Analysis Script**: Đọc CSV, thống kê, visualize

---

## 📚 Tài liệu

### Theo ngôn ngữ:
- **Python**: "Automate the Boring Stuff", "Python Crash Course"
- **JavaScript**: "Eloquent JavaScript", "You Don't Know JS"
- **Java**: "Head First Java", "Effective Java"
- **Go**: "The Go Programming Language"

### Practice Platforms:
- Exercism.io (có mentor review)
- LeetCode (Easy problems)
- Codewars (8kyu-7kyu)
- HackerRank

---

**Previous**: [← Computer Science Basics](01-computer-science-basics.md) | **Next**: [Version Control →](03-version-control.md)
