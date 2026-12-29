# Bài 3 – Node Exporter

Node Exporter mặc định lắng nghe cổng 9100 và cung cấp metrics tại /metrics.

Các volume /proc và /sys cung cấp thông tin hệ điều hành Linux.
Volume / được gắn vào /rootfs để thu thập thông tin hệ thống tệp.
Các tham số path tương ứng giúp exporter đọc các đường dẫn này.

Cấu hình dành cho Linux. Khởi chạy bằng docker compose up -d.
Địa chỉ node-exporter:9100 trong prometheus.yml giả định Prometheus
và Node Exporter cùng mạng Docker. Nếu Prometheus chạy ở nơi khác,
hãy thay target bằng địa chỉ mà Prometheus có thể truy cập.

Node Exporter mặc định không yêu cầu mật khẩu. Cổng 9100 cung cấp
thông tin máy chủ; công khai ra Internet có thể làm lộ thông tin vận hành.
