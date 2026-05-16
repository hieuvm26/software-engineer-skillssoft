# 💻 Computer Science Basics

Nền tảng cơ bản về khoa học máy tính mà mọi software engineer cần biết.

## 1. How Computers Work

### 1.1 CPU (Central Processing Unit)
- **Chức năng**: Bộ não của máy tính, thực thi các lệnh
- **Các thành phần chính**:
  - ALU (Arithmetic Logic Unit): Thực hiện phép toán số học và logic
  - Control Unit: Điều khiển luồng dữ liệu
  - Registers: Bộ nhớ tốc độ cao trong CPU
  - Cache (L1, L2, L3): Bộ nhớ đệm giữa CPU và RAM
- **Khái niệm quan trọng**:
  - Clock Speed (GHz): Tốc độ xử lý
  - Cores & Threads: Đa nhiệm
  - Instruction Pipeline: Tăng hiệu suất thực thi

### 1.2 Memory (RAM)
- **Chức năng**: Lưu trữ dữ liệu tạm thời khi chương trình chạy
- **Đặc điểm**:
  - Volatile (mất dữ liệu khi tắt điện)
  - Tốc độ truy cập nhanh hơn storage
  - Đơn vị: Bytes (KB, MB, GB, TB)
- **Memory Hierarchy**:
  ```
  CPU Registers (nhanh nhất, nhỏ nhất)
      ↓
  CPU Cache (L1, L2, L3)
      ↓
  RAM (Main Memory)
      ↓
  Storage (SSD/HDD - chậm nhất, lớn nhất)
  ```

### 1.3 Storage
- **HDD (Hard Disk Drive)**: 
  - Cơ học, rẻ, dung lượng lớn, chậm
- **SSD (Solid State Drive)**:
  - Không có phần chuyển động, nhanh, bền, đắt hơn
- **NVMe SSD**: 
  - Giao thức PCIe, tốc độ cực cao (3000-7000 MB/s)

### 1.4 I/O (Input/Output)
- **Input Devices**: Keyboard, Mouse, Touchscreen, Microphone
- **Output Devices**: Monitor, Printer, Speakers
- **I/O Ports**: USB, HDMI, Ethernet, Thunderbolt
- **I/O Operations**: Read, Write, Seek

### 1.5 Binary System
- **Cơ số 2**: Chỉ dùng 0 và 1
- **Bit & Byte**: 
  - 1 bit = 0 hoặc 1
  - 1 byte = 8 bits
- **Biểu diễn số**:
  - Decimal → Binary: Chia 2 lấy dư
  - Binary → Decimal: Tổng các lũy thừa của 2
- **ASCII & Unicode**: Mã hóa ký tự
- **Two's Complement**: Biểu diễn số âm

**📝 Bài tập thực hành**:
- Chuyển đổi số thập phân sang binary và ngược lại
- Tìm hiểu cách máy tính biểu diễn số âm
- Viết chương trình chuyển đổi base (2, 8, 10, 16)

---

## 2. Operating Systems

### 2.1 Process vs Thread

| Process | Thread |
|---------|--------|
| Chương trình đang chạy | Đơn vị thực thi nhỏ nhất trong process |
| Có không gian bộ nhớ riêng | Chia sẻ bộ nhớ với các thread cùng process |
| Nặng, tạo/xóa tốn kém | Nhẹ, tạo/xóa nhanh |
| Giao tiếp qua IPC (Inter-Process Communication) | Giao tiếp trực tiếp qua shared memory |
| Nếu 1 process crash, không ảnh hưởng process khác | Nếu 1 thread crash, có thể ảnh hưởng cả process |

**Ví dụ**:
- **Process**: Chrome browser (mỗi tab là 1 process)
- **Thread**: Các thread trong 1 tab (render, network, JavaScript execution)

### 2.2 Memory Management
- **Virtual Memory**: Mở rộng RAM bằng disk space
- **Paging**: Chia memory thành các page cố định
- **Segmentation**: Chia memory theo logical units
- **Memory Allocation**:
  - Stack: Tự động, LIFO, local variables
  - Heap: Thủ công (malloc/free, new/delete), dynamic allocation
- **Garbage Collection**: Tự động giải phóng memory (Java, Python, JavaScript)
- **Memory Leaks**: Quên giải phóng memory → ứng dụng chậm/crash

### 2.3 File Systems
- **Chức năng**: Tổ chức, lưu trữ, truy xuất dữ liệu trên storage
- **Phổ biến**:
  - Windows: NTFS, FAT32, exFAT
  - macOS: APFS, HFS+
  - Linux: ext4, XFS, Btrfs
- **File Permissions**:
  - Unix: rwx (read, write, execute) cho owner/group/others
  - Windows: ACL (Access Control Lists)
