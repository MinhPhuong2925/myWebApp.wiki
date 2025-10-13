
# Laravel Middleware, Authentication và Blade Template

## 🧩 1. Middleware

### **Khái niệm**
Middleware là **lớp trung gian** nằm giữa request của người dùng và response của ứng dụng.  
Nó dùng để **lọc, kiểm tra hoặc thay đổi dữ liệu** trước khi yêu cầu được xử lý.

### **Công dụng**
- Kiểm tra **người dùng đã đăng nhập chưa**  
- Chặn hoặc cho phép truy cập tùy điều kiện (VD: chỉ admin mới được vào)  
- Ghi log, xác thực token, kiểm tra ngôn ngữ, v.v.

### **Ví dụ Code**
**Tạo Middleware:**
```bash
php artisan make:middleware CheckAdmin
```

**app/Http/Middleware/CheckAdmin.php**
```php
namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;

class CheckAdmin
{
    public function handle(Request $request, Closure $next)
    {
        if (!auth()->user() || !auth()->user()->is_admin) {
            return redirect('/'); // Không phải admin thì quay về trang chủ
        }
        return $next($request);
    }
}
```

**Đăng ký Middleware trong `app/Http/Kernel.php`:**
```php
protected $routeMiddleware = [
    'admin' => \App\Http\Middleware\CheckAdmin::class,
];
```

**Dùng trong route:**
```php
Route::get('/dashboard', function () {
    return view('dashboard');
})->middleware('admin');
```

---

## 🔐 2. Authentication (Xác thực)

### **Khái niệm**
Authentication là quá trình **kiểm tra danh tính người dùng** (đăng nhập, đăng xuất, đăng ký).  
Laravel hỗ trợ sẵn hệ thống Auth để xác thực dễ dàng.

### **Công dụng**
- Bảo vệ các route chỉ cho người đăng nhập truy cập  
- Tự động lưu thông tin người dùng trong session  
- Quản lý login, logout, register, password reset

### **Ví dụ Code**
**Tạo Auth sẵn bằng Breeze (cách hiện đại, nhẹ):**
```bash
composer require laravel/breeze --dev
php artisan breeze:install
npm install && npm run dev
php artisan migrate
```

**Route mẫu trong `routes/web.php`:**
```php
Route::get('/dashboard', function () {
    return view('dashboard');
})->middleware(['auth'])->name('dashboard');
```

**Kiểm tra đăng nhập trong Controller:**
```php
if (Auth::check()) {
    return view('dashboard');
} else {
    return redirect('login');
}
```

---

## 🧱 3. Blade Template

### **Khái niệm**
Blade là **template engine** của Laravel giúp **tách riêng giao diện và logic**.  
Nó hỗ trợ viết **HTML kết hợp PHP** ngắn gọn và dễ đọc.

### **Công dụng**
- Dễ dàng tái sử dụng layout (`@extends`, `@section`, `@yield`)  
- Dùng cú pháp ngắn gọn thay cho PHP (`{{ }}`, `@if`, `@foreach` …)  
- Tăng tốc độ phát triển giao diện

### **Ví dụ Code**
**resources/views/layouts/app.blade.php**
```html
<!DOCTYPE html>
<html>
<head>
    <title>@yield('title')</title>
</head>
<body>
    <div class="container">
        @yield('content')
    </div>
</body>
</html>
```

**resources/views/home.blade.php**
```html
@extends('layouts.app')

@section('title', 'Trang chủ')

@section('content')
    <h1>Chào mừng đến với Laravel!</h1>

    @if(Auth::check())
        <p>Xin chào, {{ Auth::user()->name }}!</p>
    @else
        <p>Bạn chưa đăng nhập.</p>
    @endif
@endsection
```

---
