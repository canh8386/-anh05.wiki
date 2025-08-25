# PHP Cơ Bản và Ứng Dụng Trong Framework
## 1.1. Giới thiệu

PHP là nền tảng cho nhiều framework mạnh mẽ như Laravel, Symfony, CodeIgniter. Việc nắm vững PHP cơ bản giúp bạn hiểu rõ cách framework hoạt động ở “bên trong”.

Ví dụ:

PHP thuần: bạn viết code xử lý request, truy vấn cơ sở dữ liệu, trả HTML thủ công.

Laravel: framework đã gói gọn công việc này thành Routing, Controller, View, ORM → giúp code gọn gàng, dễ bảo trì.

## 1.2. Cú pháp PHP và Framework
Biến và Kiểu dữ liệu

Trong PHP, dữ liệu được lưu bằng biến $. Laravel tận dụng điều này trong Controller để nhận và xử lý dữ liệu.

Ví dụ PHP thuần:

<?php
  $name = $_GET['name'];
  echo "Xin chào, $name";
?>


Trong Laravel (Controller):

public function sayHello(Request $request) {
    $name = $request->input('name');
    return "Xin chào, $name";
}


→ Framework giúp quản lý dữ liệu đầu vào an toàn hơn (Validation, Middleware).

## 1.3. Cấu trúc điều khiển

Các câu lệnh if, for, foreach trong PHP được Laravel “nâng cấp” bằng Blade Template Engine.

Ví dụ PHP thuần:

<?php
  if ($user == "admin") {
      echo "Xin chào quản trị viên";
  }
?>


Trong Laravel (Blade template):

@if($user == "admin")
   Xin chào quản trị viên
@endif


→ Laravel biến cú pháp gọn hơn và dễ đọc hơn, đặc biệt khi xây dựng giao diện web.

## 1.4. Hàm

Trong PHP, bạn định nghĩa hàm để tái sử dụng. Trong Laravel, khái niệm này được nâng cấp thành Service, Helper, Controller Method.

Ví dụ PHP thuần:

<?php
function tinhTong($a, $b) {
    return $a + $b;
}
echo tinhTong(5, 10);
?>


Trong Laravel (Helper function):

if (!function_exists('tinhTong')) {
    function tinhTong($a, $b) {
        return $a + $b;
    }
}


→ Framework khuyến khích tách logic thành class và service, thay vì để hàm rời rạc.

## 1.5. Vai trò của PHP và Framework
PHP thuần

Bạn phải viết mọi thứ từ đầu: routing, kết nối DB, session, bảo mật.

Khó bảo trì khi ứng dụng lớn dần.

Laravel (framework)

Routing: định nghĩa URL → Controller dễ dàng.

MVC kiến trúc: tách Model (dữ liệu), View (giao diện), Controller (xử lý logic).

ORM (Eloquent): làm việc với DB bằng cú pháp hướng đối tượng, thay vì viết SQL thuần.

Bảo mật: hỗ trợ sẵn CSRF protection, Validation, Middleware.

Tái sử dụng: dùng Service Provider, Dependency Injection.

Minh họa sự kết nối

Ví dụ: Xử lý đăng nhập người dùng

PHP thuần:

<?php
  $username = $_POST['username'];
  $password = $_POST['password'];

  $db = new mysqli("localhost", "root", "", "mydb");
  $result = $db->query("SELECT * FROM users WHERE username='$username' AND password='$password'");

  if ($result->num_rows > 0) {
      echo "Đăng nhập thành công";
  } else {
      echo "Sai thông tin";
  }
?>


(Nhược điểm: dễ dính SQL Injection, không có CSRF protection)

Laravel:

public function login(Request $request) {
    $credentials = $request->only('username', 'password');

    if (Auth::attempt($credentials)) {
        return redirect()->intended('dashboard');
    }

    return back()->withErrors([
        'login_error' => 'Thông tin đăng nhập không chính xác',
    ]);
}


(Ưu điểm: có bảo mật, session quản lý sẵn, code ngắn gọn)