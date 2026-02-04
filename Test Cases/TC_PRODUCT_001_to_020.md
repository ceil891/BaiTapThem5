# TEST CASES - PRODUCT & CART MODULE

## TC_PRODUCT_001 - Tìm kiếm sản phẩm với từ khóa hợp lệ
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_PRODUCT_001 |
| **Tiêu đề (Title)** | Tìm kiếm sản phẩm với từ khóa tồn tại |
| **Điều kiện trước (Precondition)** | Có ít nhất 5 sản phẩm trong hệ thống |
| **Các bước (Steps)** | 1. Truy cập trang chủ<br>2. Nhập từ khóa "laptop" vào ô tìm kiếm<br>3. Click nút "Tìm kiếm" |
| **Kết quả mong đợi (Expected Result)** | Hiển thị danh sách sản phẩm chứa từ "laptop" trong tên hoặc mô tả |
| **Độ ưu tiên (Priority)** | High |
| **Loại test (Type)** | Positive |

## TC_PRODUCT_002 - Tìm kiếm sản phẩm không tồn tại
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_PRODUCT_002 |
| **Tiêu đề (Title)** | Tìm kiếm sản phẩm với từ khóa không tồn tại |
| **Điều kiện trước (Precondition)** | Hệ thống có dữ liệu sản phẩm |
| **Các bước (Steps)** | 1. Nhập từ khóa "xyz123nonexistent" vào ô tìm kiếm<br>2. Click nút "Tìm kiếm" |
| **Kết quả mong đợi (Expected Result)** | Hiển thị thông báo "Không tìm thấy sản phẩm nào" |
| **Độ ưu tiên (Priority)** | High |
| **Loại test (Type)** | Negative |

## TC_PRODUCT_003 - Tìm kiếm với từ khóa trống
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_PRODUCT_003 |
| **Tiêu đề (Title)** | Tìm kiếm với ô tìm kiếm để trống |
| **Điều kiện trước (Precondition)** | Trang chủ đang hiển thị |
| **Các bước (Steps)** | 1. Để trống ô tìm kiếm<br>2. Click nút "Tìm kiếm" |
| **Kết quả mong đợi (Expected Result)** | Hiển thị tất cả sản phẩm hoặc thông báo "Vui lòng nhập từ khóa tìm kiếm" |
| **Độ ưu tiên (Priority)** | Medium |
| **Loại test (Type)** | Boundary |

## TC_PRODUCT_004 - Lọc sản phẩm theo giá thấp đến cao
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_PRODUCT_004 |
| **Tiêu đề (Title)** | Lọc sản phẩm theo giá từ thấp đến cao |
| **Điều kiện trước (Precondition)** | Có ít nhất 3 sản phẩm với giá khác nhau |
| **Các bước (Steps)** | 1. Truy cập trang danh sách sản phẩm<br>2. Chọn bộ lọc "Giá: Thấp đến Cao"<br>3. Xem kết quả |
| **Kết quả mong đợi (Expected Result)** | Sản phẩm được sắp xếp theo giá tăng dần |
| **Độ ưu tiên (Priority)** | Medium |
| **Loại test (Type)** | Positive |

## TC_PRODUCT_005 - Lọc sản phẩm theo giá cao đến thấp
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_PRODUCT_005 |
| **Tiêu đề (Title)** | Lọc sản phẩm theo giá từ cao đến thấp |
| **Điều kiện trước (Precondition)** | Có ít nhất 3 sản phẩm với giá khác nhau |
| **Các bước (Steps)** | 1. Truy cập trang danh sách sản phẩm<br>2. Chọn bộ lọc "Giá: Cao đến Thấp"<br>3. Xem kết quả |
| **Kết quả mong đợi (Expected Result)** | Sản phẩm được sắp xếp theo giá giảm dần |
| **Độ ưu tiên (Priority)** | Medium |
| **Loại test (Type)** | Positive |

## TC_PRODUCT_006 - Lọc sản phẩm theo danh mục
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_PRODUCT_006 |
| **Tiêu đề (Title)** | Lọc sản phẩm theo danh mục cụ thể |
| **Điều kiện trước (Precondition)** | Có ít nhất 2 danh mục với sản phẩm |
| **Các bước (Steps)** | 1. Truy cập trang danh sách sản phẩm<br>2. Chọn danh mục "Điện thoại"<br>3. Xem kết quả |
| **Kết quả mong đợi (Expected Result)** | Chỉ hiển thị sản phẩm thuộc danh mục "Điện thoại" |
| **Độ ưu tiên (Priority)** | Medium |
| **Loại test (Type)** | Positive |

