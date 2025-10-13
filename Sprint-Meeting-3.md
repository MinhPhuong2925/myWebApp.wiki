
# Laravel Route, Controller và View

## 1. Route

### **Khái niệm**
**Route** (định tuyến) là nơi **xác định đường dẫn URL** mà người dùng có thể truy cập và **chỉ định hành động** tương ứng trong ứng dụng.

### **Công dụng**
- Xác định đường dẫn (URL) cho các trang web.  
- Gọi hàm hoặc controller để xử lý request.  
- Quản lý các nhóm route, middleware, prefix, name,…

### **Ví dụ Code**
**routes/web.php**
```php
use Illuminate\Support\Facades\Route;

// Route cơ bản
Route::get('/', function () {
    return view('welcome');
});

// Route có tham số
Route::get('/user/{id}', function ($id) {
    return "User ID: " . $id;
});

// Route gọi Controller
Route::get('/books', [BookController::class, 'index'])->name('books.index');

// Route có middleware
Route::get('/dashboard', [DashboardController::class, 'show'])->middleware('auth');
```

---

## 2. Controller

### **Khái niệm**
**Controller** là lớp chịu trách nhiệm **xử lý logic nghiệp vụ**, sau đó **trả dữ liệu cho View** để hiển thị.

### **Công dụng**
- Tách biệt logic xử lý với giao diện.  
- Dễ bảo trì, tái sử dụng và kiểm thử.  
- Tương tác với Model, xử lý request/response.

### **Ví dụ Code**
**Tạo Controller:**
```bash
php artisan make:controller BookController
```

**app/Http/Controllers/BookController.php**
```php
namespace App\Http\Controllers;

use App\Models\Book;
use Illuminate\Http\Request;

class BookController extends Controller
{
    public function index()
    {
        $books = Book::all();
        return view('books.index', compact('books'));
    }

    public function show($id)
    {
        $book = Book::findOrFail($id);
        return view('books.show', compact('book'));
    }
}
```

**Gọi Controller trong Route:**
```php
Route::get('/books', [BookController::class, 'index']);
Route::get('/books/{id}', [BookController::class, 'show']);
```

---

## 3. View

### **Khái niệm**
**View** là nơi **hiển thị dữ liệu ra giao diện người dùng** (HTML, CSS, JS).  
Laravel sử dụng **Blade Template** để render View nhanh, gọn và có thể tái sử dụng.

### **Công dụng**
- Hiển thị dữ liệu từ Controller.  
- Xây dựng giao diện web động.  
- Giúp tách riêng phần hiển thị và xử lý logic.

### **Ví dụ Code**
**resources/views/books/index.blade.php**
```html
@extends('layouts.app')

@section('title', 'Danh sách sách')

@section('content')
<h1>Danh sách Sách</h1>
<ul>
    @foreach($books as $book)
        <li><a href="{{ url('/books/' . $book->id) }}">{{ $book->title }}</a></li>
    @endforeach
</ul>
@endsection
```

**resources/views/books/show.blade.php**
```html
@extends('layouts.app')

@section('title', $book->title)

@section('content')
<h1>{{ $book->title }}</h1>
<p>Tác giả: {{ $book->author }}</p>
<p>Năm xuất bản: {{ $book->year }}</p>
<a href="{{ route('books.index') }}">Quay lại danh sách</a>
@endsection
```

---

<img width="619" height="414" alt="image" src="https://github.com/user-attachments/assets/f2d56323-d49e-472e-873f-165d3af6dfab" />



