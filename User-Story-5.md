# 1. Route là gì trong Laravel?

Khái niệm:
Trong Laravel, Route (tuyến đường) là cơ chế để xác định đường đi của một request từ trình duyệt đến phần xử lý trong ứng dụng.
Khi người dùng gõ một URL (ví dụ: http://example.com/home), Laravel sẽ dựa vào Route để quyết định nên trả về nội dung gì.

Chức năng chính:

* Mapping (ánh xạ) giữa URL và logic xử lý (Closure, Controller, View).
* Giúp tổ chức code gọn gàng, dễ bảo trì.
* Hỗ trợ nhiều phương thức HTTP: GET, POST, PUT, DELETE,…

# 2. Code mẫu về Route trong Laravel
a) Route cơ bản
use Illuminate\Support\Facades\Route;

// Định nghĩa một route GET
Route::get('/', function () {
    return "Xin chào, đây là trang chủ!";
});


* Giải thích:

Route::get('/', ...) nghĩa là: Khi người dùng truy cập URL / bằng phương thức GET, thì Laravel sẽ chạy đoạn code trong Closure và trả về chuỗi "Xin chào, đây là trang chủ!".

b) Route trả về view
Route::get('/welcome', function () {
    return view('welcome');
});


* Giải thích:

Khi truy cập /welcome, Laravel sẽ load file resources/views/welcome.blade.php.

c) Route có tham số
Route::get('/user/{id}', function ($id) {
    return "Thông tin người dùng có ID: " . $id;
});


* Giải thích:

{id} là tham số động.

Nếu bạn truy cập http://example.com/user/5, kết quả trả về sẽ là:

Thông tin người dùng có ID: 5

# # 3. Comment (nhận xét)

Ưu điểm của Route trong Laravel:
* Cú pháp gọn gàng, dễ đọc, dễ viết.
* Hỗ trợ nhiều kiểu: Closure, Controller, Resource Route.
* Có thể dễ dàng thêm middleware (kiểm tra đăng nhập, phân quyền).
* Tách biệt rõ ràng giữa web route (routes/web.php) và API route (routes/api.php).

Hạn chế (nếu chỉ dùng Closure nhiều):
* Code sẽ khó bảo trì nếu logic phức tạp (nên tách ra Controller).
* Khó tái sử dụng nếu viết nhiều Closure giống nhau.