# 04. Business Acumen - Tư duy Kinh doanh cho Kỹ sư

Một Software Engineer xuất sắc không chỉ viết code giỏi mà còn hiểu rõ code đó tạo ra giá trị gì cho doanh nghiệp. **Business Acumen** là khả năng hiểu và xử lý các tình huống kinh doanh theo cách mang lại kết quả tốt nhất cho tổ chức.

## 1. Tại sao Business Acumen quan trọng?

- **Ra quyết định đúng đắn:** Giúp chọn giải pháp kỹ thuật phù hợp với ngân sách và thời gian (Time-to-market).
- **Giao tiếp hiệu quả:** Nói cùng ngôn ngữ với Product Managers, Sales, và C-level executives.
- **Thăng tiến sự nghiệp:** Các vị trí cao (Staff, Principal, CTO) yêu cầu tư duy chiến lược gắn liền với lợi nhuận.
- **Tránh lãng phí:** Không xây dựng những tính năng "cool" nhưng không ai dùng (Over-engineering).

## 2. Các chỉ số kinh doanh cốt lõi (Key Business Metrics)

Kỹ sư cần hiểu các con số này để đo lường tác động của mình.

### 2.1. Metrics cho SaaS/Product
| Chỉ số | Ý nghĩa | Tác động của Tech |
|--------|---------|-------------------|
| **ARR/MRR** (Annual/Monthly Recurring Revenue) | Doanh thu định kỳ hàng năm/tháng. | Tính ổn định hệ thống, khả năng scale khi user tăng. |
| **Churn Rate** | Tỷ lệ khách hàng hủy dịch vụ. | Performance kém, bug nhiều, UX tệ làm tăng Churn. |
| **CAC** (Customer Acquisition Cost) | Chi phí để có 1 khách mới. | Automation marketing, tối ưu landing page load speed giúp giảm CAC. |
| **LTV** (Lifetime Value) | Giá trị trọn đời của 1 khách. | Giữ chân user lâu hơn nhờ tính năng tốt, data insights. |
| **DAU/MAU** (Daily/Monthly Active Users) | Số lượng user hoạt động. | Push notification reliability, performance app ảnh hưởng trực tiếp. |
| **Conversion Rate** | Tỷ lệ người xem thành người mua. | Tối ưu checkout flow, giảm latency, A/B testing infrastructure. |

### 2.2. Metrics cho Hiệu suất Đội ngũ (Engineering Productivity)
Sử dụng mô hình **DORA Metrics** (từ nghiên cứu của Google):
1.  **Deployment Frequency:** Tần suất deploy code lên production.
2.  **Lead Time for Changes:** Thời gian từ commit code đến khi chạy trên production.
3.  **Change Failure Rate:** Tỷ lệ deploy gây ra lỗi/fail.
4.  **Mean Time to Recovery (MTTR):** Thời gian trung bình để khôi phục khi có sự cố.

## 3. Giao tiếp với Stakeholders

### 3.1. Dịch yêu cầu Kinh doanh <-> Kỹ thuật
- **Từ Business sang Tech:**
    - *Business:* "Chúng ta cần tăng tốc độ trang web để khách không bỏ đi."
    - *Tech Translation:* "Giảm Latency p95 xuống dưới 200ms, tối ưu Core Web Vitals (LCP, FID)."
- **Từ Tech sang Business:**
    - *Tech:* "Chúng ta cần refactor database vì technical debt cao quá."
    - *Business Translation:* "Nếu không nâng cấp, hệ thống sẽ chậm dần trong mùa sale tới, dự kiến mất 10% doanh thu do timeout. Cần 2 tuần để cải thiện, đảm bảo chịu tải gấp 5 lần."

### 3.2. Quản lý kỳ vọng
- Luôn đưa ra các phương án với Trade-off rõ ràng: "Nhanh - Rẻ - Tốt: Chọn 2".
- Sử dụng dữ liệu để chứng minh: Đừng nói "Tôi nghĩ", hãy nói "Dữ liệu cho thấy...".
- Thông báo sớm khi có rủi ro trễ deadline.

## 4. Ưu tiên hóa công việc (Prioritization)