- **Path Types**:
  - Absolute path: `/home/user/file.txt`
  - Relative path: `./file.txt`, `../folder/file.txt`

### 2.4 Basic Linux Commands

#### Navigation & File Operations
```bash
# Di chuyển thư mục
cd /path/to/directory
cd ..              # Lên 1 cấp
cd ~               # Về home directory
pwd                # Hiển thị đường dẫn hiện tại

# Xem danh sách file
ls                 # Danh sách cơ bản
ls -la             # Chi tiết (bao gồm file ẩn)
ls -lh             # Kích thước dễ đọc
tree               # Cấu trúc cây (cần cài đặt)

# Tạo/Xóa file và folder
touch filename     # Tạo file rỗng
mkdir dirname      # Tạo thư mục
mkdir -p a/b/c     # Tạo nested directories
rm filename        # Xóa file
rm -r dirname      # Xóa thư mục
rm -rf dirname     # Xóa thư mục bắt buộc (CẨN THẬN!)

# Copy/Move/Rename
cp source dest     # Copy
mv source dest     # Move hoặc Rename
```

#### Viewing & Editing Files
```bash
cat filename       # Xem toàn bộ file
less filename      # Xem từng trang (q để thoát)
head -n 10 file    # 10 dòng đầu
tail -n 10 file    # 10 dòng cuối
tail -f logfile    # Theo dõi file log real-time
nano filename      # Editor đơn giản
vim filename       # Editor mạnh mẽ (có learning curve)
```

#### Searching
```bash
grep "pattern" file          # Tìm chuỗi trong file
grep -r "pattern" .          # Tìm đệ quy trong thư mục
grep -i "pattern" file       # Case insensitive
find /path -name "filename"  # Tìm file theo tên
find . -type f -size +10M    # Tìm file > 10MB
```

#### Permissions & Ownership
```bash
chmod 755 filename   # Thay đổi permissions
chmod +x script.sh   # Thêm quyền execute
chown user:group file # Thay đổi owner
```

#### System Information
```bash
ps aux               # Xem các process đang chạy
top                  # Monitor hệ thống real-time
htop                 # top cải tiến (cần cài)
df -h                # Disk usage
du -sh folder        # Kích thước thư mục
free -h              # RAM usage
uname -a             # System information
whoami               # User hiện tại
```

#### Network
```bash
ping google.com      # Kiểm tra kết nối
curl http://url      # Gửi HTTP request
wget http://url/file # Download file
ssh user@host        # SSH remote
scp file user@host:/path # Copy file qua SSH
netstat -tulpn       # Xem các port đang listen
```

#### Process Management
```bash
kill PID             # Kill process
kill -9 PID          # Force kill
pkill process_name   # Kill theo tên
bg                   # Đưa process xuống background
fg                   # Đưa process lên foreground
&                    # Chạy command dưới background
```

**📝 Bài tập thực hành**:
1. Tạo cấu trúc thư mục project với nested folders
2. Tìm tất cả file `.log` lớn hơn 1MB trong thư mục
3. Viết script bash đơn giản backup files
4. Thực hành chmod để bảo vệ file nhạy cảm
5. Dùng grep tìm kiếm lỗi trong log file

---

## 3. Networking Basics

### 3.1 OSI Model (7 Layers)

```
Layer 7: Application    (HTTP, FTP, SMTP, DNS) - Giao diện người dùng
Layer 6: Presentation   (SSL/TLS, JPEG, MP3) - Mã hóa, nén dữ liệu
Layer 5: Session        (NetBIOS, RPC) - Quản lý session
Layer 4: Transport      (TCP, UDP) - Truyền tải end-to-end
Layer 3: Network        (IP, ICMP, Router) - Định tuyến
Layer 2: Data Link      (Ethernet, Switch, MAC) - Truyền frame
Layer 1: Physical       (Cable, Hub, Bit) - Truyền bit
```

**Mnemonic**: "Please Do Not Throw Sausage Pizza Away"

### 3.2 TCP/IP Model (4 Layers)
```
Application Layer (HTTP, FTP, SMTP, DNS)
Transport Layer (TCP, UDP)
Internet Layer (IP, ICMP)
Network Access Layer (Ethernet, WiFi)
```

### 3.3 TCP vs UDP

| TCP | UDP |
|-----|-----|
| Connection-oriented | Connectionless |
| Reliable (có ACK, retransmission) | Unreliable (không guarantee delivery) |
| Ordered data delivery | No ordering guarantee |
| Slower (overhead cao) | Faster (ít overhead) |
| Flow control & congestion control | No flow control |
| Use cases: Web, Email, File transfer | Use cases: Video streaming, VoIP, Gaming, DNS |

