# LỮ HÀNH VIỆT — MẠNG XÃ HỘI & NHẬT KÝ DU LỊCH TRỰC TUYẾN
**Bài tập lớn cuối học kỳ — Học phần: Lập trình Web (`RIPT1306-20261-02`)**
- **Nhóm thực hiện:** Nhóm 9 (`9_RIPT1306-20261-02_LTW_CuoiKy`)
- **Kiến trúc:** Full-Stack React 19 + TypeScript + Redux Toolkit + Node.js/Express + MongoDB Atlas + Socket.IO

---

## 1. Cấu trúc thư mục dự án (Client & Server)
- **`frontend/` (Client):** Ứng dụng React 19 + TypeScript + Tailwind CSS v4 + Redux Toolkit + React-Leaflet.
- **`backend/` (Server):** Hệ thống RESTful API Express.js + Mongoose ODM (MongoDB Atlas) + Socket.IO + Nodemailer OTP.
- **`server.ts`:** Điểm khởi chạy tích hợp Server API, WebSocket và phục vụ giao diện Client.

---

## 2. Hướng dẫn Cài đặt & Khởi chạy trên máy Local

### Bước 1: Cài đặt thư viện
Yêu cầu máy tính đã cài đặt **Node.js (v18 trở lên)**. Mở Terminal tại thư mục gốc của dự án và chạy:
```bash
npm install
```

### Bước 2: Cấu hình biến môi trường (`.env`)
Tạo file `.env` tại thư mục gốc (hoặc sao chép từ file `.env.example`):
```env
PORT=3000
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/travel_journal?retryWrites=true&w=majority
JWT_SECRET=luhanhviet_super_secret_jwt_key_2026
SMTP_USER=luhanhvietltw@gmail.com
SMTP_PASS=<mat_khau_ung_dung_16_ky_tu>
```
*(Nếu không khai báo `MONGODB_URI`, hệ thống tự động chạy với cơ sở dữ liệu JSON cục bộ tại `backend/data/db.json` để có thể chấm điểm và kiểm thử ngay lập tức).*

### Bước 3: Chạy Script khởi tạo dữ liệu mẫu (Seed Database)
Để khởi tạo dữ liệu mẫu và đồng bộ lên MongoDB Atlas, chạy lệnh:
```bash
npm run seed
```

### Bước 4: Khởi chạy ứng dụng
- **Chế độ phát triển (Development):**
  ```bash
  npm run dev
  ```
- **Chế độ sản phẩm (Production Build & Start):**
  ```bash
  npm run build
  npm run start
  ```
Sau khi chạy, mở trình duyệt tại địa chỉ: **[http://localhost:3000](http://localhost:3000)**

---

## 3. Tài khoản Demo cho từng vai trò (Admin & Thành viên)

Giảng viên có thể đăng nhập trực tiếp tại trang `/login` bằng **Email** hoặc **Username** với các tài khoản có sẵn sau (hoặc dùng nút **Đăng nhập bằng Google**):

| Vai trò (Role) | Email / Username đăng nhập | Mật khẩu | Quyền hạn chính |
|:---|:---|:---|:---|
| **Quản trị viên (`admin`)** | • Email: `2k7nguyenquan@gmail.com`<br>• Username: `nguyenquan` | `123456789` | • Toàn quyền thành viên<br>• Truy cập trang **Quản trị (`/admin`)**<br>• Ẩn/hiện bài viết, xử lý báo cáo vi phạm, khóa/mở khóa tài khoản |
| **Thành viên (`member`)** | • Email: `luhanhvietltw@gmail.com`<br>• Username: `minhanh_travel` | `123456789` | • Đăng bài viết hành trình, định vị GPS, bình luận 2 cấp, thả tim, lưu bài<br>• Nhắn tin thời gian thực (Socket.IO), chia sẻ bài viết, ghim tin nhắn<br>• Xem bản đồ hành trình & cài đặt quyền riêng tư |

---

## 4. Liên kết triển khai thực tế (Cloud Deployment)
- **Web Application & Server (Render.com):** *(https://lu-hanh-viet.onrender.com/)*
- **Cơ sở dữ liệu đám mây:** MongoDB Atlas (`database: travel_journal`)
