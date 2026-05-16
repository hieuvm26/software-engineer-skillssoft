# 03. Technical Leadership

Kỹ năng lãnh đạo kỹ thuật (Technical Leadership) không chỉ dành cho Engineering Manager hay CTO. Một Senior/Staff Engineer cũng cần những kỹ năng này để dẫn dắt dự án, định hướng kiến trúc và nâng cao chất lượng đội ngũ.

## 1. Vai trò của Technical Leader

Khác với quản lý hành chính (People Management), Technical Leader tập trung vào:
- **Định hướng công nghệ:** Chọn stack, tools, patterns phù hợp.
- **Nâng cao chất lượng code:** Thiết lập standards, quy trình review.
- **Giải quyết vấn đề khó:** Nhảy vào xử lý các bugs phức tạp, bottlenecks.
- **Mentorship:** Đào tạo và phát triển năng lực cho các thành viên khác.
- **Cầu nối:** Dịch ngôn ngữ kinh doanh sang kỹ thuật và ngược lại.

## 2. Code Review Chiến lược

Code review không chỉ là tìm lỗi cú pháp, mà là chia sẻ kiến thức và đảm bảo maintainability.

### 2.1. Những gì cần tập trung
- **Thiết kế & Kiến trúc:** Code có đi theo design pattern đã thống nhất không? Có vi phạm nguyên lý SOLID không?
- **Logic nghiệp vụ:** Code có giải quyết đúng yêu cầu không? Có edge cases nào bị bỏ sót?
- **Bảo mật:** Có lỗ hổng SQL Injection, XSS, hard-coded secrets không?
- **Hiệu năng:** Có vòng lặp vô tận, query N+1, hay leak resource không?
- **Khả năng đọc hiểu:** Tên biến/hàm có rõ nghĩa không? Comment có giải thích "Tại sao" thay vì "Cái gì" không?

### 2.2. Nghệ thuật phản hồi (Feedback Art)
- **Constructive Criticism:** Phê bình code, không phê bình người.
    - ❌ "Sao bạn viết code tệ thế?"
    - ✅ "Hàm này khá dài và làm nhiều việc, chúng ta có thể tách nhỏ ra để dễ test hơn không?"
- **Ask Questions:** Dùng câu hỏi để gợi mở thay vì ra lệnh.
    - "Điều gì sẽ xảy ra nếu input này null?"
    - "Chúng ta đã cân nhắc phương án X chưa?"
- **Praise Good Work:** Khen ngợi những đoạn code hay, sáng tạo để khích lệ.

### 2.3. Quy trình Review hiệu quả
- **Kích thước PR nhỏ:** < 400 dòng code để reviewer tập trung.
- **Thời gian phản hồi:** Cam kết review trong vòng 24h để không block đồng đội.
- **Automated Checks:** Bắt buộc CI pass (test, lint, build) trước khi con người vào review.

## 3. Quản lý Tech Debt (Nợ kỹ thuật)

Tech debt giống như nợ tài chính: vay nhanh để giao hàng nhanh, nhưng phải trả lãi (bảo trì khó, bug nhiều) và gốc sau này.

### 3.1. Phân loại Tech Debt
- **Intentional:** Cố tình chấp nhận làm nhanh, biết là sẽ refactor sau (ví dụ: MVP cho kịp deadline). -> *Cần theo dõi.*
- **Unintentional:** Do thiếu kiến thức, thiết kế kém, hoặc yêu cầu thay đổi khiến code cũ trở nên lạc hậu. -> *Cần khắc phục.*

### 3.2. Chiến lược quản lý
- **Đo lường:** Sử dụng metrics như Code Coverage, Cyclomatic Complexity, SonarQube rating.
- **Trả nợ dần:** Dành 15-20% thời gian mỗi sprint để refactor hoặc fix debt.
- **Boy Scout Rule:** "Rời khỏi trại sạch hơn lúc bạn đến". Bất cứ khi nào chạm vào code cũ, hãy cải thiện nó một chút (rename variable, extract method).
- **Ngăn chặn:** Không cho phép debt mới tích lũy qua quy trình review nghiêm ngặt.

