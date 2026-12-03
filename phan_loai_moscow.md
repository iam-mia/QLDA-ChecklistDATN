# Phân Loại Hạng Mục & Chức Năng Theo Mô Hình MoSCoW

**Đề tài:** Xây dựng hệ thống Thương mại Điện tử B2C trên nền tảng Flutter  
**Tham chiếu:** [TomTatDeCuongDATN.docx](file:///c:/Users/Administrator.DESKTOP-98TGIBL/Documents/nam_4/ki_7/QLDA/decuongDATN/TomTatDeCuongDATN.docx)

---

## 1. Must have (Bắt buộc phải có)
*Các hạng mục cốt lõi quyết định sự thành công và đáp ứng trực tiếp yêu cầu tối thiểu của đề cương.*

| Nhóm | Hạng mục / Chức năng | Ghi chú |
| :--- | :--- | :--- |
| **Tài khoản & Bảo mật** | Đăng ký, Đăng nhập, Đăng xuất | Bắt buộc có mã hóa mật khẩu (`password_hash`) và xác thực Token. |
| **Sản phẩm & Danh mục** | Hiển thị danh sách sản phẩm theo danh mục | Điện thoại, máy tính, gia dụng thông minh, phụ kiện. |
| **Sản phẩm & Danh mục** | Tìm kiếm sản phẩm theo từ khóa | Trả về kết quả nhanh, chính xác. |
| **Sản phẩm & Danh mục** | Trang chi tiết sản phẩm | Hình ảnh, giá, mô tả, thông số kỹ thuật, số lượng tồn kho. |
| **Giỏ hàng & Thanh toán** | Thêm / Sửa số lượng / Xóa sản phẩm trong giỏ | Đồng bộ dữ liệu giỏ hàng qua PHP API. |
| **Giỏ hàng & Thanh toán** | Đặt hàng & Thanh toán (COD) | Tạo đơn hàng, lưu chi tiết đơn và trừ số lượng tồn kho. |
| **Quản lý đơn hàng** | Xem lịch sử & trạng thái đơn hàng | Khách hàng theo dõi được đơn đã đặt. |
| **Hạ tầng & Triển khai** | Backend PHP RESTful API + MySQL (phpMyAdmin) + CORS | Đảm bảo Flutter Web giao tiếp ổn định với server. |
| **Giao diện** | Giao diện Flutter Web responsive cơ bản | Hiển thị tốt trên trình duyệt máy tính và thiết bị di động. |

---

## 2. Should have (Nên có)
*Các chức năng quan trọng giúp hoàn thiện trải nghiệm người dùng và quản trị hệ thống.*

| Nhóm | Hạng mục / Chức năng | Ghi chú |
| :--- | :--- | :--- |
| **Tương tác** | Đánh giá & Bình luận sản phẩm (Rating/Review) | Đã nêu trong mục *Vấn đề cần giải quyết* của đề cương. |
| **Hỗ trợ khách hàng** | Kênh hỗ trợ qua Email / Form liên hệ hoặc Chat cơ bản | Đáp ứng mục tiêu *Xây dựng kênh tương tác và hỗ trợ khách hàng*. |
| **Tìm kiếm nâng cao** | Lọc sản phẩm theo khoảng giá, sắp xếp theo giá/mới nhất | Tăng trải nghiệm mua sắm trực tuyến. |
| **Quản trị (Admin)** | Trang quản lý sản phẩm, danh mục, tồn kho & duyệt đơn | Giúp vận hành hệ thống hoàn chỉnh thay vì nhập tay qua phpMyAdmin. |
| **Tài khoản** | Cập nhật thông tin cá nhân & địa chỉ giao hàng mặc định | Tiện lợi khi thanh toán nhiều lần. |

---

## 3. Could have (Có cũng được)
*Các tính năng mở rộng giúp tăng tính chuyên nghiệp nếu còn dư thời gian.*

| Nhóm | Hạng mục / Chức năng | Ghi chú |
| :--- | :--- | :--- |
| **Thanh toán** | Tích hợp thanh toán trực tuyến (VNPay / MoMo / QR) | Ngoài phương thức COD mặc định. |
| **Tương tác** | Chat trực tuyến thời gian thực (WebSocket / Firebase) | Nâng cấp từ form liên hệ/chat cơ bản. |
| **Trải nghiệm** | Danh sách sản phẩm yêu thích (Wishlist) | Lưu sản phẩm để xem sau. |
| **Khuyến mãi** | Mã giảm giá (Coupon / Voucher) | Áp dụng khi thanh toán. |
| **Đa nền tảng** | Đóng gói thêm bản Mobile App (Android APK) từ Flutter | Tận dụng ưu thế đa nền tảng của Flutter. |

---

## 4. Won't have (Không cần thiết trong phạm vi đồ án)
*Các hạng mục nằm ngoài phạm vi B2C cơ bản hoặc quá phức tạp so với thời lượng đồ án.*

| Hạng mục / Chức năng | Lý do loại trừ |
| :--- | :--- |
| **Mô hình đa nhà bán (Multi-vendor / C2C / B2B)** | Đề tài tập trung vào mô hình **B2C** (1 doanh nghiệp bán cho khách hàng). |
| **Hệ thống gợi ý bằng AI / Machine Learning** | Không nằm trong mục tiêu công nghệ của đề cương (Flutter + PHP + MySQL). |
| **Tích hợp vận chuyển tự động (GHN, GHTK API thật)** | Chỉ cần quản lý trạng thái đơn hàng nội bộ, không cần kết nối đối tác giao vận thật. |
| **Đa ngôn ngữ (i18n) & Đa tiền tệ** | Hệ thống phục vụ thị trường trong nước với 1 ngôn ngữ (Tiếng Việt) và VNĐ. |

