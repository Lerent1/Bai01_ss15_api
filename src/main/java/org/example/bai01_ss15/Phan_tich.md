# Phần 1: Phân tích logic

## Tại sao tài khoản `user` vẫn truy cập được `/admin/orders`?

Nguyên nhân là do cấu hình Spring Security hiện tại chỉ kiểm tra người dùng đã đăng nhập hay chưa, mà chưa kiểm tra vai trò (Role) của người dùng.

### Phân tích

- `requestMatchers("/")` cho phép mọi người truy cập trang chủ mà không cần đăng nhập.
- `anyRequest().authenticated()` yêu cầu tất cả các request còn lại phải được xác thực (đăng nhập thành công).

Khi người dùng đăng nhập bằng tài khoản `user`:

- Hệ thống xác nhận tài khoản hợp lệ.
- Người dùng được xem là đã xác thực (authenticated).
- Đường dẫn `/admin/orders` không có quy tắc nào yêu cầu quyền `ADMIN`.
- Vì vậy request này được xử lý bởi `anyRequest().authenticated()` và được phép truy cập.

### Nguyên nhân gốc rễ

Hệ thống chưa cấu hình phân quyền dựa trên vai trò cho các đường dẫn quản trị.

Thiếu quy tắc:

```java
.requestMatchers("/admin/**").hasRole("ADMIN")
```

Do đó Spring Security chỉ kiểm tra trạng thái đăng nhập mà không kiểm tra quyền hạn của người dùng.