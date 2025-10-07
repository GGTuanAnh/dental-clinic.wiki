# User Story 1: Module 1 - Giới thiệu PHP

## 1.1 Giới thiệu PHP
PHP là ngôn ngữ lập trình phía server phổ biến để phát triển ứng dụng web.  
- Nhúng trực tiếp vào HTML và xử lý request trên server  
- Chạy trong LAMP hoặc LEMP  
- PHP 7 và PHP 8: hiệu năng tốt, có type hinting, arrow functions, match expression  
- Laravel: framework PHP theo mô hình MVC, giúp phát triển nhanh và chuẩn hóa  

---

## 1.2 Cú pháp PHP

**Thẻ mở/đóng**
- `<?php ... ?>` (khuyến nghị)  
- `<?= $var ?>` tương đương `<?php echo $var ?>`  
- Tránh `<? ... ?>` vì có thể bị tắt trong cấu hình  

**Biến và kiểu cơ bản**
```php
<?php
$age = 28;              // int
$name = "Tuan";         // string
$isActive = true;       // bool
$items = ["apple","banana"]; // array

echo "Tên: $name, tuổi: $age";
echo 'Tên: ' . $name . ', tuổi: ' . $age;

var_dump($items);
print_r($items);

Comment
// 1 dòng
/* nhiều dòng */
# 1 dòng khác
Heredoc & Nowdoc
<?php
$text = <<<EOT
Dòng 1
Dòng 2: $name
EOT;

$raw = <<<'EOT'
Dòng raw, biến không nội suy: $name
EOT;

## 1.3 Cấu trúc điều khiển

If/Else, Ternary, Null coalescing, Switch, Match