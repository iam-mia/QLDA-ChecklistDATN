# Đặc Tả Công Nghệ, Hạ Tầng, Kiến Trúc & Chức Năng Hệ Thống

**Đề tài:** Xây dựng hệ thống Thương mại Điện tử B2C trên nền tảng Flutter  
**Tham chiếu đề cương:** [TomTatDeCuongDATN.docx](file:///c:/Users/Administrator.DESKTOP-98TGIBL/Documents/nam_4/ki_7/QLDA/decuongDATN/TomTatDeCuongDATN.docx)  
**Lưu ý:** Tài liệu này chi tiết hóa từ đề cương và bổ sung các giả định kỹ thuật hợp lý để đảm bảo tính đầy đủ, logic khi triển khai.

---

## 1. Công nghệ sử dụng (Tech Stack)

| Thành phần | Công nghệ / Công cụ | Vai trò & Lý do lựa chọn |
| :--- | :--- | :--- |
| **Frontend** | **Flutter (Web) & Dart** | Xây dựng giao diện người dùng (UI) đơn mã nguồn, responsive trên trình duyệt máy tính và thiết bị di động. |
| **Quản lý trạng thái (State)** | **Provider / Riverpod** *(giả định)* | Quản lý trạng thái giỏ hàng, phiên đăng nhập và dữ liệu tải từ API một cách tách biệt, dễ bảo trì. |
| **Giao tiếp mạng** | **HTTP / Dio** *(giả định)* | Gửi request RESTful API, xử lý header xác thực (Token), timeout và bắt lỗi mạng. |
| **Backend** | **PHP 8.x** | Xử lý nghiệp vụ (Business Logic), xác thực người dùng, kiểm tra tồn kho, tạo đơn hàng và trả về JSON. |
| **Cơ sở dữ liệu** | **MySQL / MariaDB** | Lưu trữ dữ liệu có cấu trúc (người dùng, sản phẩm, đơn hàng, đánh giá). |
| **Quản trị CSDL** | **phpMyAdmin** | Giao diện trực quan để tạo bảng, kiểm tra dữ liệu và sao lưu/khôi phục CSDL. |
| **Bảo mật** | **PDO, `password_hash`, JWT/Token** | Chống SQL Injection, băm mật khẩu an toàn và xác thực phiên làm việc không trạng thái. |

---

## 2. Hạ tầng hệ thống (Infrastructure)

Hệ thống được tổ chức theo mô hình **Client – Server** tách biệt rõ Frontend và Backend:

```mermaid
flowchart LR
    User["Người dùng (Trình duyệt / Mobile)"] -->|HTTPS| WebHost["Frontend Hosting (Flutter Web Build)"]
    WebHost -->|REST API / JSON + CORS| AppServer["Backend Server (Apache / Nginx + PHP 8.x)"]
    AppServer -->|PDO / TCP 3306| DB["Database Server (MySQL / MariaDB)"]
    Admin["Quản trị viên"] -->|Web UI| PMA["phpMyAdmin"]
    PMA --> DB
    AppServer -->|Lưu / Đọc file| Storage["Thư mục lưu trữ ảnh sản phẩm (/uploads)"]
```

### Chi tiết hạ tầng triển khai
* **Môi trường phát triển (Local):** XAMPP hoặc Laragon (tích hợp sẵn Apache, PHP, MySQL, phpMyAdmin) + Flutter SDK.
* **Môi trường triển khai (Production - giả định):**
  * **Frontend:** Build tĩnh bằng `flutter build web` và host trên Firebase Hosting, Vercel, Netlify hoặc cùng VPS với Backend.
  * **Backend & CSDL:** VPS / Shared Hosting hỗ trợ PHP 8.x + MySQL, bật HTTPS (SSL/TLS) và cấu hình `Access-Control-Allow-Origin` (CORS) cho tên miền Frontend.
  * **Lưu trữ media:** Ảnh sản phẩm lưu tại thư mục `/uploads/products/` trên server và trả về URL đầy đủ qua API.

---

## 3. Kiến trúc hệ thống (System Architecture)

### 3.1. Kiến trúc phân tầng (Layered Architecture)

```mermaid
flowchart TB
    subgraph Client ["Frontend (Flutter Web)"]
        UI["Presentation Layer (Pages / Widgets)"]
        State["State Management (Provider / Riverpod)"]
        Service["API Service Layer (HTTP / Dio)"]
        UI --> State --> Service
    end

    subgraph Server ["Backend (PHP RESTful API)"]
        Router["API Endpoints / Router"]
        Auth["Middleware (CORS, Auth Token)"]
        Controller["Controllers / Business Logic"]
        Model["Data Access Layer (PDO)"]
        Router --> Auth --> Controller --> Model
    end

    subgraph Data ["Database (MySQL)"]
        Tables[("users, categories, products, carts, orders, reviews")]
    end

    Service <-->|JSON over HTTPS| Router
    Model <-->|SQL Queries| Tables
```

### 3.2. Luồng xử lý điển hình: Đặt hàng (Checkout Flow)

```mermaid
sequenceDiagram
    actor U as Khách hàng
    participant F as Flutter Web
    participant P as PHP API
    participant D as MySQL

    U->>F: Nhấn "Đặt hàng" tại Giỏ hàng
    F->>P: POST /api/orders (Token, thông tin nhận hàng)
    P->>P: Xác thực Token
    P->>D: Kiểm tra tồn kho sản phẩm trong giỏ
    alt Đủ tồn kho
        P->>D: Tạo bản ghi orders & order_items
        P->>D: Trừ số lượng tồn kho (products)
        P->>D: Xóa giỏ hàng hiện tại
        P-->>F: 201 Created (Mã đơn hàng)
        F-->>U: Hiển thị thông báo đặt hàng thành công
    else Hết hàng / Không đủ số lượng
        P-->>F: 400 Bad Request (Chi tiết sản phẩm thiếu)
        F-->>U: Cảnh báo cập nhật lại giỏ hàng
    end
```

---

## 4. Đặc tả chức năng hệ thống (Functional Specifications)

Hệ thống phục vụ 2 nhóm đối tượng chính: **Khách hàng (B2C)** và **Quản trị viên (Admin)**.

### 4.1. Phân hệ Khách hàng (Customer)
1. **Tài khoản & Xác thực:**
   * Đăng ký tài khoản mới (kiểm tra trùng email/SĐT, mã hóa mật khẩu).
   * Đăng nhập, đăng xuất, duy trì phiên bằng Token.
   * Xem và cập nhật thông tin cá nhân, địa chỉ giao hàng.
2. **Khám phá & Tìm kiếm sản phẩm:**
   * Trang chủ hiển thị danh mục công nghệ (Điện thoại, Laptop, Thiết bị gia dụng thông minh, Phụ kiện) và sản phẩm nổi bật.
   * Tìm kiếm theo từ khóa, lọc theo danh mục và khoảng giá.
   * Xem chi tiết sản phẩm: bộ ảnh, giá bán, mô tả, bảng thông số kỹ thuật, trạng thái tồn kho.
3. **Giỏ hàng & Thanh toán:**
   * Thêm sản phẩm vào giỏ, tăng/giảm số lượng, xóa sản phẩm, tự động tính tổng tiền.
   * Thanh toán (Checkout): nhập thông tin người nhận, chọn phương thức thanh toán (COD / Chuyển khoản — *giả định*), xác nhận đặt hàng.
4. **Đơn hàng & Đánh giá:**
   * Theo dõi lịch sử và trạng thái đơn hàng (Chờ xác nhận, Đang giao, Hoàn thành, Đã hủy).
   * Gửi đánh giá (số sao + bình luận) cho sản phẩm đã mua.
5. **Tương tác & Hỗ trợ khách hàng:**
   * Kênh chat trực tuyến hoặc gửi yêu cầu hỗ trợ qua form/email/điện thoại.

### 4.2. Phân hệ Quản trị viên (Admin) *(giả định bổ sung để hoàn chỉnh luồng B2C)*
1. **Quản lý danh mục & sản phẩm:** Thêm, sửa, xóa danh mục; cập nhật giá, thông số kỹ thuật, hình ảnh và số lượng tồn kho.
2. **Quản lý đơn hàng:** Xem danh sách đơn hàng, cập nhật trạng thái xử lý/giao hàng.
3. **Quản lý người dùng & phản hồi:** Xem danh sách khách hàng, kiểm duyệt đánh giá và trả lời tin nhắn hỗ trợ.

