# KwVPS 0.50.25 — Sửa phụ thuộc APT kho PHP Ondřej (`libpcre2-8-0`, `php-common`) và tương thích `sudo-rs`

- **Giải quyết xung đột phụ thuộc thư viện khi cài PHP bổ sung từ kho Ondřej (`8.3`, `8.4`, `7.4`):** trên Ubuntu 26.04 (`packages.sury.org/php` suite `resolute`), các gói PHP của Ondřej yêu cầu thêm thư viện mới hơn kho Ubuntu (như `libpcre2-8-0 >= 10.47` bên cạnh `php-common >= 2:103~`), bị APT Solver 3.0 chặn do ghim toàn cục `Pin-Priority: 100`. KwVPS nay mở khóa ưu tiên tạm thời qua `Dir::Etc::preferencesparts` cô lập cho riêng phiên mô phỏng và cài đặt đó (ở cả menu **Quản lý PHP** và **Laravel theo site → PHP CLI**), đồng thời giữ nguyên ghim `Pin-Priority: 100` trên hệ thống, chặn mọi thao tác gỡ gói (`Remv`/`Purg`) và chặn mọi thay đổi sang phiên bản PHP khác đang chạy.
- **Cài đặt không kẹt hộp thoại `needrestart` & tương thích `sudo-rs` trên Ubuntu 26.04:** bổ sung `DEBIAN_FRONTEND=noninteractive NEEDRESTART_MODE=a` vào bộ cài `install.sh` và cập nhật lệnh cài một dòng dùng chung cho cả Ubuntu 24.04 và 26.04 trong `README.md`.

VPS đã cài `0.50.24` có thể vào ngay **15. Quản lý Update → Kiểm tra / cập nhật KwVPS** để lên `0.50.25` rồi cài PHP bổ sung.
