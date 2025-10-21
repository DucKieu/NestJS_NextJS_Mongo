# Sales Application - NestJS + Next.js với Clean Architecture

Một ứng dụng bán hàng được xây dựng bằng NestJS (backend) và Next.js (frontend) theo mô hình Clean Architecture, kết nối với MongoDB local.

## 📁 Cấu trúc dự án

```
/
├── backend/                    # NestJS Backend
│   ├── src/
│   │   ├── domain/            # Domain Layer
│   │   │   ├── entities/      # Domain Entities
│   │   │   │   ├── product.entity.ts
│   │   │   │   ├── order.entity.ts
│   │   │   │   └── user.entity.ts
│   │   │   ├── repositories/  # Repository Interfaces
│   │   │   │   ├── product.repository.ts
│   │   │   │   ├── order.repository.ts
│   │   │   │   └── user.repository.ts
│   │   │   └── usecases/      # Business Logic (Use Cases)
│   │   │       ├── product.usecases.ts
│   │   │       ├── order.usecases.ts
│   │   │       └── user.usecases.ts
│   │   ├── infrastructure/    # Infrastructure Layer
│   │   │   ├── database/
│   │   │   │   ├── database.module.ts
│   │   │   │   └── schemas/
│   │   │   │       ├── product.schema.ts
│   │   │   │       ├── order.schema.ts
│   │   │   │       └── user.schema.ts
│   │   │   └── repositories/  # Repository Implementations
│   │   │       ├── product.repository.impl.ts
│   │   │       ├── order.repository.impl.ts
│   │   │       └── user.repository.impl.ts
│   │   ├── application/       # Application Layer
│   │   │   ├── controllers/   # API Controllers
│   │   │   │   ├── product.controller.ts
│   │   │   │   ├── order.controller.ts
│   │   │   │   └── user.controller.ts
│   │   │   ├── services/      # Application Services
│   │   │   │   ├── product.service.ts
│   │   │   │   ├── order.service.ts
│   │   │   │   └── user.service.ts
│   │   │   └── dto/           # Data Transfer Objects
│   │   │       ├── create-product.dto.ts
│   │   │       ├── create-order.dto.ts
│   │   │       └── create-user.dto.ts
│   │   ├── app.module.ts      # Main Application Module
│   │   ├── app.service.ts
│   │   ├── app.controller.ts
│   │   └── main.ts
│   ├── .env                   # Environment Variables
│   ├── package.json
│   └── tsconfig.json
│
├── frontend/                  # Next.js Frontend
│   ├── src/
│   │   ├── app/
│   │   │   ├── layout.tsx     # Root Layout
│   │   │   ├── page.tsx       # Home Page
│   │   │   ├── products/
│   │   │   │   └── page.tsx   # Products List
│   │   │   ├── orders/
│   │   │   │   └── page.tsx   # Orders List
│   │   │   └── create-product/
│   │   │       └── page.tsx   # Create Product Form
│   │   └── globals.css        # Global Styles
│   ├── public/                # Static Assets
│   ├── package.json
│   └── next.config.ts
│
└── README.md                  # Documentation
```

## 🏗️ Kiến trúc Clean Architecture

### Nguyên tắc chính:
1. **Domain Layer** (Lớp miền): Chứa business logic cốt lõi, entities, và interfaces
2. **Application Layer** (Lớp ứng dụng): Orchestrates domain objects, DTOs, và controllers
3. **Infrastructure Layer** (Lớp hạ tầng): Implementations của interfaces, database, external services

### Luồng dữ liệu:
Controller → Service → Use Case → Repository Interface → Repository Implementation → Database

## 📋 Yêu cầu hệ thống

- Node.js (v16 hoặc cao hơn)
- npm hoặc yarn
- MongoDB (chạy local trên port 27017)
- Git

## 🚀 Cài đặt và chạy

### 1. Clone và cài đặt dependencies

```bash
# Cài đặt backend dependencies
cd backend
npm install

# Cài đặt frontend dependencies
cd ../frontend
npm install

# Quay lại thư mục gốc
cd ..
```

### 2. Cấu hình MongoDB

Đảm bảo MongoDB đang chạy trên máy local:

```bash
# Kiểm tra MongoDB service
sudo systemctl status mongod
# hoặc
brew services list | grep mongodb

# Nếu chưa chạy, start MongoDB
sudo systemctl start mongod
# hoặc
brew services start mongodb-community
```

### 3. Cấu hình Environment Variables

Backend đã có file `.env` với cấu hình mặc định:
```
MONGODB_URI=mongodb://localhost:27017/sales-app
```

### 4. Chạy ứng dụng

#### Terminal 1: Backend (NestJS)
```bash
cd backend
npm run start:dev
```
Backend sẽ chạy trên: `http://localhost:3000`

#### Terminal 2: Frontend (Next.js)
```bash
cd frontend
npm run dev
```
Frontend sẽ chạy trên: `http://localhost:3001`

