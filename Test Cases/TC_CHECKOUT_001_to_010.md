# TEST CASES - CHECKOUT MODULE

## TC_CHECKOUT_001 - Thanh toán với địa chỉ giao hàng đầy đủ
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_CHECKOUT_001 |
| **Tiêu đề (Title)** | Đặt hàng với thông tin giao hàng đầy đủ |
| **Điều kiện trước (Precondition)** | Có sản phẩm trong giỏ hàng, đã đăng nhập |
| **Các bước (Steps)** | 1. Truy cập trang thanh toán<br>2. Nhập đầy đủ thông tin giao hàng (tên, số điện thoại, địa chỉ)<br>3. Chọn phương thức thanh toán COD<br>4. Click "Đặt hàng" |
| **Kết quả mong đợi (Expected Result)** | Đặt hàng thành công, hiển thị mã đơn hàng và thông tin đơn hàng |
| **Độ ưu tiên (Priority)** | High |
| **Loại test (Type)** | Positive |

## TC_CHECKOUT_002 - Thanh toán thiếu địa chỉ giao hàng
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_CHECKOUT_002 |
| **Tiêu đề (Title)** | Đặt hàng với địa chỉ giao hàng để trống |
| **Điều kiện trước (Precondition)** | Có sản phẩm trong giỏ hàng |
| **Các bước (Steps)** | 1. Truy cập trang thanh toán<br>2. Để trống trường địa chỉ<br>3. Nhập đầy đủ các trường khác<br>4. Click "Đặt hàng" |
| **Kết quả mong đợi (Expected Result)** | Đặt hàng thất bại, hiển thị thông báo "Vui lòng nhập địa chỉ giao hàng" |
| **Độ ưu tiên (Priority)** | High |
| **Loại test (Type)** | Negative |

## TC_CHECKOUT_003 - Thanh toán thiếu số điện thoại
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_CHECKOUT_003 |
| **Tiêu đề (Title)** | Đặt hàng với số điện thoại để trống |
| **Điều kiện trước (Precondition)** | Có sản phẩm trong giỏ hàng |
| **Các bước (Steps)** | 1. Truy cập trang thanh toán<br>2. Để trống trường số điện thoại<br>3. Nhập đầy đủ các trường khác<br>4. Click "Đặt hàng" |
| **Kết quả mong đợi (Expected Result)** | Đặt hàng thất bại, hiển thị thông báo "Vui lòng nhập số điện thoại" |
| **Độ ưu tiên (Priority)** | High |
| **Loại test (Type)** | Negative |

## TC_CHECKOUT_004 - Thanh toán với số điện thoại sai định dạng
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_CHECKOUT_004 |
| **Tiêu đề (Title)** | Đặt hàng với số điện thoại không đúng định dạng |
| **Điều kiện trước (Precondition)** | Có sản phẩm trong giỏ hàng |
| **Các bước (Steps)** | 1. Nhập số điện thoại: "abc123"<br>2. Nhập đầy đủ các trường khác<br>3. Click "Đặt hàng" |
| **Kết quả mong đợi (Expected Result)** | Đặt hàng thất bại, hiển thị thông báo "Số điện thoại không đúng định dạng" |
| **Độ ưu tiên (Priority)** | Medium |
| **Loại test (Type)** | Negative |

## TC_CHECKOUT_005 - Chọn phương thức thanh toán COD
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_CHECKOUT_005 |
| **Tiêu đề (Title)** | Chọn thanh toán khi nhận hàng (COD) |
| **Điều kiện trước (Precondition)** | Có sản phẩm trong giỏ hàng |
| **Các bước (Steps)** | 1. Truy cập trang thanh toán<br>2. Chọn phương thức "Thanh toán khi nhận hàng"<br>3. Nhập thông tin giao hàng<br>4. Click "Đặt hàng" |
| **Kết quả mong đợi (Expected Result)** | Đặt hàng thành công với phương thức COD |
| **Độ ưu tiên (Priority)** | High |
| **Loại test (Type)** | Positive |

