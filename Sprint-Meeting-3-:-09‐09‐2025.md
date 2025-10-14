# User story 5: Route (Định tuyến)

## Route là gì?

**Route (Định tuyến)** là bảng hướng dẫn trong ứng dụng: mỗi sự kết hợp giữa **(URL + HTTP METHOD)** sẽ được chuyển tới đúng nơi xử lý (**Controller / Closure**). Bạn có thể hình dung nó giống quầy lễ tân trong một tòa nhà – nhận yêu cầu và chỉ bạn tới đúng phòng.

> Nói ngắn gọn: **(URL + METHOD) → (Controller / Closure)**.

### Ví dụ Route

**Ví dụ từ dự án (routes/admin.php):**
```php
// filepath: c:\Users\tuans\OneDrive\Desktop\dental-clinic\src-tmp\routes\admin.php
use App\Http\Controllers\Admin\AppointmentAdminController;

Route::prefix('admin')->name('admin.')->group(function () {
    Route::get('/appointments', [AppointmentAdminController::class, 'index'])->name('appointments.index');
    Route::get('/appointments/{id}', [AppointmentAdminController::class, 'show'])->name('appointments.show');
});
```

**Ví dụ dùng Controller + Đặt tên:**
```php
// filepath: c:\Users\tuans\OneDrive\Desktop\dental-clinic\src-tmp\routes\web.php
Route::get('/products/{id}', [App\Http\Controllers\ProductController::class, 'show'])->name('products.show');
```

### Các điểm chính của Route

- HTTP method:
  - `get` (Lấy dữ liệu)
  - `post` (Gửi form / Tạo mới)
  - `put` / `patch` (Cập nhật dữ liệu)
  - `delete` (Xóa dữ liệu)
- Tham số động: `{id}` trong URL tự động map vào tham số của hàm xử lý.
- Named route (Route được đặt tên): Gắn “nhãn” giúp gọi bằng hàm `route()` thay vì viết chuỗi URL → dễ bảo trì.
- Middleware: Lớp lọc/bảo vệ chạy trước khi yêu cầu tới Controller (ví dụ: `auth`, `throttle`, ...).
- Gom nhóm (Group): Các hàm `prefix`, `name`, `middleware` giúp tránh lặp khi có nhiều route cùng ngữ cảnh.

---

# User story 6: Controller

## Controller là gì?

Controller là "người điều phối": nhận request (từ Route), gọi Model / Service để xử lý nghiệp vụ, sau đó trả về phản hồi (View / JSON / redirect).

Mục tiêu: giữ route gọn, gom logic theo chủ đề và tạo điểm mở rộng sạch sẽ theo kiến trúc MVC.

### Ví dụ Controller (AppointmentAdminController)

```php
// filepath: c:\Users\tuans\OneDrive\Desktop\dental-clinic\src-tmp\app\Http\Controllers\Admin\AppointmentAdminController.php
<?php

namespace App\Http\Controllers\Admin;

use App\Http\Controllers\BaseAdminController;
use App\Models\Appointment;
use Illuminate\Http\Request;

class AppointmentAdminController extends BaseAdminController
{
    // Danh sách lịch (hỗ trợ HTMX partial bằng renderView)
    public function index(Request $request)
    {
        $query = Appointment::with(['patient', 'service', 'doctor'])
            ->orderBy('appointment_at', 'desc');

        // Ví dụ lọc theo service nếu truyền service_id
        if ($request->filled('service_id')) {
            $query->where('service_id', $request->service_id);
        }

        // Lọc theo period (ví dụ: today, 7days, 1month, ...)
        if ($request->filled('period')) {
            switch ($request->period) {
                case 'today':
                    $query->whereDate('appointment_at', now()->toDateString());
                    break;
                case '7days':
                    $query->where('appointment_at', '>=', now()->subDays(7));
                    break;
                case '1month':
                    $query->where('appointment_at', '>=', now()->subMonth());
                    break;
                // thêm cases khác theo nhu cầu
            }
        }

        $appointments = $query->paginate(15)->withQueryString();

        // BaseAdminController::renderView trả partial khi HTMX request
        return $this->renderView('admin.appointments.index-partial', compact('appointments'));
    }

    public function show($id)
    {
        $appointment = Appointment::with(['patient','service','doctor'])->findOrFail($id);
        return $this->renderView('admin.appointments.show-partial', compact('appointment'));
    }
}
```