## 📡 API Endpoints

### Products
- `GET /products` - Lấy tất cả sản phẩm
- `GET /products/:id` - Lấy sản phẩm theo ID
- `POST /products` - Tạo sản phẩm mới
- `PUT /products/:id` - Cập nhật sản phẩm
- `DELETE /products/:id` - Xóa sản phẩm

### Orders
- `GET /orders` - Lấy tất cả đơn hàng
- `GET /orders/:id` - Lấy đơn hàng theo ID
- `GET /orders/user/:userId` - Lấy đơn hàng theo User ID
- `POST /orders` - Tạo đơn hàng mới
- `PUT /orders/:id` - Cập nhật đơn hàng
- `DELETE /orders/:id` - Xóa đơn hàng

### Users
- `GET /users` - Lấy tất cả người dùng
- `GET /users/:id` - Lấy người dùng theo ID
- `GET /users/email/:email` - Lấy người dùng theo Email
- `POST /users` - Tạo người dùng mới
- `PUT /users/:id` - Cập nhật người dùng
- `DELETE /users/:id` - Xóa người dùng

## 🎨 Giao diện Frontend

### Trang chính (/)
- Tổng quan ứng dụng
- Navigation menu
- Links đến các trang con

### Trang sản phẩm (/products)
- Hiển thị danh sách sản phẩm dạng grid
- Thông tin: tên, mô tả, giá, tồn kho, danh mục

### Trang đơn hàng (/orders)
- Hiển thị danh sách đơn hàng
- Thông tin: ID đơn hàng, User ID, sản phẩm, tổng tiền, trạng thái, ngày tạo

### Tạo sản phẩm (/create-product)
- Form tạo sản phẩm mới
- Validation phía client
- Redirect về trang sản phẩm sau khi tạo thành công

## ⚠️ Lưu ý quan trọng

### 1. Clean Architecture Implementation
- **Domain Layer**: Không phụ thuộc vào framework, chứa business rules
- **Application Layer**: Sử dụng NestJS decorators, phụ thuộc vào domain
- **Infrastructure Layer**: Implementations cụ thể, có thể thay đổi

### 2. Dependency Injection
- Sử dụng NestJS DI container
- Repositories được inject vào Use Cases
- Use Cases được inject vào Services

### 3. Validation
- Sử dụng `class-validator` cho DTOs
- Validation pipes trong controllers
- Error handling tự động

### 4. Database Schema
- Mongoose schemas cho MongoDB
- Timestamps tự động
- Indexes cho performance

### 5. CORS
- Frontend và backend chạy trên port khác nhau
- Cần cấu hình CORS nếu cần (hiện tại chưa có)

### 6. Error Handling
- Global exception filters (NestJS default)
- Custom error responses
- Logging với NestJS logger

## 🔧 Scripts hữu ích

### Backend
```bash
# Development
npm run start:dev

# Production build
npm run build
npm run start:prod

# Testing
npm run test
npm run test:cov

# Linting
npm run lint
```

### Frontend
```bash
# Development
npm run dev

# Build for production
npm run build
npm run start

# Linting
npm run lint
```

## 🐛 Troubleshooting

### MongoDB Connection Issues
```bash
# Kiểm tra MongoDB đang chạy
ps aux | grep mongod

# Kiểm tra port 27017
netstat -an | grep 27017

# Restart MongoDB
sudo systemctl restart mongod
```

### Port Conflicts
- Backend: `http://localhost:3000`
- Frontend: `http://localhost:3001`
- Nếu conflict, thay đổi port trong `main.ts` (backend) hoặc `next.config.ts` (frontend)

### Build Errors
```bash
# Clear node_modules và reinstall
rm -rf node_modules package-lock.json
npm install

# Clear Next.js cache
cd frontend
rm -rf .next
npm run build
```

## 📚 Công nghệ sử dụng

### Backend
- **NestJS**: Node.js framework
- **MongoDB**: NoSQL database
- **Mongoose**: ODM cho MongoDB
- **TypeScript**: Type safety
- **class-validator**: Validation
- **class-transformer**: Object transformation

### Frontend
- **Next.js**: React framework
- **TypeScript**: Type safety
- **Tailwind CSS**: Utility-first CSS
- **React Hooks**: State management

## 🔄 Mở rộng dự án

### Thêm tính năng mới
1. Authentication/Authorization (JWT)
2. File upload cho hình ảnh sản phẩm
3. Pagination cho danh sách
4. Search và filter
5. Email notifications
6. Payment integration
7. Admin dashboard
8. API documentation (Swagger)

### Cải thiện kiến trúc
1. CQRS pattern
2. Event sourcing
3. Microservices
4. Docker containerization
5. CI/CD pipeline

---

**Tác giả**: AI Assistant
**Ngày tạo**: 2025-10-16
**Phiên bản**: 1.0.0