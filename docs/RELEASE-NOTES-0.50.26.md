# KwVPS 0.50.26 — Sửa lỗi trùng `server_tokens` khi áp Baseline Nginx toàn cục trên Ubuntu 26.04 LTS

- **Tương thích Baseline Nginx toàn cục với `/etc/nginx/nginx.conf` mặc định của Ubuntu 26.04 LTS:** gói `nginx` trên Ubuntu 26.04 LTS đã bật sẵn `server_tokens off;` trong khối `http {}` của `/etc/nginx/nginx.conf`, khiến việc ghi thêm `server_tokens off;` trong `/etc/nginx/conf.d/kwvps-baseline.conf` gặp lỗi `[emerg] "server_tokens" directive is duplicate` và bị KwVPS rollback.
- **Nhận diện thông minh ngữ cảnh `http {}`:** `kw_nginx_render_baseline` nay kiểm tra chính xác khối `http {}` của `/etc/nginx/nginx.conf` và các file `/etc/nginx/conf.d/*.conf` khác (bỏ qua comment `#` và không nhầm với khối `server {}`), tự động bỏ qua chỉ thị `server_tokens` hoặc `client_max_body_size` đã được cấu hình sẵn ở cấp `http` và áp các chỉ thị còn lại (`client_max_body_size 32m;`).

VPS đang chạy bản trước có thể chọn **15. Quản lý Update → Kiểm tra / cập nhật KwVPS** để lên `0.50.26`, sau đó chạy lại **6. Quản lý Nginx → 2. Áp baseline global**.
