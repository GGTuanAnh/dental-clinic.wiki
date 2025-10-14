# User Story 11: CRUD 

---

## 1. Routes (admin)

```php
// filepath: c:\Users\tuans\OneDrive\Desktop\dental-clinic\src-tmp\routes\admin.php
use App\Http\Controllers\Admin\ServiceAdminController;
use App\Http\Controllers\Admin\PatientAdminController;

Route::prefix('admin')->name('admin.')->middleware(['auth','can:access-admin'])->group(function () {
    Route::resource('services', ServiceAdminController::class);
    Route::resource('patients', PatientAdminController::class)->only(['index','show','edit','update','destroy']);
});
```

---

## 2. Controller (Service CRUD) 

```php
// filepath: c:\Users\tuans\OneDrive\Desktop\dental-clinic\src-tmp\app\Http\Controllers\Admin\ServiceAdminController.php
<?php
namespace App\Http\Controllers\Admin;

use App\Http\Controllers\BaseAdminController;
use App\Models\Service;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Storage;

class ServiceAdminController extends BaseAdminController
{
    public function index(Request $request)
    {
        $services = Service::orderBy('group')->orderBy('name')->paginate(20)->withQueryString();
        return $this->renderView('admin.services.index', compact('services'));
    }

    public function create()
    {
        return $this->renderView('admin.services.create');
    }

    public function store(Request $request)
    {
        $data = $request->validate([
            'name' => 'required|string|max:255',
            'group' => 'nullable|string|max:100',
            'price' => 'nullable|numeric|min:0',
            'description' => 'nullable|string',
            'image' => 'nullable|image|max:4096',
        ]);

        if ($request->hasFile('image')) {
            $data['image_url'] = $request->file('image')->store('services','public');
        }

        Service::create($data);

        return redirect()->route('admin.services.index')->with('success','Dịch vụ đã được tạo');
    }

    public function edit(Service $service)
    {
        return $this->renderView('admin.services.edit', compact('service'));
    }

    public function update(Request $request, Service $service)
    {
        $data = $request->validate([
            'name' => 'required|string|max:255',
            'group' => 'nullable|string|max:100',
            'price' => 'nullable|numeric|min:0',
            'description' => 'nullable|string',
            'image' => 'nullable|image|max:4096',
        ]);

        if ($request->hasFile('image')) {
            if ($service->image_url) Storage::disk('public')->delete($service->image_url);
            $data['image_url'] = $request->file('image')->store('services','public');
        }

        $service->update($data);

        return redirect()->route('admin.services.index')->with('success','Dịch vụ đã được cập nhật');
    }

    public function destroy(Service $service)
    {
        if ($service->image_url) Storage::disk('public')->delete($service->image_url);
        $service->delete();
        return redirect()->route('admin.services.index')->with('success','Dịch vụ đã bị xóa');
    }
}
```

---

## 3. Blade form 
```html
// filepath: c:\Users\tuans\OneDrive\Desktop\dental-clinic\src-tmp\resources\views\admin\services\form.blade.php
<form action="{{ $action }}" method="POST" enctype="multipart/form-data">
  @csrf
  @if(isset($method) && $method === 'PUT') @method('PUT') @endif

  <div class="mb-2">
    <label class="form-label">Tên dịch vụ</label>
    <input name="name" class="form-control" value="{{ old('name', $service->name ?? '') }}" required>
  </div>

  <div class="mb-2">
    <label class="form-label">Nhóm</label>
    <input name="group" class="form-control" value="{{ old('group', $service->group ?? '') }}">
  </div>

  <div class="mb-2">
    <label class="form-label">Giá</label>
    <input name="price" type="number" step="0.01" class="form-control" value="{{ old('price', $service->price ?? '') }}">
  </div>

  <div class="mb-2">
    <label class="form-label">Ảnh</label>
    <input type="file" name="image" accept="image/*" class="form-control-file">
    @if(!empty($service->image_url))
      <img src="{{ asset('storage/'.$service->image_url) }}" alt="" class="mt-2" style="max-height:80px;">
    @endif
  </div>

  <button class="btn btn-primary" type="submit">Lưu</button>
</form>
```

Ghi chú: form có enctype để upload ảnh; controllers lưu file vào storage/app/public; chạy `php artisan storage:link` nếu chưa có.

---

## 4. Delete form 
```html
<form action="{{ route('admin.services.destroy', $service->id) }}" method="POST" onsubmit="return confirm('Bạn có chắc chắn?')">
  @csrf
  @method('DELETE')
  <button class="btn btn-sm btn-danger">Xóa</button>
</form>
```

---

# User Story 12: Authentication 

### 1. Gate để phân quyền admin

```php
// filepath: c:\Users\tuans\OneDrive\Desktop\dental-clinic\src-tmp\app\Providers\AuthServiceProvider.php
<?php
namespace App\Providers;

use Illuminate\Foundation\Support\Providers\AuthServiceProvider as ServiceProvider;
use Illuminate\Support\Facades\Gate;

class AuthServiceProvider extends ServiceProvider
{
    public function boot()
    {
        $this->registerPolicies();

        Gate::define('access-admin', function ($user) {
            return in_array($user->role ?? null, ['admin','staff']);
        });
    }
}
```

### 2. Seeder tạo admin

```php
// filepath: c:\Users\tuans\OneDrive\Desktop\dental-clinic\src-tmp\database\seeders\AdminUserSeeder.php
<?php
namespace Database\Seeders;

use Illuminate\Database\Seeder;
use App\Models\User;
use Illuminate\Support\Facades\Hash;

class AdminUserSeeder extends Seeder
{
    public function run()
    {
        User::firstOrCreate(
            ['email' => 'admin@example.com'],
            [
                'name' => 'Admin',
                'password' => Hash::make('password'),
                'role' => 'admin'
            ]
        );
    }
}
```

### 3. Middleware (nếu dùng explicit middleware)

```php
// filepath: c:\Users\tuans\OneDrive\Desktop\dental-clinic\src-tmp\app\Http\Middleware\EnsureUserIsAdmin.php
<?php
namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Gate;

class EnsureUserIsAdmin
{
    public function handle(Request $request, Closure $next)
    {
        if (!auth()->check() || !Gate::allows('access-admin')) {
            abort(403);
        }
        return $next($request);
    }
}
```

Đăng ký middleware nếu cần trong `app/Http/Kernel.php`.

---

## 5. Login / logout 

- Dùng Laravel auth (Auth::attempt, session regenerate).
- Bảo vệ route admin bằng middleware `auth` + `can:access-admin` (hoặc `EnsureUserIsAdmin`).

---