# 🧮 Algorithms & Problem Solving

## 📋 Mục tiêu học tập

Sau khi hoàn thành module này, bạn sẽ:
- Hiểu và phân tích được độ phức tạp thuật toán (Big O)
- Thành thạo các cấu trúc dữ liệu nâng cao
- Áp dụng được các pattern giải quyết vấn đề
- Giải được 150+ bài tập trên LeetCode (Easy → Medium → Hard)

---

## 1. Big O Notation - Độ phức tạp thuật toán

### 1.1. Khái niệm cơ bản

**Big O Notation** là cách đo lường hiệu suất của thuật toán dựa trên:
- **Time Complexity**: Thời gian thực thi tăng như thế nào khi input tăng
- **Space Complexity**: Bộ nhớ sử dụng tăng như thế nào khi input tăng

### 1.2. Các mức độ phức tạp phổ biến

| Độ phức tạp | Tên gọi | Ví dụ | Mô tả |
|------------|---------|-------|-------|
| O(1) | Constant | Access array element | Tốt nhất - không đổi |
| O(log n) | Logarithmic | Binary search | Rất tốt |
| O(n) | Linear | Linear search | Chấp nhận được |
| O(n log n) | Linearithmic | Merge Sort, Quick Sort | Tốt cho sorting |
| O(n²) | Quadratic | Bubble Sort, nested loops | Tránh với data lớn |
| O(2ⁿ) | Exponential | Recursive Fibonacci | Rất tệ |
| O(n!) | Factorial | Permutations | Tệ nhất |

### 1.3. Cách tính Big O

```python
# O(1) - Constant Time
def get_first_element(arr):
    return arr[0]

# O(n) - Linear Time
def find_element(arr, target):
    for item in arr:
        if item == target:
            return item
    return None

# O(n²) - Quadratic Time
def print_all_pairs(arr):
    for i in arr:
        for j in arr:
            print(i, j)

# O(log n) - Logarithmic Time
def binary_search(arr, target):
    left, right = 0, len(arr) - 1
    while left <= right:
        mid = (left + right) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    return -1
```

### 1.4. Rules để tính Big O

1. **Bỏ qua hằng số**: O(2n) → O(n)
2. **Bỏ qua terms nhỏ**: O(n² + n) → O(n²)
3. **Cộng cho sequential operations**: O(a) + O(b) = O(a + b)
4. **Nhân cho nested operations**: O(a) × O(b) = O(a × b)

---

## 2. Sorting Algorithms

### 2.1. Tổng quan các thuật toán

| Algorithm | Best Case | Average Case | Worst Case | Space | Stable |
|-----------|-----------|--------------|------------|-------|--------|
| Bubble Sort | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Selection Sort | O(n²) | O(n²) | O(n²) | O(1) | No |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) | No |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) | No |
| Counting Sort | O(n+k) | O(n+k) | O(n+k) | O(k) | Yes |
| Radix Sort | O(nk) | O(nk) | O(nk) | O(n+k) | Yes |

### 2.2. Implementation chi tiết

#### **Merge Sort** (Divide & Conquer)

```python
def merge_sort(arr):
    if len(arr) <= 1:
        return arr
    
    # Divide
    mid = len(arr) // 2
    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])
    
    # Conquer
    return merge(left, right)

def merge(left, right):
    result = []
    i = j = 0
    
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1
    
    result.extend(left[i:])
    result.extend(right[j:])
    return result
```

#### **Quick Sort** (Divide & Conquer)

```python
def quick_sort(arr, low=0, high=None):
    if high is None:
        high = len(arr) - 1
    
    if low < high:
        pivot_index = partition(arr, low, high)
        quick_sort(arr, low, pivot_index - 1)
        quick_sort(arr, pivot_index + 1, high)
    
    return arr

def partition(arr, low, high):
    pivot = arr[high]
    i = low - 1
    
    for j in range(low, high):
        if arr[j] <= pivot:
            i += 1
            arr[i], arr[j] = arr[j], arr[i]
    
    arr[i + 1], arr[high] = arr[high], arr[i + 1]
    return i + 1
```

---

## 3. Searching Algorithms

### 3.1. Linear Search
```python
def linear_search(arr, target):
    for i, val in enumerate(arr):
        if val == target:
            return i
    return -1
# Time: O(n), Space: O(1)
```

