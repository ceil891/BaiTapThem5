# BÁO CÁO LỖI (BUG REPORTS)

## Danh sách Bug Reports

### BUG_AUTH_001 - Critical
| Trường | Nội dung |
|--------|---------|
| **Bug ID** | BUG_AUTH_001 |
| **Tóm tắt (Summary)** | Đăng ký thành công nhưng không gửi email xác nhận |
| **Các bước tái hiện (Steps to Reproduce)** | 1. Truy cập trang đăng ký<br>2. Nhập thông tin hợp lệ: email test@example.com, password Password123<br>3. Click "Đăng ký"<br>4. Kiểm tra email |
| **Kết quả mong đợi (Expected)** | Nhận được email xác nhận đăng ký thành công |
| **Kết quả thực tế (Actual)** | Không nhận được email xác nhận nào |
| **Mức độ nghiêm trọng (Severity)** | Critical |
| **Độ ưu tiên (Priority)** | High |
| **Môi trường (Environment)** | Chrome 120, Windows 11 |

### BUG_AUTH_002 - Critical
| Trường | Nội dung |
|--------|---------|
| **Bug ID** | BUG_AUTH_002 |
| **Tóm tắt (Summary)** | Session không bị xóa sau khi đăng xuất |
| **Các bước tái hiện (Steps to Reproduce)** | 1. Đăng nhập thành công<br>2. Click "Đăng xuất"<br>3. Thử truy cập lại trang cần authentication<br>4. Nhấn nút Back của browser |
| **Kết quả mong đợi (Expected)** | Bị chuyển hướng về trang đăng nhập |
| **Kết quả thực tế (Actual)** | Vẫn có thể truy cập được các trang yêu cầu đăng nhập |
| **Mức độ nghiêm trọng (Severity)** | Critical |
| **Độ ưu tiên (Priority)** | High |
| **Môi trường (Environment)** | Chrome 120, Windows 11 |

### BUG_CART_003 - Major
| Trường | Nội dung |
|--------|---------|
| **Bug ID** | BUG_CART_003 |
| **Tóm tắt (Summary)** | Tổng tiền giỏ hàng tính sai khi có mã giảm giá |
| **Các bước tái hiện (Steps to Reproduce)** | 1. Thêm sản phẩm giá 200.000đ vào giỏ<br>2. Áp dụng mã giảm giá 10% "SALE10"<br>3. Kiểm tra tổng tiền |
| **Kết quả mong đợi (Expected)** | Tổng tiền = 180.000đ (200.000 - 10%) |
| **Kết quả thực tế (Actual)** | Tổng tiền hiển thị 190.000đ (chỉ giảm 5%) |
| **Mức độ nghiêm trọng (Severity)** | Major |
| **Độ ưu tiên (Priority)** | High |
| **Môi trường (Environment)** | Chrome 120, Windows 11 |

### BUG_PRODUCT_004 - Major
| Trường | Nội dung |
|--------|---------|
| **Bug ID** | BUG_PRODUCT_004 |
| **Tóm tắt (Summary)** | Lọc theo danh mục không hoạt động |
| **Các bước tái hiện (Steps to Reproduce)** | 1. Truy cập trang sản phẩm<br>2. Chọn danh mục "Điện thoại"<br>3. Xem kết quả hiển thị |
| **Kết quả mong đợi (Expected)** | Chỉ hiển thị sản phẩm điện thoại |
| **Kết quả thực tế (Actual)** | Hiển thị tất cả sản phẩm, không lọc theo danh mục |
| **Mức độ nghiêm trọng (Severity)** | Major |
| **Độ ưu tiên (Priority)** | Medium |
| **Môi trường (Environment)** | Chrome 120, Windows 11 |

### BUG_CHECKOUT_005 - Major
| Trường | Nội dung |
|--------|---------|
| **Bug ID** | BUG_CHECKOUT_005 |
| **Tóm tắt (Summary)** | Thanh toán COD không lưu địa chỉ giao hàng |
| **Các bước tái hiện (Steps to Reproduce)** | 1. Thêm sản phẩm vào giỏ<br>2. Thanh toán với COD, nhập địa chỉ "123 Đường ABC"<br>3. Đặt hàng thành công<br>4. Kiểm tra chi tiết đơn hàng |
| **Kết quả mong đợi (Expected)** | Địa chỉ giao hàng hiển thị "123 Đường ABC" |
| **Kết quả thực tế (Actual)** | Địa chỉ giao hàng để trống |
| **Mức độ nghiêm trọng (Severity)** | Major |
| **Độ ưu tiên (Priority)** | High |
| **Môi trường (Environment)** | Chrome 120, Windows 11 |