Không thể làm tất cả mọi thứ. Cần biết nói "Không" hoặc "Chưa phải bây giờ".

### 4.1. Ma trận Eisenhower
- **Quan trọng & Khẩn cấp:** Làm ngay (Critical bugs, Security patches).
- **Quan trọng & Không khẩn cấp:** Lên kế hoạch làm (Refactoring, New features chiến lược). *Đây là vùng tạo ra giá trị dài hạn.*
- **Không quan trọng & Khẩn cấp:** Ủy quyền hoặc làm nhanh (Họp hành không cần thiết, một số meeting interrupt).
- **Không quan trọng & Không khẩn cấp:** Loại bỏ (Tối ưu hóa vi mô không cần thiết, tính năng ít người dùng).

### 4.2. RICE Scoring Model
Công thức chấm điểm ưu tiên tính năng:
$$RICE Score = \frac{Reach \times Impact \times Confidence}{Effort}$$
- **Reach:** Bao nhiêu người dùng bị ảnh hưởng?
- **Impact:** Tác động thế nào đến mục tiêu (ví dụ: tăng conversion)? (Thang 0.25 - 3).
- **Confidence:** Độ tin cậy của ước lượng (%).
- **Effort:** Tốn bao nhiêu "người-tháng" để làm?

## 5. ROI (Return on Investment) trong Kỹ thuật

Mọi khoản đầu tư kỹ thuật (mua server mới, thuê tool trả phí, dành thời gian refactor) đều phải tính ROI.

- **Công thức cơ bản:** $ROI = \frac{Lợi\_ích - Chi\_phí}{Chi\_phí} \times 100\%$
- **Ví dụ:**
    - *Dự án:* Mua tool monitoring trị giá $500/tháng.
    - *Lợi ích:* Giảm 10 giờ làm việc của engineer/tháng (tương đương $1000) + Tránh được 1 incident gây thiệt hại $2000. Tổng lợi = $3000.
    - *ROI:* $(3000 - 500) / 500 = 500\%$. -> **Quyết định: Đầu tư.**

## 6. Build vs Buy Decision

Khi cần một giải pháp mới (ví dụ: Hệ thống Authentication, Chat, Analytics):

| Yếu tố | Nên BUILD (Tự làm) | Nên BUY (Mua/SaaS) |
|--------|--------------------|--------------------|
| **Lợi thế cạnh tranh** | Là cốt lõi tạo nên sự khác biệt của công ty. | Là tiện ích phổ biến, không tạo khác biệt. |
| **Nguồn lực** | Có đội ngũ mạnh, dư nhân sự. | Đội ngũ nhỏ, cần tập trung vào core product. |
| **Thời gian** | Có thời gian phát triển dài hạn. | Cần triển khai ngay (Time-to-market quan trọng). |
| **Chi phí** | Chi phí vận hành lâu dài thấp hơn (với quy mô rất lớn). | Chấp nhận trả phí để tiết kiệm chi phí tuyển dụng/vận hành. |
| **Bảo mật** | Có chuyên gia bảo mật riêng. | Vendor có chứng chỉ bảo mật uy tín (SOC2, ISO). |

## ✅ Checklist kỹ năng Business Acumen
- [ ] Hiểu và giải thích được các chỉ số ARR, Churn, CAC, LTV của công ty.
- [ ] Áp dụng được DORA Metrics để đo lường hiệu suất team.
- [ ] Sử dụng thành thạo RICE hoặc Ma trận Eisenhower để ưu tiên task.
- [ ] Tính toán được ROI cơ bản cho các đề xuất kỹ thuật.
- [ ] Có khả năng trình bày vấn đề kỹ thuật trước Ban giám đốc (non-tech audience).
- [ ] Ra quyết định Build vs Buy có lập luận vững chắc.

## 📚 Tài liệu tham khảo
- **"Lean Analytics"** - Alistair Croll & Benjamin Yoskovitz.
- **"Inspired"** - Marty Cagan (Về xây dựng sản phẩm tech).
- **"Measure What Matters"** - John Doerr (Về OKRs).
- [Google DORA Research](https://cloud.google.com/devops)
