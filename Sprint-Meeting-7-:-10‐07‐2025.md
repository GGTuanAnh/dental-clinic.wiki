
# User Story 16 — Phát triển RESTful API trong dự án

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
# DEMO API appointments 
<img width="742" height="980" alt="image" src="https://github.com/user-attachments/assets/709f35ac-1ecf-4dec-9698-763376acdc50" />

# User Story 17: API Controller

1. Mô tả
   
API Controllers trong WebBookingTravel xử lý requests từ API endpoints, tách logic vào models / services khi cần, và trả về JSON responses.

2. Code

ApiServiceController
```php
<?php
namespace App\Http\Controllers\Api;
use App\Http\Controllers\Controller;
use App\Models\Service;
use App\Http\Resources\ServiceResource;

class ServiceController extends Controller
{
  public function index()
  {
    $services = Service::orderBy('name')->paginate(20);
    return ServiceResource::collection($services);
  }

  public function show($id)
  {
    $service = Service::findOrFail($id);
    return new ServiceResource($service);
  }
}
```

ApiAppointmentController
```php
<?php
namespace App\Http\Controllers\Api;
use App\Http\Controllers\Controller;
use Illuminate\Http\Request;
use App\Models\Appointment;
use App\Models\Patient;

class AppointmentController extends Controller
{
  public function index(Request $request)
  {
    $period = $request->query('period');
    $query = Appointment::with(['patient','service','doctor'])->orderBy('appointment_at', 'desc');

    if ($period) {
      $now = now();
      switch ($period) {
        case '7days': $from = $now->subDays(7); break;
        case '1month': $from = $now->subMonth(); break;
        case '3months': $from = $now->subMonths(3); break;
        case '6months': $from = $now->subMonths(6); break;
        case '1year': $from = $now->subYear(); break;
        case 'today': $from = now()->startOfDay(); break;
        default: $from = null;
      }
      if (isset($from)) {
        $query->where('appointment_at', '>=', $from);
      }
    }

    $perPage = (int) $request->query('per_page', 20);
    $appts = $query->paginate($perPage)->withQueryString();

    return response()->json($appts);
  }

  public function show($id)
  {
    $appt = Appointment::with(['patient','service','doctor'])->findOrFail($id);
    return response()->json($appt);
  }

  public function store(Request $request)
  {
    $data = $request->validate([
      'name' => 'required|string|max:255',
      'phone' => 'required|string|max:30',
      'service_id' => 'required|exists:services,id',
      'appointment_at' => 'required|date',
      'note' => 'nullable|string',
    ]);

    $patient = Patient::firstOrCreate(
      ['phone' => $data['phone']],
      ['name' => $data['name']]
    );

    $appt = Appointment::create([
      'patient_id' => $patient->id,
      'service_id' => $data['service_id'],
      'doctor_id' => 1,
      'appointment_at' => $data['appointment_at'],
      'status' => 'pending',
      'note' => $data['note'] ?? null,
    ]);

    return response()->json($appt, 201);
  }
}
```

3. Demo

- GET /api/v1/services: Trả JSON danh sách dịch vụ (paginate, field theo `ServiceResource`).
<img width="1061" height="1006" alt="image" src="https://github.com/user-attachments/assets/182fbdb8-d42d-47ae-acf5-7c931d02252f" />


