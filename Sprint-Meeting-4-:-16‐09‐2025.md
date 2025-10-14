## User Story 8 — Database Model (áp dụng cho dự án)

Trong dự án này các Model chính là:
- User (app/Models/User.php)
- Patient (app/Models/Patient.php)
- Service (app/Models/Service.php)
- Appointment (app/Models/Appointment.php)
- Doctor (app/Models/Doctor.php)
- Banner, GalleryImage (ảnh/media)

Nguyên tắc:
- Sử dụng Eloquent models trong `app/Models`.
- Định nghĩa `$fillable`, quan hệ (`belongsTo`, `hasMany`) và accessor khi cần.
- Dùng `created_at` / `updated_at` mặc định (timestamps).
- Nếu model lưu đường dẫn ảnh, dùng cột như `image_url` hoặc `avatar` và lưu file vào `storage/app/public`.

Ví dụ model rút gọn (theo cấu trúc dự án):

Patient
```php
// filepath: c:\Users\tuans\OneDrive\Desktop\dental-clinic\src-tmp\app\Models\Patient.php
<?php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Patient extends Model
{
    protected $fillable = [
        'name','phone','email','gender','birthday','address','avatar'
    ];

    public function appointments()
    {
        return $this->hasMany(Appointment::class);
    }
}
```

Service
```php
// filepath: c:\Users\tuans\OneDrive\Desktop\dental-clinic\src-tmp\app\Models\Service.php
<?php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Service extends Model
{
    protected $fillable = ['name','group','price','description','image_url'];

    public function appointments()
    {
        return $this->hasMany(Appointment::class);
    }
}
```

Appointment
```php
// filepath: c:\Users\tuans\OneDrive\Desktop\dental-clinic\src-tmp\app\Models\Appointment.php
<?php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Appointment extends Model
{
    protected $dates = ['appointment_at','created_at','updated_at'];
    protected $fillable = [
        'patient_id','service_id','doctor_id','appointment_at','status','total_amount','note','paid_at'
    ];

    public function patient() { return $this->belongsTo(Patient::class); }
    public function service() { return $this->belongsTo(Service::class); }
    public function doctor()  { return $this->belongsTo(Doctor::class); }
}
```

User (auth)
```php
// filepath: c:\Users\tuans\OneDrive\Desktop\dental-clinic\src-tmp\app\Models\User.php
<?php
namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;

class User extends Authenticatable
{
    protected $fillable = ['name','email','password','role'];
    protected $hidden = ['password','remember_token'];
}
```

---

## User Story 9 — Migration (gợi ý cho dự án)

Project đã có migrations trong `database/migrations`. Ví dụ migration bảng patients (tóm tắt):

```php
// ví dụ: database/migrations/2025_09_15_000001_create_patients_table.php
Schema::create('patients', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->string('phone')->nullable();
    $table->string('email')->nullable();
    $table->enum('gender', ['male','female','other'])->nullable();
    $table->date('birthday')->nullable();
    $table->text('address')->nullable();
    $table->string('avatar')->nullable(); // lưu path trong storage/app/public
    $table->timestamps();
});
```

Lưu ý:
- Tên bảng trong project dùng thường (`patients`, `appointments`, `services`), không bắt buộc viết hoa.
- Nếu cần thay đổi schema, tạo migration mới (php artisan make:migration ...).

---

## User Story 10 — Eloquent ORM & ví dụ truy vấn (theo dự án)

Eloquent giúp viết truy vấn gọn, ví dụ thực tế dùng trong controller/admin:

- Lấy danh sách appointments kèm quan hệ và phân trang:
```php
$appointments = Appointment::with(['patient','service','doctor'])
    ->orderBy('appointment_at','desc')
    ->paginate(15);
```

- Lọc theo service / period:
```php
$query = Appointment::query();
if ($request->filled('service_id')) $query->where('service_id', $request->service_id);
if ($request->period === '7days') $query->where('appointment_at', '>=', now()->subDays(7));
$appointments = $query->with(['patient','service'])->paginate(15)->withQueryString();
```

- Tính doanh thu trong khoảng:
```php
$revenue = Appointment::where('status','completed')
    ->whereBetween('appointment_at', [$from, $to])
    ->sum('total_amount');
```

- Truy vấn một patient với tất cả lịch:
```php
$patient = Patient::with('appointments.service')->findOrFail($id);
```

---

## Các best-practices áp dụng cho dự án

- Eager-load quan hệ (`with`) để tránh N+1.
- Chỉ trả partial views cho HTMX requests (project đang dùng HTMX).
- Lưu file upload vào `storage/app/public` và tạo symbolic link `php artisan storage:link`.
- Hash password khi tạo user: `Hash::make($password)`.
- Dùng migrations + seeders có sẵn trong `database/seeders` để tái tạo dữ liệu.
- Đặt validate input ở Controller/Request classes.

---

## Tập tin tham khảo trong dự án

- Models: `app/Models/Patient.php`, `Service.php`, `Appointment.php`, `Doctor.php`, `User.php`
- Migrations: `database/migrations/2025_09_15_*`
- Seeders: `database/seeders/*`
- Controllers admin: `app/Http/Controllers/Admin/*` (ví dụ `AppointmentAdminController`)
- Views partials: `resources/views/admin/appointments/index-partial.blade.php`