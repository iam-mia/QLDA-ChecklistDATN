# Phân Tích Phạm Vi Đề Tài NCKH

**Đề tài:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hóa thời gian lựa chọn của người dùng

---

## 1. Công nghệ sử dụng (Tech Stack)

| Thành phần | Công nghệ / Công cụ | Vai trò |
| :--- | :--- | :--- |
| **Frontend** | **Flutter (Mobile/Web)** hoặc **React/Next.js** | Giao diện quản lý tủ đồ, xem gợi ý phối đồ nhanh và đánh giá kết quả. |
| **Backend API** | **Python (FastAPI / Flask)** | Cung cấp RESTful API và tích hợp trực tiếp với mô hình gợi ý AI/ML. |
| **Thuật toán gợi ý (AI/ML)** | **Content-Based Filtering + Rule-Based** *(kết hợp Embedding ảnh/thuộc tính)* | Gợi ý trang phục dựa trên thời tiết, dịp sử dụng, màu sắc và sở thích cá nhân. |
| **Xử lý ảnh (tùy chọn)** | **Pre-trained CNN / CLIP / Remove.bg API** | Tự động gắn nhãn loại trang phục, màu sắc hoặc tách nền ảnh quần áo. |
| **Cơ sở dữ liệu** | **PostgreSQL / MySQL** | Lưu thông tin người dùng, tủ đồ, thuộc tính trang phục, lịch sử phối đồ. |
| **API Thời tiết** | **OpenWeatherMap API** | Lấy dữ liệu nhiệt độ, trạng thái thời tiết (nắng, mưa, lạnh) theo vị trí. |

---

## 2. Hạ tầng hệ thống (Infrastructure)

```mermaid
flowchart LR
    User["Người dùng (App / Web)"] -->|HTTPS| Backend["Backend API (FastAPI)"]
    Backend -->|SQL| DB[("CSDL (PostgreSQL / MySQL)")]
    Backend -->|Lưu / Đọc ảnh| Storage["Object Storage / Local Uploads"]
    Backend -->|Gọi API| Weather["OpenWeatherMap API"]
    Backend -->|Inference| RecEngine["Recommendation Engine (Python)"]
```

* **Môi trường phát triển:** Máy cá nhân / Google Colab (huấn luyện & thử nghiệm mô hình gợi ý), Docker hoặc môi trường ảo Python (`venv`).
* **Lưu trữ ảnh:** Lưu ảnh trang phục người dùng tải lên tại thư mục server hoặc Cloud Storage (Cloudinary/S3).

---

## 3. Kiến trúc hệ thống (System Architecture)

```mermaid
flowchart TB
    subgraph Client ["Frontend (Mobile / Web)"]
        UI["Màn hình Tủ đồ, Gợi ý hôm nay, Lịch sử"]
    end

    subgraph Server ["Backend (FastAPI)"]
        Auth["Xác thực người dùng (JWT)"]
        Wardrobe["Quản lý Tủ đồ (CRUD)"]
        Context["Thu thập Ngữ cảnh (Thời tiết, Dịp)"]
        Engine["Bộ máy Gợi ý (Rule + ML Scoring)"]
    end

    subgraph Data ["Dữ liệu"]
        DB[("Users, Items, Outfits, Feedback")]
    end

    UI <-->|JSON| Auth
    UI <-->|JSON| Wardrobe
    UI -->|Yêu cầu gợi ý| Context --> Engine
    Wardrobe <--> DB
    Engine <--> DB
```

### Luồng xử lý gợi ý trang phục
1. Người dùng chọn **Dịp sử dụng** (Đi học, Đi làm, Đi chơi, Dự tiệc) hoặc hệ thống tự lấy **Thời tiết hiện tại**.
2. **Engine** lọc các món đồ phù hợp trong tủ đồ cá nhân (theo mùa, độ dày, quy tắc phối màu).
3. Chấm điểm các bộ trang phục (Outfit) dựa trên lịch sử **Thích / Không thích** của người dùng.
4. Trả về **Top 3 bộ trang phục** gợi ý nhanh để người dùng chọn trong vài giây.

---

## 4. Đặc tả chức năng hệ thống

1. **Quản lý tài khoản & Hồ sơ phong cách:** Đăng ký/Đăng nhập, thiết lập sở thích cá nhân (phong cách tối giản, năng động, công sở...).
2. **Quản lý Tủ đồ cá nhân (Digital Wardrobe):** Thêm trang phục (ảnh, loại: Áo/Quần/Váy/Giày, màu sắc, mùa phù hợp), sửa, xóa, đánh dấu đồ đang giặt/sẵn sàng.
3. **Gợi ý trang phục thông minh:** Gợi ý tự động theo thời tiết + dịp sử dụng; nút "Đổi gợi ý khác" nếu chưa ưng ý.
4. **Phản hồi & Học thói quen:** Người dùng nhấn Thích / Chọn mặc / Bỏ qua để hệ thống cải thiện độ chính xác cho các lần sau.
5. **Thống kê tủ đồ & Thời gian lựa chọn:** Xem lịch sử trang phục đã mặc, món đồ mặc nhiều/ít nhất.

