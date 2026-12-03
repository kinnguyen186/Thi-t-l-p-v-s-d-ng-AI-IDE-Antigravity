# Đề Xuất Dự Án: Hệ Thống Quản Lý & Tiện Ích Đặt Phòng Thông Minh (Nhóm Tiện Ích)

> **Bối cảnh:** Mở rộng từ hệ thống đặt phòng cơ bản cho sinh viên/giảng viên sử dụng email `@tlu.edu.vn`, tập trung vào **Nhóm Tiện ích** nhằm tối ưu hóa trải nghiệm tìm kiếm, báo cáo, nhắc nhở và đánh giá chất lượng thiết bị phòng học/phòng họp.

---

## 1. Tổng Quan Dự Án

- **Tên dự án:** TLU Room Utility & Smart Booking (Phiên bản Nhóm Tiện ích)
- **Mục tiêu:** Nâng cấp trải nghiệm người dùng và hiệu quả quản lý phòng thông qua 4 nhóm tính năng tiện ích cốt lõi:
  1. Lọc phòng theo thiết bị (máy chiếu, âm thanh, điều hòa, sức chứa...).
  2. Xuất dữ liệu lịch đặt phòng & thống kê ra Excel/CSV.
  3. Gửi thông báo nhắc lịch tự động qua Email & Telegram Bot.
  4. Đánh giá sao & phản hồi tình trạng thiết bị phòng.
- **Đối tượng sử dụng:** Sinh viên, Giảng viên (`@tlu.edu.vn`), và Quản trị viên (Admin/Phòng Quản trị Thiết bị).

---

## 2. Dự Đoán & Chi Tiết Chức Năng

### 2.1. Chức năng nền tảng (Kế thừa/Tích hợp từ Nhóm Cơ bản)
- **Đăng nhập SSO / OAuth2:** Chỉ cho phép tài khoản `@tlu.edu.vn`.
- **Xem lịch phòng theo tuần:** Giao diện lịch trực quan (Calendar View), phân biệt trạng thái (Trống / Đã đặt / Chờ duyệt).
- **Đặt & Hủy phòng chống trùng:** Kiểm tra xung đột thời gian thực (real-time conflict check) trước khi lưu đơn.
- **Trang Admin duyệt đơn:** Phê duyệt, từ chối kèm lý do.

### 2.2. Chức năng trọng tâm — Nhóm Tiện ích

#### A. Bộ lọc phòng theo máy chiếu & thiết bị
- **Tìm kiếm & Lọc đa tiêu chí:**
  - Lọc theo có/không có **máy chiếu** (hoặc màn hình TV, bảng tương tác).
  - Lọc theo tình trạng máy chiếu (Hoạt động tốt / Đang bảo trì).
  - Lọc kết hợp: Tòa nhà, tầng, sức chứa, khung giờ trống.
- **Hiển thị trực quan:** Gắn badge/icon thiết bị ngay trên thẻ phòng để người dùng nhận biết nhanh.

#### B. Xuất dữ liệu Excel / CSV
- **Dành cho Admin / Giảng viên:**
  - Xuất danh sách lịch đặt phòng theo ngày, tuần, tháng hoặc theo từng phòng/tòa nhà.
  - Xuất báo cáo tần suất sử dụng phòng và thống kê số lượt hủy/duyệt.
  - Hỗ trợ 2 định dạng chuẩn: `.xlsx` (có định dạng bảng, tiêu đề) và `.csv` (UTF-8 có BOM để không lỗi font tiếng Việt khi mở bằng Excel).

#### C. Gửi Email / Telegram nhắc lịch tự động
- **Cấu hình nhắc lịch (Cron Job / Queue):**
  - Gửi thông báo ngay khi đơn đặt phòng được **Duyệt** hoặc **Từ chối**.
  - Gửi nhắc lịch tự động trước giờ sử dụng phòng (ví dụ: trước 30 phút hoặc 1 ngày).
- **Đa kênh:**
  - **Email:** Gửi qua SMTP / Gmail API / Resend tới địa chỉ `@tlu.edu.vn`.
  - **Telegram:** Người dùng liên kết tài khoản với Telegram Bot của trường để nhận tin nhắn tức thì (kèm thông tin phòng, giờ, mã đơn).

#### D. Đánh giá sao thiết bị
- **Sau khi kết thúc ca sử dụng:**
  - Hệ thống mở form đánh giá 1–5 sao cho từng hạng mục: Máy chiếu, Âm thanh/Mic, Điều hòa, Vệ sinh.
  - Cho phép đính kèm ghi chú nhanh (ví dụ: *"Máy chiếu mờ"*, *"Hết pin mic"*) hoặc ảnh minh họa.
- **Tổng hợp cho Admin:**
  - Tính điểm trung bình sao của từng phòng.
  - Tự động cảnh báo cho bộ phận kỹ thuật nếu phòng bị đánh giá dưới 3 sao liên tiếp.

