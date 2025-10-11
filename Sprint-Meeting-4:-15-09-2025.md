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
Miêu tả
Migration (di chuyển, chuyển đổi) là quá trình chuyển dữ liệu, hệ thống, hoặc nền tảng từ nơi này sang nơi khác — thường với mục tiêu nâng cấp, tối ưu, hoặc thay đổi công nghệ.

Code
php artisan make:migration create_books_table

Code

<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::create('books', function (Blueprint $table) {
            $table->id();
            $table->timestamps();
            $table->string('bookID');
            $table->string('bookName');
            $table->string('NXB');
        });
    }

    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('books');
    }
};


# User story 9: ORM
Miêu tả
ORM là một kỹ thuật lập trình cho phép bạn làm việc với cơ sở dữ liệu quan hệ (như MySQL, PostgreSQL, SQL Server…) bằng cách sử dụng các đối tượng trong ngôn ngữ lập trình thay vì phải viết các câu lệnh SQL thủ công.

Thực hiện
Bước 1: key generate
php artisam key:generate

@nglthu ➜ /workspaces/myWebApp/QuanLyThuVien (main) $ php artisan key:generate
Xdebug: [Step Debug] Could not connect to debugging client. Tried: localhost:9003 (through xdebug.client_host/xdebug.client_port).

   INFO  Application key set successfully.  
Bước 2: migrate
php artisan migrate

@nglthu ➜ /workspaces/myWebApp/QuanLyThuVien (main) $ php artisan migrate
Xdebug: [Step Debug] Could not connect to debugging client. Tried: localhost:9003 (through xdebug.client_host/xdebug.client_port).

   INFO  Running migrations.  

  2025_09_15_011318_create_books_table ................................................................................................. 6.74ms DONE

Bước 3: db:seed
Dữ liệu trong databaseseeder

php artisan db:seed

@nglthu ➜ /workspaces/myWebApp/QuanLyThuVien (main) $ php artisan db:seed
Xdebug: [Step Debug] Could not connect to debugging client. Tried: localhost:9003 (through xdebug.client_host/xdebug.client_port).

   INFO  Seeding database.  
Review
Read Controller
public function book(){
        //Read in CRUD
        $books = Book::All();

        return view('books', compact('books'));
    }


# View
<div>

    {{ $books }}
    <p>===========================================</p>

    @foreach($books as $book)
        <div class="row">
            {{$book->bookID}}
        </div>
        <div class="row">
            {{$book->bookName}}
        </div>
        <div class="row">
            {{$book->NXB}}
        </div>
    @endforeach
</div>
Route
Route::get('/book', 'App\Http\Controllers\ThuVienController@book');
Screenshot
<img width="1480" height="247" alt="image" src="https://github.com/user-attachments/assets/32415eea-e1bd-4091-b0ce-e987a029d39b" />
