
# Laravel Database, Migration và ORM (Eloquent)

## 1. Database

### **Khái niệm**
**Database** (Cơ sở dữ liệu) là nơi **lưu trữ và quản lý dữ liệu** của ứng dụng.  
Laravel hỗ trợ nhiều hệ quản trị CSDL như MySQL, PostgreSQL, SQLite, SQL Server.

### **Công dụng**
- Lưu trữ thông tin người dùng, sản phẩm, bài viết,...  
- Kết nối và truy xuất dữ liệu dễ dàng thông qua cấu hình trong `.env`.  
- Hỗ trợ thao tác với dữ liệu bằng **Eloquent ORM** hoặc **Query Builder**.

### **Cấu hình kết nối Database**
**File `.env`**
```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel_db
DB_USERNAME=root
DB_PASSWORD=
```

**File `config/database.php`**
Laravel sẽ tự đọc thông tin từ `.env` để kết nối với database.

### **Ví dụ truy vấn nhanh bằng Query Builder**
```php
use Illuminate\Support\Facades\DB;

$users = DB::table('users')->where('active', 1)->get();
```

---

## 2. Migration

### **Khái niệm**
**Migration** là công cụ giúp **quản lý cấu trúc bảng (schema)** trong cơ sở dữ liệu.  
Giống như **version control** cho database — giúp tạo, chỉnh sửa, rollback bảng một cách an toàn.

### **Công dụng**
- Tạo, cập nhật, xóa bảng hoặc cột dễ dàng bằng code.  
- Dễ dàng chia sẻ cấu trúc DB giữa nhiều lập trình viên.  
- Có thể rollback khi cần khôi phục trạng thái trước đó.

### **Ví dụ Code**
**Tạo Migration:**
```bash
php artisan make:migration create_books_table
```

**database/migrations/xxxx_xx_xx_create_books_table.php**
```php
use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration {
    public function up(): void
    {
        Schema::create('books', function (Blueprint $table) {
            $table->id();
            $table->string('title');
            $table->string('author');
            $table->year('year')->nullable();
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('books');
    }
};
```

**Chạy migration:**
```bash
php artisan migrate
```

**Rollback (quay lại trước đó):**
```bash
php artisan migrate:rollback
```

---

## 3. ORM (Eloquent)

### **Khái niệm**
**Eloquent ORM** là hệ thống **Object Relational Mapping** của Laravel,  
giúp bạn **làm việc với database bằng cú pháp hướng đối tượng (OOP)** thay vì viết SQL.

### **Công dụng**
- Dễ thao tác dữ liệu (CRUD) với cú pháp thân thiện.  
- Tự động ánh xạ giữa bảng và model (table ↔ class).  
- Hỗ trợ quan hệ giữa các bảng (1-1, 1-n, n-n).

### **Ví dụ Code**
**Tạo Model:**
```bash
php artisan make:model Book
```

**app/Models/Book.php**
```php
namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Book extends Model
{
    use HasFactory;

    protected $fillable = ['title', 'author', 'year'];
}
```

**Thao tác với Eloquent**
```php
// Lấy tất cả sách
$books = Book::all();

// Thêm mới
Book::create([
    'title' => 'Lập trình Laravel',
    'author' => 'Nguyễn Văn A',
    'year' => 2024
]);

// Cập nhật
$book = Book::find(1);
$book->update(['title' => 'Laravel Pro Edition']);

// Xóa
$book->delete();
```

**Quan hệ giữa các bảng (Ví dụ: 1-n)**
```php
// app/Models/Author.php
class Author extends Model
{
    public function books()
    {
        return $this->hasMany(Book::class);
    }
}

// app/Models/Book.php
class Book extends Model
{
    public function author()
    {
        return $this->belongsTo(Author::class);
    }
}
```

---