## TC_PRODUCT_007 - Xem chi tiết sản phẩm
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_PRODUCT_007 |
| **Tiêu đề (Title)** | Xem thông tin chi tiết của sản phẩm |
| **Điều kiện trước (Precondition)** | Có ít nhất 1 sản phẩm trong hệ thống |
| **Các bước (Steps)** | 1. Truy cập trang danh sách sản phẩm<br>2. Click vào tên hoặc hình ảnh của sản phẩm đầu tiên<br>3. Xem trang chi tiết |
| **Kết quả mong đợi (Expected Result)** | Hiển thị đầy đủ thông tin: tên, giá, mô tả, hình ảnh, đánh giá |
| **Độ ưu tiên (Priority)** | High |
| **Loại test (Type)** | Positive |

## TC_PRODUCT_008 - Thêm sản phẩm vào giỏ hàng lần đầu
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_PRODUCT_008 |
| **Tiêu đề (Title)** | Thêm sản phẩm vào giỏ hàng khi giỏ trống |
| **Điều kiện trước (Precondition)** | Người dùng đã đăng nhập, giỏ hàng trống |
| **Các bước (Steps)** | 1. Truy cập trang chi tiết sản phẩm<br>2. Click nút "Thêm vào giỏ hàng"<br>3. Xem icon giỏ hàng |
| **Kết quả mong đợi (Expected Result)** | Sản phẩm được thêm thành công, icon giỏ hàng hiển thị số lượng "1" |
| **Độ ưu tiên (Priority)** | High |
| **Loại test (Type)** | Positive |

## TC_PRODUCT_009 - Thêm sản phẩm đã có trong giỏ
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_PRODUCT_009 |
| **Tiêu đề (Title)** | Thêm sản phẩm đã tồn tại trong giỏ hàng |
| **Điều kiện trước (Precondition)** | Sản phẩm A đã có 1 cái trong giỏ |
| **Các bước (Steps)** | 1. Truy cập trang chi tiết sản phẩm A<br>2. Click nút "Thêm vào giỏ hàng"<br>3. Xem giỏ hàng |
| **Kết quả mong đợi (Expected Result)** | Số lượng sản phẩm A tăng lên 2 |
| **Độ ưu tiên (Priority)** | High |
| **Loại test (Type)** | Positive |

## TC_PRODUCT_010 - Thêm sản phẩm không có sẵn
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_PRODUCT_010 |
| **Tiêu đề (Title)** | Thêm sản phẩm hết hàng vào giỏ |
| **Điều kiện trước (Precondition)** | Sản phẩm có trạng thái "Hết hàng" |
| **Các bước (Steps)** | 1. Truy cập trang chi tiết sản phẩm hết hàng<br>2. Click nút "Thêm vào giỏ hàng" |
| **Kết quả mong đợi (Expected Result)** | Hiển thị thông báo "Sản phẩm tạm thời hết hàng" |
| **Độ ưu tiên (Priority)** | High |
| **Loại test (Type)** | Negative |

## TC_PRODUCT_011 - Cập nhật số lượng trong giỏ hàng
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_PRODUCT_011 |
| **Tiêu đề (Title)** | Thay đổi số lượng sản phẩm trong giỏ hàng |
| **Điều kiện trước (Precondition)** | Có ít nhất 1 sản phẩm trong giỏ |
| **Các bước (Steps)** | 1. Truy cập trang giỏ hàng<br>2. Thay đổi số lượng từ 1 thành 3<br>3. Click nút "Cập nhật" |
| **Kết quả mong đợi (Expected Result)** | Số lượng cập nhật thành 3, tổng tiền được tính lại chính xác |
| **Độ ưu tiên (Priority)** | High |
| **Loại test (Type)** | Positive |

## TC_PRODUCT_012 - Cập nhật số lượng bằng 0
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_PRODUCT_012 |
| **Tiêu đề (Title)** | Cập nhật số lượng sản phẩm thành 0 |
| **Điều kiện trước (Precondition)** | Có ít nhất 1 sản phẩm trong giỏ |
| **Các bước (Steps)** | 1. Truy cập trang giỏ hàng<br>2. Thay đổi số lượng thành 0<br>3. Click nút "Cập nhật" |
| **Kết quả mong đợi (Expected Result)** | Sản phẩm bị xóa khỏi giỏ hàng |
| **Độ ưu tiên (Priority)** | Medium |
| **Loại test (Type)** | Boundary |

## TC_PRODUCT_013 - Cập nhật số lượng vượt quá tồn kho
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_PRODUCT_013 |
| **Tiêu đề (Title)** | Cập nhật số lượng vượt quá số lượng tồn kho |
| **Điều kiện trước (Precondition)** | Sản phẩm có tồn kho là 5 cái |
| **Các bước (Steps)** | 1. Truy cập trang giỏ hàng<br>2. Thay đổi số lượng thành 10<br>3. Click nút "Cập nhật" |
| **Kết quả mong đợi (Expected Result)** | Hiển thị thông báo lỗi "Số lượng vượt quá tồn kho hiện có" |
| **Độ ưu tiên (Priority)** | Medium |
| **Loại test (Type)** | Boundary |

