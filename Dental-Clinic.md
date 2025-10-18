# Dental Clinic — Project Overview

Mục lục

- Giới thiệu về dự án
- Công nghệ sử dụng
- Phương pháp phát triển
- Sprint / milestones
- Chức năng hệ thống
- Product Backlog
- Thiết kế hệ thống
- Hướng dẫn cài đặt & chạy (local)
- Demo & kiểm tra nhanh

---

## 1. Giới thiệu về dự án

`dental-clinic` là một ứng dụng quản lý phòng khám nha khoa được xây dựng bằng Laravel. Ứng dụng có hai phần chính: giao diện quản trị (admin) để quản lý dịch vụ, bác sĩ, bệnh nhân, lịch hẹn, hình ảnh; và phần front-end (public) phục vụ hiển thị dịch vụ, gallery, và chức năng đặt lịch/đăng ký khám.

Ứng dụng hỗ trợ:

- Quản lý bệnh nhân (hồ sơ, thông tin liên lạc)
- Quản lý lịch hẹn (appointments) và trạng thái thanh toán
- Quản lý dịch vụ, bác sĩ, gallery, banners
- Giao diện admin với quyền truy cập và thông báo (toast)

## 2. Công nghệ sử dụng

- Backend: Laravel (10+), PHP 8.1+
- Database: SQLite (local dev) / MySQL (production)
- Frontend: Blade templates, Bootstrap, HTMX (partial/ajax), Bootstrap Icons
- Authentication: Laravel guards + policies
- Deployment: Railway / PHP built-in server for local tests
- Tools: Composer, NPM (optional), Git, VS Code, SQLite CLI

## 3. Phương pháp phát triển

- Theo phương pháp Agile (làm theo Sprint ngắn)
- Quản lý phiên bản bằng Git (GitHub)
- Kiểm thử thủ công và một vài unit/integration test (PHPUnit)
- Sử dụng migrations + seeders để dựng dữ liệu mẫu

## 4. Sprint metting 
* -[Sprint Meeting 1: 19‐08‐2025](https://github.com/GGTuanAnh/dental-clinic/wiki/Sprint-Meeting-1:-19%E2%80%9008%E2%80%902025)
* -[Sprint Meeting 2 : 27‐08‐2025](https://github.com/GGTuanAnh/dental-clinic/wiki/Sprint-Meeting-2-:-27%E2%80%9008%E2%80%902025)
* -[Sprint Meeting 3 : 09‐09‐2025](https://github.com/GGTuanAnh/dental-clinic/wiki/Sprint-Meeting-3-:-09%E2%80%9009%E2%80%902025)
* -[Sprint Meeting 4 : 16‐09‐2025](https://github.com/GGTuanAnh/dental-clinic/wiki/Sprint-Meeting-4-:-16%E2%80%9009%E2%80%902025)
* -[Sprint Meeting 5: 23‐09‐2025](https://github.com/GGTuanAnh/dental-clinic/wiki/Sprint-Meeting-5:-23%E2%80%9009%E2%80%902025)
* -[Sprint Meeting 6: 30‐09‐2025](https://github.com/GGTuanAnh/dental-clinic/wiki/Sprint-Meeting-6:-30%E2%80%9009%E2%80%902025)-
* -[Sprint Meeting 7 : 10‐07‐2025](https://github.com/GGTuanAnh/dental-clinic/wiki/Sprint-Meeting-7-:-10%E2%80%9007%E2%80%902025)

## 5. Chức năng hệ thống

Client / Admin (tóm tắt):

- Hồ sơ bệnh nhân: xem, chỉnh sửa (tên, số điện thoại, giới tính, ngày sinh, địa chỉ)
- Lịch hẹn: tạo, cập nhật trạng thái, trường `appointment_at`, `status`, `paid_at`, tổng tiền
- Dịch vụ (Services): CRUD, upload ảnh, phân trang
- Bác sĩ: CRUD, upload ảnh
- Gallery & Banners: quản lý ảnh hiển thị
- Dashboard admin: số liệu tổng quan, thống kê đơn giản
- API endpoints: một số API public/protected nằm dưới prefix `/v1` (ví dụ: `v1/services`, `v1/appointments`)

## 6. Product Backlog

- ✅ Hồ sơ bệnh nhân: xem/ chỉnh sửa/ tìm kiếm
- ✅ Lịch hẹn: seed dữ liệu, quản lý trạng thái
- ✅ Quản lý dịch vụ & bác sĩ
- ✅ Upload ảnh & gallery
- ✅ Small admin UX improvements (toasts, HTMX partials)
- 🔄 Unify admin layout and styles across pages (ongoing)
- 🔄 Add tests & CI (planned)

## 7. Thiết kế hệ thống

- Kiến trúc: MVC (Laravel) + Service Layer cho business logic nặng
- Middleware: `auth` / `CheckAdmin` cho admin routes
- Policies: kiểm soát actions CRUD (ví dụ update patient)
- Các model chính: `Patient`, `Appointment`, `Service`, `Doctor`, `User`, `Banner`, `GalleryImage`
- Quan hệ cơ bản:
  - Patient hasMany Appointment
  - Appointment belongsTo Patient, Service, Doctor
  - Service hasMany Appointments

## 8. Hướng dẫn cài đặt & chạy (local)

> Lưu ý: trong repo này Laravel app chính nằm trong thư mục `src-tmp/`.

Yêu cầu:

- PHP 8.1+
- Composer
- SQLite (hoặc MySQL nếu bạn muốn dùng MySQL)

Các bước nhanh:

```powershell
# 1. vào thư mục ứng dụng
cd src-tmp

# 2. cài composer dependencies
composer install

# 3. copy .env
copy .env.example .env   # PowerShell

# 4. (local dev) dùng SQLite file ở repo root
#    chỉnh .env: DB_CONNECTION=sqlite, DB_DATABASE=../database/database.sqlite

# 5. tạo file sqlite nếu chưa có
mkdir ..\database -ErrorAction SilentlyContinue
ni ..\database\database.sqlite -Force | Out-Null

# 6. chạy migrate + seed
php artisan migrate --force
php artisan db:seed --class=DatabaseSeeder --force

# 7. (nếu cần) tạo storage link
php artisan storage:link

# 8. chạy server
php artisan serve

# Truy cập (local):
# - Admin: http://127.0.0.1:8000/admin
# - Frontend: http://127.0.0.1:8000/
```

Special note: repository contains a helper `src-tmp/check_db.php` (was used during debugging) — it may have been removed. The canonical local DB file used during development is `database/database.sqlite` at repo root and `src-tmp/.env` should point to it via `DB_DATABASE=../database/database.sqlite`.

## 9. Demo & kiểm tra nhanh

- Các route API public/protected (ví dụ trong project):
  - `GET /v1/services` — trả JSON danh sách dịch vụ
  - `POST /v1/login` — trả token (Sanctum)
  - `GET /v1/appointments` — yêu cầu Bearer token

Ví dụ kiểm tra nhanh:

```bash
# lấy services
curl http://127.0.0.1:8000/v1/services

# login (lấy token)
curl -X POST http://127.0.0.1:8000/v1/login -H "Content-Type: application/json" -d '{"email":"admin@example.com","password":"secret"}'

# gọi endpoint chứa dữ liệu bệnh nhân/hồ sơ
curl http://127.0.0.1:8000/admin/patients
```