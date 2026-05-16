# 01. Algorithms & Problem Solving - Thuật toán & Giải quyết Vấn đề

Thuật toán là **trái tim** của khoa học máy tính. Kỹ năng giải quyết vấn đề bằng thuật toán hiệu quả là yếu tố phân biệt giữa một coder và một software engineer thực thụ.

## 1. Phân tích Độ phức tạp (Complexity Analysis)

### 1.1. Big O Notation
Đo lường cách thời gian thực thi hoặc bộ nhớ tăng lên khi kích thước đầu vào tăng.

| Độ phức tạp | Tên gọi | Ví dụ | Hiệu suất |
|-------------|---------|-------|-----------|
| **O(1)** | Constant Time | Truy cập mảng `arr[i]`, Hash Map lookup | ⭐⭐⭐⭐⭐ Tốt nhất |
| **O(log n)** | Logarithmic | Binary Search, tìm kiếm trong BST cân bằng | ⭐⭐⭐⭐⭐ Rất tốt |
| **O(n)** | Linear | Duyệt mảng, tìm kiếm tuyến tính | ⭐⭐⭐⭐ Tốt |
| **O(n log n)** | Linearithmic | Quick Sort, Merge Sort, Heap Sort | ⭐⭐⭐ Khá |
| **O(n²)** | Quadratic | Bubble Sort, Selection Sort, nested loops | ⭐⭐ Tệ (với n lớn) |
| **O(2ⁿ)** | Exponential | Fibonacci đệ quy không memo, bài toán người bán hàng | ⭐ Rất tệ |
| **O(n!)** | Factorial | Hoán vị, bài toán người bán hàng (brute force) | ❌ Thảm họa |

### 1.2. Space Complexity
- Đo lượng bộ nhớ cần thiết.
- Trade-off thường gặp: **Time vs Space** (dùng thêm bộ nhớ để giảm thời gian).

## 2. Cấu trúc Dữ liệu (Data Structures)

### 2.1. Arrays & Strings
- **Mảng động (ArrayList/Vector):** Resize tự động, truy cập O(1), chèn/xóa O(n).
- **String Manipulation:** Immutable trong Java/Python, mutable trong C++/Ruby.
- **Kỹ thuật:** Two Pointers, Sliding Window.

```python
# Two Pointers - Kiểm tra palindrome
def is_palindrome(s):
    left, right = 0, len(s) - 1
    while left < right:
        if s[left] != s[right]:
            return False
        left += 1
        right -= 1
    return True
```

### 2.2. Linked Lists
- **Single Linked List:** Mỗi node trỏ đến node tiếp theo.
- **Double Linked List:** Trỏ cả trước và sau.
- **Operations:** Chèn/xóa O(1) nếu có pointer, tìm kiếm O(n).
- **Ứng dụng:** Implement Stack, Queue, LRU Cache.

### 2.3. Stacks & Queues
- **Stack (LIFO):** Push, Pop, Peek. Ứng dụng: Undo/Redo, DFS, Expression evaluation.
- **Queue (FIFO):** Enqueue, Dequeue. Ứng dụng: BFS, Task scheduling.
- **Priority Queue:** Phần tử có priority cao nhất ra trước. Implement bằng Heap.

### 2.4. Hash Tables (Hash Maps/Sets)
- **Nguyên lý:** Dùng hash function để map key -> index.
- **Thời gian:** Search/Insert/Delete trung bình O(1).
- **Collision Resolution:** Chaining (linked list tại mỗi bucket) hoặc Open Addressing.
- **Ứng dụng:** Frequency counting, Two Sum problem, Caching.

```python
# Hash Map - Đếm tần suất
from collections import Counter
def count_frequencies(arr):
    return Counter(arr)  # O(n)
```

### 2.5. Trees
- **Binary Tree:** Mỗi node tối đa 2 con.
- **Binary Search Tree (BST):** Con trái < Gốc < Con phải. Search O(log n) nếu cân bằng.
- **Traversal:**
    - **In-order (Left, Root, Right):** Cho dãy sorted với BST.
    - **Pre-order (Root, Left, Right):** Copy tree.
    - **Post-order (Left, Right, Root):** Delete tree.
    - **Level-order (BFS):** Theo từng tầng.

```python
# DFS trên Tree
def dfs(node):
    if not node:
        return
    # Pre-order
    print(node.val)
    dfs(node.left)
    dfs(node.right)
```

### 2.6. Heaps (Priority Queue)
- **Min-Heap:** Parent ≤ Children. Root là phần tử nhỏ nhất.
- **Max-Heap:** Parent ≥ Children. Root là phần tử lớn nhất.
- **Operations:** Insert O(log n), Extract Min/Max O(log n), Peek O(1).
- **Ứng dụng:** Top K problems, Median finding, Dijkstra's algorithm.

