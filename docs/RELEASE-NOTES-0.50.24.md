# KwVPS 0.50.24 — Hỗ trợ kiến trúc `aarch64` (`arm64`) song song với `x86_64` (`amd64`)

- **Hỗ trợ cài mới và vận hành trên VPS ARM64 (`aarch64`):** mở rộng bộ nạp `bootstrap-release.sh`, bộ cài `install.sh` và các cổng kiểm tra công cụ để hỗ trợ song song `x86_64` (`amd64`) và `aarch64` (`arm64`) trên cả Ubuntu Server 24.04 LTS và 26.04 LTS.
- **Tương thích kho Ubuntu Ports trên các nhà cung cấp Cloud ARM64:** bộ kiểm tra nguồn gói chính thức của PHP và công cụ Laravel chấp nhận đầy đủ `ports.ubuntu.com/ubuntu-ports` cùng các mirror subdomain chính thức `*.ports.ubuntu.com/ubuntu-ports`.
- **Node.js 24 riêng từ NodeSource theo đúng kiến trúc CPU:** tự động ánh xạ `x86_64` → `amd64` và `aarch64` → `arm64` khi đối chiếu SHA-256 từ chỉ mục APT đã ký của NodeSource trước khi giải nén vào `/usr/local/lib/kwvps/nodejs`.
- **Mở khóa kiểm tra ionCube Loader cho `aarch64`:** cho phép xác minh và nạp module `.so` chính thức của ionCube trên Linux `aarch64` (vẫn giữ bước kiểm tra SHA-256 và chạy thử ABI với PHP CLI trước khi kích hoạt).

VPS Ubuntu 24.04/26.04 sạch (`x86_64` hoặc `aarch64`) có thể cài trực tiếp bằng lệnh một dòng trong README; VPS đã cài có thể chọn **Quản lý Update → Kiểm tra / cập nhật KwVPS**.
