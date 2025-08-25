# Giới thiệu về PHP
## 1.1. Giới thiệu

PHP (Hypertext Preprocessor) là một ngôn ngữ lập trình kịch bản phía máy chủ (server-side scripting language) mã nguồn mở, được phát triển từ năm 1994. PHP được thiết kế để:

Xây dựng trang web động.

Tương tác với cơ sở dữ liệu.

Xử lý yêu cầu từ phía người dùng và trả về kết quả dưới dạng HTML.

Với PHP, trang web không chỉ hiển thị nội dung tĩnh mà còn có thể thay đổi theo người dùng hoặc dữ liệu.

## 1.2. Cú pháp PHP
Thẻ PHP
<?php
  echo "Xin chào PHP!";
?>

Biến

Bắt đầu bằng ký hiệu $.

<?php
  $ten = "Nguyen Van A";
  $tuoi = 20;
?>

Kiểu dữ liệu

Số nguyên (int), Số thực (float), Chuỗi (string), Mảng (array).

Toán tử

Số học: + - * / %

So sánh: == != > <

Logic: && || !

Cú pháp câu lệnh

Mỗi câu lệnh phải kết thúc bằng dấu ;.

## 1.3. Cấu trúc điều khiển
Câu lệnh điều kiện
<?php
  $diem = 8;
  if ($diem >= 9) {
      echo "Xuất sắc";
  } elseif ($diem >= 7) {
      echo "Khá";
  } else {
      echo "Trung bình";
  }
?>

Vòng lặp
<?php
  for ($i = 1; $i <= 5; $i++) {
      echo "Số: $i <br>";
  }
?>

## 1.4. Hàm
Định nghĩa và gọi hàm
<?php
  function xinChao($ten) {
      return "Xin chào, $ten!";
  }

  echo xinChao("Lan");
?>

Truyền tham số và trả về giá trị

Hàm có thể nhận tham số và trả về kết quả để tái sử dụng.

## 1.5. Vai trò của PHP trong phát triển ứng dụng web

PHP đóng vai trò như "bộ não" của ứng dụng web:

Tạo nội dung động: sinh ra trang web thay đổi theo dữ liệu và người dùng.

Xử lý biểu mẫu: thu thập và xử lý dữ liệu từ form đăng nhập, đăng ký, liên hệ.

Tương tác với cơ sở dữ liệu: kết nối, lưu trữ và truy xuất dữ liệu từ các hệ quản trị như MySQL.

Quản lý phiên và người dùng: duy trì trạng thái đăng nhập và quyền truy cập của người dùng.