### 3.4 DNS (Domain Name System)
- **Chức năng**: Phân giải domain name → IP address
- **Quy trình**:
  1. Browser kiểm tra cache
  2. Query OS DNS cache
  3. Query DNS Resolver (ISP)
  4. Query Root Server
  5. Query TLD Server (.com, .org, .vn)
  6. Query Authoritative Name Server
  7. Return IP address
- **Record Types**:
  - A: IPv4 address
  - AAAA: IPv6 address
  - CNAME: Alias
  - MX: Mail server
  - TXT: Text records (verification)
  - NS: Name server

**Commands**:
```bash
nslookup google.com
dig google.com
dig google.com MX
host google.com
```

### 3.5 HTTP/HTTPS

#### HTTP Methods
- **GET**: Lấy dữ liệu (idempotent)
- **POST**: Tạo mới
- **PUT**: Cập nhật toàn bộ (idempotent)
- **PATCH**: Cập nhật một phần
- **DELETE**: Xóa (idempotent)
- **HEAD**: Giống GET nhưng không trả body
- **OPTIONS**: Hỏi server hỗ trợ methods gì

#### HTTP Status Codes
- **1xx**: Informational
- **2xx**: Success
  - 200 OK
  - 201 Created
  - 204 No Content
- **3xx**: Redirection
  - 301 Moved Permanently
  - 302 Found (Temporary redirect)
  - 304 Not Modified
- **4xx**: Client Error
  - 400 Bad Request
  - 401 Unauthorized
  - 403 Forbidden
  - 404 Not Found
  - 405 Method Not Allowed
- **5xx**: Server Error
  - 500 Internal Server Error
  - 502 Bad Gateway
  - 503 Service Unavailable
  - 504 Gateway Timeout

#### HTTPS
- HTTP + SSL/TLS encryption
- Port 443 (HTTP là 80)
- Certificate Authority (CA) xác thực
- Bảo vệ dữ liệu khỏi eavesdropping, tampering

### 3.6 IP Address & Subnetting

#### IPv4
- 32 bits, dạng `xxx.xxx.xxx.xxx` (0-255 mỗi octet)
- Ví dụ: `192.168.1.1`
- Private ranges:
  - 10.0.0.0 - 10.255.255.255
  - 172.16.0.0 - 172.31.255.255
  - 192.168.0.0 - 192.168.255.255

#### IPv6
- 128 bits, dạng hex `xxxx:xxxx:xxxx:xxxx:xxxx:xxxx:xxxx:xxxx`
- Giải quyết thiếu hụt IPv4

#### Subnet Mask
- Xác định network portion và host portion
- Ví dụ: `255.255.255.0` hoặc `/24` (CIDR notation)
- `192.168.1.0/24` = 254 hosts (192.168.1.1 - 192.168.1.254)

**📝 Bài tập thực hành**:
1. Dùng `curl` gọi các API public và phân tích response
2. Dùng Wireshark sniff HTTP traffic (chỉ educational!)
3. Tính subnet cho mạng công ty với yêu cầu cụ thể
4. Setup local DNS với `/etc/hosts`
5. Tạo self-signed SSL certificate và test HTTPS

---

## 🎯 Checklist mastery

Sau khi học xong chapter này, bạn nên:

- [ ] Giải thích được sự khác nhau giữa Process và Thread
- [ ] Hiểu memory hierarchy và tại sao cache quan trọng
- [ ] Sử dụng thành thạo 20+ Linux commands
- [ ] Viết được bash script đơn giản
- [ ] Giải thích được 7 layers của OSI model
- [ ] Phân biệt TCP và UDP, khi nào dùng cái nào
- [ ] Hiểu DNS hoạt động như thế nào
- [ ] Biết các HTTP methods và status codes phổ biến
- [ ] Tính được subnet mask cho bài toán cơ bản
- [ ] Chuyển đổi thành công decimal ↔ binary ↔ hex

---

## 📚 Tài liệu tham khảo thêm

### Sách
- "Computer Organization and Design" - David Patterson
- "Operating Systems: Three Easy Pieces" (free online)
- "Computer Networking: A Top-Down Approach" - Kurose & Ross

### Websites
- [Computer Science Field Guide](https://csfieldguide.org.nz/)
- [TeachYourselfCS.com](https://teachyourselfcs.com/)
- [Linux Journey](https://linuxjourney.com/)

### Videos
- CS50 (Harvard YouTube)
- NetworkChuck (YouTube - networking tutorials)
- Professor Messer (YouTube - CompTIA training)

---

**Previous**: [← Foundation Overview](README.md) | **Next**: [Programming Language Mastery →](02-programming-language-mastery.md)
