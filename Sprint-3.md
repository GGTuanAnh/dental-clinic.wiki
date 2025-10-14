# User story 5: Route (Định tuyến)

## Route là gì?

**Route (Định tuyến)** là bảng hướng dẫn trong ứng dụng: mỗi sự kết hợp giữa **(URL + HTTP METHOD)** sẽ được chuyển tới đúng nơi xử lý (**Controller / Closure**). Bạn có thể hình dung nó giống quầy lễ tân trong một tòa nhà – nhận yêu cầu và chỉ bạn tới đúng phòng.

> Nói ngắn gọn: **(URL + METHOD) → (Controller / Closure)**.

### Ví dụ Route:

**Ví dụ đơn giản (Closure):**
```php
Route::get('/hello', function() { 
    return 'Xin chào'; 
});
```
Ví dụ dùng Controller + Đặt tên:
```php 
Route::get('/products/{id}', [ProductController::class,'show'])->name('products.show');```
**Các điểm chính của Route
HTTP method:

get (Lấy dữ liệu)

post (Gửi form/Tạo mới)

put/patch (Cập nhật dữ liệu)

delete (Xóa dữ liệu)

Tham số động: {id} trong URL tự động map vào tham số của hàm xử lý.

Named route (Route được đặt tên): Gắn “nhãn” giúp gọi bằng hàm route() thay vì viết chuỗi URL → dễ bảo trì.

Middleware: Lớp lọc/bảo vệ chạy trước khi yêu cầu tới Controller (ví dụ: auth, throttle...).

Gom nhóm (Group): Các hàm prefix, name, middleware giúp tránh lặp khi có nhiều route cùng ngữ cảnh.