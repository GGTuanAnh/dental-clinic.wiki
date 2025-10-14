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
Tuyệt vời, đây là toàn bộ nội dung của các User Story 5, 6, và 7 được gộp lại và định dạng thành một file Markdown (file .md) hoàn chỉnh:

Markdown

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
Ví dụ dùng Controller + Đặt tên:

PHP

Route::get('/products/{id}', [ProductController::class,'show'])->name('products.show');
Các điểm chính của Route
HTTP method:

get (Lấy dữ liệu)

post (Gửi form/Tạo mới)

put/patch (Cập nhật dữ liệu)

delete (Xóa dữ liệu)

Tham số động: {id} trong URL tự động map vào tham số của hàm xử lý.

Named route (Route được đặt tên): Gắn “nhãn” giúp gọi bằng hàm route() thay vì viết chuỗi URL → dễ bảo trì.

Middleware: Lớp lọc/bảo vệ chạy trước khi yêu cầu tới Controller (ví dụ: auth, throttle...).

Gom nhóm (Group): Các hàm prefix, name, middleware giúp tránh lặp khi có nhiều route cùng ngữ cảnh.

User story 6: Controller
Controller là gì?
Controller là "người điều phối": nhận request (từ Route), gọi Model / Service để xử lý nghiệp vụ, sau đó trả về phản hồi (View / JSON / redirect).

Mục tiêu: giữ route gọn, gom logic theo chủ đề và tạo điểm mở rộng sạch sẽ theo kiến trúc MVC.

Ví dụ Controller:
PHP

class ProductController extends Controller {
    public function index() { 
        return view('products.index'); 
    }
    public function show($id) { 
        return Product::findOrFail($id); 
    }
}
Khai báo Route tương ứng:
PHP

Route::get('/products', [ProductController::class,'index']);
Route::get('/products/{id}', [ProductController::class,'show']);
Các điểm chính của Controller
Gom nhóm logic theo resource (ví dụ: UserController, TourController...).

Tách biệt trách nhiệm: Route chỉ điều hướng – Controller chứa logic – không viết query/HTML tại Route.

Dependency Injection: Laravel tự động cung cấp Request, service custom vào tham số hàm.

Middleware cấp Controller: Có thể đặt trong hàm __construct() để áp dụng chung.

Nguyên tắc Single Responsibility: Giữ mỗi action làm một việc rõ ràng (dễ test / đọc).

User story 7: View
View là gì?
View là tầng trình bày: nhận dữ liệu đã chuẩn hóa từ Controller rồi tạo HTML cho trình duyệt.

View không nên tự truy vấn DB hay chứa nghiệp vụ phức tạp – điều đó giúp thay đổi giao diện mà không ảnh hưởng logic.

Ví dụ View (Blade Template):
File: resources/views/products/index.blade.php

HTML

<h1>Danh sách sản phẩm</h1>
<ul>
    @foreach($products as $p)
        <li>{{ $p->name }} - {{ number_format($p->price) }} VND</li>
    @endforeach
</ul>
Controller cung cấp dữ liệu:
PHP

public function index() {
    $products = Product::all();
    return view('products.index', compact('products'));
}
Các điểm chính của View (Blade)
Layout tái sử dụng: Sử dụng @extends() + @section().

Escape mặc định (Bảo mật):

{{ $biến }}: An toàn XSS (Escape HTML).

{!! $biến !!}: Chỉ dùng khi tin tưởng nguồn (Không Escape).

Tái sử dụng code: Sử dụng @include, components cho các khối lặp.

Phân trang (Pagination): Hàm {{ $list->links() }} tạo sẵn HTML phân trang.

Giảm logic: Chuẩn bị dữ liệu đầy đủ ở Controller (ví dụ format số, gắn cờ trạng thái) trước khi truyền sang View.