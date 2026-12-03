# Phân Loại Hạng Mục & Chức Năng Theo Mô Hình MoSCoW — Quản Lý Quán Ăn

**Đề tài:** Xây dựng hệ thống Quản lý Quán ăn

---

## 1. Must have (Bắt buộc phải có)
*Các chức năng cốt lõi để quán ăn vận hành được quy trình: Nhận bàn → Gọi món → Chế biến → Thanh toán.*

| Nhóm | Hạng mục / Chức năng | Ghi chú |
| :--- | :--- | :--- |
| **Tài khoản & Phân quyền** | Đăng nhập nhân viên (Quản lý, Thu ngân, Phục vụ, Bếp) | Phân quyền cơ bản theo vai trò. |
| **Quản lý bàn** | Xem sơ đồ bàn & trạng thái (Trống / Đang phục vụ) | Mở bàn mới khi có khách vào. |
| **Gọi món (Order)** | Chọn món từ thực đơn, thêm/bớt số lượng, gửi đơn | Lưu chi tiết đơn theo từng bàn. |
| **Quản lý thực đơn** | Thêm, sửa, xóa món ăn và danh mục món | Cập nhật giá bán và trạng thái còn/hết món. |
| **Điều phối bếp** | Bếp xem danh sách món cần làm & đánh dấu đã xong | Giúp phục vụ biết món nào đã sẵn sàng. |
| **Thanh toán** | Tính tổng tiền, xác nhận thanh toán (Tiền mặt / Chuyển khoản) | Giải phóng bàn về trạng thái Trống sau khi thanh toán. |
| **Thống kê** | Xem doanh thu theo ngày & lịch sử hóa đơn | Nhu cầu quản lý cơ bản của chủ quán. |

---

## 2. Should have (Nên có)
*Các chức năng giúp thao tác thực tế linh hoạt và chuyên nghiệp hơn.*

| Nhóm | Hạng mục / Chức năng | Ghi chú |
| :--- | :--- | :--- |
| **Nghiệp vụ bàn** | Chuyển bàn, gộp bàn | Xử lý khi khách đổi chỗ hoặc đi nhóm đông. |
| **Gọi món** | Ghi chú món ăn (ví dụ: không hành, ít cay) | Truyền đạt chính xác yêu cầu tới bếp. |
| **Thanh toán** | Áp dụng giảm giá / Khuyến mãi theo % hoặc số tiền | Linh hoạt khi có chương trình ưu đãi. |
| **In ấn** | Xuất / In hóa đơn tạm tính và hóa đơn thanh toán | Hỗ trợ máy in bill hoặc xuất PDF. |
| **Thống kê** | Thống kê top món ăn bán chạy theo tuần/tháng | Hỗ trợ chủ quán nhập nguyên liệu. |

---

## 3. Could have (Có cũng được)
*Các tính năng nâng cao nếu còn thời gian phát triển.*

| Nhóm | Hạng mục / Chức năng | Ghi chú |
| :--- | :--- | :--- |
| **Đặt bàn** | Đặt bàn trước (Reservation) theo giờ | Quản lý khách đặt trước qua điện thoại. |
| **Khách hàng** | Khách tự quét mã QR tại bàn để xem menu & gọi món | Giảm tải cho nhân viên phục vụ. |
| **Kho nguyên liệu** | Quản lý nhập/xuất tồn kho nguyên liệu (thịt, rau, gia vị) | Cảnh báo khi nguyên liệu sắp hết. |
| **Thanh toán** | Tạo mã VietQR động tự động điền số tiền | Tiện lợi khi khách chuyển khoản. |

---

## 4. Won't have (Không cần thiết trong phạm vi đề tài)
*Các hạng mục quá phức tạp hoặc nằm ngoài phạm vi quản lý một quán ăn.*

| Hạng mục / Chức năng | Lý do loại trừ |
| :--- | :--- |
| **Quản lý chuỗi nhiều chi nhánh** | Phạm vi tập trung vào quản lý 1 quán ăn độc lập. |
| **Tích hợp app giao đồ ăn bên thứ 3 (GrabFood, ShopeeFood)** | Cần API đối tác thương mại, vượt phạm vi đồ án. |
| **Chấm công & Tính lương nhân viên tự động (HR/Payroll)** | Thuộc phân hệ nhân sự chuyên sâu, không phải trọng tâm bán hàng. |
| **Kế toán thuế & Hóa đơn điện tử (VNPT/Viettel)** | Yêu cầu kết nối hạ tầng pháp lý và chữ ký số. |