### 3.2. Binary Search (yêu cầu sorted array)
```python
def binary_search(arr, target):
    left, right = 0, len(arr) - 1
    
    while left <= right:
        mid = left + (right - left) // 2  # Avoid overflow
        
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    
    return -1
# Time: O(log n), Space: O(1)
```

### 3.3. Binary Search Variations

```python
# Tìm first occurrence
def find_first_occurrence(arr, target):
    left, right = 0, len(arr) - 1
    result = -1
    
    while left <= right:
        mid = left + (right - left) // 2
        if arr[mid] == target:
            result = mid
            right = mid - 1  # Continue searching left
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    
    return result

# Tìm last occurrence
def find_last_occurrence(arr, target):
    left, right = 0, len(arr) - 1
    result = -1
    
    while left <= right:
        mid = left + (right - left) // 2
        if arr[mid] == target:
            result = mid
            left = mid + 1  # Continue searching right
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    
    return result
```

---

## 4. Advanced Data Structures

### 4.1. Trees

#### Binary Search Tree (BST)

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right

class BST:
    def __init__(self):
        self.root = None
    
    def insert(self, val):
        self.root = self._insert(self.root, val)
    
    def _insert(self, node, val):
        if not node:
            return TreeNode(val)
        
        if val < node.val:
            node.left = self._insert(node.left, val)
        elif val > node.val:
            node.right = self._insert(node.right, val)
        
        return node
    
    def search(self, val):
        return self._search(self.root, val)
    
    def _search(self, node, val):
        if not node:
            return False
        if node.val == val:
            return True
        elif val < node.val:
            return self._search(node.left, val)
        else:
            return self._search(node.right, val)
    
    # In-order traversal (sorted order)
    def inorder(self):
        result = []
        self._inorder(self.root, result)
        return result
    
    def _inorder(self, node, result):
        if node:
            self._inorder(node.left, result)
            result.append(node.val)
            self._inorder(node.right, result)
```

#### AVL Tree (Self-balancing BST)

```python
class AVLNode:
    def __init__(self, val):
        self.val = val
        self.left = None
        self.right = None
        self.height = 1

class AVLTree:
    def get_height(self, node):
        return node.height if node else 0
    
    def get_balance(self, node):
        return self.get_height(node.left) - self.get_height(node.right) if node else 0
    
    def update_height(self, node):
        node.height = 1 + max(self.get_height(node.left), self.get_height(node.right))
    
    def rotate_right(self, y):
        x = y.left
        T2 = x.right
        
        x.right = y
        y.left = T2
        
        self.update_height(y)
        self.update_height(x)
        
        return x
    
    def rotate_left(self, x):
        y = x.right
        T2 = y.left
        
        y.left = x
        x.right = T2
        
        self.update_height(x)
        self.update_height(y)
        
        return y
    
    def insert(self, node, val):
        if not node:
            return AVLNode(val)
        
        if val < node.val:
            node.left = self.insert(node.left, val)
        elif val > node.val:
            node.right = self.insert(node.right, val)
        else:
            return node  # Duplicate not allowed
        
        self.update_height(node)
        
        balance = self.get_balance(node)
        
        # Left Left Case
        if balance > 1 and val < node.left.val:
            return self.rotate_right(node)
        
        # Right Right Case
        if balance < -1 and val > node.right.val:
            return self.rotate_left(node)
        
        # Left Right Case
        if balance > 1 and val > node.left.val:
            node.left = self.rotate_left(node.left)
            return self.rotate_right(node)
        
        # Right Left Case
        if balance < -1 and val < node.right.val:
            node.right = self.rotate_right(node.right)
            return self.rotate_left(node)
        
        return node
```

### 4.2. Graphs

```python
from collections import deque, defaultdict
import heapq

