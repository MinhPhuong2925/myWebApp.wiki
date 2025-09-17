# User Story 7
## Khái niệm

- Database là hệ thống lưu trữ và quản lý dữ liệu.
- Trong Laravel, Database thường được dùng thông qua 3 lớp chính:
+ Migration → quản lý cấu trúc bảng (schema).
+ Seeder → sinh dữ liệu mẫu.
+ Eloquent Model → lớp trung gian để thao tác dữ liệu trong bảng.
Laravel dùng Eloquent ORM để ánh xạ database table ↔ PHP class (Model). Nhờ đó bạn thao tác database bằng code hướng đối tượng thay vì SQL thủ công.


##  Khái niệm (Migration)

Migration trong Laravel là một cách để định nghĩa và quản lý cấu trúc Database bằng code.
Nó hoạt động giống như version control cho database → mỗi lần bạn muốn thay đổi (tạo bảng, thêm cột, sửa bảng) thì viết trong file migration thay vì chạy SQL thủ công.
Nhờ vậy, team làm việc chung có thể đồng bộ database dễ dàng, chỉ cần chạy php artisan migrate.

## Khái niệm (ORM)

ORM (Object-Relational Mapping) là phương pháp ánh xạ giữa các bảng trong cơ sở dữ liệu và các đối tượng trong lập trình hướng đối tượng.
Eloquent là ORM mặc định của Laravel, nó giúp bạn tương tác với database bằng cách thao tác các Model (lớp PHP), thay vì viết SQL thuần. 
Laravel
Mỗi bảng trong database thường có một Model tương ứng. Model này đại diện cho một hàng (record) trong bảng, và bạn có thể dùng nó để tạo, đọc, cập nhật, xoá (CRUD), cũng như quản lý quan hệ giữa các bảng. 
Laravel
