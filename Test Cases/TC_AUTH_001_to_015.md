# TEST CASES - AUTHENTICATION MODULE

## TC_AUTH_001 - Đăng ký với email hợp lệ
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_AUTH_001 |
| **Tiêu đề (Title)** | Đăng ký tài khoản với email hợp lệ |
| **Điều kiện trước (Precondition)** | Người dùng chưa có tài khoản, trang đăng ký đang hiển thị |
| **Các bước (Steps)** | 1. Truy cập trang đăng ký<br>2. Nhập email: test@example.com<br>3. Nhập mật khẩu: Password123<br>4. Nhập xác nhận mật khẩu: Password123<br>5. Click nút "Đăng ký" |
| **Kết quả mong đợi (Expected Result)** | Đăng ký thành công, hiển thị thông báo "Đăng ký thành công" và chuyển hướng đến trang đăng nhập |
| **Độ ưu tiên (Priority)** | High |
| **Loại test (Type)** | Positive |

## TC_AUTH_002 - Đăng ký với email đã tồn tại
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_AUTH_002 |
| **Tiêu đề (Title)** | Đăng ký với email đã tồn tại trong hệ thống |
| **Điều kiện trước (Precondition)** | Email test@example.com đã được đăng ký trước đó |
| **Các bước (Steps)** | 1. Truy cập trang đăng ký<br>2. Nhập email: test@example.com<br>3. Nhập mật khẩu: Password123<br>4. Nhập xác nhận mật khẩu: Password123<br>5. Click nút "Đăng ký" |
| **Kết quả mong đợi (Expected Result)** | Đăng ký thất bại, hiển thị thông báo lỗi "Email đã tồn tại trong hệ thống" |
| **Độ ưu tiên (Priority)** | High |
| **Loại test (Type)** | Negative |

## TC_AUTH_003 - Đăng ký với email sai định dạng
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_AUTH_003 |
| **Tiêu đề (Title)** | Đăng ký với email không đúng định dạng |
| **Điều kiện trước (Precondition)** | Trang đăng ký đang hiển thị |
| **Các bước (Steps)** | 1. Truy cập trang đăng ký<br>2. Nhập email: invalid-email<br>3. Nhập mật khẩu: Password123<br>4. Nhập xác nhận mật khẩu: Password123<br>5. Click nút "Đăng ký" |
| **Kết quả mong đợi (Expected Result)** | Đăng ký thất bại, hiển thị thông báo "Email không đúng định dạng" |
| **Độ ưu tiên (Priority)** | High |
| **Loại test (Type)** | Negative |

## TC_AUTH_004 - Đăng ký với mật khẩu quá ngắn
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_AUTH_004 |
| **Tiêu đề (Title)** | Đăng ký với mật khẩu ít hơn 8 ký tự |
| **Điều kiện trước (Precondition)** | Trang đăng ký đang hiển thị |
| **Các bước (Steps)** | 1. Truy cập trang đăng ký<br>2. Nhập email: test@example.com<br>3. Nhập mật khẩu: 123<br>4. Nhập xác nhận mật khẩu: 123<br>5. Click nút "Đăng ký" |
| **Kết quả mong đợi (Expected Result)** | Đăng ký thất bại, hiển thị thông báo "Mật khẩu phải có ít nhất 8 ký tự" |
| **Độ ưu tiên (Priority)** | High |
| **Loại test (Type)** | Boundary |

## TC_AUTH_005 - Đăng ký với mật khẩu xác nhận không khớp
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_AUTH_005 |
| **Tiêu đề (Title)** | Đăng ký với mật khẩu xác nhận không khớp |
| **Điều kiện trước (Precondition)** | Trang đăng ký đang hiển thị |
| **Các bước (Steps)** | 1. Truy cập trang đăng ký<br>2. Nhập email: test@example.com<br>3. Nhập mật khẩu: Password123<br>4. Nhập xác nhận mật khẩu: Password456<br>5. Click nút "Đăng ký" |
| **Kết quả mong đợi (Expected Result)** | Đăng ký thất bại, hiển thị thông báo "Mật khẩu xác nhận không khớp" |
| **Độ ưu tiên (Priority)** | High |
| **Loại test (Type)** | Negative |

## TC_AUTH_006 - Đăng ký với trường bắt buộc trống
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_AUTH_006 |
| **Tiêu đề (Title)** | Đăng ký với các trường bắt buộc để trống |
| **Điều kiện trước (Precondition)** | Trang đăng ký đang hiển thị |
| **Các bước (Steps)** | 1. Truy cập trang đăng ký<br>2. Để trống tất cả các trường<br>5. Click nút "Đăng ký" |
| **Kết quả mong đợi (Expected Result)** | Đăng ký thất bại, hiển thị thông báo lỗi cho từng trường bắt buộc |
| **Độ ưu tiên (Priority)** | High |
| **Loại test (Type)** | Negative |

## TC_AUTH_007 - Đăng nhập với thông tin hợp lệ
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_AUTH_007 |
| **Tiêu đề (Title)** | Đăng nhập với email và mật khẩu hợp lệ |
| **Điều kiện trước (Precondition)** | Tài khoản test@example.com/Password123 đã tồn tại |
| **Các bước (Steps)** | 1. Truy cập trang đăng nhập<br>2. Nhập email: test@example.com<br>3. Nhập mật khẩu: Password123<br>4. Click nút "Đăng nhập" |
| **Kết quả mong đợi (Expected Result)** | Đăng nhập thành công, chuyển hướng đến trang chủ và hiển thị tên người dùng |
| **Độ ưu tiên (Priority)** | High |
| **Loại test (Type)** | Positive |

