Laravel framework Web (repo Project)
Trong User Story 1, ta đã học:
Cú pháp PHP:

php echo "Xin chào";
Cấu trúc điều khiển: if, for, foreach…

Hàm: có thể return hoặc không trả về gì (void).

Vai trò PHP: xử lý logic, tương tác CSDL, quản lý session, tạo API.

Khi áp dụng vào Project Laravel (web bán điện thoại & laptop):

Cú pháp PHP → thay bằng Blade Template:

{{ $product->name }}
(tương đương với

php echo $product->name;
Cấu trúc điều khiển → trong Blade:

@foreach($products as $product)
{{ $product->name }} - {{ number_format($product->price) }} VND
@endforeach
Hàm → chính là các method trong Controller:

public function index() {
$products = Product::all();
return view('products.index', compact('products'));
}
Vai trò PHP trong web → Laravel tổ chức thành MVC:
Model: Product, User, Order.

Controller: ProductController, CartController.

View: Blade templates (products/index.blade.php).

Ghép nối kiến thức của User Story 1 với minh họa cụ thể từ Project vừa tạo
🔹 Bước 1: Tạo route trong routes/web.php
Route::get('/products', [ProductController::class, 'index']);
🔹 Bước 2: Tạo Controller
<?php
namespace App\Http\Controllers;
use App\Models\Product;
class ProductController extends Controller
{
public function index() {
$products = Product::all(); // Lấy dữ liệu từ DB
return view('products.index', compact('products'));
}
}
🔹 Bước 3: Tạo View với Blade
<title>Danh sách sản phẩm</title>
Điện thoại & Laptop
@foreach($products as $product)
{{ $product->name }} - {{ number_format($product->price) }} VND
@endforeach
Phân tích Project Framework
Laravel tổ chức project thành 3 phần chính:

Model (M)
Đại diện cho dữ liệu, ánh xạ tới bảng trong DB.

Ví dụ: Product quản lý bảng products.

Eloquent ORM giúp thao tác dữ liệu ngắn gọn:

$products = Product::all();
View (V)
Hiển thị giao diện cho người dùng.

Dùng Blade Template: dễ nhúng biến, viết cấu trúc điều khiển.

Ví dụ:

{{ $product->name }}
Controller (C)
Xử lý request, gọi Model lấy dữ liệu, trả về View.

Ví dụ:

public function index() {
$products = Product::all();
return view('products.index', compact('products'));
}