## TC_CHECKOUT_006 - Chọn phương thức thanh toán Visa
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_CHECKOUT_006 |
| **Tiêu đề (Title)** | Chọn thanh toán bằng thẻ Visa |
| **Điều kiện trước (Precondition)** | Có sản phẩm trong giỏ hàng, Visa payment được enable |
| **Các bước (Steps)** | 1. Chọn phương thức "Thanh toán bằng thẻ Visa"<br>2. Nhập thông tin thẻ giả lập (số thẻ, ngày hết hạn, CVV)<br>3. Click "Đặt hàng" |
| **Kết quả mong đợi (Expected Result)** | Đặt hàng thành công với phương thức Visa |
| **Độ ưu tiên (Priority)** | High |
| **Loại test (Type)** | Positive |

## TC_CHECKOUT_007 - Thanh toán với Visa không hợp lệ
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_CHECKOUT_007 |
| **Tiêu đề (Title)** | Thanh toán với thông tin thẻ Visa sai |
| **Điều kiện trước (Precondition)** | Có sản phẩm trong giỏ hàng |
| **Các bước (Steps)** | 1. Chọn phương thức Visa<br>2. Nhập số thẻ không hợp lệ: "1234 5678 9012 3456"<br>3. Nhập ngày hết hạn quá khứ<br>4. Click "Đặt hàng" |
| **Kết quả mong đợi (Expected Result)** | Thanh toán thất bại, hiển thị thông báo lỗi thẻ |
| **Độ ưu tiên (Priority)** | Medium |
| **Loại test (Type)** | Negative |

## TC_CHECKOUT_008 - Xem lịch sử đơn hàng
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_CHECKOUT_008 |
| **Tiêu đề (Title)** | Xem danh sách đơn hàng đã đặt |
| **Điều kiện trước (Precondition)** | Có ít nhất 1 đơn hàng đã đặt thành công |
| **Các bước (Steps)** | 1. Đăng nhập vào tài khoản<br>2. Truy cập trang "Đơn hàng của tôi"<br>3. Xem danh sách đơn hàng |
| **Kết quả mong đợi (Expected Result)** | Hiển thị danh sách đơn hàng với thông tin: mã đơn, ngày đặt, trạng thái, tổng tiền |
| **Độ ưu tiên (Priority)** | Medium |
| **Loại test (Type)** | Positive |

## TC_CHECKOUT_009 - Xem chi tiết đơn hàng
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_CHECKOUT_009 |
| **Tiêu đề (Title)** | Xem chi tiết thông tin đơn hàng |
| **Điều kiện trước (Precondition)** | Có đơn hàng đã đặt |
| **Các bước (Steps)** | 1. Truy cập trang "Đơn hàng của tôi"<br>2. Click vào mã đơn hàng<br>3. Xem chi tiết |
| **Kết quả mong đợi (Expected Result)** | Hiển thị đầy đủ thông tin: sản phẩm, số lượng, giá, địa chỉ giao hàng, phương thức thanh toán |
| **Độ ưu tiên (Priority)** | Medium |
| **Loại test (Type)** | Positive |

## TC_CHECKOUT_010 - Đặt hàng với giỏ trống
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_CHECKOUT_010 |
| **Tiêu đề (Title)** | Thử đặt hàng khi giỏ hàng trống |
| **Điều kiện trước (Precondition)** | Giỏ hàng không có sản phẩm nào |
| **Các bước (Steps)** | 1. Truy cập trang thanh toán trực tiếp<br>2. Nhập thông tin giao hàng<br>3. Click "Đặt hàng" |
| **Kết quả mong đợi (Expected Result)** | Chuyển hướng về trang chủ hoặc hiển thị thông báo "Giỏ hàng trống" |
| **Độ ưu tiên (Priority)** | Low |
| **Loại test (Type)** | Negative |