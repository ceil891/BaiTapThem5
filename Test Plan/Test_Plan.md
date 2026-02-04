# KẾ HOẠCH KIỂM THỬ (TEST PLAN)

## 1. GIỚI THIỆU (INTRODUCTION)

### 1.1 Mục đích
Kế hoạch kiểm thử này được lập cho hệ thống website bán hàng online (E-commerce) với mục đích đảm bảo chất lượng sản phẩm trước khi đưa vào sử dụng. Kế hoạch này sẽ hướng dẫn toàn bộ quá trình kiểm thử thủ công cho các module chính của hệ thống.

### 1.2 Phạm vi dự án
Hệ thống E-commerce bao gồm các chức năng chính:
- Xác thực người dùng (Authentication)
- Quản lý sản phẩm và giỏ hàng (Product & Cart)
- Quy trình thanh toán (Checkout)

### 1.3 Tài liệu tham khảo
- Tài liệu yêu cầu hệ thống (Requirements)
- Thiết kế giao diện người dùng (UI/UX Design)
- Cấu trúc cơ sở dữ liệu

## 2. PHẠM VI KIỂM THỬ (SCOPE)

### 2.1 Trong phạm vi (In-scope)
- **Chức năng**: Đăng ký, đăng nhập, quên mật khẩu, tìm kiếm sản phẩm, lọc sản phẩm, xem chi tiết sản phẩm, quản lý giỏ hàng, thanh toán, xem lịch sử đơn hàng
- **Giao diện**: Kiểm thử cơ bản các thành phần UI (buttons, forms, navigation)
- **Tương thích**: Trình duyệt Chrome trên Windows
- **Loại kiểm thử**: Functional testing, UI testing, Regression testing

### 2.2 Ngoài phạm vi (Out-of-scope)
- **Performance testing**: Load testing, stress testing, performance optimization
- **Security testing**: Advanced security vulnerabilities (SQL injection, XSS, etc.)
- **Automation testing**: Selenium, API testing
- **Cross-browser testing**: Firefox, Safari, Edge
- **Mobile testing**: Responsive design trên mobile devices
- **Integration testing**: Third-party integrations

## 3. PHƯƠNG PHÁP KIỂM THỬ (TEST APPROACH)

### 3.1 Chiến lược kiểm thử
- **Functional Testing**: Kiểm thử các chức năng chính theo yêu cầu
- **UI Testing**: Kiểm thử giao diện cơ bản (layout, navigation, forms)
- **Regression Testing**: Smoke testing sau mỗi thay đổi lớn

### 3.2 Kỹ thuật thiết kế test case
- **Equivalence Partitioning**: Chia dữ liệu thành các lớp tương đương
- **Boundary Value Analysis**: Kiểm thử các giá trị biên
- **Decision Table**: Kiểm thử logic nghiệp vụ phức tạp
- **State Transition**: Kiểm thử các trạng thái của hệ thống

### 3.3 Tiêu chí đánh giá chất lượng
- Tỷ lệ pass test case >= 95%
- Không có bug Critical/Major còn tồn đọng
- Coverage yêu cầu >= 90%
- Thời gian thực thi test trong phạm vi dự kiến

## 4. MÔI TRƯỜNG KIỂM THỬ (TEST ENVIRONMENT)

### 4.1 Phần cứng
- CPU: Intel Core i5 hoặc tương đương
- RAM: 8GB trở lên
- Storage: 256GB SSD

### 4.2 Phần mềm
- **Hệ điều hành**: Windows 10/11
- **Trình duyệt**: Google Chrome version 120+
- **Công cụ ghi nhận**: Excel/Google Sheets, Markdown
- **Công cụ capture**: Snipping Tool, Lightshot

### 4.3 Dữ liệu test
- Tài khoản test: 5 tài khoản với vai trò khác nhau
- Sản phẩm test: 10 sản phẩm mẫu với các danh mục
- Địa chỉ test: 3 địa chỉ giao hàng mẫu
- Phương thức thanh toán: COD và Visa giả lập

## 5. ĐIỀU KIỆN VÀO / RA (ENTRY / EXIT CRITERIA)