### Khai báo Route tương ứng

```php
// filepath: c:\Users\tuans\OneDrive\Desktop\dental-clinic\src-tmp\routes\admin.php
Route::get('/appointments', [AppointmentAdminController::class, 'index'])->name('appointments.index');
Route::get('/appointments/{id}', [AppointmentAdminController::class, 'show'])->name('appointments.show');
```

### Các điểm chính của Controller

- Gom nhóm logic theo resource (ví dụ: `AppointmentAdminController` cho lịch).
- Tách biệt trách nhiệm: Route chỉ điều hướng – Controller chuẩn bị dữ liệu – View chỉ chịu trách nhiệm hiển thị.
- Dependency Injection: nhận `Request` tự động.
- Middleware cấp Controller: có thể đặt trong `__construct()` của controller.
- Trả partial cho HTMX requests bằng `renderView()` để tránh render layout full.

---

# User story 7: View

## View là gì?

View là tầng trình bày: nhận dữ liệu đã chuẩn hóa từ Controller rồi tạo HTML cho trình duyệt.

View không nên tự truy vấn DB hay chứa nghiệp vụ phức tạp – điều đó giúp thay đổi giao diện mà không ảnh hưởng logic.

### Ví dụ View (Blade Template - appointments index partial)

```html
<!-- filepath: c:\Users\tuans\OneDrive\Desktop\dental-clinic\src-tmp\resources\views\admin\appointments\index-partial.blade.php -->
<div data-page-title="Lịch hẹn">
  <div class="card">
    <div class="card-body">
      <table class="table table-striped">
        <thead>
          <tr>
            <th>#</th>
            <th>Thời gian</th>
            <th>Bệnh nhân</th>
            <th>Dịch vụ</th>
            <th>BS</th>
            <th>Trạng thái</th>
          </tr>
        </thead>
        <tbody>
          @foreach($appointments as $a)
            <tr>
              <td>{{ $loop->iteration + ($appointments->currentPage()-1)*$appointments->perPage() }}</td>
              <td>{{ \Carbon\Carbon::parse($a->appointment_at)->format('d/m/Y H:i') }}</td>
              <td>{{ $a->patient->name ?? '—' }}</td>
              <td>{{ $a->service->name ?? '—' }}</td>
              <td>{{ $a->doctor->name ?? '—' }}</td>
              <td><span class="badge badge-{{ $a->status_class ?? 'secondary' }}">{{ $a->status }}</span></td>
            </tr>
          @endforeach
        </tbody>
      </table>

      <div class="mt-3 d-flex justify-content-center">
        {{ $appointments->links() }}
      </div>
    </div>
  </div>
</div>
```

### Controller cung cấp dữ liệu

```php
// filepath: c:\Users\tuans\OneDrive\Desktop\dental-clinic\src-tmp\app\Http\Controllers\Admin\AppointmentAdminController.php
public function index(Request $request) {
    $appointments = Appointment::with(['patient','service','doctor'])
        ->orderBy('appointment_at','desc')
        ->paginate(15)
        ->withQueryString();

    return $this->renderView('admin.appointments.index-partial', compact('appointments'));
}
```

## Các điểm chính của View (Blade)

- Layout tái sử dụng: Sử dụng `@extends()` + `@section()` cho full views; partial views (dành cho HTMX) KHÔNG `@extends`.
- Escape mặc định (Bảo mật):
  - `{{ $biến }}`: An toàn XSS (Escape HTML).
  - `{!! $biến !!}`: Chỉ dùng khi tin tưởng nguồn (Không Escape).
- Tái sử dụng code: Sử dụng `@include`, components cho các khối lặp.
- Phân trang (Pagination): Hàm `{{ $list->links() }}` tạo HTML phân trang; với HTMX cần tùy chỉnh pagination view để thêm `hx-` attributes.
- Giảm logic: Chuẩn bị dữ liệu đầy đủ ở Controller (ví dụ format số, gắn cờ trạng thái) trước khi truyền sang View.

---