class Graph:
    def __init__(self, directed=False):
        self.graph = defaultdict(list)
        self.directed = directed
    
    def add_edge(self, u, v, weight=1):
        self.graph[u].append((v, weight))
        if not self.directed:
            self.graph[v].append((u, weight))
    
    # Breadth-First Search (BFS)
    def bfs(self, start, target=None):
        visited = set()
        queue = deque([start])
        visited.add(start)
        result = []
        
        while queue:
            node = queue.popleft()
            result.append(node)
            
            if target and node == target:
                return result
            
            for neighbor, _ in self.graph[node]:
                if neighbor not in visited:
                    visited.add(neighbor)
                    queue.append(neighbor)
        
        return result if not target else None
    
    # Depth-First Search (DFS)
    def dfs(self, start, target=None):
        visited = set()
        result = []
        
        def _dfs(node):
            visited.add(node)
            result.append(node)
            
            if target and node == target:
                return True
            
            for neighbor, _ in self.graph[node]:
                if neighbor not in visited:
                    if _dfs(neighbor):
                        return True
            
            return False
        
        _dfs(start)
        return result if not target else (result if target in result else None)
    
    # Dijkstra's Algorithm (Shortest Path)
    def dijkstra(self, start):
        distances = {node: float('inf') for node in self.graph}
        distances[start] = 0
        pq = [(0, start)]
        visited = set()
        
        while pq:
            current_dist, current_node = heapq.heappop(pq)
            
            if current_node in visited:
                continue
            
            visited.add(current_node)
            
            for neighbor, weight in self.graph[current_node]:
                distance = current_dist + weight
                
                if distance < distances[neighbor]:
                    distances[neighbor] = distance
                    heapq.heappush(pq, (distance, neighbor))
        
        return distances
    
    # Topological Sort (for DAG)
    def topological_sort(self):
        in_degree = defaultdict(int)
        for node in self.graph:
            for neighbor, _ in self.graph[node]:
                in_degree[neighbor] += 1
        
        queue = deque([node for node in self.graph if in_degree[node] == 0])
        result = []
        
        while queue:
            node = queue.popleft()
            result.append(node)
            
            for neighbor, _ in self.graph[node]:
                in_degree[neighbor] -= 1
                if in_degree[neighbor] == 0:
                    queue.append(neighbor)
        
        return result if len(result) == len(self.graph) else None  # Cycle detected
```

### 4.3. Heaps (Priority Queue)

```python
import heapq

class MinHeap:
    def __init__(self):
        self.heap = []
    
    def push(self, val):
        heapq.heappush(self.heap, val)
    
    def pop(self):
        return heapq.heappop(self.heap) if self.heap else None
    
    def peek(self):
        return self.heap[0] if self.heap else None
    
    def size(self):
        return len(self.heap)

class MaxHeap:
    def __init__(self):
        self.heap = []
    
    def push(self, val):
        heapq.heappush(self.heap, -val)
    
    def pop(self):
        return -heapq.heappop(self.heap) if self.heap else None
    
    def peek(self):
        return -self.heap[0] if self.heap else None

# Application: Find K largest elements
def find_k_largest(nums, k):
    min_heap = []
    
    for num in nums:
        if len(min_heap) < k:
            heapq.heappush(min_heap, num)
        elif num > min_heap[0]:
            heapq.heapreplace(min_heap, num)
    
    return min_heap
```

### 4.4. Tries (Prefix Tree)

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end_of_word = False

class Trie:
    def __init__(self):
        self.root = TrieNode()
    
    def insert(self, word):
        node = self.root
        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()
            node = node.children[char]
        node.is_end_of_word = True
    
    def search(self, word):
        node = self._find_node(word)
        return node is not None and node.is_end_of_word
    
    def starts_with(self, prefix):
        return self._find_node(prefix) is not None
    
    def _find_node(self, prefix):
        node = self.root
        for char in prefix:
            if char not in node.children:
                return None
            node = node.children[char]
        return node
    
    def delete(self, word):
        def _delete(node, word, depth):
            if depth == len(word):
                if not node.is_end_of_word:
                    return False
                node.is_end_of_word = False
                return len(node.children) == 0
            
            char = word[depth]
            if char not in node.children:
                return False
            
            should_delete = _delete(node.children[char], word, depth + 1)
            
            if should_delete:
                del node.children[char]
                return len(node.children) == 0 and not node.is_end_of_word
            
            return False
        
        _delete(self.root, word, 0)
```

---

## 5. Algorithm Patterns

### 5.1. Two Pointers

```python
# Pattern 1: Opposite directions (palindrome, two sum sorted)
def two_sum_sorted(arr, target):
    left, right = 0, len(arr) - 1
    
    while left < right:
        current_sum = arr[left] + arr[right]
        
        if current_sum == target:
            return [left, right]
        elif current_sum < target:
            left += 1
        else:
            right -= 1
    
    return [-1, -1]

# Pattern 2: Same direction (remove duplicates, move zeros)
def remove_duplicates(arr):
    if not arr:
        return 0
    
    write_pointer = 1
    
    for read_pointer in range(1, len(arr)):
        if arr[read_pointer] != arr[read_pointer - 1]:
            arr[write_pointer] = arr[read_pointer]
            write_pointer += 1
    
    return write_pointer
```

### 5.2. Sliding Window

