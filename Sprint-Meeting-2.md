# 1.6: Giới thiệu Laravel
Laravel là một framework mã nguồn mở dành cho PHP, được phát triển bởi Taylor Otwell vào năm 2011. Laravel giúp việc xây dựng ứng dụng web trở nên dễ dàng và nhanh chóng hơn, nhờ vào các tính năng mạnh mẽ như routing, authentication, queue management, và các công cụ hỗ trợ MVC (Model-View-Controller).

# 1.7: Cài đặt môi trường phát triển Laravel
Cài đặt PHP: Laravel yêu cầu phiên bản PHP 7.3 trở lên. Bạn có thể cài đặt PHP thông qua [trang chính thức PHP](https://www.php.net/) hoặc sử dụng các công cụ như XAMPP, MAMP, hoặc Laragon để cài đặt PHP và máy chủ Apache.

Cài đặt Composer: Composer là trình quản lý thư viện cho PHP, giúp bạn cài đặt và quản lý các thư viện của Laravel.

Tải Composer tại composer.org

Cài đặt Web Server: Bạn có thể sử dụng Apache hoặc Nginx làm web server cho Laravel. Nếu sử dụng XAMPP hoặc Laragon, chúng đã tích hợp sẵn Apache.

Cài đặt Database: Laravel hỗ trợ nhiều loại cơ sở dữ liệu, bao gồm MySQL, PostgreSQL, SQLite, và SQL Server. Bạn cần cài đặt một trong các cơ sở dữ liệu này để sử dụng trong ứng dụng Laravel.

Chạy ứng dụng Laravel: Sau khi cài đặt thành công, bạn có thể chạy ứng dụng Laravel bằng cách sử dụng lệnh:

# 1.8: Cấu trúc code Laravel
app/: Chứa mã nguồn của ứng dụng, bao gồm các thư mục con như:

Http/: Chứa các controller, middleware và các lớp liên quan đến HTTP request.

Models/: Chứa các mô hình dữ liệu Eloquent.

Console/: Chứa các lệnh Artisan tuỳ chỉnh.

bootstrap/: Thư mục này chứa các tệp cần thiết để khởi động ứng dụng. Tệp app.php trong thư mục này khởi tạo các thành phần cơ bản của ứng dụng.

config/: Chứa các tệp cấu hình của ứng dụng, như cấu hình cơ sở dữ liệu, email, session, và các dịch vụ khác.

database/: Chứa các tệp migration và seeding của cơ sở dữ liệu.

migrations/: Quản lý các thay đổi trong cơ sở dữ liệu, như tạo bảng, chỉnh sửa bảng,…

factories/: Chứa các factory để tạo dữ liệu giả lập cho ứng dụng.

seeds/: Quản lý việc tạo dữ liệu mẫu cho cơ sở dữ liệu.

public/: Thư mục này là nơi chứa các tệp tài nguyên công khai như ảnh, CSS, JavaScript. Tệp index.php trong thư mục này là điểm vào của ứng dụng web.

resources/: Chứa các tệp tài nguyên của ứng dụng, bao gồm:

views/: Chứa các tệp Blade template.

lang/: Chứa các tệp ngôn ngữ cho ứng dụng.

sass/, js/: Chứa các tệp nguồn cho các tài nguyên front-end như CSS (Sass) và JavaScript.

routes/: Chứa các tệp định nghĩa routes (định tuyến URL) cho ứng dụng. Thư mục này bao gồm các tệp như web.php, api.php, nơi bạn định nghĩa các tuyến đường cho ứng dụng của mình.

storage/: Thư mục này chứa các tệp tạm thời của ứng dụng như logs, cache, và các tệp tải lên của người dùng.

tests/: Chứa các tệp kiểm thử ứng dụng.

vendor/: Thư mục này chứa tất cả các thư viện được cài đặt qua Composer.