
# User Story 14 — Phát triển RESTful API trong dự án

## 1. Mô tả
RESTful API cho phép client (mobile/web) giao tiếp với backend qua HTTP/JSON. Tài liệu này trình bày cách tích hợp API vào dự án hiện tại (models: Service, Appointment, Patient, User; auth bằng Sanctum).

---

## 2. Yêu cầu nhanh
- Cài Sanctum nếu cần: `composer require laravel/sanctum` + publish/config + migrate.
- User model: dùng trait `Laravel\Sanctum\HasApiTokens`.
- Routes: đặt trong `routes/api.php` (ví dụ prefix `v1`).
- Trả dữ liệu JSON, dùng API Resources để chuẩn hoá.
- Bảo vệ endpoint bằng `auth:sanctum` và optional gates/roles.

---

## 3. Routes (ví dụ)

```php
// filepath: c:\Users\tuans\OneDrive\Desktop\dental-clinic\src-tmp\routes\api.php
use App\Http\Controllers\Api\AuthController;
use App\Http\Controllers\Api\ServiceController;
use App\Http\Controllers\Api\AppointmentController;

Route::prefix('v1')->group(function () {
    // Public
    Route::get('services/{id}', [ServiceController::class, 'show'])->name('api.services.show');

    // Authentication
    Route::post('login', [AuthController::class, 'login'])->name('api.login');

    // Protected
    Route::middleware('auth:sanctum')->group(function () {
        Route::post('logout', [AuthController::class, 'logout'])->name('api.logout');
        Route::get('appointments', [AppointmentController::class, 'index'])->name('api.appointments.index');
        Route::get('appointments/{id}', [AppointmentController::class, 'show'])->name('api.appointments.show');
        Route::post('appointments', [AppointmentController::class, 'store'])->name('api.appointments.store');
    });
});
```

---

## 4. Auth Controller (API token)

```php
// filepath: c:\Users\tuans\OneDrive\Desktop\dental-clinic\src-tmp\app\Http\Controllers\Api\AuthController.php
<?php
namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;
use App\Models\User;

class AuthController extends Controller
{
    public function login(Request $request)
    {
        $data = $request->validate([
            'email' => ['required','email'],
            'password' => ['required'],
        ]);

        $user = User::where('email', $data['email'])->first();
        if (!$user || !Hash::check($data['password'], $user->password)) {
            return response()->json(['message' => 'Invalid credentials'], 401);
        }

        $token = $user->createToken('api-token')->plainTextToken;

        return response()->json([
            'user' => $user->only(['id','name','email','role']),
            'token' => $token,
            'token_type' => 'Bearer',
        ]);
    }

    public function logout(Request $request)
    {
        $request->user()->currentAccessToken()?->delete();
        return response()->json(['message' => 'Logged out']);
    }
}
```

---

## 5. Service API Resource & Controller

```php
// filepath: c:\Users\tuans\OneDrive\Desktop\dental-clinic\src-tmp\app\Http\Resources\ServiceResource.php
<?php
namespace App\Http\Resources;

use Illuminate\Http\Resources\Json\JsonResource;

class ServiceResource extends JsonResource
{
    public function toArray($request)
    {
        return [
            'id' => $this->getKey(),
            'name' => $this->name,
            'group' => $this->group,
            'price' => $this->price,
            'description' => $this->description,
            'image_url' => $this->image_url ? asset('storage/'.$this->image_url) : null,
        ];
    }
}
```

```php
// filepath: c:\Users\tuans\OneDrive\Desktop\dental-clinic\src-tmp\app\Http\Controllers\Api\ServiceController.php
<?php
namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\Service;
use App\Http\Resources\ServiceResource;

class ServiceController extends Controller
{
    public function show(int $id)
    {
        $service = Service::findOrFail($id);
        return new ServiceResource($service);
    }
}
```

---

## 6. Appointment API (list, show, create)

```php
// filepath: c:\Users\tuans\OneDrive\Desktop\dental-clinic\src-tmp\app\Http\Controllers\Api\AppointmentController.php
<?php
namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\Appointment;
use Illuminate\Http\Request;

class AppointmentController extends Controller
{
    public function index(Request $request)
    {
        $query = Appointment::with(['patient','service','doctor'])->orderBy('appointment_at','desc');

        if ($request->filled('period')) {
            switch ($request->period) {
                case 'today':   $query->whereDate('appointment_at', now()->toDateString()); break;
                case '7days':   $query->where('appointment_at','>=', now()->subDays(7)); break;
                case '1month':  $query->where('appointment_at','>=', now()->subMonth()); break;
                case '3months': $query->where('appointment_at','>=', now()->subMonths(3)); break;
                case '6months': $query->where('appointment_at','>=', now()->subMonths(6)); break;
                case '1year':   $query->where('appointment_at','>=', now()->subYear()); break;
            }
        }

        if ($request->filled('from')) $query->whereDate('appointment_at','>=', $request->from);
        if ($request->filled('to'))   $query->whereDate('appointment_at','<=', $request->to);
        if ($request->filled('service_id')) $query->where('service_id', $request->service_id);
        if ($request->filled('status'))     $query->where('status', $request->status);

        $perPage = (int) $request->get('per_page', 20);
        $appointments = $query->paginate($perPage)->withQueryString();

        return response()->json([
            'data' => $appointments->items(),
            'meta' => [
                'current_page' => $appointments->currentPage(),
                'last_page' => $appointments->lastPage(),
                'per_page' => $appointments->perPage(),
                'total' => $appointments->total(),
            ]
        ]);
    }

    public function show($id)
    {
        $appointment = Appointment::with(['patient','service','doctor'])->findOrFail($id);
        return response()->json($appointment);
    }

    public function store(Request $request)
    {
        $data = $request->validate([
            'patient_id' => 'required|exists:patients,id',
            'service_id' => 'required|exists:services,id',
            'doctor_id'  => 'nullable|exists:doctors,id',
            'appointment_at' => 'required|date',
            'note' => 'nullable|string',
        ]);

        $data['status'] = 'scheduled';
        $appointment = Appointment::create($data);

        return response()->json($appointment, 201);
    }
}
```

---

## 7. Cấu hình cần thiết
- Thêm `HasApiTokens` vào `app/Models/User.php`:
```php
use Laravel\Sanctum\HasApiTokens;

class User extends Authenticatable
{
    use HasApiTokens, Notifiable;
    // ...
}
```
- Publish sanctum config & migrate nếu chưa:
```bash
php artisan vendor:publish --provider="Laravel\Sanctum\SanctumServiceProvider"
php artisan migrate
```

---

## 8. Test nhanh (curl)

- Login:
```bash
curl -X POST https://your.dev/api/v1/login -H "Content-Type: application/json" -d '{"email":"admin@example.com","password":"password"}'
```
- Get appointments (with token):
```bash
curl -H "Authorization: Bearer <TOKEN>" "https://your.dev/api/v1/appointments?period=7days"
```
- Create appointment:
```bash
curl -X POST https://your.dev/api/v1/appointments \
 -H "Authorization: Bearer <TOKEN>" -H "Content-Type: application/json" \
 -d '{"patient_id":1,"service_id":2,"appointment_at":"2025-10-20 10:00:00","note":"test"}'
```

---