```python
# Fixed size window
def max_sum_subarray(arr, k):
    if len(arr) < k:
        return None
    
    window_sum = sum(arr[:k])
    max_sum = window_sum
    
    for i in range(k, len(arr)):
        window_sum = window_sum + arr[i] - arr[i - k]
        max_sum = max(max_sum, window_sum)
    
    return max_sum

# Variable size window
def min_window_substring(s, t):
    from collections import Counter
    
    need = Counter(t)
    missing = len(t)
    left = 0
    result = (0, float('inf'))
    
    for right, char in enumerate(s, 1):
        if need[char] > 0:
            missing -= 1
        need[char] -= 1
        
        if missing == 0:
            while left < right and need[s[left]] < 0:
                need[s[left]] += 1
                left += 1
            
            if right - left < result[1] - result[0]:
                result = (left, right)
            
            need[s[left]] += 1
            missing += 1
            left += 1
    
    return s[result[0]:result[1]] if result[1] != float('inf') else ""
```

### 5.3. Dynamic Programming

```python
# Pattern 1: 1D DP (Fibonacci, Climbing Stairs)
def climb_stairs(n):
    if n <= 2:
        return n
    
    dp = [0] * (n + 1)
    dp[1], dp[2] = 1, 2
    
    for i in range(3, n + 1):
        dp[i] = dp[i - 1] + dp[i - 2]
    
    return dp[n]

# Space optimized
def climb_stairs_optimized(n):
    if n <= 2:
        return n
    
    prev2, prev1 = 1, 2
    
    for i in range(3, n + 1):
        current = prev1 + prev2
        prev2, prev1 = prev1, current
    
    return prev1

# Pattern 2: Knapsack Problem
def knapsack(weights, values, capacity):
    n = len(weights)
    dp = [[0] * (capacity + 1) for _ in range(n + 1)]
    
    for i in range(1, n + 1):
        for w in range(capacity + 1):
            dp[i][w] = dp[i - 1][w]
            if weights[i - 1] <= w:
                dp[i][w] = max(dp[i][w], 
                              dp[i - 1][w - weights[i - 1]] + values[i - 1])
    
    return dp[n][capacity]

# Pattern 3: Longest Common Subsequence
def lcs(text1, text2):
    m, n = len(text1), len(text2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if text1[i - 1] == text2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + 1
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])
    
    return dp[m][n]
```

### 5.4. Greedy Algorithms

```python
# Activity Selection Problem
def activity_selection(start_times, end_times):
    activities = list(zip(start_times, end_times))
    activities.sort(key=lambda x: x[1])  # Sort by end time
    
    result = [activities[0]]
    last_end_time = activities[0][1]
    
    for i in range(1, len(activities)):
        if activities[i][0] >= last_end_time:
            result.append(activities[i])
            last_end_time = activities[i][1]
    
    return result

# Coin Change (Greedy works for canonical coin systems)
def coin_change_greedy(coins, amount):
    coins.sort(reverse=True)
    count = 0
    
    for coin in coins:
        count += amount // coin
        amount %= coin
    
    return count if amount == 0 else -1
```

### 5.5. Backtracking

```python
# Subset Generation
def subsets(nums):
    result = []
    
    def backtrack(start, path):
        result.append(path[:])
        
        for i in range(start, len(nums)):
            path.append(nums[i])
            backtrack(i + 1, path)
            path.pop()
    
    backtrack(0, [])
    return result

# Permutations
def permutations(nums):
    result = []
    
    def backtrack(path, used):
        if len(path) == len(nums):
            result.append(path[:])
            return
        
        for i in range(len(nums)):
            if used[i]:
                continue
            
            used[i] = True
            path.append(nums[i])
            backtrack(path, used)
            path.pop()
            used[i] = False
    
    backtrack([], [False] * len(nums))
    return result

# N-Queens Problem
def solve_n_queens(n):
    result = []
    board = [['.'] * n for _ in range(n)]
    cols = set()
    pos_diag = set()  # row + col
    neg_diag = set()  # row - col
    
    def backtrack(row):
        if row == n:
            result.append([''.join(row) for row in board])
            return
        
        for col in range(n):
            if col in cols or (row + col) in pos_diag or (row - col) in neg_diag:
                continue
            
            cols.add(col)
            pos_diag.add(row + col)
            neg_diag.add(row - col)
            board[row][col] = 'Q'
            
            backtrack(row + 1)
            
            cols.remove(col)
            pos_diag.remove(row + col)
            neg_diag.remove(row - col)
            board[row][col] = '.'
    
    backtrack(0)
    return result
```

