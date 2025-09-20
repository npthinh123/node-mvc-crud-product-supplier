# 🏢 Product Supplier Management System

Một ứng dụng web CRUD hoàn chỉnh để quản lý nhà cung cấp và sản phẩm, được xây dựng với Node.js, MongoDB và Mongoose theo kiến trúc MVC.

## 📋 Mô tả dự án

Hệ thống quản lý nhà cung cấp và sản phẩm cho phép người dùng:
- Quản lý thông tin nhà cung cấp (tên, địa chỉ, số điện thoại)
- Quản lý sản phẩm (tên, giá, số lượng, nhà cung cấp)
- Thực hiện các thao tác CRUD (Create, Read, Update, Delete)
- Giao diện thân thiện với Bootstrap 5

## 🗄️ Cấu trúc Database

### Bảng Suppliers (Nhà cung cấp)
- `oid`: Thời gian tạo (Timestamp)
- `name`: Tên nhà cung cấp (String, required)
- `address`: Địa chỉ (String, required)
- `phone`: Số điện thoại (String, required)

### Bảng Products (Sản phẩm)
- `oid`: Thời gian tạo (Timestamp)
- `name`: Tên sản phẩm (String, required)
- `price`: Giá (Number, required)
- `quantity`: Số lượng (Number, required)
- `supplierId`: ID nhà cung cấp (ObjectId, FK to Suppliers)

## 🚀 Tính năng

### ✅ Quản lý Nhà cung cấp
- Xem danh sách tất cả nhà cung cấp
- Thêm nhà cung cấp mới
- Chỉnh sửa thông tin nhà cung cấp
- Xóa nhà cung cấp
- Hiển thị thời gian tạo

### ✅ Quản lý Sản phẩm
- Xem danh sách tất cả sản phẩm với thông tin nhà cung cấp
- Thêm sản phẩm mới với giá và số lượng
- Chỉnh sửa thông tin sản phẩm
- Xóa sản phẩm
- Hiển thị thời gian tạo và định dạng giá tiền

### ✅ Giao diện người dùng
- Thiết kế responsive với Bootstrap 5
- Icons đẹp mắt từ Bootstrap Icons
- Hiệu ứng hover và animations
- Trang chủ thông tin dự án

## 🛠️ Công nghệ sử dụng

- **Backend**: Node.js, Express.js
- **Database**: MongoDB với Mongoose ODM
- **Template Engine**: EJS
- **Frontend**: Bootstrap 5, Bootstrap Icons
- **Tools**: method-override, dotenv

## 📁 Cấu trúc thư mục

```
node-mvc-crud-product-supplier/
├── 📁 models/              # Models (Mongoose schemas)
│   ├── Supplier.js         # Model nhà cung cấp
│   └── Product.js          # Model sản phẩm
├── 📁 controllers/         # Controllers (Business logic)
│   ├── supplierController.js
│   └── productController.js
├── 📁 routes/              # Routes (URL handling)
│   ├── supplierRoutes.js
│   └── productRoutes.js
├── 📁 views/               # Views (EJS templates)
│   ├── 📁 partials/
│   │   ├── header.ejs
│   │   └── footer.ejs
│   ├── 📁 suppliers/
│   │   ├── index.ejs
│   │   ├── new.ejs
│   │   └── edit.ejs
│   ├── 📁 products/
│   │   ├── index.ejs
│   │   ├── new.ejs
│   │   └── edit.ejs
│   └── index.ejs
├── 📁 public/              # Static files
│   └── 📁 css/
│       └── style.css
├── 📄 app.js               # Main application file
├── 📄 seed.js              # Database seeding
├── 📄 package.json         # Dependencies
└── 📄 .env                 # Environment variables
```

## ⚙️ Cài đặt và chạy dự án

### Yêu cầu hệ thống
- Node.js (v14 hoặc cao hơn)
- MongoDB (đang chạy trên local hoặc cloud)
- Git

### Bước 1: Clone dự án
```bash
git clone <repository-url>
cd node-mvc-crud-product-supplier
```

### Bước 2: Cài đặt dependencies
```bash
npm install
```

