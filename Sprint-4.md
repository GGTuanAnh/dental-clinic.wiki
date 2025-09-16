# Sprint 4 — Module 2 (Database/Migration/Eloquent)

## User Story 2.4 — Database/Model 
### Miêu tả
Khái niệm và thực hành làm việc với CSDL trong Laravel:
- Kết nối CSDL thông qua file cấu hình môi trường `.env` (driver, host, port, tên DB, tài khoản).
- Driver phổ biến: `mysql`, `pgsql`, `sqlite`, `sqlsrv`. Dự án này dùng MySQL.
- Quản lý schema bằng Migration; khởi tạo dữ liệu bằng Seeder; tương tác dữ liệu qua Eloquent ORM hoặc Query Builder.
- Dùng Artisan/Tinker để kiểm thử truy vấn nhanh trong quá trình phát triển.
### Code

```
class Appointment extends Model
{
    protected $fillable = [
        'patient_id', 'service_id', 'appointment_at', 'status', 'note',
        'doctor_id', 'total_amount', 'paid_at', 'follow_up_at'
    ];

    protected $casts = [
        'appointment_at' => 'datetime',
        'paid_at' => 'datetime',
        'follow_up_at' => 'date',
    ];

    public function patient()
    {
        return $this->belongsTo(Patient::class);
    }

    public function service()
    {
        return $this->belongsTo(Service::class);
    }

    public function doctor()
    {
        return $this->belongsTo(Doctor::class);
    }

    public function prescription()
    {
        return $this->hasOne(Prescription::class);
    }
}
```
Ví dụ cấu hình DB trong dự án (trích từ hướng dẫn cài đặt local):

```env
DB_CONNECTION=mysql
DB_HOST=localhost
DB_PORT=3306
DB_DATABASE=***********
DB_USERNAME=***********
DB_PASSWORD="************"
```

Tạo database và phân quyền (tham khảo script đã dùng):

```sql
CREATE DATABASE IF NOT EXISTS dental_clinic
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_0900_ai_ci;

CREATE USER IF NOT EXISTS '*********'@'localhost' IDENTIFIED BY '**********';
GRANT ALL PRIVILEGES ON dental_clinic.* TO ************'@'localhost';
FLUSH PRIVILEGES;
```

### Tổng kết (demo ảnh màn hình)

---

## User Story 2.4.1 — Migration
### Miêu tả
Migration giúp quản lý phiên bản lược đồ CSDL bằng code:
- Định nghĩa bảng/cột/khóa ngoại trong phương thức `up()`, hoàn tác trong `down()`.
- Hỗ trợ tạo mới (create), chỉnh sửa (table), thêm khóa ngoại, chỉ mục.
- Có thể dùng lệnh SQL thô khi cần (ví dụ nâng cấp kiểu dữ liệu sang LONGBLOB cho ảnh lớn).
- Thao tác: `php artisan migrate`, `migrate:rollback`, `migrate:fresh`, v.v.
### Code
Ví dụ tạo bảng `services`:

```php
<?php
use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration {
	public function up(): void
	{
		Schema::create('services', function (Blueprint $table) {
			$table->id();
			$table->string('name');
			$table->decimal('price', 12, 2)->default(0);
			$table->timestamps();
		});
	}

	public function down(): void
	{
		Schema::dropIfExists('services');
	}
};
```

Ví dụ bổ sung cột ảnh BLOB và mô tả cho `services`:

```php
<?php
use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration {
	public function up(): void
	{
		Schema::table('services', function (Blueprint $table) {
			$table->binary('image')->nullable();
			$table->string('image_mime')->nullable();
			$table->text('description')->nullable();
		});
	}

	public function down(): void
	{
		Schema::table('services', function (Blueprint $table) {
			$table->dropColumn(['image','image_mime','description']);
		});
	}
};
```

Ví dụ nâng cấp cột ảnh sang LONGBLOB (MySQL-only) để hỗ trợ ảnh lớn:

```php
<?php
use Illuminate\Database\Migrations\Migration;
use Illuminate\Support\Facades\DB;

return new class extends Migration {
	public function up(): void
	{
		$driver = config('database.default');
		if ($driver !== 'mysql') return; // Only apply for MySQL

		DB::statement('ALTER TABLE banners MODIFY image LONGBLOB NULL');
		DB::statement('ALTER TABLE services MODIFY image LONGBLOB NULL');
		DB::statement('ALTER TABLE doctors MODIFY photo LONGBLOB NULL');
	}

	public function down(): void
	{
		$driver = config('database.default');
		if ($driver !== 'mysql') return;

		DB::statement('ALTER TABLE banners MODIFY image BLOB NULL');
		DB::statement('ALTER TABLE services MODIFY image BLOB NULL');
		DB::statement('ALTER TABLE doctors MODIFY photo BLOB NULL');
	}
};
```

### Tổng kết (demo ảnh màn hình)

---

## User Story 2.4.2 — Eloquent ORM
### Miêu tả
Eloquent là ORM của Laravel giúp làm việc với dữ liệu như đối tượng PHP:
- Khai báo Model ánh xạ với bảng, dùng `$fillable` để bảo vệ gán hàng loạt.
- Định nghĩa quan hệ: `belongsTo`, `hasOne/hasMany`, `belongsToMany`.
- Hỗ trợ `casts` cho kiểu ngày/tiền; `with()` để eager loading tránh N+1.
- Kết hợp query builder với phân trang `paginate()` khi cần.
### Code
Ví dụ Model `Service` (fillable các trường chính):

```php
<?php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Service extends Model
{
	protected $fillable = ['name', 'price', 'description', 'image', 'image_mime'];
}
```

Ví dụ Model `Appointment` (casts thời gian, định nghĩa các quan hệ):

```php
<?php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Appointment extends Model
{
	protected $fillable = [
		'patient_id', 'service_id', 'appointment_at', 'status', 'note',
		'doctor_id', 'total_amount', 'paid_at', 'follow_up_at'
	];

	protected $casts = [
		'appointment_at' => 'datetime',
		'paid_at' => 'datetime',
		'follow_up_at' => 'date',
	];

	public function patient()
	{
		return $this->belongsTo(Patient::class);
	}

	public function service()
	{
		return $this->belongsTo(Service::class);
	}

	public function doctor()
	{
		return $this->belongsTo(Doctor::class);
	}

	public function prescription()
	{
		return $this->hasOne(Prescription::class);
	}
}
```

### Tổng kết (demo ảnh màn hình)
