== User Story 11: CRUD Operations ==

=== Create ===
* Thực hiện thông qua @CSRF (Form)
* Bao gồm xác thực người dùng (User Validation)

=== Read ===
* Chức năng: <code>Cup::All()</code> – hiển thị toàn bộ dữ liệu

=== Update (Edit) ===
* Áp dụng @CSRF để đảm bảo an toàn
* Yêu cầu xác thực người dùng (User Validation)

=== Delete ===
* Cho phép xóa dữ liệu theo quyền hạn được xác định

== User Story 12: Authentication ==

=== Authentication Framework ===
* Sử dụng '''Laravel Breeze'''

=== Session ===
* Đảm bảo cơ chế '''session an toàn'''

=== CRUD Người dùng ===
* Hỗ trợ đầy đủ chức năng: Create, Read, Update, Delete
* Yêu cầu xác thực dữ liệu (Validation)

== Validation ==

=== Frontend Validation ===
* Kiểm tra dữ liệu đầu vào ngay trên giao diện người dùng (client-side)

=== Backend Validation ===
* Thực hiện kiểm tra lại dữ liệu trên máy chủ (server-side)
* Đảm bảo tính toàn vẹn và an toàn trước khi ghi nhận dữ liệu