### Bước 3: Cấu hình môi trường
Tạo file `.env` trong thư mục gốc:
```env
MONGO_URI=mongodb://localhost:27017/product-supplier-db
PORT=3000
```

**Lưu ý**: Thay đổi `MONGO_URI` theo cấu hình MongoDB của bạn:
- Local: `mongodb://localhost:27017/product-supplier-db`
- MongoDB Atlas: `mongodb+srv://username:password@cluster.mongodb.net/database`

### Bước 4: Seed dữ liệu mẫu (Tùy chọn)
```bash
npm run seed
```

### Bước 5: Chạy ứng dụng
```bash
# Development mode
npm run dev

# Production mode
npm start
```

Ứng dụng sẽ chạy tại: `http://localhost:3000`

## 🎯 Hướng dẫn sử dụng

### 1. Trang chủ
- Truy cập `http://localhost:3000`
- Xem tổng quan về hệ thống
- Điều hướng đến quản lý Suppliers hoặc Products

### 2. Quản lý Nhà cung cấp
- **Xem danh sách**: `/suppliers`
- **Thêm mới**: Click "Add New Supplier"
- **Chỉnh sửa**: Click "Edit" tại hàng cần sửa
- **Xóa**: Click "Delete" (có xác nhận)

### 3. Quản lý Sản phẩm
- **Xem danh sách**: `/products`
- **Thêm mới**: Click "Add New Product"
- **Chỉnh sửa**: Click "Edit" tại hàng cần sửa
- **Xóa**: Click "Delete" (có xác nhận)

## 🧪 Scripts có sẵn

```bash
npm start          # Chạy ứng dụng
npm run dev        # Chạy với nodemon (auto-reload)
npm run seed       # Tạo dữ liệu mẫu
```

## 🔧 API Endpoints

### Suppliers
- `GET /suppliers` - Lấy danh sách nhà cung cấp
- `GET /suppliers/new` - Form thêm nhà cung cấp
- `POST /suppliers` - Tạo nhà cung cấp mới
- `GET /suppliers/:id` - Xem chi tiết nhà cung cấp
- `GET /suppliers/:id/edit` - Form chỉnh sửa
- `PUT /suppliers/:id` - Cập nhật nhà cung cấp
- `DELETE /suppliers/:id` - Xóa nhà cung cấp

### Products
- `GET /products` - Lấy danh sách sản phẩm
- `GET /products/new` - Form thêm sản phẩm
- `POST /products` - Tạo sản phẩm mới
- `GET /products/:id` - Xem chi tiết sản phẩm
- `GET /products/:id/edit` - Form chỉnh sửa
- `PUT /products/:id` - Cập nhật sản phẩm
- `DELETE /products/:id` - Xóa sản phẩm

## 🎨 Giao diện

- **Framework**: Bootstrap 5.3.2
- **Icons**: Bootstrap Icons
- **Responsive**: Tương thích mọi thiết bị
- **Theme**: Modern, professional
- **Colors**: Primary blue theme

## 🐛 Xử lý lỗi thường gặp

### Lỗi kết nối MongoDB
```
Error: connect ECONNREFUSED ::1:27017
```
**Giải pháp**: Kiểm tra MongoDB đã khởi động và MONGO_URI đúng

### Lỗi Port đã được sử dụng
```
Error: listen EADDRINUSE :::3000
```
**Giải pháp**: Thay đổi PORT trong file .env hoặc tắt ứng dụng đang chạy

### Lỗi Module not found
```
Error: Cannot find module 'express'
```
**Giải pháp**: Chạy `npm install` để cài đặt dependencies

## 🤝 Đóng góp

1. Fork dự án
2. Tạo feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Mở Pull Request

## 📝 License

Dự án này được phân phối dưới giấy phép ISC. Xem file `LICENSE` để biết thêm chi tiết.

## 👨‍💻 Tác giả

- **Nguyễn Phước Thịnh**
- Email: [thinh98.tt2@gmail.com]
- GitHub: [npthinh123]

## 📞 Hỗ trợ

Nếu bạn gặp vấn đề hoặc có câu hỏi, vui lòng tạo issue trên GitHub hoặc liên hệ trực tiếp.

---
⭐ **Nếu dự án hữu ích, hãy cho một star!** ⭐