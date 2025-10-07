
## User Story 13: Triển khai thư viện PHP trong Laravel  

Trong phát triển ứng dụng với **Laravel**, việc tích hợp các thư viện PHP bên ngoài đóng vai trò quan trọng nhằm mở rộng chức năng cho hệ thống. Laravel sử dụng **Composer** làm công cụ quản lý gói, cho phép cài đặt và quản lý phiên bản thư viện một cách tự động và hiệu quả.  

### Quy trình triển khai thư viện:
1. Sử dụng lệnh `composer require <tên-thư-viện>` để cài đặt.  
2. Composer sẽ tải thư viện về thư mục `vendor/` và cập nhật thông tin trong tập tin `composer.json`.  
3. Trong trường hợp thư viện yêu cầu, cần đăng ký thêm **Service Provider** hoặc sử dụng **Facade** để truy cập dễ dàng.  
4. Laravel hỗ trợ **Dependency Injection**, giúp tích hợp thư viện tuân theo nguyên tắc OOP và dễ bảo trì.  

---

## User Story 14: An toàn session và bảo vệ CSRF  

### An toàn session
Trong Laravel, **session** lưu trữ dữ liệu tạm thời của người dùng. Framework hỗ trợ nhiều cơ chế: file, cookie, database, Redis.  

Để đảm bảo an toàn:  
- Laravel tự động mã hóa và ký dữ liệu session.  
- Cookie session được gắn thuộc tính `HttpOnly` và `SameSite`, ngăn chặn nguy cơ tấn công **XSS** hoặc **Session Hijacking**.  

### Bảo vệ CSRF
Một trong những nguy cơ phổ biến là **Cross-Site Request Forgery (CSRF)**.  

Laravel cung cấp cơ chế chống CSRF mặc định:  
- Mỗi form được gắn một **CSRF Token** ngẫu nhiên.  
- Token được lưu trong session, và mỗi request **POST/PUT/DELETE** phải gửi kèm token.  
- Nếu token không hợp lệ → request bị từ chối.  

Cơ chế này đảm bảo chỉ những yêu cầu hợp lệ từ ứng dụng mới được chấp nhận, giảm thiểu nguy cơ bị giả mạo.  

---

## User Story 15: Kiểm tra dữ liệu người dùng trong Laravel  

**Validation** đóng vai trò quan trọng trong bảo mật và ổn định ứng dụng. Laravel hỗ trợ nhiều phương thức:  

- **Form Request Validation**: Tạo một class riêng để định nghĩa quy tắc.  
- **Controller Validation**: Sử dụng trực tiếp phương thức `validate()` trong Controller.  

Ví dụ:  
```php
$validated = $request->validate([
    'email' => 'required|email|unique:users',
    'password' => 'required|min:6'
]);