### 2.7. Graphs
- **Biểu diễn:** Adjacency Matrix (O(1) check edge, O(V²) space) hoặc Adjacency List (tiết kiệm space hơn).
- **Traversal:**
    - **BFS (Queue):** Tìm đường đi ngắn nhất trên unweighted graph.
    - **DFS (Stack/Recursion):** Tìm cycle, topological sort.
- **Algorithms:**
    - **Dijkstra:** Shortest path (weighted, non-negative).
    - **Bellman-Ford:** Shortest path (có thể có negative weights).
    - **Prim/Kruskal:** Minimum Spanning Tree.
    - **Topological Sort:** Sắp xếp công việc có dependency.

```python
# BFS trên Graph
from collections import deque
def bfs(graph, start):
    visited = set()
    queue = deque([start])
    visited.add(start)
    
    while queue:
        node = queue.popleft()
        print(node)
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
```

### 2.8. Tries (Cây tiền tố)
- Chuyên cho string operations.
- **Ứng dụng:** Autocomplete, Spell checker, IP routing.
- **Time:** Insert/Search O(m) với m là độ dài từ.

### 2.9. Advanced Data Structures
- **Segment Tree:** Range queries (sum, min, max) O(log n).
- **Fenwick Tree (Binary Indexed Tree):** Prefix sum O(log n).
- **Union-Find (Disjoint Set):** Quản lý các tập hợp rời nhau, tìm cycle trong graph.
- **AVL / Red-Black Trees:** Self-balancing BSTs.

## 3. Thuật toán (Algorithms)

### 3.1. Sorting Algorithms
| Algorithm | Best | Average | Worst | Space | Stable | Notes |
|-----------|------|---------|-------|-------|--------|-------|
| **Bubble Sort** | O(n) | O(n²) | O(n²) | O(1) | Yes | Chỉ dùng để học |
| **Selection Sort** | O(n²) | O(n²) | O(n²) | O(1) | No | Đơn giản nhưng chậm |
| **Insertion Sort** | O(n) | O(n²) | O(n²) | O(1) | Yes | Tốt cho mảng nhỏ/gần sorted |
| **Merge Sort** | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes | Divide & Conquer, stable |
| **Quick Sort** | O(n log n) | O(n log n) | O(n²) | O(log n) | No | Nhanh nhất trong practice |
| **Heap Sort** | O(n log n) | O(n log n) | O(n log n) | O(1) | No | Dựa trên Heap |
| **Counting Sort** | O(n+k) | O(n+k) | O(n+k) | O(k) | Yes | Non-comparison, cần biết range |
| **Radix Sort** | O(nk) | O(nk) | O(nk) | O(n+k) | Yes | Non-comparison, cho số nguyên |

### 3.2. Searching Algorithms
- **Linear Search:** O(n) - Duyệt tuần tự.
- **Binary Search:** O(log n) - Mảng đã sorted.
```python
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

### 3.3. Recursion & Backtracking
- **Recursion:** Hàm gọi chính nó. Cần base case để dừng.
- **Backtracking:** Thử các lựa chọn, nếu sai thì quay lại (backtrack).
- **Bài toán điển hình:** N Queens, Sudoku, Permutations, Combinations.

```python
# Generate all permutations
def permute(nums):
    result = []
    def backtrack(path, remaining):
        if not remaining:
            result.append(path[:])
            return
        for i in range(len(remaining)):
            path.append(remaining[i])
            backtrack(path, remaining[:i] + remaining[i+1:])
            path.pop()
    backtrack([], nums)
    return result
```

### 3.4. Dynamic Programming (DP)
Giải quyết bài toán bằng cách chia nhỏ và lưu trữ kết quả con (memoization/tabulation).

- **Nhận diện:** Bài toán tối ưu, có overlapping subproblems, optimal substructure.
- **Cách tiếp cận:**
    1. Định nghĩa state (dp[i] nghĩa là gì?).
    2. Tìm recurrence relation (công thức chuyển trạng thái).
    3. Xác định base cases.
    4. Chọn cách triển khai: Top-down (memoization) hoặc Bottom-up (tabulation).

**Bài toán kinh điển:**
- **Fibonacci:** `dp[i] = dp[i-1] + dp[i-2]`
- **Knapsack:** Max value với weight constraint.
- **Longest Common Subsequence (LCS).**
- **Coin Change:** Số coin ít nhất để tạo amount.
- **Edit Distance:** Số bước biến đổi string A thành B.

```python
# Coin Change - Bottom-up DP
def coin_change(coins, amount):
    dp = [float('inf')] * (amount + 1)
    dp[0] = 0
    
    for i in range(1, amount + 1):
        for coin in coins:
            if i >= coin:
                dp[i] = min(dp[i], dp[i - coin] + 1)
    
    return dp[amount] if dp[amount] != float('inf') else -1
