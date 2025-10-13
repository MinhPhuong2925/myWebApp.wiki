# RESTful API Request POST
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