---

## 3. Đề Xuất Kiến Trúc Kỹ Thuật (Tham Khảo)

| Thành phần | Công nghệ đề xuất | Lý do lựa chọn |
| :--- | :--- | :--- |
| **Frontend** | Next.js / React + Tailwind CSS | Giao diện nhanh, dễ làm bộ lọc và lịch tuần |
| **Backend** | Node.js (Express/NestJS) hoặc Python (FastAPI) | Xử lý tốt API, Cron Job nhắc lịch, xuất file |
| **Database** | PostgreSQL | Đảm bảo toàn vẹn dữ liệu, chống trùng lịch đặt phòng |
| **Xuất Excel/CSV** | `exceljs` (Node.js) hoặc `openpyxl` (Python) | Nhẹ, hỗ trợ tiếng Việt và định dạng bảng tốt |
| **Thông báo** | Telegram Bot API + Nodemailer / Resend | Miễn phí (Telegram) và chi phí thấp (Email) |
| **Hosting** | VPS (1–2 vCPU, 2GB RAM) hoặc Cloud PaaS | Đủ tải cho quy mô trường học |

---

## 4. Dự Đoán Chi Phí Dự Án

Chi phí được ước tính theo 2 giai đoạn: **Chi phí xây dựng ban đầu** và **Chi phí vận hành hàng tháng**.

### 4.1. Chi phí phát triển (Làm mới / Thuê ngoài hoặc Đồ án)
*Giả định thực hiện bởi nhóm 2–3 sinh viên/lập trình viên trong 4–6 tuần (khoảng 160–200 giờ công).*

| Hạng mục | Ước tính thời gian | Chi phí tham khảo (VNĐ) | Ghi chú |
| :--- | :--- | :--- | :--- |
| Phân tích nghiệp vụ & Thiết kế UI/UX | 20 giờ | 3.000.000 – 5.000.000 | Wireframe lịch, bộ lọc, trang admin |
| Phát triển Nhóm Cơ bản (Auth, Lịch, Đặt/Duyệt) | 60 giờ | 10.000.000 – 15.000.000 | Nền tảng bắt buộc để chạy tiện ích |
| Lọc phòng theo thiết bị & máy chiếu | 20 giờ | 3.000.000 – 4.500.000 | Query tối ưu + UI filter |
| Xuất Excel / CSV & Thống kê | 20 giờ | 3.000.000 – 4.500.000 | Export theo bộ lọc, xử lý UTF-8 |
| Tích hợp Email & Telegram Bot nhắc lịch | 25 giờ | 4.000.000 – 6.000.000 | Webhook Telegram + Cron Job |
| Đánh giá sao thiết bị & Cảnh báo Admin | 25 giờ | 4.000.000 – 6.000.000 | Rating 1–5 sao + Dashboard |
| Kiểm thử (Testing) & Triển khai (Deploy) | 20 giờ | 3.000.000 – 4.000.000 | Test chống trùng lịch, load test nhẹ |
| **Tổng chi phí phát triển (ước tính)** | **~190 giờ** | **30.000.000 – 45.000.000 VNĐ** | *Nếu làm đồ án sinh viên: 0 VNĐ nhân công* |

### 4.2. Chi phí hạ tầng & dịch vụ hàng tháng (Vận hành)

| Hạng mục | Chi phí / Tháng (VNĐ) | Ghi chú |
| :--- | :--- | :--- |
| **Server / VPS + Database** | 150.000 – 350.000 | VPS cơ bản (2GB RAM) hoặc Render/Railway |
| **Tên miền (Domain)** | ~25.000 | Quy đổi từ ~300.000 VNĐ/năm (nếu dùng subdomain trường thì 0 VNĐ) |
| **Telegram Bot API** | 0 VNĐ | Miễn phí hoàn toàn |
| **Dịch vụ gửi Email (SMTP/Resend)** | 0 – 200.000 | Miễn phí gói cơ bản (3.000–10.000 email/tháng) |
| **Tổng chi phí vận hành / tháng** | **~175.000 – 575.000 VNĐ** | Rất tiết kiệm, phù hợp quy mô nội bộ trường |

---

## 5. Lộ Trình Triển Khai Đề Xuất (4 Tuần)

- **Tuần 1:** Chốt yêu cầu, thiết kế CSDL (User, Room, Equipment, Booking, Rating), dựng Auth `@tlu.edu.vn`.
- **Tuần 2:** Hoàn thiện đặt/hủy chống trùng, trang Admin duyệt đơn, và **Bộ lọc phòng theo máy chiếu**.
- **Tuần 3:** Xây dựng **Xuất Excel/CSV** và tích hợp **Telegram Bot + Email nhắc lịch**.
- **Tuần 4:** Xây dựng **Đánh giá sao thiết bị**, kiểm thử toàn hệ thống và triển khai thực tế.
