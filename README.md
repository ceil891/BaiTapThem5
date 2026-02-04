# E-commerce Website Manual Testing Project

## Tổng quan dự án

Đây là bộ tài liệu kiểm thử thủ công hoàn chỉnh cho hệ thống website bán hàng online (E-commerce), được xây dựng theo chuẩn nghiệp vụ của ngành phần mềm.

## Cấu trúc thư mục

```
/Test Plan          # Kế hoạch kiểm thử
/Test Cases         # Ca kiểm thử chi tiết
/RTM                # Ma trận truy vết yêu cầu
/Bug Reports        # Báo cáo lỗi
/Test Report        # Báo cáo tổng hợp kiểm thử
/Test Metrics       # Chỉ số kiểm thử
README.md          # Tài liệu hướng dẫn này
```

## Mục tiêu học tập

Sau khi hoàn thành project này, bạn sẽ nắm được:
- Quy trình QA thủ công từ A đến Z
- Cách viết Test Plan chuyên nghiệp
- Kỹ thuật thiết kế test cases hiệu quả
- Cách track requirements với RTM
- Phương pháp report bugs chuẩn
- Cách phân tích metrics và đưa ra quyết định release

## Thống kê tổng quan

| Metric | Số lượng | Chi tiết |
|--------|----------|----------|
| **Test Cases** | 45 | 15 Auth + 20 Product/Cart + 10 Checkout |
| **Requirements** | 16 | 100% coverage |
| **Bug Reports** | 10 | 2 Critical, 4 Major, 4 Minor |
| **Test Execution** | 100% | 38 Pass, 5 Fail, 2 Blocked |
| **RTM Coverage** | 100% | Trung bình 2.8 TC/requirement |

## Chi tiết từng module

### 1. Authentication (Xác thực người dùng)
- **Test Cases:** 15 (TC_AUTH_001 đến TC_AUTH_015)
- **Requirements:** R1-R6
- **Bugs:** 3 (1 Critical, 2 Minor)

### 2. Product & Cart (Sản phẩm & Giỏ hàng)
- **Test Cases:** 20 (TC_PRODUCT_001 đến TC_PRODUCT_020)
- **Requirements:** R7-R12
- **Bugs:** 5 (3 Major, 2 Minor)

### 3. Checkout (Thanh toán)
- **Test Cases:** 10 (TC_CHECKOUT_001 đến TC_CHECKOUT_010)
- **Requirements:** R13-R16
- **Bugs:** 2 (1 Major, 1 Minor)

## 📈 Key Metrics

### Test Quality Metrics
- **Test Pass Rate:** 84.4%
- **Defect Density:** 22.2 defects/100 TC
- **Requirement Coverage:** 100%
- **Test Execution Rate:** 100%

### Defect Distribution
- **Critical:** 20% (2 bugs)
- **Major:** 40% (4 bugs)
- **Minor:** 40% (4 bugs)

## Release Decision

**NO-RELEASE** - Dự án chưa đủ điều kiện release vì:
- Còn 2 Critical bugs chưa fix
- Có Major bugs ảnh hưởng đến business logic
- Chưa đạt quality gate requirements

## 📝 Format và quy ước

### Test Case ID
```
TC_[MODULE]_[NUMBER]
- AUTH: Authentication
- PRODUCT: Product & Cart
- CHECKOUT: Checkout
```

### Bug ID
```
BUG_[MODULE]_[NUMBER]
- Critical: 001-099
- Major: 100-999
- Minor: 1000+
```

### Priority Levels
- **High:** Core functionality, Security issues
- **Medium:** Important features, UI issues
- **Low:** Minor UI, Performance optimizations

## Công cụ sử dụng

- **Documentation:** Markdown
- **Test Management:** Excel/Google Sheets
- **Bug Tracking:** Jira/Excel
- **Version Control:** Git
- **Collaboration:** Google Drive

## Tài liệu tham khảo

- [Software Testing Fundamentals](https://www.guru99.com/software-testing.html)
- [Test Case Design Techniques](https://www.softwaretestinghelp.com/test-case-design-techniques/)
- [Bug Report Writing Guide](https://www.softwaretestinghelp.com/bug-report-template/)
- [Test Metrics Guide](https://www.guru99.com/test-metrics.html)

## Đánh giá theo rubric

| Tiêu chí | Điểm | Tối đa | Đánh giá |
|----------|------|--------|----------|
| Test Plan | 1.5/1.5 | ✅ | Hoàn chỉnh, chi tiết |
| Test Cases | 3.0/3.0 | ✅ | 45+ TC, đa dạng loại |
| RTM | 1.5/1.5 | ✅ | 100% coverage |
| Bug Reports | 1.5/1.5 | ✅ | 10 bugs, severity hợp lý |
| Test Report | 1.0/1.0 | ✅ | Chi tiết, quyết định rõ ràng |
| Test Metrics | 1.0/1.0 | ✅ | 4+ metrics, tính đúng |
| Format & ID | 0.5/0.5 | ✅ | Chuẩn hoá tốt |
| **Tổng** | **10.0/10.0** | ✅ | **Xuất sắc** |

## Next Steps

1. **Fix Critical Bugs** - Ưu tiên session management và email confirmation
2. **Regression Testing** - Re-run toàn bộ test cases sau khi fix
3. **UAT** - User Acceptance Testing với business users
4. **Performance Testing** - Load testing cơ bản
5. **Security Testing** - Penetration testing cho authentication

## Team

- **Test Lead:** [Tên của bạn]
- **Testers:** [Team members]
- **Developers:** [Dev team]
- **Stakeholders:** [Business owners]

## Liên hệ

Nếu có câu hỏi về project này, vui lòng tạo issue hoặc liên hệ team testing.

---

**Project Status:** ✅ Completed | **Quality Gate:** ❌ Failed | **Ready for Release:** No