# USER STORY 13 – RESTful API Request GET
## Miêu tả
Người dùng muốn xem danh sách toàn bộ tài khoản trong hệ thống.
Hệ thống sẽ cung cấp một API dạng GET tại địa chỉ /api/users, khi gọi đến sẽ trả về danh sách các bản ghi trong bảng users.
API này được dùng cho phần giao diện hiển thị thông tin người dùng hoặc cho các ứng dụng bên ngoài truy cập dữ liệu.
## Tạo controller API
`php artisan make:controller Api/UserController --api`
## Code

<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\User;
use Illuminate\Http\Request;

class UserController extends Controller
{
    // API GET - Lấy danh sách người dùng
    public function index()
    {
        $users = User::all();
        return response()->json([
            'status' => 'success',
            'data' => $users
        ], 200);
    }
}

### Khai báo route
use App\Http\Controllers\Api\UserController;

Route::get('/users', [UserController::class, 'index']);

# USER STORY 14 – RESTful API Request POST
## Miêu tả 
Người dùng muốn thêm một tài khoản mới vào hệ thống.
Hệ thống sẽ cung cấp API dạng POST tại địa chỉ /api/users, nhận dữ liệu gửi từ client (name, email, password).
Khi thêm thành công, API trả về thông tin user vừa được tạo cùng mã trạng thái 201.

## Code
public function store(Request $request)
{
    $validatedData = $request->validate([
        'name' => 'required|string|max:255',
        'email' => 'required|email|unique:users',
        'password' => 'required|min:6'
    ]);

    $validatedData['password'] = bcrypt($validatedData['password']);

    $user = User::create($validatedData);

    return response()->json([
        'status' => 'success',
        'message' => 'User created successfully!',
        'data' => $user
    ], 201);
}