### BUG_PRODUCT_006 - Major
| Trường | Nội dung |
|--------|---------|
| **Bug ID** | BUG_PRODUCT_006 |
| **Tóm tắt (Summary)** | Không thể thêm sản phẩm hết hàng vào giỏ |
| **Các bước tái hiện (Steps to Reproduce)** | 1. Tìm sản phẩm có trạng thái "Hết hàng"<br>2. Click "Thêm vào giỏ hàng" |
| **Kết quả mong đợi (Expected)** | Hiển thị thông báo "Sản phẩm tạm thời hết hàng" |
| **Kết quả thực tế (Actual)** | Sản phẩm vẫn được thêm vào giỏ hàng |
| **Mức độ nghiêm trọng (Severity)** | Major |
| **Độ ưu tiên (Priority)** | Medium |
| **Môi trường (Environment)** | Chrome 120, Windows 11 |

### BUG_AUTH_007 - Minor
| Trường | Nội dung |
|--------|---------|
| **Bug ID** | BUG_AUTH_007 |
| **Tóm tắt (Summary)** | Thông báo lỗi email không rõ ràng |
| **Các bước tái hiện (Steps to Reproduce)** | 1. Truy cập trang đăng ký<br>2. Nhập email: "invalid-email"<br>3. Click "Đăng ký" |
| **Kết quả mong đợi (Expected)** | Thông báo: "Email không đúng định dạng. Ví dụ: user@example.com" |
| **Kết quả thực tế (Actual)** | Thông báo: "Email sai" |
| **Mức độ nghiêm trọng (Severity)** | Minor |
| **Độ ưu tiên (Priority)** | Low |
| **Môi trường (Environment)** | Chrome 120, Windows 11 |

### BUG_PRODUCT_008 - Minor
| Trường | Nội dung |
|--------|---------|
| **Bug ID** | BUG_PRODUCT_008 |
| **Tóm tắt (Summary)** | Hình ảnh sản phẩm không hiển thị thumbnail |
| **Các bước tái hiện (Steps to Reproduce)** | 1. Truy cập trang danh sách sản phẩm<br>2. Quan sát các sản phẩm có hình ảnh |
| **Kết quả mong đợi (Expected)** | Hình ảnh thumbnail hiển thị rõ nét |
| **Kết quả thực tế (Actual)** | Hình ảnh bị nén, chất lượng kém |
| **Mức độ nghiêm trọng (Severity)** | Minor |
| **Độ ưu tiên (Priority)** | Low |
| **Môi trường (Environment)** | Chrome 120, Windows 11 |

### BUG_CHECKOUT_009 - Minor
| Trường | Nội dung |
|--------|---------|
| **Bug ID** | BUG_CHECKOUT_009 |
| **Tóm tắt (Summary)** | Button "Đặt hàng" không có loading state |
| **Các bước tái hiện (Steps to Reproduce)** | 1. Nhập thông tin thanh toán đầy đủ<br>2. Click "Đặt hàng" nhanh 2 lần |
| **Kết quả mong đợi (Expected)** | Button disabled và hiển thị loading trong quá trình xử lý |
| **Kết quả thực tế (Actual)** | Có thể click nhiều lần, tạo nhiều đơn hàng trùng |
| **Mức độ nghiêm trọng (Severity)** | Minor |
| **Độ ưu tiên (Priority)** | Low |
| **Môi trường (Environment)** | Chrome 120, Windows 11 |

### BUG_PRODUCT_010 - Minor
| Trường | Nội dung |
|--------|---------|
| **Bug ID** | BUG_PRODUCT_010 |
| **Tóm tắt (Summary)** | Pagination không hoạt động trên mobile |
| **Các bước tái hiện (Steps to Reproduce)** | 1. Truy cập trang sản phẩm trên mobile<br>2. Cuộn đến cuối trang<br>3. Click "Xem thêm sản phẩm" |
| **Kết quả mong đợi (Expected)** | Load thêm sản phẩm |
| **Kết quả thực tế (Actual)** | Button không phản hồi, không load thêm |
| **Mức độ nghiêm trọng (Severity)** | Minor |
| **Độ ưu tiên (Priority)** | Low |
| **Môi trường (Environment)** | Mobile Safari, iOS 16 |

## Thống kê Bugs

### Phân bố theo Severity
- **Critical:** 2 bugs (20%)
- **Major:** 4 bugs (40%)
- **Minor:** 4 bugs (40%)

### Phân bố theo Module
- **Authentication:** 3 bugs (BUG_AUTH_001, BUG_AUTH_002, BUG_AUTH_007)
- **Product:** 4 bugs (BUG_PRODUCT_004, BUG_PRODUCT_006, BUG_PRODUCT_008, BUG_PRODUCT_010)
- **Cart:** 1 bug (BUG_CART_003)
- **Checkout:** 2 bugs (BUG_CHECKOUT_005, BUG_CHECKOUT_009)

### Phân bố theo Status (giả lập)
- **Open:** 6 bugs
- **In Progress:** 2 bugs
- **Fixed:** 2 bugs
- **Closed:** 0 bugs

## Lưu ý
- Tất cả bugs đều có thể tái hiện được với steps chi tiết
- Severity được đánh giá dựa trên tác động đến user experience và business
- Priority được xác định dựa trên frequency và impact