# KwVPS 0.50.23 — Hỗ trợ Ubuntu Server 26.04 LTS song song với 24.04 LTS

- **Hỗ trợ cài mới và vận hành trên Ubuntu Server 26.04 LTS (`resolute`):** nhận diện song song Ubuntu 24.04 LTS (PHP-FPM nền tảng mặc định `8.3`) và Ubuntu 26.04 LTS (PHP-FPM nền tảng mặc định `8.5`) trên kiến trúc `x86_64` với `systemd`.
- **Xác minh bản vá bảo mật backport PHP 8.5 của Ubuntu 26.04:** chấp nhận gói `php8.5-fpm` từ kho bảo mật chính thức của Ubuntu 26.04 (`8.5.4-0ubuntu1.5` trở lên theo USN-8948-1) bên cạnh ngưỡng upstream `8.5.12`.
- **Kho PHP bổ sung Ondřej Surý cho Ubuntu 26.04:** tự động cấu hình kho `https://packages.sury.org/php/` (`Suites: resolute`) với khóa GPG ghim cứng fingerprint `15058500A0235D97F5D10063B188E2B695BD4743` và `Pin-Priority: 100` để cài các phiên bản PHP bổ sung (`8.4`, `8.3`, `7.4`); vẫn chặn mọi kho/suite Debian (`deb.sury.org`, `bookworm`, `trixie`...). Ubuntu 24.04 tiếp tục dùng `ppa:ondrej/php`.
- **Tương thích phpMyAdmin và Cloudflare Tunnel trên cả hai bản LTS:** phpMyAdmin tự động dùng pool/extension theo phiên bản PHP nền tảng (`8.5` trên 26.04, `8.3` trên 24.04, giữ tương thích ngược cho pool hiện có); kho APT `cloudflared` chuyển sang suite đa phiên bản chính thức `any` của Cloudflare.

VPS Ubuntu 24.04/26.04 sạch có thể cài trực tiếp bằng lệnh một dòng trong README; VPS đã cài có thể chọn **Quản lý Update → Kiểm tra / cập nhật KwVPS**.
