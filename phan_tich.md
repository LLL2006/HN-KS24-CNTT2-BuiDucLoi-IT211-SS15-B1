Tài khoản user vẫn truy cập được /admin/orders vì cấu hình hiện tại chỉ kiểm tra đăng nhập hay chưa, không kiểm tra vai trò của người dùng.

Cấu hình hiện tại:

.authorizeHttpRequests(authorize -> authorize
.requestMatchers("/").permitAll()
.anyRequest().authenticated()
)

Luồng xử lý:

/ → cho phép mọi người truy cập (permitAll()).
Tất cả URL còn lại → chỉ cần đăng nhập (authenticated()).
Không có dòng nào kiểm tra:
.hasRole("ADMIN")

nên sau khi đăng nhập thành công:

user (ROLE_USER)  truy cập được /admin/orders
admin (ROLE_ADMIN)  truy cập được /admin/orders

=> Hệ thống chỉ xác thực (Authentication) mà chưa phân quyền (Authorization).
