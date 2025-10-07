User story 1: Module 1 - Giới thiệu PHP

1.1 Giới thiệu PHP  
PHP (Hypertext Preprocessor) là ngôn ngữ lập trình phía server phổ biến để phát triển ứng dụng web. Một số điểm chính:  
- Được thiết kế để nhúng vào HTML và xử lý request trên server.  
- Thường chạy trong ngăn xếp LAMP/LEMP (Linux, Apache/Nginx, MySQL/MariaDB, PHP).  
- Phiên bản hiện đại (PHP 7, PHP 8) có hiệu năng tốt, hỗ trợ kiểu tường minh, arrow functions, match expression...  
- Laravel là một framework PHP hiện đại dựa trên nhiều đặc tính của PHP và khuyến khích lập trình theo mô hình MVC.  

1.2 Cú pháp PHP  
Thẻ mở / đóng: Dùng thẻ đầy đủ `<?php ... ?>` (khuyến nghị). Short echo: `<?= $var ?>` tương đương `<?php echo $var ?>`. Tránh dùng `<? ... ?>`.  

Biến và kiểu cơ bản:  
```php
$age = 28; 
$name = "Tuan"; 
$isActive = true; 
$items = ["apple", "banana"]; 

echo "Tên: $name, tuổi: $age";
echo 'Tên: ' . $name . ', tuổi: ' . $age;

var_dump($items);
print_r($items);
Comment:

php
Sao chép mã
// comment 1 dòng
/* comment nhiều dòng */
# cũng comment 1 dòng
Heredoc & Nowdoc:

php
Sao chép mã
$text = <<<EOT
Dòng 1
Dòng 2: $name
EOT;

$raw = <<<'EOT'
Dòng raw, biến không nội suy: $name
EOT;
1.3 Cấu trúc điều khiển:

php
Sao chép mã
if ($age >= 18) {
    echo "Người lớn";
} elseif ($age >= 13) {
    echo "Thiếu niên";
} else {
    echo "Trẻ em";
}

$status = ($age >= 18) ? 'adult' : 'minor';
$username = $_GET['user'] ?? 'guest';

switch ($role) {
    case 'admin': echo 'Quản trị'; break;
    case 'user': echo 'Người dùng'; break;
    default: echo 'Khác';
}

$result = match ($status) {
    'ok' => 'Thành công',
    'error' => 'Lỗi',
    default => 'Không rõ',
};
Vòng lặp:

php
Sao chép mã
for ($i = 0; $i < 5; $i++) echo $i;

$i = 0;
while ($i < 5) echo $i++;

do { echo "ít nhất 1 lần"; } while (false);

$fruits = ['apple', 'banana'];
foreach ($fruits as $index => $fruit) {
    echo "$index - $fruit";
}
1.4 Hàm:

php
Sao chép mã
function sum(int $a, int $b = 0): int { return $a + $b; }
function maybeString(?string $s): ?string { return $s; }
function addAll(...$numbers) { return array_sum($numbers); }

$mul = function($a, $b) { return $a * $b; };
$sum = fn($a, $b) => $a + $b;
1.5 Vai trò của PHP trong phát triển ứng dụng web:

Phía server: xử lý logic, DB, session, auth, trả JSON.

Tích hợp DB: dùng PDO/MySQLi, prepared statements chống SQL Injection.

Xử lý form và bảo mật cơ bản: validate input, htmlspecialchars, prepared statements, password_hash, password_verify, CSRF token.

PHP & Laravel: routing, middleware, ORM, Blade, queue, auth.

php
Sao chép mã
Route::get('/hello', fn() => 'Hello, world!');
$user = App\Models\User::find(1);
echo $user->name;
Vai trò thực tế: backend cho web, API cho SPA/mobile, xử lý nền (queue, email, upload).

User story 2: Demo

Chương trình demo:
Tạo file test.php trong example-app:

php
Sao chép mã
<?php
declare(strict_types=1);

$name = 'Tuan';
$age  = 28;
$isActive = true;
$items = ['apple', 'banana'];

function classifyAge(int $age): string {
    if ($age >= 18) return 'Người lớn';
    if ($age >= 13) return 'Thiếu niên';
    return 'Trẻ em';
}

echo "Tên: $name, tuổi: $age\n";
echo "Phân loại: " . classifyAge($age);