### 5.1 Điều kiện vào (Entry Criteria)
- Tài liệu yêu cầu đã được phê duyệt
- Môi trường test đã được setup hoàn chỉnh
- Build ổn định có thể deploy
- Test cases đã được review và phê duyệt
- Tester đã được đào tạo về hệ thống

### 5.2 Điều kiện ra (Exit Criteria)
- Tất cả test case ưu tiên High đã pass
- Không còn bug Critical
- Coverage yêu cầu >= 90%
- Test Report và Test Metrics đã hoàn thành
- Stakeholder đã review và chấp nhận

## 6. RỦI RO & BIỆN PHÁP GIẢM THIỂU (RISKS & MITIGATION)

### 6.1 Các rủi ro chính
| Rủi ro | Xác suất | Tác động | Biện pháp giảm thiểu |
|--------|----------|----------|---------------------|
| Thiếu thời gian kiểm thử | High | High | Lập kế hoạch chi tiết, ưu tiên test case quan trọng |
| Thiếu tài nguyên tester | Medium | High | Đào tạo thêm tester, phân công rõ ràng |
| Thay đổi yêu cầu muộn | Medium | Medium | Thiết lập quy trình change control |
| Môi trường test không ổn định | High | Medium | Setup môi trường test riêng biệt, backup data |
| Bug phát hiện muộn | Medium | High | Thực hiện regression testing thường xuyên |

### 6.2 Rủi ro về chất lượng
- **Rủi ro kỹ thuật**: API không ổn định, database connection issues
- **Rủi ro nghiệp vụ**: Logic thanh toán phức tạp, validation rules
- **Rủi ro giao diện**: Responsive design, accessibility

## 7. VAI TRÒ & TRẠCH NHIỆM (ROLES & RESPONSIBILITIES)

### 7.1 Test Manager
- Phê duyệt Test Plan
- Giám sát tiến độ kiểm thử
- Báo cáo cho stakeholder
- Quyết định release

### 7.2 Test Lead
- Phân công công việc cho tester
- Review test cases và bug reports
- Điều phối với development team
- Quản lý test execution

### 7.3 Tester
- Thiết kế và thực thi test cases
- Ghi nhận và report bugs
- Thực hiện regression testing
- Cập nhật test metrics

### 7.4 Developer
- Fix bugs được report
- Hỗ trợ tester khi cần
- Review test results
- Tham gia regression testing

## 8. LỊCH TRÌNH KIỂM THỬ (TEST SCHEDULE)

### 8.1 Phase 1: Planning (Ngày 1-2)
- Phân tích yêu cầu
- Thiết kế Test Plan
- Setup môi trường test
- Training cho team

### 8.2 Phase 2: Test Design (Ngày 3-5)
- Viết Test Cases
- Review và phê duyệt Test Cases
- Tạo RTM matrix
- Chuẩn bị test data

### 8.3 Phase 3: Test Execution (Ngày 6-12)
- Thực thi test cases theo module
- Ghi nhận bugs
- Regression testing
- Daily status report

### 8.4 Phase 4: Test Closure (Ngày 13-14)
- Tạo Test Report
- Tính toán Test Metrics
- Review final results
- Release decision

### 8.5 Timeline tổng quan
```
Ngày 1-2: Planning
Ngày 3-5: Design
Ngày 6-12: Execution
Ngày 13-14: Closure
```
**Tổng thời gian**: 14 ngày
**Tổng effort**: 280 man-hours (20 hours/ngày x 14 ngày)

## 9. CÁC PHỤ LỤC (APPENDICES)

### 9.1 Danh sách Test Cases
Chi tiết trong folder Test Cases

### 9.2 Ma trận RTM
Chi tiết trong folder RTM

### 9.3 Báo cáo Bugs
Chi tiết trong folder Bug Reports

---

**Người lập kế hoạch**: [Tên Tester]  
**Ngày lập**: [Ngày tháng năm]  
**Người phê duyệt**: [Tên Test Manager]  
**Ngày phê duyệt**: [Ngày tháng năm]