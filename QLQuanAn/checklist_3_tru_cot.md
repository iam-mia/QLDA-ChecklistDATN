# Checklist 3 Trụ Cột — Đề Tài Quản Lý Quán Ăn

**Đề tài:** Xây dựng hệ thống Quản lý Quán ăn  
**Phạm vi:** Quản lý bàn, gọi món (order), điều phối bếp, thanh toán hóa đơn và thống kê doanh thu.

---

## Trụ cột 1: Công nghệ & Cơ sở dữ liệu (Tech Stack & Database)

### 1.1. Ngôn ngữ & Nền tảng
- [ ] **Frontend:** Flutter (Web / Tablet / Mobile) hoặc React/Vue cho giao diện thu ngân, phục vụ và màn hình bếp.
- [ ] **Backend:** PHP / Node.js (RESTful API trả về JSON).
- [ ] **CSDL:** MySQL / MariaDB (quản trị qua phpMyAdmin).

### 1.2. Thiết kế Cơ sở dữ liệu (MySQL)
- [ ] Bảng `users`: tài khoản nhân viên (Quản lý, Thu ngân, Phục vụ, Bếp) và phân quyền (`role`).
- [ ] Bảng `tables`: danh sách bàn ăn (tên bàn, khu vực, sức chứa, trạng thái: Trống / Đang phục vụ / Đã đặt).
- [ ] Bảng `categories`: danh mục món ăn / đồ uống (Khai vị, Món chính, Lẩu/Nướng, Đồ uống).
- [ ] Bảng `menu_items`: tên món, giá bán, hình ảnh, trạng thái còn/hết món.
- [ ] Bảng `orders` & `order_items`: đơn gọi món theo bàn, ghi chú món (ít cay, không hành...), trạng thái món (Chờ chế biến, Đang làm, Đã xong).
- [ ] Bảng `invoices` / `payments`: hóa đơn thanh toán, giảm giá, tổng tiền, phương thức thanh toán (Tiền mặt, Chuyển khoản/QR), thời gian thanh toán.

### 1.3. Bảo mật & Môi trường
- [ ] Mã hóa mật khẩu nhân viên (`password_hash`) và xác thực Token theo vai trò (RBAC).
- [ ] Sử dụng Prepared Statements / PDO chống SQL Injection.
- [ ] Cấu hình CORS nếu Frontend và Backend tách riêng.

---

## Trụ cột 2: Hạ tầng API & Nghiệp vụ Backend (API & Business Logic)

### 2.1. Hạ tầng API dùng chung
- [ ] Chuẩn hóa RESTful API (JSON, HTTP status codes rõ ràng).
- [ ] Phân quyền API theo vai trò (Phục vụ chỉ gọi món, Bếp chỉ cập nhật trạng thái món, Thu ngân thanh toán, Quản lý xem báo cáo).

### 2.2. Nhóm API Bàn ăn & Đặt món (Order)
- [ ] `GET` Danh sách bàn & trạng thái hiện tại.
- [ ] `POST` Mở bàn / Tạo đơn gọi món mới cho bàn.
- [ ] `POST` / `PUT` / `DELETE` Thêm món, tăng/giảm số lượng, hủy món (khi bếp chưa làm).
- [ ] `PUT` Chuyển bàn hoặc gộp bàn.

### 2.3. Nhóm API Bếp (Kitchen Display)
- [ ] `GET` Danh sách món đang chờ chế biến theo thứ tự thời gian.
- [ ] `PUT` Cập nhật trạng thái món (`Đang chế biến` → `Hoàn thành / Đã lên món`).

### 2.4. Nhóm API Thanh toán & Quản lý
- [ ] `POST` Tính tiền, áp dụng giảm giá (nếu có) và xuất hóa đơn; tự động chuyển trạng thái bàn về `Trống`.
- [ ] `GET` / `POST` / `PUT` / `DELETE` Quản lý thực đơn (thêm/sửa/xóa món, đánh dấu hết món).
- [ ] `GET` Báo cáo doanh thu theo ngày/tháng, món bán chạy.

---

## Trụ cột 3: Giao diện người dùng & Trải nghiệm (UI/UX & Frontend)

### 3.1. Giao diện chung
- [ ] Thiết kế trực quan, thao tác nhanh bằng chạm/click (tối ưu cho máy tính bảng/POS thu ngân và điện thoại nhân viên phục vụ).
- [ ] Phân biệt màu sắc trạng thái rõ ràng (Bàn trống: Xanh lá, Có khách: Đỏ/Cam, Món xong: Xanh dương).

### 3.2. Các màn hình cốt lõi
- [ ] **Màn hình Đăng nhập:** Chọn/đăng nhập tài khoản nhân viên theo vai trò.
- [ ] **Màn hình Sơ đồ bàn:** Hiển thị toàn bộ bàn theo khu vực, trạng thái trống/đang phục vụ, tổng tiền tạm tính.
- [ ] **Màn hình Gọi món (Order):** Danh mục món, tìm kiếm món, chọn số lượng, nhập ghi chú cho bếp, gửi order.
- [ ] **Màn hình Bếp (KDS):** Hiển thị danh sách món cần làm theo bàn, nút bấm hoàn thành món.
- [ ] **Màn hình Thanh toán (Thu ngân):** Xem chi tiết hóa đơn, nhập tiền khách đưa / chọn chuyển khoản QR, in/xác nhận thanh toán.
- [ ] **Màn hình Quản lý & Thống kê:** CRUD thực đơn, quản lý nhân viên, biểu đồ/bảng doanh thu.

