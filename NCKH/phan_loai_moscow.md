# Phân Loại Hạng Mục & Chức Năng Theo Mô Hình MoSCoW — Đề Tài NCKH

**Đề tài:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hóa thời gian lựa chọn của người dùng

---

## 1. Must have (Bắt buộc phải có)
*Các hạng mục cốt lõi để chứng minh tính khả thi của nghiên cứu và giải quyết bài toán giảm thời gian chọn đồ.*

| Nhóm | Hạng mục / Chức năng | Ghi chú |
| :--- | :--- | :--- |
| **Tài khoản** | Đăng ký, Đăng nhập người dùng | Lưu trữ tủ đồ riêng cho từng cá nhân. |
| **Tủ đồ cá nhân** | Thêm, sửa, xóa trang phục (ảnh + thuộc tính cơ bản) | Thuộc tính: Loại (Áo, Quần, Giày...), Màu sắc, Dịp, Mùa. |
| **Ngữ cảnh** | Chọn dịp sử dụng & tích hợp API thời tiết hiện tại | Yếu tố đầu vào quan trọng cho bài toán gợi ý. |
| **Thuật toán gợi ý** | Gợi ý bộ trang phục (Outfit) theo luật phối đồ + điểm phù hợp | Trả về Top 3 bộ gợi ý nhanh. |
| **Đánh giá** | Người dùng chọn "Mặc bộ này" hoặc "Đổi gợi ý" | Thu thập dữ liệu phản hồi để đo lường hiệu quả. |

---

## 2. Should have (Nên có)
*Các tính năng giúp nâng cao độ chính xác của mô hình và trải nghiệm thực tế.*

| Nhóm | Hạng mục / Chức năng | Ghi chú |
| :--- | :--- | :--- |
| **Xử lý ảnh** | Tự động nhận diện loại trang phục & màu sắc khi tải ảnh lên | Giảm thời gian nhập liệu thủ công cho người dùng. |
| **Trạng thái đồ** | Đánh dấu trang phục "Đang giặt / Bẩn" để tạm loại khỏi gợi ý | Tăng tính thực tế khi sử dụng hàng ngày. |
| **Cá nhân hóa** | Học từ lịch sử Thích / Không thích (Feedback Loop) | Cải thiện dần chất lượng gợi ý theo thời gian. |
| **Lịch sử & Thống kê** | Xem lịch sử đã mặc & đo thời gian trung bình chọn đồ | Phục vụ số liệu đánh giá trong báo cáo NCKH. |

---

## 3. Could have (Có cũng được)
*Các tính năng mở rộng nếu còn thời gian nghiên cứu.*

| Nhóm | Hạng mục / Chức năng | Ghi chú |
| :--- | :--- | :--- |
| **Xử lý ảnh nâng cao** | Tự động tách nền ảnh quần áo | Giúp giao diện tủ đồ gọn đẹp hơn. |
| **Lên lịch** | Lên lịch trang phục cho cả tuần | Tiện lợi cho người đi làm bận rộn. |
| **Thương mại** | Gợi ý mua thêm món còn thiếu để phối hợp với tủ đồ hiện tại | Mở rộng hướng ứng dụng thực tế. |

---

## 4. Won't have (Không cần thiết trong phạm vi NCKH)
*Các hạng mục quá phức tạp hoặc nằm ngoài trọng tâm nghiên cứu thuật toán gợi ý.*

| Hạng mục / Chức năng | Lý do loại trừ |
| :--- | :--- |
| **Thử đồ ảo 3D / AR (Virtual Try-on)** | Đòi hỏi xử lý đồ họa 3D/GAN rất nặng, vượt phạm vi đề tài. |
| **Mạng xã hội chia sẻ outfit** | Không phục vụ trực tiếp mục tiêu tối ưu thời gian chọn đồ cá nhân. |
| **Tích hợp sàn TMĐT bán hàng trực tiếp** | Trọng tâm là gợi ý từ tủ đồ cá nhân, không phải hệ thống bán hàng. |

