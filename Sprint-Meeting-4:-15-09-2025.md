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
# User Story 8: Migration
## Khái niệm
Migration (di chuyển, chuyển đổi) là quá trình chuyển dữ liệu, hệ thống, hoặc nền tảng từ nơi này sang nơi khác — thường với mục tiêu nâng cấp, tối ưu, hoặc thay đổi công nghệ.

Code
php artisan make:migration create_books_table

Code

`<?php`

`use Illuminate\Database\Migrations\Migration;`
`use Illuminate\Database\Schema\Blueprint;`
`use Illuminate\Support\Facades\Schema;`

`return new class extends Migration`
`{`
    `/**`
     `* Run the migrations.`
     `*/`
    `public function up(): void`
    `{`
        `Schema::create('books', function (Blueprint $table) {`
            `$table->id();`
            `$table->timestamps();`
            `$table->string('bookID');`
            `$table->string('bookName');`
            `$table->string('NXB');`
        `});`
    `}`

    `/**`
     `* Reverse the migrations.`
     `*/`
    `public function down(): void`
    `{`
        `Schema::dropIfExists('book````s');`
    `}`
`};`


# User story 9: ORM
## Khái niệm
ORM là một kỹ thuật lập trình cho phép bạn làm việc với cơ sở dữ liệu quan hệ (như MySQL, PostgreSQL, SQL Server…) bằng cách sử dụng các đối tượng trong ngôn ngữ lập trình thay vì phải viết các câu lệnh SQL thủ công.
Giảm thiểu hoặc loại bỏ việc viết SQL thủ công: Thay vì viết các truy vấn INSERT, SELECT, UPDATE, DELETE bằng SQL, lập trình viên thao tác với các đối tượng và phương thức trong code của mình.
Giúp liền mạch giữa code ứng dụng (OOP) và cơ sở dữ liệu (Relational): ORM đóng vai trò cầu nối, chuyển đổi giữa thế giới đối tượng (objects, classes) và thế giới quan hệ (tables, rows, columns).
Tăng năng suất phát triển: Lập trình viên có thể tập trung vào logic ứng dụng thay vì phải lo lắng quá nhiều về chi tiết cú pháp SQL.

php artisan key:generate
php artisan migrate
php artisan db:seed

'<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Book extends Model
{
    use HasFactory;

    protected $fillable = [
        'bookID',
        'bookName',
        'author',
        'NXB',
        'publish_year',
        'price',
    ];
}'
