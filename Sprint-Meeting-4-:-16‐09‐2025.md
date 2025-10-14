## 1) Model examples

User (theo quy ước của bạn)
```php
// filepath: c:\Users\tuans\OneDrive\Desktop\dental-clinic\src-tmp\app\Models\User.php
<?php
namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;

class User extends Authenticatable
{
    protected $table = 'Users';
    protected $primaryKey = 'userID';
    public $timestamps = true;
    protected $fillable = [
        'userName','password','email','phoneNumber','address','gender','role','status',
    ];
    protected $hidden = ['password','remember_token'];

    public function bookings()
    {
        return $this->hasMany(Booking::class, 'userID', 'userID');
    }
}
```

Category
```php
// filepath: c:\Users\tuans\OneDrive\Desktop\dental-clinic\src-tmp\app\Models\Category.php
<?php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Category extends Model
{
    protected $table = 'Categories';
    protected $primaryKey = 'categoryID';
    public $timestamps = true;
    protected $fillable = ['categoryName','description'];

    public function getNameAttribute() { return $this->categoryName; }
    public function getIdAttribute()   { return $this->categoryID; }

    public function tours() { return $this->hasMany(Tour::class, 'categoryID', 'categoryID'); }
}
```

Tour
```php
// filepath: c:\Users\tuans\OneDrive\Desktop\dental-clinic\src-tmp\app\Models\Tour.php
<?php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Tour extends Model
{
    protected $table = 'Tours';
    protected $primaryKey = 'tourID';
    public $timestamps = true;
    protected $fillable = [
        'categoryID','title','description','departurePoint','image_path',
        'tourType','priceAdult','priceChild','days'
    ];

    public function getFirstImageAttribute()
    {
        $images = is_string($this->image_path) ? json_decode($this->image_path, true) : $this->image_path;
        return is_array($images) && !empty($images) ? $images[0] : null;
    }

    public function category() { return $this->belongsTo(Category::class, 'categoryID', 'categoryID'); }
    public function bookings() { return $this->hasMany(Booking::class, 'tourID', 'tourID'); }
}
```

Booking
```php
// filepath: c:\Users\tuans\OneDrive\Desktop\dental-clinic\src-tmp\app\Models\Booking.php
<?php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Booking extends Model
{
    protected $table = 'Bookings';
    protected $primaryKey = 'bookingID';
    public $timestamps = true;
    protected $fillable = [
        'tourID','userID','adultCount','childCount','totalPrice','status','bookingDate'
    ];

    public function tour() { return $this->belongsTo(Tour::class, 'tourID', 'tourID'); }
    public function user() { return $this->belongsTo(User::class, 'userID', 'userID'); }
}
```

---

## 2) Migration example (Users)
```php
// filepath: c:\Users\tuans\OneDrive\Desktop\dental-clinic\src-tmp\database\migrations\2025_01_01_000000_create_users_table.php
<?php
use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration {
    public function up(): void
    {
        Schema::create('Users', function (Blueprint $table) {
            $table->increments('userID');
            $table->string('userName', 50)->unique();
            $table->string('password', 100);
            $table->string('email', 100)->unique();
            $table->string('phoneNumber', 30)->nullable();
            $table->string('address', 255)->nullable();
            $table->enum('gender', ['Male','Female','Other'])->nullable();
            $table->enum('role', ['admin','staff','customer'])->default('customer');
            $table->enum('status', ['Active','Inactive'])->default('Active');
            $table->rememberToken();
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('Users');
    }
};
```

Lưu ý: khuyến nghị hash password (bcrypt) thay vì plaintext — dùng Hash::make() trong seeder/controller.

---

## 3) Seeder & Factory snippets

Example: tạo 100 users nhanh
```php
// filepath: c:\Users\tuans\OneDrive\Desktop\dental-clinic\src-tmp\database\seeders\UsersSeeder.php
<?php
namespace Database\Seeders;

use Illuminate\Database\Seeder;
use App\Models\User;
use Illuminate\Support\Facades\Hash;

class UsersSeeder extends Seeder
{
    public function run()
    {
        User::factory()->count(100)->create();
        // hoặc tạo admin
        User::create([
            'userName' => 'admin',
            'password' => Hash::make('password'),
            'email' => 'admin@example.com',
            'role' => 'admin',
        ]);
    }
}
```

Factory (tương ứng)
```php
// filepath: c:\Users\tuans\OneDrive\Desktop\dental-clinic\src-tmp\database\factories\UserFactory.php
<?php
namespace Database\Factories;

use Illuminate\Database\Eloquent\Factories\Factory;
use Illuminate\Support\Str;

class UserFactory extends Factory
{
    public function definition()
    {
        return [
            'userName' => $this->faker->unique()->userName,
            'password' => bcrypt('password'),
            'email' => $this->faker->unique()->safeEmail,
            'phoneNumber' => $this->faker->phoneNumber,
            'address' => $this->faker->address,
            'gender' => $this->faker->randomElement(['Male','Female']),
            'role' => 'customer',
            'status' => 'Active'
        ];
    }
}
```

---

## 4) Ví dụ truy vấn Eloquent (Controller)

Lấy user kèm bookings:
```php
// trong controller
$user = User::with('bookings.tour')->find($id);
```

Tạo booking mới:
```php
$booking = Booking::create([
    'tourID' => $tourId,
    'userID' => $userId,
    'adultCount' => 2,
    'childCount' => 0,
    'totalPrice' => $price,
    'status' => 'Pending',
    'bookingDate' => now()->toDateString(),
]);
```

Tính doanh thu theo khoảng thời gian:
```php
$sum = Booking::where('status','Confirmed')
    ->whereBetween('bookingDate', [$from, $to])
    ->sum('totalPrice');
```




---