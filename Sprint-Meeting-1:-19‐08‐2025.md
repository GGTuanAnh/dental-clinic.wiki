# Sprint Meeting 1: 19-08-2025
_Trần Cường An edited this page last week · 4 revisions_

## User story 1: Module 1 - Giới thiệu PHP

### 1.1 Giới thiệu PHP
PHP (Hypertext Preprocessor) là ngôn ngữ phía server phổ biến để phát triển ứng dụng web.  
- Nhúng vào HTML và xử lý request trên server  
- Chạy trong ngăn xếp LAMP/LEMP (Linux, Apache/Nginx, MySQL/MariaDB, PHP)  
- PHP 7, PHP 8 có hiệu năng tốt, hỗ trợ type hinting, arrow functions, match expression  
- Laravel là framework PHP hiện đại theo mô hình MVC  

### 1.2 Cú pháp PHP
**Thẻ mở/đóng**  
- `<?php ... ?>` (khuyến nghị)  
- `<?= $var ?>` tương đương `<?php echo $var ?>`  
- Tránh `<? ... ?>` vì có thể bị tắt trong cấu hình  

**Biến và kiểu cơ bản**
```php
<?php
$age = 25; // int
$name = "An"; // string
$isActive = true; // boolean
$items = ["apple", "banana"]; // array

echo "Tên: $name, tuổi: $age";
echo 'Tên: ' . $name . ', tuổi: ' . $age;

var_dump($items);
print_r($items);
?>
Comment

php
Sao chép mã
// comment 1 dòng
/* comment nhiều dòng */
# cũng comment 1 dòng
Heredoc & Nowdoc

php
Sao chép mã
<?php
$text = <<<EOT
Dòng 1
Dòng 2: $name
EOT;

$raw = <<<'EOT'
Dòng raw, biến không nội suy: $name
EOT;
?>
1.3 Cấu trúc điều khiển
php
Sao chép mã
<?php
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
    case 'user':  echo 'Người dùng'; break;
    default:      echo 'Khác';
}

$result = match ($status) {
    'ok'    => 'Thành công',
    'error' => 'Lỗi',
    default => 'Không rõ',
};

for ($i = 0; $i < 5; $i++) echo $i;

$i = 0;
while ($i < 5) echo $i++;

do { echo "thực hiện ít nhất 1 lần"; } while (false);

$fruits = ['apple', 'banana'];
foreach ($fruits as $index => $fruit) {
    echo "$index - $fruit";
}
?>
1.4 Hàm
php
Sao chép mã
<?php
function sum(int $a, int $b = 0): int {
    return $a + $b;
}

function maybeString(?string $s): ?string {
    return $s;
}

function addAll(int ...$numbers): int {
    return array_sum($numbers);
}

$mul = function($a, $b) {
    return $a * $b;
};

$sum = fn($a, $b) => $a + $b;
?>
1.5 Vai trò của PHP trong phát triển ứng dụng web
Phía server: xử lý logic, truy vấn DB, session, xác thực, trả JSON cho frontend.

Tích hợp DB (PDO khuyến nghị):

php
Sao chép mã
<?php
$dsn = 'mysql:host=127.0.0.1;dbname=testdb;charset=utf8mb4';
$user = 'dbuser';
$pass = 'dbpass';

try {
    $pdo = new PDO($dsn, $user, $pass, [
        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
        PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
    ]);

    $stmt = $pdo->prepare('SELECT * FROM users WHERE email = :email');
    $stmt->execute(['email' => 'an@example.com']);
    $user = $stmt->fetch();
    print_r($user);
} catch (PDOException $e) {
    echo 'Lỗi kết nối: ' . $e->getMessage();
}
?>
Xử lý form & bảo mật

html
Sao chép mã
<form method="post" action="submit.php">
  <input name="name" />
  <button type="submit">Gửi</button>
</form>
php
Sao chép mã
<?php
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
  $name = htmlspecialchars($_POST['name'] ?? '', ENT_QUOTES, 'UTF-8');
  echo "Xin chào, " . $name;
}
?>
PHP & Laravel

php
Sao chép mã
<?php
Route::get('/hello', fn() => 'Hello, world!');
$user = App\Models\User::find(1);
echo $user->name;
?>
Vai trò thực tế: Backend web, API SPA/mobile, xử lý nền (queues, email, upload)

User story 2: Demo
1. Chương trình demo
Tạo file test.php trong example-app và chạy:

bash
Sao chép mã
php test.php
Nội dung:

php
Sao chép mã
<?php
declare(strict_types=1);

$name = 'An';
$age  = 25;
$isActive = true;
$items = ['apple', 'banana'];

function classifyAge(int $age): string {
  if ($age >= 18) return 'Người lớn';
  if ($age >= 13) return 'Thiếu niên';
  return 'Trẻ em';
}

echo "Tên: $name, tuổi: $age\n";
echo "Phân loại: " . classifyAge($age) . "\n";
?>
2. Kết quả chạy chương trình