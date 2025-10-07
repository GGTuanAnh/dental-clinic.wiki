
## User Story 1: Module 1 - Giới thiệu PHP  

### 1.1 Giới thiệu PHP  
PHP (Hypertext Preprocessor) là ngôn ngữ lập trình phía server phổ biến để phát triển ứng dụng web.  
- Nhúng trực tiếp vào HTML, xử lý request trên server.  
- Chạy trong LAMP/LEMP (Linux, Apache/Nginx, MySQL/MariaDB, PHP).  
- Các phiên bản PHP 7, 8 hỗ trợ nhiều tính năng mới: type hinting, arrow function, match expression.  
- Laravel là framework PHP hiện đại dựa trên PHP, khuyến khích lập trình theo mô hình MVC.  

---

### 1.2 Cú pháp PHP  

```php
<?php
$age = 28;
$name = "Tuan";
$isActive = true;
$items = ["apple", "banana"];

echo "Tên: $name, tuổi: $age";
echo 'Tên: ' . $name . ', tuổi: ' . $age;

// Comment
// 1 dòng
/* nhiều dòng */
# 1 dòng khác

// Heredoc & Nowdoc
$text = <<<EOT
Xin chào $name
EOT;

$raw = <<<'EOT'
Biến không nội suy: $name
EOT;
