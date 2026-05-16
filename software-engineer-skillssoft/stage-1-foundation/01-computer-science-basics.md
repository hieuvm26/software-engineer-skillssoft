# 💻 Computer Science Basics

> **Thời gian học**: 4-6 tuần | **Độ khó**: ⭐⭐

Nền tảng cơ bản về khoa học máy tính mà mọi software engineer cần biết.

---

## 📑 Mục Lục

1. [How Computers Work](#1-how-computers-work)
2. [Operating Systems Fundamentals](#2-operating-systems-fundamentals)
3. [Computer Networks](#3-computer-networks)
4. [Linux Command Line](#4-linux-command-line)
5. [Checklist & Assessment](#5-checklist--assessment)
6. [Practice Exercises](#6-practice-exercises)

---

## 1. How Computers Work

### 1.1. Các thành phần cơ bản

#### CPU (Central Processing Unit)
- **Chức năng**: Thực thi instructions, xử lý dữ liệu
- **Thành phần**:
  - ALU (Arithmetic Logic Unit): Tính toán số học và logic
  - Control Unit: Điều khiển luồng thực thi
  - Registers: Lưu trữ tạm thời tốc độ cao
- **Clock Speed**: Đo bằng GHz, số cycles mỗi giây
- **Cores**: Multi-core processors xử lý song song

```
┌─────────────────────────────────────┐
│              CPU                    │
│  ┌─────────┐  ┌─────────────────┐  │
│  │   ALU   │  │  Control Unit   │  │
│  └─────────┘  └─────────────────┘  │
│         Registers (R1, R2, ...)     │
└─────────────────────────────────────┘
```

#### RAM (Random Access Memory)
- **Chức năng**: Lưu trữ dữ liệu tạm thời khi chương trình chạy
- **Đặc điểm**:
  - Volatile (mất dữ liệu khi tắt điện)
  - Tốc độ truy cập nhanh hơn storage
  - Đo bằng GB (8GB, 16GB, 32GB...)
- **Types**: DDR3, DDR4, DDR5

#### Storage
- **HDD (Hard Disk Drive)**: 
  - Cơ học, chậm hơn, giá rẻ
  - Dung lượng lớn (1TB+)
- **SSD (Solid State Drive)**:
  - Không có phần chuyển động, nhanh hơn
  - Đắt hơn, bền hơn
- **NVMe**: SSD tốc độ cao qua PCIe interface

#### I/O (Input/Output)
- **Input Devices**: Keyboard, mouse, touchscreen, microphone
- **Output Devices**: Monitor, printer, speakers
- **Ports**: USB, HDMI, Ethernet, Thunderbolt

### 1.2. Binary System

#### Số nhị phân (Base-2)
- Chỉ sử dụng 2 ký tự: 0 và 1
- Mỗi digit gọi là **bit** (binary digit)
- 8 bits = 1 **byte**

**Chuyển đổi Decimal ↔ Binary:**

```python
# Decimal to Binary
def decimal_to_binary(n):
    return bin(n)[2:]  # Bỏ '0b' prefix

print(decimal_to_binary(10))  # Output: 1010
print(decimal_to_binary(255)) # Output: 11111111

# Binary to Decimal
def binary_to_decimal(b):
    return int(b, 2)

print(binary_to_decimal('1010'))  # Output: 10
print(binary_to_decimal('11111111')) # Output: 255
```

**Bảng chuyển đổi thông dụng:**

| Decimal | Binary | Hexadecimal |
|---------|--------|-------------|
| 0 | 0000 | 0x0 |
| 1 | 0001 | 0x1 |
| 2 | 0010 | 0x2 |
| 3 | 0011 | 0x3 |
| 4 | 0100 | 0x4 |
| 5 | 0101 | 0x5 |
| 6 | 0110 | 0x6 |
| 7 | 0111 | 0x7 |
| 8 | 1000 | 0x8 |
| 9 | 1001 | 0x9 |
| 10 | 1010 | 0xA |
| 15 | 1111 | 0xF |
| 255 | 11111111 | 0xFF |

#### Biểu diễn dữ liệu
- **Text**: ASCII (7-bit), Unicode/UTF-8 (variable-length)
- **Numbers**: Integer (signed/unsigned), Floating point (IEEE 754)
- **Images**: Pixels với RGB values
- **Audio**: Samples với frequency và amplitude

### 1.3. Memory Hierarchy

```
                    ┌─────────────┐
                    │   Registers │ ← Nhanh nhất, nhỏ nhất
                    └─────────────┘
                          ↓
                    ┌─────────────┐
                    │     L1/L2   │ ← Cache
                    │    Cache    │
                    └─────────────┘
                          ↓
                    ┌─────────────┐
                    │     RAM     │ ← Main memory
                    └─────────────┘
                          ↓
                    ┌─────────────┐
                    │     SSD     │ ← Storage
                    └─────────────┘
                          ↓
                    ┌─────────────┐
                    │     HDD     │ ← Chậm nhất, lớn nhất
                    └─────────────┘
```

**Nguyên lý locality:**
- **Temporal locality**: Dữ liệu vừa dùng sẽ được dùng lại
- **Spatial locality**: Dữ liệu gần nhau sẽ được dùng cùng lúc

---

## 2. Operating Systems Fundamentals

### 2.1. OS là gì?

**Operating System (Hệ điều hành)** là phần mềm quản lý hardware và cung cấp services cho applications.

**Chức năng chính:**
- Process Management
- Memory Management
- File System Management
- Device Management
- Security & Protection

**Popular OS:**
- **Desktop**: Windows, macOS, Linux (Ubuntu, Fedora, Arch)
- **Server**: Linux (Ubuntu Server, CentOS, Debian), Windows Server
- **Mobile**: Android, iOS

### 2.2. Process vs Thread

#### Process (Tiến trình)
- **Định nghĩa**: Chương trình đang thực thi
- **Đặc điểm**:
  - Có không gian bộ nhớ riêng
  - Độc lập với nhau
  - Nặng nề, tốn tài nguyên
  - Giao tiếp qua IPC (Inter-Process Communication)

#### Thread (Luồng)
- **Định nghĩa**: Đơn vị thực thi nhỏ nhất trong process
- **Đặc điểm**:
  - Chia sẻ bộ nhớ của process cha
  - Nhẹ hơn process
  - Giao tiếp dễ dàng (shared memory)
  - Race conditions cần synchronization

```
┌─────────────────────────────────────┐
│            Process A                │
│  ┌──────────┐  ┌──────────┐        │
│  │ Thread 1 │  │ Thread 2 │        │
│  │ (Stack)  │  │ (Stack)  │        │
│  └──────────┘  └──────────┘        │
│         Shared Heap & Data          │
└─────────────────────────────────────┘
```

#### So sánh Process vs Thread

| Tiêu chí | Process | Thread |
|----------|---------|--------|
| Bộ nhớ | Riêng biệt | Chia sẻ |
| Tạo mới | Chậm (heavyweight) | Nhanh (lightweight) |
| Giao tiếp | IPC (pipes, sockets) | Shared memory |
| Isolation | Cao (1 process crash không ảnh hưởng process khác) | Thấp (1 thread crash có thể ảnh hưởng cả process) |
| Use case | Browser tabs, database instances | Web server handling requests, background tasks |

### 2.3. Memory Management

#### Virtual Memory
- **Khái niệm**: abstraction giữa physical RAM và logical memory
- **Lợi ích**:
  - Programs có thể sử dụng nhiều memory hơn physical RAM
  - Process isolation
  - Simplifies programming model

#### Paging & Segmentation
- **Page**: Fixed-size block of virtual memory (thường 4KB)
- **Page Table**: Mapping từ virtual address → physical address
- **Page Fault**: Khi access page không có trong RAM, phải load từ disk

#### Memory Layout của Process

```
High Address
┌─────────────────┐
│     Stack       │ ← Local variables, function calls (grows down)
├─────────────────┤
│       ↑         │
│       |         │
│       ↓         │
│       Heap      │ ← Dynamic memory (malloc, new) (grows up)
├─────────────────┤
│  Static/Data    │ ← Global variables, static variables
├─────────────────┤
│     Code/Text   │ ← Executable instructions
└─────────────────┘
Low Address
```

### 2.4. File Systems

#### Khái niệm
- Cách tổ chức và lưu trữ files trên storage
- Cung cấp hierarchical structure (directories/folders)

#### Popular File Systems
- **Windows**: NTFS, FAT32, exFAT
- **macOS**: APFS, HFS+
- **Linux**: ext4, XFS, Btrfs, ZFS

#### Unix File Permissions

```bash
# Xem permissions
ls -l
# -rwxr-xr-- 1 user group 4096 Jan 1 file.txt

# Permission breakdown:
# - : file type (- = file, d = directory)
# rwx : owner permissions (read, write, execute)
# r-x : group permissions
# r-- : others permissions
```

**chmod commands:**
```bash
chmod 755 file.txt    # rwxr-xr-x
chmod 644 file.txt    # rw-r--r--
chmod +x script.sh    # Add execute permission
chmod u+w file.txt    # Owner add write
```

### 2.5. System Calls

**System Call**: Interface giữa user space và kernel space

**Common System Calls:**
- **Process**: fork(), exec(), wait(), exit()
- **File**: open(), read(), write(), close()
- **Memory**: mmap(), brk()
- **Network**: socket(), bind(), connect(), send(), recv()

---

## 3. Computer Networks

### 3.1. OSI Model (7 Layers)

```
Layer 7: Application    (HTTP, FTP, SMTP, DNS)     ← User interacts here
Layer 6: Presentation   (SSL/TLS, JPEG, MP3)
Layer 5: Session        (NetBIOS, RPC)
Layer 4: Transport      (TCP, UDP)                 ← End-to-end communication
Layer 3: Network        (IP, ICMP, routers)        ← Routing
Layer 2: Data Link      (Ethernet, MAC, switches)  ← Local network
Layer 1: Physical       (Cables, WiFi, hubs)       ← Raw bits transmission
```

**Mnemonic**: "All People Seem To Need Data Processing"

### 3.2. TCP/IP Model (4 Layers)

| TCP/IP Layer | OSI Equivalent | Protocols |
|--------------|----------------|-----------|
| Application | Layer 5-7 | HTTP, HTTPS, FTP, SMTP, DNS |
| Transport | Layer 4 | TCP, UDP |
| Internet | Layer 3 | IP, ICMP |
| Network Access | Layer 1-2 | Ethernet, WiFi |

### 3.3. TCP vs UDP

#### TCP (Transmission Control Protocol)
- **Connection-oriented**: 3-way handshake trước khi truyền data
- **Reliable**: Guaranteed delivery, retransmission nếu mất gói
- **Ordered**: Packets đến đúng thứ tự
- **Flow control**: Tránh overwhelm receiver
- **Use cases**: Web browsing, email, file transfer

**3-Way Handshake:**
```
Client                    Server
  |                         |
  |---- SYN --------------> |
  |                         |
  |<--- SYN-ACK ----------- |
  |                         |
  |---- ACK --------------> |
  |                         |
  |==== Connection Established ===|
```

#### UDP (User Datagram Protocol)
- **Connectionless**: Không handshake
- **Unreliable**: Không guarantee delivery
- **Unordered**: Packets có thể đến loạn xạ
- **Fast**: Overhead thấp
- **Use cases**: Video streaming, VoIP, online gaming, DNS

### 3.4. IP Addressing

#### IPv4
- 32-bit address: `192.168.1.1`
- ~4.3 billion addresses (đã cạn kiệt)
- **Classes**: A, B, C, D, E
- **Private ranges**:
  - 10.0.0.0 - 10.255.255.255
  - 172.16.0.0 - 172.31.255.255
  - 192.168.0.0 - 192.168.255.255

#### IPv6
- 128-bit address: `2001:0db8:85a3:0000:0000:8a2e:0370:7334`
- ~3.4×10³⁸ addresses (gần như vô tận)
- Built-in security (IPsec)

#### Subnet Mask
- Xác định network portion và host portion
- Ví dụ: `255.255.255.0` (/24) = 256 addresses (254 usable)

```python
# Tính số hosts trong subnet
def calculate_hosts(subnet_mask):
    # /24 = 255.255.255.0
    prefix_length = subnet_mask.count('1')
    host_bits = 32 - prefix_length
    total_addresses = 2 ** host_bits
    usable_hosts = total_addresses - 2  # Trừ network và broadcast
    return usable_hosts

print(calculate_hosts('11111111.11111111.11111111.00000000'))  # /24 → 254
```

### 3.5. DNS (Domain Name System)

**Chức năng**: Phân giải domain names → IP addresses

**DNS Query Process:**
```
User types "google.com"
        ↓
Browser cache check
        ↓
OS cache check
        ↓
DNS Resolver (ISP)
        ↓
Root Server (.com)
        ↓
TLD Server (google.com)
        ↓
Authoritative Server (returns IP)
        ↓
Browser receives IP and connects
```

**DNS Record Types:**
- **A**: IPv4 address
- **AAAA**: IPv6 address
- **CNAME**: Alias cho domain khác
- **MX**: Mail server
- **TXT**: Text records (verification, SPF)
- **NS**: Name servers

### 3.6. HTTP/HTTPS

#### HTTP Methods
- **GET**: Retrieve data (idempotent)
- **POST**: Create resource
- **PUT**: Update/replace resource
- **PATCH**: Partial update
- **DELETE**: Remove resource

#### HTTP Status Codes
- **1xx**: Informational
- **2xx**: Success (200 OK, 201 Created, 204 No Content)
- **3xx**: Redirection (301 Moved Permanently, 302 Found, 304 Not Modified)
- **4xx**: Client Error (400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found)
- **5xx**: Server Error (500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable)

#### HTTPS
- HTTP + SSL/TLS encryption
- Port 443 (HTTP là 80)
- Certificate authority (CA) verification
- Protects against eavesdropping và man-in-the-middle attacks

---

## 4. Linux Command Line

### 4.1. Basic Commands

#### Navigation
```bash
pwd                     # Print working directory
ls                      # List files
ls -la                  # List all files with details
cd /path/to/dir         # Change directory
cd ..                   # Go up one level
cd ~                    # Go to home directory
```

#### File Operations
```bash
touch file.txt          # Create empty file
mkdir directory         # Create directory
cp source dest          # Copy file/directory
cp -r src_dir dest_dir  # Copy directory recursively
mv old_name new_name    # Move/rename
rm file.txt             # Remove file
rm -rf directory        # Remove directory recursively (CẨN THẬN!)
cat file.txt            # Display file content
less file.txt           # View file page by page
head -n 10 file.txt     # First 10 lines
tail -n 10 file.txt     # Last 10 lines
tail -f log.txt         # Follow log file in real-time
```

#### Text Processing
```bash
grep "pattern" file.txt         # Search for pattern
grep -r "pattern" ./dir         # Recursive search
grep -i "pattern" file.txt      # Case-insensitive
sed 's/old/new/g' file.txt      # Replace text
awk '{print $1}' file.txt       # Print first column
wc -l file.txt                  # Count lines
sort file.txt                   # Sort lines
uniq file.txt                   # Remove duplicates
```

#### Permissions & Ownership
```bash
chmod 755 file.txt              # Change permissions
chown user:group file.txt       # Change ownership
sudo command                    # Execute as root
```

#### Process Management
```bash
ps aux                          # Show running processes
top                             # Interactive process viewer
htop                            # Better top (need to install)
kill PID                        # Kill process by PID
kill -9 PID                     # Force kill
pkill process_name              # Kill by name
```

#### Network Commands
```bash
ping google.com                 # Test connectivity
curl http://example.com         # Make HTTP request
wget http://example.com/file    # Download file
ssh user@host                   # SSH connection
scp file user@host:/path        # Secure copy
netstat -tulpn                  # Show network connections
ss -tulpn                       # Modern netstat alternative
```

#### Disk Usage
```bash
df -h                           # Disk free space (human-readable)
du -sh directory                # Directory size
free -h                         # Memory usage
```

### 4.2. Shell Scripting Basics

```bash
#!/bin/bash
# Shebang line - chỉ định interpreter

# Variables (không cần dấu $ khi gán)
NAME="World"
COUNT=10

# Print
echo "Hello, $NAME!"  # Sử dụng $ để đọc variable

# Conditionals
if [ $COUNT -gt 5 ]; then
    echo "Count is greater than 5"
elif [ $COUNT -eq 5 ]; then
    echo "Count equals 5"
else
    echo "Count is less than 5"
fi

# Loops
for i in {1..5}; do
    echo "Iteration $i"
done

while [ $COUNT -gt 0 ]; do
    echo "Countdown: $COUNT"
    COUNT=$((COUNT - 1))
done

# Functions
greet() {
    local name=$1
    echo "Hello, $name!"
}

greet "Alice"

# Check exit status
command
if [ $? -eq 0 ]; then
    echo "Command succeeded"
fi
```

### 4.3. Useful One-Liners

```bash
# Tìm files lớn hơn 100MB
find . -type f -size +100M

# Đếm số dòng code trong project
find . -name "*.py" -o -name "*.js" | xargs wc -l

# Kill tất cả processes có tên "node"
pkill -f node

# Xem 10 commands được dùng nhiều nhất
history | awk '{print $2}' | sort | uniq -c | sort -rn | head -10

# Tạo backup với timestamp
tar -czf backup_$(date +%Y%m%d_%H%M%S).tar.gz /path/to/backup

# Monitor log file với grep
tail -f app.log | grep --line-buffered "ERROR"
```

---

## 5. Checklist & Assessment

### ✅ Knowledge Check

Sau khi học xong module này, bạn nên có thể:

#### Computer Architecture
- [ ] Giải thích được chức năng của CPU, RAM, Storage
- [ ] Chuyển đổi giữa decimal, binary, hexadecimal
- [ ] Hiểu memory hierarchy và caching principles
- [ ] Phân biệt được các loại storage (HDD, SSD, NVMe)

#### Operating Systems
- [ ] Phân biệt Process vs Thread với use cases cụ thể
- [ ] Giải thích virtual memory và paging
- [ ] Hiểu memory layout của một process
- [ ] Sử dụng được Linux file permissions
- [ ] Kể tên được 5+ system calls phổ biến

#### Networking
- [ ] Trình bày được 7 layers của OSI model
- [ ] So sánh TCP vs UDP và khi nào dùng cái nào
- [ ] Tính được số hosts trong một subnet
- [ ] Giải thích DNS resolution process
- [ ] Hiểu HTTP methods và status codes
- [ ] Phân biệt HTTP vs HTTPS

#### Linux
- [ ] Sử dụng thành thạo 20+ commands cơ bản
- [ ] Viết được shell script đơn giản với loops và conditionals
- [ ] Debug được process issues với ps, top, kill
- [ ] Monitor được network và disk usage

### 📝 Self-Assessment Questions

1. **Điều gì xảy ra khi bạn gõ "google.com" vào browser?**
   <details>
   <summary>Click để xem câu trả lời</summary>
   
   1. Browser check cache cho DNS record
   2. Nếu không có, query DNS resolver
   3. DNS resolver query root server → TLD server → authoritative server
   4. Nhận IP address từ DNS
   5. Browser khởi tạo TCP connection (3-way handshake)
   6. Gửi HTTP GET request
   7. Server phản hồi với HTML
   8. Browser render page
   </details>

2. **Sự khác nhau giữa process và thread? Khi nào dùng multi-threading?**
   <details>
   <summary>Click để xem câu trả lời</summary>
   
   - Process có bộ nhớ riêng, thread chia sẻ bộ nhớ của process cha
   - Process nặng hơn, thread nhẹ hơn
   - Dùng multi-threading khi:
     - Cần xử lý concurrent tasks trong cùng application
     - Tasks chia sẻ nhiều data (tránh IPC overhead)
     - I/O-bound operations (waiting for network, disk)
   - Tránh multi-threading khi:
     - Tasks độc lập hoàn toàn (dùng multi-process)
     - Cần isolation cao (1 crash không ảnh hưởng cái khác)
   </details>

3. **Tại sao cần HTTPS thay vì HTTP?**
   <details>
   <summary>Click để xem câu trả lời</summary>
   
   - HTTPS encrypts data giữa client và server
   - Bảo vệ chống eavesdropping (nghe lén)
   - Bảo vệ chống man-in-the-middle attacks
   - Xác thực server identity qua certificates
   - Required cho sensitive data (passwords, credit cards)
   - SEO benefit (Google ưu tiên HTTPS sites)
   </details>

---

## 6. Practice Exercises

### Bài tập 1: Binary Conversion
Viết program chuyển đổi:
1. Decimal sang binary (không dùng built-in functions)
2. Binary sang decimal
3. Thêm hỗ trợ hexadecimal

### Bài tập 2: Process Explorer
Tạo script hiển thị:
1. Top 5 processes consuming most CPU
2. Total memory usage
3. Number of running processes

### Bài tập 3: Network Diagnostic Tool
Viết script thực hiện:
1. Ping một list of websites
2. Ghi lại response times
3. Alert nếu website down

### Bài tập 4: Log Analyzer
Cho một log file, viết script:
1. Đếm số lượng errors
2. Tìm top 10 IP addresses
3. Extract timestamps và tìm peak hours

### Bài tập 5: File Organizer
Tạo script organize files trong một directory:
1. Group theo extension (.jpg, .png → images/)
2. Group theo size (>100MB → large/)
3. Group theo date (older than 30 days → archive/)

---

## 📖 Tài Liệu Tham Khảo

### Sách
- "Computer Science Distilled" - Wladston Ferreira Filho
- "Operating Systems: Three Easy Pieces" - Remzi Arpaci-Dusseau (miễn phí online)
- "Computer Networking: A Top-Down Approach" - Kurose & Ross

### Websites
- [Khan Academy - Computers and Internet](https://www.khanacademy.org/computing)
- [OS Dev Wiki](https://wiki.osdev.org/)
- [Computer Networking - GeeksforGeeks](https://www.geeksforgeeks.org/computer-network-tutorials/)

### Videos
- [Crash Course Computer Science](https://www.youtube.com/playlist?list=PL8dPuuaLjXtNlUrzyH5r6jN9ulIgZBpdo) - YouTube
- [Networking Basics](https://www.youtube.com/watch?v=qiQR5rTSshw) - PowerCert Animated Videos

---

*Hoàn thành module này để tiếp tục với [Programming Language Mastery](./02-programming-language-mastery.md)*
