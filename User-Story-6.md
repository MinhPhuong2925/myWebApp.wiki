# Controllers
## Định nghĩa 

Controller (Bộ điều khiển): Lớp trung gian giữa HTTP Request và Response. Nó:
## vai trò
Nhận dữ liệu từ Router (URL, tham số, form…).
Gọi Model/Service để xử lý (truy vấn DB, nghiệp vụ, xác thực).
Trả về Response: View (HTML), JSON, Redirect, File…
Nguyên tắc: Controller “mảnh mai” (mỏng), không viết HTML, không nhồi quá nhiều nghiệp vụ (đưa qua Service/Form Request).

Code
class UserController extends Controller {
    public function getUser($id) {
        $user = User::find($id);
        return view('user.profile', ['user' => $user]);
    }
}
class ThuVienController extends Controller
{
    public function welcome(){

        $name = [
                ["Ban 01", "lop Web", "Truong Phenikaa"], 
                ["Ban 02", "lop Web", "Truong Phenikaa"]
                ];
        return view('thuvien', compact('name'));
    }
}