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
