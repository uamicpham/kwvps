# KwVPS 0.50.22 — Sửa Clone/Pull SSH Deploy Key và reload PHP-FPM sau deploy Laravel

- **Sửa lỗi Clone/Pull Git qua SSH với Deploy Key riêng của site:** tự động tạo `.ssh/known_hosts` (`0600`, thuộc user site, từ chối symlink) và ghim sẵn host key chính thức của `github.com` (Ed25519 và ECDSA) cho cả site mới lẫn site đã tạo Deploy Key từ các bản trước. Khắc phục lỗi `Host key verification failed` khi `StrictHostKeyChecking=yes` chạy trên user site mới chưa có `known_hosts`.
- **Hỗ trợ Git host SSH ngoài GitHub:** khi chạy Clone tương tác trên terminal với host chưa có trong `known_hosts`, OpenSSH hỏi xác nhận fingerprint máy chủ lần đầu và tắt xác thực mật khẩu.
- **Cách ly môi trường user site & bảo vệ `.ssh`:** chuyển thư mục làm việc sang `/` và đặt `HOME` theo site root trước mọi lệnh Git/SSH để tránh lỗi quyền khi mở `sudo kwvps` từ `/root`; giữ chuẩn quyền `0700`/`0600` cho `.ssh` khi chạy *Phân lại quyền hạn*.
- **Reload PHP-FPM sau khi deploy Laravel:** sau bước kiểm tra HTTP đầu tiên, KwVPS kiểm tra cú pháp `php-fpm -t`, reload dịch vụ PHP-FPM của phiên bản site rồi kiểm tra HTTP lần nữa trên worker mới để tránh OPcache cũ; tự động hoàn tác release nếu reload hoặc health check thất bại.

Sau khi phát hành, VPS đã cài có thể chọn **Quản lý Update → Kiểm tra / cập nhật KwVPS** rồi mở lại `sudo kwvps`.
