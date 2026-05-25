# 🎓 HỆ THỐNG ĐIỂM DANH KHUÔN MẶT - 3 VAI TRÒ

## 🔐 Phân Quyền Hệ Thống

### 👑 **ADMIN** (Quản trị viên)
- ✅ Toàn quyền quản lý hệ thống
- ✅ Quản lý sinh viên (thêm/xóa)
- ✅ Đăng ký khuôn mặt
- ✅ Quản lý danh mục (Khoa, Lớp, Môn học, Giảng viên, Lịch học)
- ✅ Xem điểm danh và cảnh báo

### 👨‍🏫 **GIẢNG VIÊN**
- ✅ Đăng ký khuôn mặt cho sinh viên
- ✅ Xem điểm danh
- ✅ Xem cảnh báo sinh viên
- ❌ Không thể quản lý danh mục hệ thống

### 👨‍🎓 **SINH VIÊN**
- ✅ Xem điểm danh
- ✅ Xem cảnh báo của bản thân
- ❌ Không thể đăng ký khuôn mặt
- ❌ Không thể quản lý dữ liệu

---

## 🗄️ Cài Đặt Database

```sql
-- Chạy script SQL đầy đủ trong file Database/scripts.sql
-- Hoặc chỉ thêm bảng NGUOI_DUNG:

CREATE TABLE NGUOI_DUNG (
    MaNguoiDung VARCHAR(50) PRIMARY KEY,
    MatKhau VARCHAR(255) NOT NULL,
    HoTen NVARCHAR(100) NOT NULL,
    VaiTro VARCHAR(20) NOT NULL CHECK (VaiTro IN ('admin', 'giangvien', 'sinhvien')),
    TrangThai BIT DEFAULT 1
);

-- Thêm tài khoản mẫu
INSERT INTO NGUOI_DUNG (MaNguoiDung, MatKhau, HoTen, VaiTro)
VALUES
('admin', 'admin123', N'Quản trị viên', 'admin'),
('GV001', 'gv123', N'Nguyễn Thị Giảng Viên', 'giangvien'),
('B21DCCN001', 'sv123', N'Trần Văn Sinh Viên', 'sinhvien');
```

---

## 🚀 Khởi Động

### Backend:
```bash
cd Backend
pip install -r requirements.txt
python main.py
```

### Frontend:
```bash
cd Fontend
npm install
npm run dev
```

Truy cập: **http://localhost:5173**

---

## 🔑 Tài Khoản Demo

| Vai trò | Username | Password | Quyền hạn |
|---------|----------|----------|-----------|
| 👑 Admin | `admin` | `admin123` | Toàn quyền |
| 👨‍🏫 Giảng viên | `GV001` | `gv123` | Đăng ký khuôn mặt, xem dữ liệu |
| 👨‍🎓 Sinh viên | `B21DCCN001` | `sv123` | Chỉ xem |

---

## 🎨 Giao Diện Mới

### Màu sắc:
- **Primary:** Blue (#3b82f6)
- **Secondary:** Purple (#8b5cf6)
- **Accent:** Cyan (#06b6d4)
- **Background:** Dark gradient (Navy → Indigo → Purple)

### Font chữ:
- **Inter** - Modern, clean, professional

### Đặc điểm:
- ✨ Glass-morphism design
- 🎭 Role badges với màu riêng biệt
- 🌊 Smooth transitions
- 📱 Responsive layout

---

## 🔧 API Endpoints

### Công khai:
- `POST /api/login` - Đăng nhập

### Yêu cầu đăng nhập:
- `GET /api/students` - Xem sinh viên
- `GET /api/data/{table}` - Xem dữ liệu
- `GET /api/schedules` - Xem lịch học
- `POST /api/face/recognize` - Nhận diện
- `GET /api/warnings` - Xem cảnh báo

### Yêu cầu Giảng viên hoặc Admin:
- `POST /api/face/register` - Đăng ký khuôn mặt

### Chỉ Admin:
- `POST /api/students` - Thêm sinh viên
- `DELETE /api/students/{masv}` - Xóa sinh viên
- `POST /api/data/{table}` - Thêm dữ liệu
- `DELETE /api/data/{table}/{id_col}/{id_val}` - Xóa dữ liệu

---

## 📝 Thêm Tài Khoản

### Thêm Giảng viên:
```sql
-- 1. Thêm vào bảng GIANG_VIEN
INSERT INTO GIANG_VIEN (MaGiangVien, HoTen, Email, MaKhoa)
VALUES ('GV002', N'Trần Văn B', 'gv002@school.edu.vn', 'CNTT');

-- 2. Thêm tài khoản đăng nhập
INSERT INTO NGUOI_DUNG (MaNguoiDung, MatKhau, HoTen, VaiTro)
VALUES ('GV002', 'password123', N'Trần Văn B', 'giangvien');
```

### Thêm Sinh viên:
```sql
-- 1. Thêm vào bảng SINH_VIEN
INSERT INTO SINH_VIEN (MaSinhVien, HoTen, NgaySinh, GioiTinh, Email, MaLop)
VALUES ('B21DCCN002', N'Nguyễn Văn C', '2003-05-15', N'Nam', 'sv002@school.edu.vn', 'D21CN1');

-- 2. Thêm tài khoản đăng nhập
INSERT INTO NGUOI_DUNG (MaNguoiDung, MatKhau, HoTen, VaiTro)
VALUES ('B21DCCN002', 'password123', N'Nguyễn Văn C', 'sinhvien');
```

---

## 🛡️ Bảo Mật

- JWT token với thời gian hết hạn 8 giờ
- Middleware kiểm tra quyền trên mỗi endpoint
- Auto logout khi token hết hạn
- Role-based access control (RBAC)

**Khuyến nghị production:**
- Mã hóa mật khẩu bằng bcrypt
- Sử dụng HTTPS
- Thêm rate limiting
- Audit logging

---

## 🎯 Luồng Hoạt Động

1. **Đăng nhập** → Nhận JWT token + role
2. **Frontend** lưu token vào localStorage
3. **Mọi request** gửi kèm token trong header
4. **Backend** verify token → kiểm tra role → cho phép/từ chối
5. **Frontend** hiển thị menu theo role

---

**Tác giả:** Từ Văn Hải  
**Cập nhật:** 2026-05-25  
**Version:** 2.0 - Multi-role System