---

## 6. Practice Roadmap

### Level 1: Beginner (Weeks 1-4)
**Mục tiêu**: Làm quen với cấu trúc dữ liệu cơ bản và patterns đơn giản

| Tuần | Chủ đề | Số bài | Độ khó |
|------|--------|--------|--------|
| 1 | Arrays & Strings | 20 | Easy |
| 2 | Two Pointers & Sliding Window | 15 | Easy |
| 3 | Hash Tables | 20 | Easy |
| 4 | Basic Recursion | 15 | Easy |

**Bài tập gợi ý**:
- Two Sum (LeetCode #1)
- Valid Palindrome (#125)
- Contains Duplicate (#217)
- Best Time to Buy and Sell Stock (#121)
- Valid Anagram (#242)

### Level 2: Intermediate (Weeks 5-10)
**Mục tiêu**: Thành thạo các cấu trúc dữ liệu nâng cao và DP cơ bản

| Tuần | Chủ đề | Số bài | Độ khó |
|------|--------|--------|--------|
| 5 | Linked Lists | 15 | Easy-Medium |
| 6 | Stacks & Queues | 15 | Medium |
| 7 | Binary Trees & BST | 20 | Medium |
| 8 | Heaps & Priority Queues | 15 | Medium |
| 9 | Dynamic Programming (1D) | 20 | Medium |
| 10 | Graphs (BFS/DFS) | 20 | Medium |

**Bài tập gợi ý**:
- Reverse Linked List (#206)
- Valid Parentheses (#20)
- Binary Tree Level Order Traversal (#102)
- Top K Frequent Elements (#347)
- Climbing Stairs (#70)
- Number of Islands (#200)

### Level 3: Advanced (Weeks 11-16)
**Mục tiêu**: Giải quyết các bài toán phức tạp và optimize solutions

| Tuần | Chủ đề | Số bài | Độ khó |
|------|--------|--------|--------|
| 11 | Tries & Advanced Trees | 15 | Medium-Hard |
| 12 | Dynamic Programming (2D) | 20 | Medium-Hard |
| 13 | Graph Algorithms (Dijkstra, Topological Sort) | 15 | Hard |
| 14 | Backtracking | 15 | Hard |
| 15 | Greedy & Bit Manipulation | 15 | Medium-Hard |
| 16 | Mixed Practice & Mock Interviews | 25 | All levels |

**Bài tập gợi ý**:
- Implement Trie (#208)
- Longest Common Subsequence (#1143)
- Course Schedule II (#210)
- Word Search II (#212)
- Merge Intervals (#56)

---

## 7. Tips & Best Practices

### Khi giải bài tập:
1. **Hiểu rõ đề bài**: Đọc kỹ, xác định input/output, edge cases
2. **Phân tích độ phức tạp**: Ước lượng constraints trước khi code
3. **Bắt đầu với brute force**: Sau đó optimize dần
4. **Viết test cases**: Include edge cases (empty, single element, duplicates)
5. **Refactor code**: Clean code, đặt tên biến rõ ràng

### Patterns nhận diện nhanh:
- **Sorted array + search** → Binary Search
- **Subarray/Substring** → Sliding Window hoặc Two Pointers
- **Permutations/Combinations** → Backtracking
- **Optimization (max/min)** → Dynamic Programming hoặc Greedy
- **Tree/Graph traversal** → BFS hoặc DFS
- **Top K elements** → Heap
- **Prefix problems** → Trie

### Tài nguyên học tập:
- **LeetCode**: https://leetcode.com
- **HackerRank**: https://hackerrank.com
- **Codeforces**: https://codeforces.com
- **NeetCode**: https://neetcode.io (Video solutions)
- **GeeksforGeeks**: https://geeksforgeeks.org

---

## ✅ Checklist hoàn thành

- [ ] Hiểu và giải thích được Big O cho mọi solution
- [ ] Giải thành thạo 50+ bài Easy
- [ ] Giải thành thạo 75+ bài Medium
- [ ] Giải được 25+ bài Hard
- [ ] Nhận diện pattern nhanh trong vòng 2 phút
- [ ] Code sạch, có comments, handle edge cases
- [ ] Có thể explain solution rõ ràng cho người khác
- [ ] Hoàn thành ít nhất 2 mock interviews

---

**Next Topic**: [Database Management →](02-database-management.md)
