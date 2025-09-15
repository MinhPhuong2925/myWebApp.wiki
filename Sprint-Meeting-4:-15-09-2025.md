# User Story 7
## Khái niệm

- Database là hệ thống lưu trữ và quản lý dữ liệu.
- Trong Laravel, Database thường được dùng thông qua 3 lớp chính:
+ Migration → quản lý cấu trúc bảng (schema).
+ Seeder → sinh dữ liệu mẫu.
+ Eloquent Model → lớp trung gian để thao tác dữ liệu trong bảng.
Laravel dùng Eloquent ORM để ánh xạ database table ↔ PHP class (Model). Nhờ đó bạn thao tác database bằng code hướng đối tượng thay vì SQL thủ công.