# Checklist 3 Trụ Cột — Đồ Án Tốt Nghiệp

**Đề tài:** Xây dựng hệ thống Thương mại Điện tử B2C trên nền tảng Flutter  
**Nguồn rà soát:** [TomTatDeCuongDATN.docx](file:///c:/Users/Administrator.DESKTOP-98TGIBL/Documents/nam_4/ki_7/QLDA/decuongDATN/TomTatDeCuongDATN.docx)  
**Giáo viên hướng dẫn:** TS. Đỗ Oanh Cương

---

## Trụ cột 1: Công nghệ & Cơ sở dữ liệu (Tech Stack & Database)

### 1.1. Ngôn ngữ & Framework
- [ ] **Frontend:** Dart + Flutter (tập trung Flutter Web theo mục tiêu triển khai trang web).
- [ ] **Backend:** PHP (xây dựng RESTful API trả về JSON).
- [ ] **CSDL:** MySQL/MariaDB, quản trị qua **phpMyAdmin** *(Lưu ý: trong đề cương ghi "CSDL phpMyAdmin" — khi viết báo cáo cần diễn đạt chuẩn là MySQL quản trị bằng phpMyAdmin)*.

### 1.2. Thiết kế Cơ sở dữ liệu (MySQL)
- [ ] Bảng `users`: lưu thông tin tài khoản, đăng ký/đăng nhập, thông tin liên hệ.
- [ ] Bảng `categories`: danh mục sản phẩm công nghệ (điện thoại thông minh, máy tính, thiết bị gia dụng thông minh, phụ kiện).
- [ ] Bảng `products`: tên, giá, mô tả, hình ảnh, số lượng tồn kho, thông số kỹ thuật.
- [ ] Bảng `carts` / `cart_items`: lưu trạng thái giỏ hàng của người dùng.
- [ ] Bảng `orders` & `order_items`: quản lý đơn hàng, trạng thái đơn, thông tin thanh toán.
- [ ] Bảng `reviews`: lưu đánh giá sản phẩm từ khách hàng.
- [ ] Bảng `support_messages` / `chats` *(nếu làm chat trực tuyến lưu DB)*: hỗ trợ tương tác khách hàng.

### 1.3. Bảo mật & Môi trường
- [ ] Mã hóa mật khẩu người dùng (`password_hash` / `password_verify` trong PHP).
- [ ] Sử dụng PDO hoặc MySQLi Prepared Statements để chống SQL Injection.
- [ ] Cấu hình môi trường chạy ổn định (XAMPP/Laragon/Docker hoặc hosting thực tế khi triển khai).

---

## Trụ cột 2: Hạ tầng API & Nghiệp vụ Backend (API & Business Logic)

### 2.1. Hạ tầng API dùng chung
- [ ] Chuẩn hóa giao tiếp RESTful API (JSON request/response, HTTP status codes rõ ràng).
- [ ] Cấu hình **CORS** trên PHP để Flutter Web gọi API không bị chặn trên trình duyệt.
- [ ] Cơ chế xác thực phiên/token (JWT hoặc token lưu DB) cho các API cần đăng nhập.
- [ ] Xử lý lưu trữ & trả về đường dẫn hình ảnh sản phẩm.

### 2.2. Nhóm API Người dùng & Xác thực
- [ ] `POST` Đăng ký tài khoản.
- [ ] `POST` Đăng nhập.
- [ ] `GET` / `PUT` Xem và cập nhật thông tin tài khoản người dùng.

### 2.3. Nhóm API Sản phẩm & Danh mục
- [ ] `GET` Danh sách danh mục sản phẩm.
- [ ] `GET` Danh sách sản phẩm (hỗ trợ phân trang, lọc theo danh mục).
- [ ] `GET` Tìm kiếm sản phẩm theo từ khóa.
- [ ] `GET` Chi tiết sản phẩm (hình ảnh, mô tả, thông số kỹ thuật, tồn kho).
- [ ] `POST` / `PUT` / `DELETE` Quản lý sản phẩm, giá cả, số lượng tồn kho (phía quản trị).

### 2.4. Nhóm API Giỏ hàng, Đơn hàng & Đánh giá
- [ ] `GET` / `POST` / `PUT` / `DELETE` Quản lý giỏ hàng (thêm, sửa số lượng, xóa).
- [ ] `POST` Tạo đơn hàng & xử lý thanh toán (cập nhật trừ tồn kho).
- [ ] `GET` / `PUT` Quản lý & theo dõi trạng thái đơn hàng.
- [ ] `GET` / `POST` Xem và gửi đánh giá sản phẩm.

### 2.5. Nhóm API Tương tác & Hỗ trợ khách hàng
- [ ] Kênh chat trực tuyến (API gửi/nhận tin nhắn hoặc tích hợp dịch vụ chat).
- [ ] Kênh hỗ trợ qua email / biểu mẫu liên hệ.

---

## Trụ cột 3: Giao diện người dùng & Trải nghiệm (UI/UX & Frontend)

### 3.1. Giao diện chung & Tính tương thích
- [ ] Thiết kế trực quan, thân thiện, hấp dẫn, phù hợp sản phẩm công nghệ.
- [ ] **Responsive:** Hiển thị tốt trên nhiều kích thước màn hình và trình duyệt khác nhau (Flutter Web).
- [ ] Điều hướng rõ ràng (Header/Menu danh mục, thanh tìm kiếm, icon giỏ hàng, tài khoản).

### 3.2. Các màn hình / trang cốt lõi
- [ ] **Trang chủ:** Trưng bày sản phẩm nổi bật, danh mục sản phẩm công nghệ.
- [ ] **Trang danh sách & Tìm kiếm:** Hiển thị kết quả tìm kiếm, lọc theo danh mục/giá.
- [ ] **Trang chi tiết sản phẩm:** Hình ảnh, mô tả, thông số kỹ thuật, nút thêm vào giỏ hàng, khu vực đánh giá sản phẩm.
- [ ] **Trang Giỏ hàng:** Xem danh sách đã chọn, tăng/giảm số lượng, xóa sản phẩm, tính tổng tiền.
- [ ] **Trang Thanh toán (Checkout):** Nhập thông tin nhận hàng, chọn phương thức thanh toán, xác nhận đặt hàng.
- [ ] **Trang Tài khoản:** Đăng ký, Đăng nhập, quản lý thông tin cá nhân, lịch sử/trạng thái đơn hàng.
- [ ] **Kênh hỗ trợ:** Widget chat trực tuyến và thông tin hỗ trợ qua email/điện thoại.

### 3.3. Hoàn thiện & Triển khai
- [ ] Kết nối đầy đủ UI Flutter với các API PHP (xử lý trạng thái loading, lỗi mạng, thông báo thành công).
- [ ] Build Flutter Web (`flutter build web`) và triển khai lên môi trường truy cập được như kết quả dự kiến.

