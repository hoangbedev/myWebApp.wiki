# User Story 5

## 1. Route (Định tuyến)

### Khái niệm:
Route trong Laravel là nơi định nghĩa các URL và xác định hành động nào sẽ được thực thi khi người dùng truy cập vào URL đó.

### Cấu hình:
Các route được định nghĩa trong file:
- `routes/web.php` (dùng cho ứng dụng web)
- `routes/api.php` (dùng cho API)

### Ví dụ:

```php
// Route trả về chuỗi đơn giản
Route::get('/hello', function () {
    return "Xin chào Laravel!";
});

// Route với tham số
Route::get('/user/{id}', function ($id) {
    return "User ID: " . $id;
});

// Route gọi tới Controller
Route::get('/products', [ProductController::class, 'index']);
```
### Route trong ứng dụng web:

Thiết lập đường dẫn để bộ điều khiển (Controller) lấy, xử lý hoặc gửi dữ liệu (Model) ra bộ hiển thị (View).

Thiết lập đường dẫn để thực hiện yêu cầu từ bộ hiển thị (View) — tương tác và dữ liệu người dùng — để Controller nhận và xử lý logic nghiệp vụ hoặc gửi dữ liệu phản hồi.

# User Story 6

## Controller

### Khái niệm:
Controller là nơi xử lý logic của ứng dụng. Nó nhận request từ Route, xử lý dữ liệu (Model) và trả về response (View hoặc JSON).

### Tạo Controller:

```bash
php artisan make:controller ProductController
```

Controller là một Class.
Phương thức trong Controller dùng để mô tả, xử lý các vận hành và logic nghiệp vụ.

### Ví dụ:
```bash
namespace App\Http\Controllers;

use App\Models\Product;

class ProductController extends Controller
{
    public function index() {
        $products = Product::all();
        return view('products.index', compact('products'));
    }

    public function show($id) {
        $product = Product::findOrFail($id);
        return view('products.show', compact('product'));
    }
}
```
# User Story 7
## View
## Khái niệm:

View là phần giao diện hiển thị cho người dùng, thường sử dụng Blade Template (.blade.php) trong thư mục resources/views.

### Cú pháp Blade:
```bash
<!-- Biến -->
<h1>{{ $product->name }}</h1>
```
```bash
<!-- Vòng lặp -->
@foreach($products as $product)
    <p>{{ $product->name }} - {{ $product->price }} VND</p>
@endforeach
```
```bash
<!-- Cấu trúc điều kiện -->
@if($product->price > 100000)
    <span>Hàng cao cấp</span>
@endif
```
### Kết hợp Layout:

Tạo file layouts/app.blade.php để tái sử dụng giao diện:
```bash
<!DOCTYPE html>
<html>
<head>
    <title>@yield('title')</title>
</head>
<body>
    <div class="container">
        @yield('content')
    </div>
</body>
</html>
```
### Ví dụ sử dụng layout:
```bash
@extends('layouts.app')

@section('title', 'Danh sách sản phẩm')

@section('content')
    <h1>Sản phẩm</h1>
    @foreach($products as $product)
        <p>{{ $product->name }} - {{ $product->price }} VND</p>
    @endforeach
@endsection
```
### Tóm tắt dòng chảy MVC trong Laravel:

Người dùng truy cập URL → Route xác định.

Route gọi Controller → Controller xử lý dữ liệu từ Model.

Controller trả về View → View render dữ liệu cho người dùng.