## TC_PRODUCT_014 - Xóa sản phẩm khỏi giỏ hàng
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_PRODUCT_014 |
| **Tiêu đề (Title)** | Xóa một sản phẩm khỏi giỏ hàng |
| **Điều kiện trước (Precondition)** | Có ít nhất 2 sản phẩm trong giỏ |
| **Các bước (Steps)** | 1. Truy cập trang giỏ hàng<br>2. Click nút "Xóa" của sản phẩm đầu tiên<br>3. Xác nhận xóa |
| **Kết quả mong đợi (Expected Result)** | Sản phẩm bị xóa khỏi giỏ, tổng tiền được cập nhật |
| **Độ ưu tiên (Priority)** | High |
| **Loại test (Type)** | Positive |

## TC_PRODUCT_015 - Xóa tất cả sản phẩm khỏi giỏ
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_PRODUCT_015 |
| **Tiêu đề (Title)** | Xóa tất cả sản phẩm khỏi giỏ hàng |
| **Điều kiện trước (Precondition)** | Có ít nhất 1 sản phẩm trong giỏ |
| **Các bước (Steps)** | 1. Truy cập trang giỏ hàng<br>2. Click nút "Xóa tất cả"<br>3. Xác nhận xóa |
| **Kết quả mong đợi (Expected Result)** | Giỏ hàng trống, hiển thị thông báo "Giỏ hàng của bạn đang trống" |
| **Độ ưu tiên (Priority)** | Medium |
| **Loại test (Type)** | Positive |

## TC_PRODUCT_016 - Xem giỏ hàng trống
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_PRODUCT_016 |
| **Tiêu đề (Title)** | Xem giỏ hàng khi không có sản phẩm |
| **Điều kiện trước (Precondition)** | Giỏ hàng trống |
| **Các bước (Steps)** | 1. Click icon giỏ hàng<br>2. Xem nội dung giỏ hàng |
| **Kết quả mong đợi (Expected Result)** | Hiển thị trang giỏ hàng trống với lời mời mua hàng |
| **Độ ưu tiên (Priority)** | Low |
| **Loại test (Type)** | Positive |

## TC_PRODUCT_017 - Thêm sản phẩm khi chưa đăng nhập
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_PRODUCT_017 |
| **Tiêu đề (Title)** | Thêm sản phẩm vào giỏ khi chưa đăng nhập |
| **Điều kiện trước (Precondition)** | Người dùng chưa đăng nhập |
| **Các bước (Steps)** | 1. Truy cập trang chi tiết sản phẩm<br>2. Click nút "Thêm vào giỏ hàng" |
| **Kết quả mong đợi (Expected Result)** | Chuyển hướng đến trang đăng nhập hoặc hiển thị popup đăng nhập |
| **Độ ưu tiên (Priority)** | Medium |
| **Loại test (Type)** | Negative |

## TC_PRODUCT_018 - Tính tổng tiền giỏ hàng
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_PRODUCT_018 |
| **Tiêu đề (Title)** | Kiểm tra tính toán tổng tiền giỏ hàng |
| **Điều kiện trước (Precondition)** | Có 2 sản phẩm với giá 100.000đ và 200.000đ |
| **Các bước (Steps)** | 1. Thêm sản phẩm A (100.000đ) và B (200.000đ) vào giỏ<br>2. Xem tổng tiền |
| **Kết quả mong đợi (Expected Result)** | Tổng tiền hiển thị chính xác là 300.000đ |
| **Độ ưu tiên (Priority)** | High |
| **Loại test (Type)** | Positive |

## TC_PRODUCT_019 - Áp dụng mã giảm giá
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_PRODUCT_019 |
| **Tiêu đề (Title)** | Áp dụng mã giảm giá hợp lệ |
| **Điều kiện trước (Precondition)** | Có mã giảm giá 10% còn hạn sử dụng |
| **Các bước (Steps)** | 1. Thêm sản phẩm vào giỏ (giá 200.000đ)<br>2. Nhập mã giảm giá "SALE10"<br>3. Click "Áp dụng" |
| **Kết quả mong đợi (Expected Result)** | Giảm 20.000đ, tổng tiền thành 180.000đ |
| **Độ ưu tiên (Priority)** | Medium |
| **Loại test (Type)** | Positive |

## TC_PRODUCT_020 - Áp dụng mã giảm giá không hợp lệ
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_PRODUCT_020 |
| **Tiêu đề (Title)** | Áp dụng mã giảm giá không tồn tại |
| **Điều kiện trước (Precondition)** | Có sản phẩm trong giỏ hàng |
| **Các bước (Steps)** | 1. Nhập mã giảm giá "INVALID123"<br>2. Click "Áp dụng" |
| **Kết quả mong đợi (Expected Result)** | Hiển thị thông báo "Mã giảm giá không hợp lệ" |
| **Độ ưu tiên (Priority)** | Medium |
| **Loại test (Type)** | Negative |