## TC_AUTH_008 - Đăng nhập với mật khẩu sai
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_AUTH_008 |
| **Tiêu đề (Title)** | Đăng nhập với mật khẩu không đúng |
| **Điều kiện trước (Precondition)** | Tài khoản test@example.com đã tồn tại |
| **Các bước (Steps)** | 1. Truy cập trang đăng nhập<br>2. Nhập email: test@example.com<br>3. Nhập mật khẩu: WrongPassword<br>4. Click nút "Đăng nhập" |
| **Kết quả mong đợi (Expected Result)** | Đăng nhập thất bại, hiển thị thông báo "Email hoặc mật khẩu không đúng" |
| **Độ ưu tiên (Priority)** | High |
| **Loại test (Type)** | Negative |

## TC_AUTH_009 - Đăng nhập với email không tồn tại
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_AUTH_009 |
| **Tiêu đề (Title)** | Đăng nhập với email không tồn tại trong hệ thống |
| **Điều kiện trước (Precondition)** | Email nonexistent@example.com chưa được đăng ký |
| **Các bước (Steps)** | 1. Truy cập trang đăng nhập<br>2. Nhập email: nonexistent@example.com<br>3. Nhập mật khẩu: Password123<br>4. Click nút "Đăng nhập" |
| **Kết quả mong đợi (Expected Result)** | Đăng nhập thất bại, hiển thị thông báo "Email hoặc mật khẩu không đúng" |
| **Độ ưu tiên (Priority)** | High |
| **Loại test (Type)** | Negative |

## TC_AUTH_010 - Đăng nhập với trường trống
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_AUTH_010 |
| **Tiêu đề (Title)** | Đăng nhập với các trường để trống |
| **Điều kiện trước (Precondition)** | Trang đăng nhập đang hiển thị |
| **Các bước (Steps)** | 1. Truy cập trang đăng nhập<br>2. Để trống trường email<br>3. Để trống trường mật khẩu<br>4. Click nút "Đăng nhập" |
| **Kết quả mong đợi (Expected Result)** | Đăng nhập thất bại, hiển thị thông báo "Vui lòng nhập email và mật khẩu" |
| **Độ ưu tiên (Priority)** | Medium |
| **Loại test (Type)** | Negative |

## TC_AUTH_011 - Quên mật khẩu với email hợp lệ
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_AUTH_011 |
| **Tiêu đề (Title)** | Khôi phục mật khẩu với email hợp lệ |
| **Điều kiện trước (Precondition)** | Tài khoản test@example.com đã tồn tại |
| **Các bước (Steps)** | 1. Truy cập trang quên mật khẩu<br>2. Nhập email: test@example.com<br>3. Click nút "Gửi email khôi phục" |
| **Kết quả mong đợi (Expected Result)** | Hiển thị thông báo "Email khôi phục đã được gửi" và email được gửi đến test@example.com |
| **Độ ưu tiên (Priority)** | Medium |
| **Loại test (Type)** | Positive |

## TC_AUTH_012 - Quên mật khẩu với email không tồn tại
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_AUTH_012 |
| **Tiêu đề (Title)** | Khôi phục mật khẩu với email không tồn tại |
| **Điều kiện trước (Precondition)** | Email nonexistent@example.com chưa được đăng ký |
| **Các bước (Steps)** | 1. Truy cập trang quên mật khẩu<br>2. Nhập email: nonexistent@example.com<br>3. Click nút "Gửi email khôi phục" |
| **Kết quả mong đợi (Expected Result)** | Hiển thị thông báo "Email không tồn tại trong hệ thống" |
| **Độ ưu tiên (Priority)** | Medium |
| **Loại test (Type)** | Negative |

## TC_AUTH_013 - Quên mật khẩu với email sai định dạng
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_AUTH_013 |
| **Tiêu đề (Title)** | Khôi phục mật khẩu với email sai định dạng |
| **Điều kiện trước (Precondition)** | Trang quên mật khẩu đang hiển thị |
| **Các bước (Steps)** | 1. Truy cập trang quên mật khẩu<br>2. Nhập email: invalid-email<br>3. Click nút "Gửi email khôi phục" |
| **Kết quả mong đợi (Expected Result)** | Hiển thị thông báo "Email không đúng định dạng" |
| **Độ ưu tiên (Priority)** | Medium |
| **Loại test (Type)** | Negative |

## TC_AUTH_014 - Đăng xuất thành công
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_AUTH_014 |
| **Tiêu đề (Title)** | Đăng xuất khỏi hệ thống |
| **Điều kiện trước (Precondition)** | Người dùng đã đăng nhập thành công |
| **Các bước (Steps)** | 1. Click vào menu user<br>2. Click nút "Đăng xuất" |
| **Kết quả mong đợi (Expected Result)** | Đăng xuất thành công, chuyển hướng về trang đăng nhập và session bị xóa |
| **Độ ưu tiên (Priority)** | Medium |
| **Loại test (Type)** | Positive |

## TC_AUTH_015 - Đăng nhập sau khi session hết hạn
| Trường | Nội dung |
|--------|---------|
| **TC_ID** | TC_AUTH_015 |
| **Tiêu đề (Title)** | Hành vi hệ thống khi session hết hạn |
| **Điều kiện trước (Precondition)** | Session timeout được thiết lập là 30 phút |
| **Các bước (Steps)** | 1. Đăng nhập thành công<br>2. Chờ 31 phút không hoạt động<br>3. Thực hiện một action yêu cầu authentication |
| **Kết quả mong đợi (Expected Result)** | Chuyển hướng về trang đăng nhập với thông báo "Phiên đăng nhập đã hết hạn" |
| **Độ ưu tiên (Priority)** | Medium |
| **Loại test (Type)** | Boundary |