## 4. Ra quyết định kỹ thuật (Decision Making)

Lãnh đạo kỹ thuật phải đưa ra các quyết định khó khăn với thông tin không đầy đủ.

### 4.1. Framework ra quyết định
- **Phân tích Trade-off:** Mọi lựa chọn đều có cái được và cái mất.
    - Ví dụ: Microservices tăng khả năng scale nhưng tăng độ phức tạp vận hành.
- **Build vs Buy:** Tự làm hay mua giải pháp có sẵn?
    - Yếu tố cốt lõi của business? -> Nên Build.
    - Commoditized (như authentication, logging)? -> Nên Buy/SaaS.
- **RFC Process (Request for Comments):** Viết tài liệu đề xuất, gửi team thảo luận trước khi quyết định. Giúp thu thập ý kiến đa chiều và tạo sự đồng thuận.

### 4.2. Documenting Decisions (ADRs)
Sử dụng **Architecture Decision Records (ADRs)** để lưu lại:
- Bối cảnh vấn đề.
- Các phương án đã cân nhắc.
- Quyết định cuối cùng và lý do.
- Hậu quả (consequences) của quyết định.
-> Giúp người sau hiểu tại sao hệ thống lại được xây dựng như vậy, tránh "lịch sử lặp lại".

## 5. Incident Management & Post-Mortem

Khi sự cố xảy ra (system down, data loss), cách phản ứng định nghĩa văn hóa kỹ thuật.

### 5.1. Trong sự cố (During Incident)
- **Ưu tiên số 1:** Khôi phục dịch vụ (Restore service), không phải tìm nguyên nhân gốc rễ ngay.
- **Role phân công:**
    - *Incident Commander:* Điều phối chung.
    - *Tech Lead:* Chỉ đạo giải pháp kỹ thuật.
    - *Communicator:* Cập nhật tình hình cho stakeholders/khách hàng.

### 5.2. Sau sự cố (Post-Mortem)
- **Blameless Culture:** Văn hóa không đổ lỗi. Tập trung vào "Quy trình nào sai?", "Hệ thống nào thiếu?", không phải "Ai làm sai?".
- **5 Whys:** Hỏi "Tại sao" 5 lần để tìm nguyên nhân gốc rễ (Root Cause).
- **Action Items:**列出 các đầu việc cụ thể để ngăn sự cố tái diễn (thêm alert, fix bug, cải thiện test).

## 6. Mentoring & Coaching

Phát triển con người là đòn bẩy lớn nhất của một leader.

- **Sponsorship:** Tạo cơ hội cho junior được làm việc khó, được trình bày trước đám đông.
- **Career Pathing:** Giúp thành viên xác định lộ trình phát triển (IC track vs Management track).
- **Feedback liên tục:** Không đợi đến kỳ review lương mới góp ý. Feedback nên diễn ra hàng tuần/hàng ngày.

## ✅ Checklist kỹ năng Leadership
- [ ] Đã từng chủ trì một buổi Code Review quan trọng.
- [ ] Viết được ADR cho một quyết định kiến trúc lớn.
- [ ] Tham gia xử lý ít nhất một Production Incident nghiêm trọng.
- [ ] Viết báo cáo Post-mortem theo tinh thần Blameless.
- [ ] Đang mentor trực tiếp cho ít nhất 1-2 engineers.
- [ ] Có khả năng giải thích các khái niệm kỹ thuật phức tạp cho người không chuyên (non-tech).

## 📚 Tài liệu tham khảo
- **"The Manager's Path"** - Camille Fournier.
- **"Accelerate"** - Nicole Forsgren (Về đo lường hiệu suất team).
- **"An Elegant Puzzle"** - Will Larson (Về kỹ thuật quản lý engineering).
- [Google's Site Reliability Engineering Books](https://sre.google/books/)
