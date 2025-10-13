# USER STORY 13 – RESTful API Request GET
## Miêu tả
Người dùng muốn xem danh sách toàn bộ tài khoản trong hệ thống.
Hệ thống sẽ cung cấp một API dạng GET tại địa chỉ /api/users, khi gọi đến sẽ trả về danh sách các bản ghi trong bảng users.
API này được dùng cho phần giao diện hiển thị thông tin người dùng hoặc cho các ứng dụng bên ngoài truy cập dữ liệu.
## Tạo controller API
php artisan make:controller Api/UserController --api
## Code
<?php
namespace App\Http\Controllers\Api;
use App\Http\Controllers\Controller;
use App\Models\User;
use Illuminate\Http\Request;

class UserController extends Controller
{
 
    public function index()
    {
        $users = User::all();
        return response()->json([
            'status' => 'success',
            'data' => $users
        ], 200);
    }
}

## Khai báo route
use App\Http\Controllers\Api\UserController;
Route::get('/users', [UserController::class, 'index']);




