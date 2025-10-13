#  RESTful API trong Laravel – Request GET và POST

## RESTful API

**RESTful API (Representational State Transfer)** là phong cách thiết kế API giúp các hệ thống giao tiếp với nhau qua giao thức HTTP.  
Trong Laravel, RESTful API được xây dựng dựa trên **Route**, **Controller**, và **Response JSON**.

###  Đặc điểm chính của RESTful API:
| Phương thức | Chức năng chính |
|--------------|----------------|
| **GET** | Lấy dữ liệu từ server |
| **POST** | Gửi dữ liệu mới lên server |
| **PUT / PATCH** | Cập nhật dữ liệu có sẵn |
| **DELETE** | Xóa dữ liệu |

---

## 1. RESTful API – Request GET

###  **Mục đích**
Dùng để **lấy dữ liệu** từ server (ví dụ: danh sách người dùng, chi tiết sản phẩm…).

###  **Ví dụ Route**
```php
use Illuminate\Support\Facades\Route;
use App\Http\Controllers\UserController;

Route::get('/users', [UserController::class, 'index']);
```

### **Ví dụ Controller**
``` php
namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\User;

class UserController extends Controller
{
    public function index()
    {
        // Lấy toàn bộ người dùng từ database
        $users = User::all();

        // Trả về dạng JSON
        return response()->json([
            'status' => 'success',
            'data' => $users
        ], 200);
    }
}

```
### **Cách gọi API POST**

Từ trình duyệt: http://localhost:8000/api/users

Bằng Postman hoặc Curl:
```
curl -X GET http://localhost:8000/api/users
```
## 2. RESTful API – Request POST

### Mục đích
Dùng để gửi dữ liệu mới từ client lên server (ví dụ: tạo người dùng mới, thêm sản phẩm…).

###  Ví dụ Route
```php
use Illuminate\Support\Facades\Route;
use App\Http\Controllers\UserController;

Route::post('/users', [UserController::class, 'store']);
```

### **Ví dụ Controller**
```php
namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\User;

class UserController extends Controller
{
    public function store(Request $request)
    {
        // Kiểm tra dữ liệu hợp lệ
        $validated = $request->validate([
            'name' => 'required|string|max:100',
            'email' => 'required|email|unique:users',
            'password' => 'required|min:6'
        ]);

        // Tạo người dùng mới
        $user = User::create([
            'name' => $validated['name'],
            'email' => $validated['email'],
            'password' => bcrypt($validated['password'])
        ]);

        // Trả về phản hồi JSON
        return response()->json([
            'status' => 'success',
            'message' => 'User created successfully!',
            'data' => $user
        ], 201);
    }
}
```

### **Cách gọi API POST**

**Bằng Postman:**

Method: POST

URL: http://localhost:8000/api/users

Body (JSON):
```
{
  "name": "Minh Phương",
  "email": "phuong@example.com",
  "password": "123456"
}

```
Bằng Curl:
```
curl -X POST http://localhost:8000/api/users \
```
```
-H "Content-Type: application/json" \
-d '{"name": "Minh Phương", "email": "phuong@example.com", "password": "123456"}'
```
