# 04. Testing & Quality Assurance

## 🎯 Mục tiêu
Đảm bảo phần mềm hoạt động đúng như mong đợi, giảm thiểu lỗi (bugs) khi triển khai và tạo niềm tin để refactor code. "Code không có test là code nợ" (Technical Debt).

---

## 1. Testing Pyramid

Mô hình kiểm thử kinh điển, càng lên cao chi phí càng lớn và tốc độ càng chậm.

```
      /\
     /  \       E2E Tests (UI)
    /----\      (Ít nhất, chậm, dễ vỡ)
   /------\
  /--------\    Integration Tests
 /----------\   (Vừa phải, kiểm tra sự kết hợp)
/------------\
--------------  Unit Tests (Nhiều nhất, nhanh, rẻ)
```

### 1.1. Unit Tests (Kiểm thử đơn vị)
*   **Mục tiêu:** Test từng hàm/class nhỏ nhất một cách cô lập.
*   **Đặc điểm:** Chạy cực nhanh, không phụ thuộc DB/Network/File system (dùng Mocks/Stubs).
*   **Khi nào viết:** Luôn luôn viết cho logic nghiệp vụ quan trọng.
*   **Công cụ:** Jest (JS), PyTest/unittest (Python), JUnit (Java), Go testing.

### 1.2. Integration Tests (Kiểm thử tích hợp)
*   **Mục tiêu:** Test sự tương tác giữa các module (ví dụ: API call vào Database thật).
*   **Đặc điểm:** Chậm hơn Unit test, cần môi trường thật (DB test, Message Queue test).
*   **Khi nào viết:** Cho các API endpoints, repository layer.

### 1.3. E2E Tests (End-to-End)
*   **Mục tiêu:** Test toàn bộ luồng người dùng từ đầu đến cuối trên trình duyệt.
*   **Đặc điểm:** Chậm nhất, dễ "flaky" (lúc pass lúc fail do timing), tốn tài nguyên.
*   **Khi nào viết:** Chỉ cho các luồng quan trọng nhất (Critical paths: Login, Checkout, Payment).
*   **Công cụ:** Cypress, Playwright, Selenium.

---

## 2. Test-Driven Development (TDD)

Phương pháp phát triển phần mềm dựa trên việc viết test trước khi viết code.

### 2.1. Quy trình Red-Green-Refactor
1.  **Red:** Viết một test case cho tính năng mới -> Chạy test -> **Thất bại** (vì chưa có code).
2.  **Green:** Viết code đơn giản nhất để test đó **Pass**. Chưa cần quan tâm code đẹp.
3.  **Refactor:** Cải thiện code (clean up, optimize) nhưng vẫn giữ test Pass.

### 2.2. Lợi ích của TDD
*   Code coverage 100% tự nhiên.
*   Thiết kế code tốt hơn (vì phải nghĩ đến interface trước).
*   Giảm fear khi refactor (có test suite bảo vệ).
*   Documentation sống (test case mô tả cách code hoạt động).

### 2.3. Nhược điểm
*   Tốn thời gian ban đầu.
*   Khó áp dụng cho UI phức tạp hoặc prototype nhanh.

---

## 3. Key Concepts & Techniques

### 3.1. Mocks vs Stubs vs Spies
*   **Stub:** Cung cấp câu trả lời giả định cho lời gọi hàm (ví dụ: mock DB return data cứng).
*   **Mock:** Đối tượng giả định có thể kiểm tra xem hàm đã được gọi hay chưa, gọi mấy lần, với tham số gì.
*   **Spy:** Bao bọc hàm thật để theo dõi cách nó được gọi mà không thay đổi hành vi.

### 3.2. Arrange-Act-Assert (AAA Pattern)
Cấu trúc chuẩn cho một test case dễ đọc:
```javascript
test('calculateTotal returns correct sum', () => {
  // Arrange (Chuẩn bị dữ liệu)
  const cart = new Cart();
  cart.addItem({ price: 10, qty: 2 });

  // Act (Thực hiện hành động)
  const total = cart.calculateTotal();

  // Assert (Kiểm tra kết quả)
  expect(total).toBe(20);
});
```

### 3.3. Code Coverage
*   Tỷ lệ % dòng code được thực thi khi chạy test.
*   **Mục tiêu hợp lý:** 80% là tốt. 100% là không cần thiết và tốn kém (luật diminishing returns).
*   **Lưu ý:** Coverage cao không đồng nghĩa với chất lượng test cao (có thể test hời hợt).

---

## 4. Testing Tools Ecosystem

### 4.1. JavaScript/TypeScript
*   **Jest:** Framework toàn diện (Test runner + Assertion + Mocking). Phổ biến nhất.
*   **Vitest:** Nhanh hơn Jest, tương thích tốt với Vite.
*   **React Testing Library:** Test React component tập trung vào hành vi user thay vì implementation details.
*   **Cypress/Playwright:** E2E testing. Playwright đang lên ngôi do hỗ trợ đa browser tốt hơn.

### 4.2. Python
*   **PyTest:** Hiện đại, dễ viết, plugin phong phú. Khuyến khích dùng.
*   **unittest:** Có sẵn trong thư viện chuẩn, cú pháp kiểu Java cũ.

### 4.3. Java
*   **JUnit 5:** Standard industry.
*   **Mockito:** Mocking framework mạnh mẽ.

### 4.4. Backend API Testing
*   **Postman/Newman:** Test thủ công và tự động hóa collection.
*   **Supertest:** Test HTTP endpoints trong Node.js.

---

## ✅ Checklist: Testing & QA

| Kỹ năng | Mức độ | Cách kiểm tra |
| :--- | :--- | :--- |
| Phân biệt Unit/Integration/E2E | ⬜⬜⬜⬜⬜ | Chọn đúng loại test cho tình huống? |
| Viết Unit Test | ⬜⬜⬜⬜⬜ | Test coverage > 80% cho logic chính? |
| Sử dụng Mocks/Stubs | ⬜⬜⬜⬜⬜ | Mock thành công API call/DB trong test? |
| Hiểu TDD | ⬜⬜⬜⬜⬜ | Đã từng thử quy trình Red-Green-Refactor? |
| CI/CD Integration | ⬜⬜⬜⬜⬜ | Test tự động chạy khi push code? |
| Test Frontend Component | ⬜⬜⬜⬜⬜ | Dùng React Testing Library/Cypress? |
| Debug Failed Tests | ⬜⬜⬜⬜⬜ | Đọc log và fix test lỗi nhanh chóng? |

---

## 📚 Tài nguyên học tập

*   **Sách:**
    *   *"The Art of Unit Testing"* - Roy Osherove.
    *   *"Test Driven Development: By Example"* - Kent Beck.
*   **Website:**
    *   [Testing JavaScript](https://testingjavascript.com/) (Kent C. Dodds).
    *   Docs chính chủ của Jest, PyTest, Cypress.
*   **Thực hành:**
    *   Viết unit test cho một hàm utility cũ của bạn.
    *   Setup CI pipeline chạy test tự động trên GitHub Actions.
    *   Thử viết một tính năng nhỏ theo quy trình TDD hoàn chỉnh.

---
*Tiếp theo: Stage 3 - Advanced Engineering*
