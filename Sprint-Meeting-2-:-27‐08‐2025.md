# User story 3: Module 1 - Giới thiệu PHP

## 1.6 Giới thiệu Laravel

**Laravel** là một **framework PHP hiện đại, mã nguồn mở**, được thiết kế để phát triển ứng dụng web nhanh chóng, an toàn và dễ bảo trì.

### Đặc điểm chính:

* **Cú pháp rõ ràng**, dễ đọc.
* Có sẵn hệ thống **routing, middleware, session, cache**.
* **ORM Eloquent** mạnh mẽ để làm việc với cơ sở dữ liệu.
* **Blade Template Engine** để tách HTML và logic.
* Hỗ trợ **Queue, Event, Notification, Authentication** (xác thực người dùng).

---

## 1.7 Cài đặt môi trường phát triển Laravel

### Yêu cầu hệ thống

* **PHP >= 8.1**
* **Composer** (trình quản lý gói PHP)
* **Database**: MySQL/PostgreSQL/SQLite
* **Node.js + npm** (nếu cần frontend build)

### Các bước cài đặt

1.  **Cài Composer**: Truy cập [https://getcomposer.org](https://getcomposer.org) và làm theo hướng dẫn.
2.  **Tạo project Laravel mới**:
    ```bash
    composer create-project laravel/laravel example-app
    ```
3.  **Chạy server phát triển**:
    ```bash
    cd example-app
    php artisan serve
    ```
4.  Truy cập **http://127.0.0.1:8000** để xem kết quả.
5.  **Cấu hình `.env`** (file cấu hình môi trường):
    ```ini
    APP_NAME="MyApp"
    APP_ENV=local
    APP_KEY=base64:...
    APP_URL=http://localhost

    DB_CONNECTION=mysql
    DB_HOST=127.0.0.1
    DB_PORT=3306
    DB_DATABASE=myapp
    DB_USERNAME=root
    DB_PASSWORD=
    ```

### Công cụ hỗ trợ

* **Laravel Sail**: Môi trường **Docker** chính thức cho Laravel.
* **Valet** (Mac) hoặc **Laragon** (Windows): Môi trường dev nhanh gọn.

---

## 1.8 Cấu trúc code Laravel

Sau khi cài đặt, Laravel có cấu trúc thư mục như sau:

<img width="297" height="362" alt="image" src="https://github.com/user-attachments/assets/92dd56d9-b618-4db0-9c3d-da30ec886a55" />
***

### Vai trò chính

* `app/`: Chứa **logic chính** của ứng dụng.
    * `Models`: Ánh xạ bảng DB.
    * `Http/Controllers`: Xử lý request.
    * `Http/Middleware`: Lọc request/response.
* `routes/web.php`: Định nghĩa **URL** cho ứng dụng web.
* `resources/views`: Chứa **Blade template** (giao diện).
* `database/migrations`: Định nghĩa **cấu trúc DB**.

---


# User story 4: Tạo project Laravel mới

## 2.1 Tạo project mới

Sử dụng câu lệnh **Composer** để tạo project Laravel mới:

```bash
composer create-project laravel/laravel src-tmp

```

## 2.2 Chạy server phát triển

Để khởi động máy chủ phát triển (development server) của Laravel:

1.  **Di chuyển vào thư mục project:**
    ```bash
    cd src-tmp    ```
2.  **Khởi chạy server bằng Artisan:**
    ```bash
    php artisan serve
    ```
<img width="494" height="74" alt="image" src="https://github.com/user-attachments/assets/6bf4ab8e-4403-4aa8-8a03-8f2e0ac0da4a" />

    *Truy cập ứng dụng tại địa chỉ hiển thị, thường là `http://127.0.0.1:8000`.*