```

### 3.5. Greedy Algorithms
Chọn lựa chọn tối ưu cục bộ ở mỗi bước với hy vọng đạt tối ưu toàn cục.

- **Khi nào dùng:** Khi greedy choice property và optimal substructure được chứng minh đúng.
- **Bài toán điển hình:** Activity Selection, Huffman Coding, Fractional Knapsack, Dijkstra.

### 3.6. Divide and Conquer
Chia bài toán lớn thành các bài toán con độc lập, giải quyết riêng rồi hợp nhất kết quả.

- **Ví dụ:** Merge Sort, Quick Sort, Binary Search, Strassen's Matrix Multiplication.

## 4. Các Patterns Giải Quyết Vấn đề

### 4.1. Two Pointers
Dùng hai pointer di chuyển trên mảng/string để giảm từ O(n²) xuống O(n).

**Áp dụng:** Pair with target sum, Triplet sum, Palindrome check, Container with most water.

### 4.2. Sliding Window
Duy trì một window trên mảng/string và slide nó để tìm subarray/substring thỏa mãn điều kiện.

**Áp dụng:** Max sum subarray of size K, Longest substring without repeating characters.

```python
# Max sum subarray of size k
def max_subarray_sum(arr, k):
    window_sum = sum(arr[:k])
    max_sum = window_sum
    
    for i in range(k, len(arr)):
        window_sum += arr[i] - arr[i - k]
        max_sum = max(max_sum, window_sum)
    
    return max_sum
```

### 4.3. Fast & Slow Pointers
Hai pointer di chuyển với tốc độ khác nhau để phát hiện cycle.

**Áp dụng:** Linked List Cycle, Find middle of linked list, Happy Number.

### 4.4. Merge Intervals
Gộp các khoảng chồng lấn.

**Áp dụng:** Calendar conflicts, Insert interval, Merge overlapping intervals.

### 4.5. Top 'K' Elements
Tìm K phần tử lớn/nhỏ nhất.

**Công cụ:** Heap (Priority Queue).

**Áp dụng:** Top K frequent elements, Kth largest element, Merge K sorted lists.

### 4.6. Modified Binary Search
Áp dụng binary search cho các biến thể.

**Áp dụng:** Search in rotated sorted array, Find peak element, Square root calculation.

## 5. Roadmap Thực hành 16 Tuần

| Tuần | Chủ đề | Số bài tập | Nguồn |
|------|--------|------------|-------|
| 1-2 | Arrays, Strings, Two Pointers | 30 bài | LeetCode Easy |
| 3 | Hash Tables, Sliding Window | 20 bài | LeetCode Easy/Medium |
| 4 | Linked Lists, Fast & Slow Pointers | 15 bài | LeetCode Easy/Medium |
| 5 | Stacks, Queues, Recursion | 20 bài | LeetCode Medium |
| 6-7 | Trees (BST, Traversals) | 25 bài | LeetCode Medium |
| 8 | Heaps, Priority Queue | 15 bài | LeetCode Medium |
| 9-10 | Graphs (BFS, DFS, Shortest Path) | 25 bài | LeetCode Medium/Hard |
| 11-12 | Dynamic Programming (Cơ bản) | 30 bài | LeetCode Medium |
| 13 | Dynamic Programming (Nâng cao) | 20 bài | LeetCode Hard |
| 14 | Backtracking, Bit Manipulation | 15 bài | LeetCode Medium/Hard |
| 15 | Tries, Segment Trees, Advanced DS | 10 bài | LeetCode Hard |
| 16 | Mock Interviews, Review | 10 bài | Pramp, Interviewing.io |

**Tổng:** 250+ bài tập

## ✅ Checklist kỹ năng Algorithms
- [ ] Hiểu và giải thích được Big O cho mọi code viết ra.
- [ ] Thành thạo ít nhất 5 data structures (Array, Hash Map, Tree, Graph, Heap).
- [ ] Giải được ít nhất 150 bài LeetCode (50 Easy, 80 Medium, 20 Hard).
- [ ] Nhận diện được pattern phù hợp cho mỗi bài toán mới.
- [ ] Có thể explain solution rõ ràng cho người khác.
- [ ] Hoàn thành roadmap 16 tuần thực hành.

## 📚 Tài liệu tham khảo
- **Sách:** "Introduction to Algorithms" (CLRS), "Cracking the Coding Interview".
- **Websites:** LeetCode, HackerRank, Codeforces, AtCoder.
- **Khóa học:** Algorithms Specialization (Stanford/Coursera), Grokking Algorithms.
