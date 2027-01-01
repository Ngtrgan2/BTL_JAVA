# AN Luxury — Website Thương Mại Điện Tử Trang Sức Cao Cấp

Bài tập lớn bộ môn JavaScript và lập trình Web, Nền tảng thương mại điện tử full-stack cho cửa hàng trang sức cao cấp **AN Luxury**, xây dựng bằng **Node.js thuần (HTTP module)**, **MongoDB**, **Socket.IO** và tích hợp trợ lý tư vấn **AI (Google Gemini)**.

## Tính năng nổi bật

### Phía khách hàng (Storefront)
- **Danh mục & chi tiết sản phẩm:** Lọc theo loại trang sức, tìm kiếm, xem ảnh/video sản phẩm, lượt thích và chia sẻ SEO (`/share/product/:id`).
- **Giỏ hàng & thanh toán:** Quản lý giỏ hàng, áp dụng mã giảm giá (`/api/discounts/validate/:code`), đặt hàng và xuất hóa đơn (`invoice.html`).
- **Tài khoản & bảo mật:** Đăng ký, đăng nhập (JWT + bcrypt), **Google Sign-In**, quên/đặt lại mật khẩu, quản lý hồ sơ và danh sách yêu thích.
- **Đặt lịch tư vấn & bảo hành:** Đặt lịch hẹn tại cửa hàng (`booking.html`), tra cứu bảo hành theo mã (`bao-hanh.html`), xem tin tức & bình luận sản phẩm.
- **Chat trực tuyến & Trợ lý AI:** Tư vấn real-time qua **Socket.IO** kết hợp AI chatbot dùng **Google Gemini** (`@google/genai`).

### Phía quản trị (Admin & Staff Dashboard)
- Trang quản trị riêng tại `/pages/admin/` gồm: **Dashboard**, **Quản lý sản phẩm** (hỗ trợ giảm giá hàng loạt), **Đơn hàng**, **Doanh thu**, **Khách hàng** (phân quyền, khóa/mở tài khoản), **Mã giảm giá**, **Đặt lịch**, **Bảo hành**, **Tin tức**, **Chat hỗ trợ**, và **Cài đặt hệ thống**.

## Công nghệ sử dụng

- **Backend:** Node.js (`http` module), Custom REST Router (`router.js`), Socket.IO (`4.8.x`)
- **Database:** MongoDB (`mongodb` native driver `7.x`)
- **Auth & Security:** JWT (`jsonwebtoken`), `bcryptjs`, Google Auth Library
- **AI Integration:** Google Gemini API (`@google/genai`)
- **Frontend:** HTML5, CSS3, Vanilla JavaScript (Fetch API, Socket.IO Client)

## Cấu trúc thư mục

```text
jewelry-luxury/
├── server.js               # Entry point: HTTP server, MongoDB & Socket.IO
├── db.js                   # Cấu hình kết nối MongoDB
├── router.js               # Định tuyến REST API và phục vụ static files
├── utils.js                # Helpers: parse body, verify JWT, validate ObjectId
├── controllers/            # Business logic theo từng domain (MVC)
│   ├── aiController.js
│   ├── bookingController.js
│   ├── chatController.js
│   ├── commentController.js
│   ├── discountController.js
│   ├── newsController.js
│   ├── orderController.js
│   ├── productController.js
│   ├── settingsController.js
│   ├── userController.js
│   └── warrantyController.js
├── database/               # Dữ liệu JSON mẫu (MongoDB collections)
├── scripts/
│   └── seed/               # Các script khởi tạo dữ liệu mẫu
│       ├── seed.js
│       ├── seed_products.js
│       ├── seed_users.js
│       └── seed_warranties.js
├── public/                 # Giao diện người dùng & tài nguyên tĩnh
│   ├── css/
│   ├── js/
│   ├── images/
│   └── pages/              # Trang khách hàng & /pages/admin/
├── .env.example            # Mẫu cấu hình biến môi trường
├── .gitignore
└── package.json
```

## Hướng dẫn cài đặt và chạy local

### 1. Cài đặt dependencies
```bash
npm install
```

### 2. Cấu hình biến môi trường
Sao chép `.env.example` thành `.env` và điền thông tin của bạn:
```bash
cp .env.example .env
```
Các biến môi trường:
- `PORT`: Cổng chạy server (mặc định `5000`)
- `MONGO_URI`: Chuỗi kết nối MongoDB local hoặc MongoDB Atlas
- `JWT_SECRET`: Khóa bí mật để ký JWT token
- `GEMINI_API_KEY`: API key cho trợ lý AI Google Gemini

### 3. Khởi tạo dữ liệu mẫu (tùy chọn)
```bash
npm run seed
```

### 4. Chạy server
```bash
# Chế độ production
npm start

# Chế độ development (tự reload với nodemon)
npm run dev
```

Mở trình duyệt tại: `http://localhost:5000`
