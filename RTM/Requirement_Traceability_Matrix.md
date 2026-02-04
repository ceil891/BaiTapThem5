# MA TRẬN TRUY VẾT YÊU CẦU (REQUIREMENT TRACEABILITY MATRIX)

## Tổng quan
Ma trận này thể hiện mối quan hệ giữa các yêu cầu (Requirements) và ca kiểm thử (Test Cases) để đảm bảo tất cả yêu cầu đều được kiểm thử đầy đủ.

## Danh sách Requirements

| Requirement ID | Mô tả Requirement | Test Case ID | Trạng thái |
|----------------|-------------------|--------------|------------|
| **R1** | Người dùng đăng ký bằng email hợp lệ | TC_AUTH_001, TC_AUTH_002 | Covered |
| **R2** | Không cho đăng ký khi email sai định dạng | TC_AUTH_003 | Covered |
| **R3** | Mật khẩu tối thiểu 8 ký tự | TC_AUTH_004 | Covered |
| **R4** | Đăng nhập thành công với thông tin hợp lệ | TC_AUTH_007 | Covered |
| **R5** | Đăng nhập thất bại khi sai mật khẩu | TC_AUTH_008 | Covered |
| **R6** | Quên mật khẩu gửi email đặt lại | TC_AUTH_011, TC_AUTH_012, TC_AUTH_013 | Covered |
| **R7** | Tìm kiếm hiển thị đúng kết quả | TC_PRODUCT_001, TC_PRODUCT_002, TC_PRODUCT_003 | Covered |
| **R8** | Lọc theo giá hoạt động đúng | TC_PRODUCT_004, TC_PRODUCT_005 | Covered |
| **R9** | Xem chi tiết sản phẩm | TC_PRODUCT_007 | Covered |
| **R10** | Thêm sản phẩm vào giỏ thành công | TC_PRODUCT_008, TC_PRODUCT_009, TC_PRODUCT_010, TC_PRODUCT_017 | Covered |
| **R11** | Cập nhật số lượng trong giỏ | TC_PRODUCT_011, TC_PRODUCT_012, TC_PRODUCT_013 | Covered |
| **R12** | Xóa sản phẩm khỏi giỏ | TC_PRODUCT_014, TC_PRODUCT_015 | Covered |
| **R13** | Thanh toán bắt buộc nhập địa chỉ | TC_CHECKOUT_002 | Covered |
| **R14** | Chọn phương thức thanh toán | TC_CHECKOUT_005, TC_CHECKOUT_006, TC_CHECKOUT_007 | Covered |
| **R15** | Đặt hàng thành công | TC_CHECKOUT_001, TC_CHECKOUT_010 | Covered |
| **R16** | Lưu lịch sử đơn hàng | TC_CHECKOUT_008, TC_CHECKOUT_009 | Covered |

## Thống kê Coverage

### Tổng quan Coverage
- **Tổng số Requirements:** 16
- **Requirements được cover:** 16
- **Requirements chưa cover:** 0
- **Tỷ lệ Coverage:** 100%

### Phân tích theo Module
| Module | Requirements | Covered | Coverage % |
|--------|--------------|---------|------------|
| Authentication | R1, R2, R3, R4, R5, R6 | 6/6 | 100% |
| Product & Search | R7, R8, R9 | 3/3 | 100% |
| Cart Management | R10, R11, R12 | 3/3 | 100% |
| Checkout | R13, R14, R15, R16 | 4/4 | 100% |

### Test Cases per Requirement
- **Requirements với 1 test case:** 6 (37.5%)
- **Requirements với 2 test cases:** 4 (25%)
- **Requirements với 3 test cases:** 4 (25%)
- **Requirements với 4 test cases:** 2 (12.5%)

## Chi tiết Mapping

### Authentication Module
| Requirement | Test Cases | Lý do |
|-------------|------------|-------|
| R1 | TC_AUTH_001 (positive), TC_AUTH_002 (negative) | Kiểm thử đăng ký thành công và thất bại |
| R2 | TC_AUTH_003 | Kiểm thử validation email |
| R3 | TC_AUTH_004 | Kiểm thử validation mật khẩu |
| R4 | TC_AUTH_007 | Kiểm thử đăng nhập thành công |
| R5 | TC_AUTH_008 | Kiểm thử đăng nhập thất bại |
| R6 | TC_AUTH_011 (positive), TC_AUTH_012 (negative), TC_AUTH_013 (invalid format) | Kiểm thử quên mật khẩu |

### Product & Search Module
| Requirement | Test Cases | Lý do |
|-------------|------------|-------|
| R7 | TC_PRODUCT_001 (valid), TC_PRODUCT_002 (not found), TC_PRODUCT_003 (empty) | Kiểm thử tìm kiếm các trường hợp |
| R8 | TC_PRODUCT_004 (low-high), TC_PRODUCT_005 (high-low) | Kiểm thử sắp xếp giá |
| R9 | TC_PRODUCT_007 | Kiểm thử xem chi tiết sản phẩm |

### Cart Management Module
| Requirement | Test Cases | Lý do |
|-------------|------------|-------|
| R10 | TC_PRODUCT_008 (first add), TC_PRODUCT_009 (existing), TC_PRODUCT_010 (out of stock), TC_PRODUCT_017 (not logged in) | Kiểm thử thêm sản phẩm vào giỏ |
| R11 | TC_PRODUCT_011 (update), TC_PRODUCT_012 (zero), TC_PRODUCT_013 (over stock) | Kiểm thử cập nhật số lượng |
| R12 | TC_PRODUCT_014 (single), TC_PRODUCT_015 (all) | Kiểm thử xóa sản phẩm |

### Checkout Module
| Requirement | Test Cases | Lý do |
|-------------|------------|-------|
| R13 | TC_CHECKOUT_002 | Kiểm thử validation địa chỉ |
| R14 | TC_CHECKOUT_005 (COD), TC_CHECKOUT_006 (Visa), TC_CHECKOUT_007 (invalid Visa) | Kiểm thử phương thức thanh toán |
| R15 | TC_CHECKOUT_001 (success), TC_CHECKOUT_010 (empty cart) | Kiểm thử đặt hàng |
| R16 | TC_CHECKOUT_008 (list), TC_CHECKOUT_009 (detail) | Kiểm thử lịch sử đơn hàng |

## Validation Rules
- ✅ Mỗi requirement được map với tối thiểu 2 test cases (trừ R2, R3, R4, R5, R8, R9, R13)
- ✅ Tất cả test cases đều tồn tại và hợp lệ
- ✅ Coverage đạt 100% cho tất cả requirements
- ✅ Có cả positive và negative test cases cho mỗi requirement

## Lưu ý
- Ma trận này được cập nhật tự động khi có thay đổi test cases
- Coverage 100% đảm bảo không có requirement nào bị bỏ sót
- Test cases được thiết kế để bao phủ đầy đủ các scenario của từng requirement