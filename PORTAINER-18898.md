# phpIPAM — IT-MANAGER / Portainer 18898

## 1. Fork và hướng triển khai

Repo fork **chính thức của người dùng**: `https://github.com/hoangthang0106/phpipam`.

Nhánh **`portainer-18898`** chỉ gồm `docker-compose.yml` và tài liệu này để Portainer clone nhanh, không có symlink từ mã nguồn, không cần build. Nhánh `master` của fork nguyên trạng.

Docker images do dự án phpIPAM phát hành trên Docker Hub:
- `phpipam/phpipam-www:latest` (web)
- `phpipam/phpipam-cron:latest` (quét IP theo lịch)
- `mariadb:11.4` (DB)

Tệp Compose sử dụng image sẵn có, **không build thay đổi trong nguồn fork**.

## 2. Cần làm trước khi cài

**A.** Xóa Stack NocoDB đang dùng port `18898` ở Portainer > Stacks, **không xóa volume dữ liệu NocoDB**. Nếu vẫn giữ NocoDB trên cổng này thì phpIPAM sẽ không deploy được.

**B.** Trên Docker host kiểm tra cổng:
```bash
sudo ss -lntp | grep ':18898' || echo '18898 chua co tien trinh lang nghe'
docker ps --format 'table {{.Names}}\t{{.Ports}}'
```

## 3. Portainer: triển khai Git Stack

1. **Stacks > Add stack > Git repository**.
2. Name: `phpipam-18898`
3. Repository URL: `https://github.com/hoangthang0106/phpipam`
4. Repository reference: **`refs/heads/portainer-18898`**
5. Compose path: `docker-compose.yml`
6. Tại **Environment variables**, nhập **hai biến bắt buộc** với mật khẩu mạnh khác nhau (không chứa dấu `$` để tránh nội suy Compose):
   - `IPAM_DB_PASS` — mật khẩu tài khoản SQL `phpipam`, chỉ đặt trong Portainer.
   - `IPAM_DB_ROOT_PASS` — mật khẩu SQL `root`, chỉ đặt trong Portainer.
7. Chọn **Deploy the stack**.

Sau khi các container chạy, truy cập **`http://192.168.20.194:18898/`**.

## 4. Làm bước đầu trên phpIPAM

Lần đầu mở web phpIPAM sẽ xuất hiện trang cài DB. Chọn **New phpipam installation > Automatic database installation** (tên hiển thị có thể thay đổi theo phiên bản).

- Dùng SQL root user `root`, mật khẩu **`IPAM_DB_ROOT_PASS`** đã đặt trong Portainer nếu trình cài đặt yêu cầu.
- Host DB là `127.0.0.1`, tên DB `phpipam`, SQL user ứng dụng `phpipam`, password ứng dụng `IPAM_DB_PASS`.
- DB và user ứng dụng được tạo ở bước cài lần đầu, đúng cách cài của dự án. **Không đổi mật khẩu trên Stack khi đã khởi tạo DB** nếu chưa thực hiện đổi cả trong SQL.
- Đặt mật khẩu admin web mạnh, đăng nhập, cập nhật cấu hình.

Sau khi cài thành công, để chặn truy cập trình cài đặt khi chạy production, thêm **`IPAM_DISABLE_INSTALLER: "1"`** vào phần `environment` của `phpipam-web` trong nhánh Git rồi redeploy. Không làm trước khi cài hoàn tất.

## 5. Tự động quét IP/VLAN mỗi 15 phút

1. Vào **Subnets > Sections** tạo Section `IT Network` (nếu chưa có).
2. Tạo subnet thật, ví dụ **`192.168.20.0/24`** (ví dụ dựa trên IP Docker host; chỉ dùng nếu mask mạng thực tế là /24); bổ sung các subnet VLAN khác đang có.
3. Trong phần sửa subnet, bật:
   - **Check hosts status: Yes** — kiểm tra up/down.
   - **Discover new hosts: Yes** — phát hiện IP mới và tự bổ sung.
   - **Resolve DNS names: Yes** — lấy hostname nếu DNS có bản ghi.
4. Job trong `phpipam-cron`: `SCAN_INTERVAL=15m` chạy `discoveryCheck.php`, `pingCheck.php`, `resolveIPaddresses.php`.
5. phpIPAM **không tự tìm tất cả VLAN trong doanh nghiệp**. Phải thêm subnet cần scan một lần và bảo đảm đường IP từ máy Docker tới từng VLAN. Router/ACL/ICMP/firewall có thể ngăn phản hồi; dữ liệu MAC/vendor chỉ có được trong phạm vi thiết bị/cấu hình hỗ trợ.

## 6. Network và Port: bảo vệ LAN

- **Không tạo network/subnet mới**: web `network_mode: bridge` sử dụng default Docker bridge của host, như ở `172.17.0.0/16` trong ảnh Portainer trước.
- DB và cron dùng Compose `network_mode: service:phpipam-web` để **dùng chung network namespace với web**, vì trên default bridge Docker không tự phân giải tên các dịch vụ Compose.
- DB chỉ lắng nghe `127.0.0.1:3306` bên trong namespace dùng chung, **không publish SQL port ra host hoặc LAN**.
- Apache được đổi `Listen 80` và `VirtualHost *:80` sang `18898` lúc khởi động. Host/container publish port **`18898:18898/tcp`**.
- Chỉ publish port web `18898`. IP LAN host `192.168.20.194` không thay đổi.

## 7. Kiểm tra lỗi (SSH Docker host)

```bash
docker ps -a --filter name=phpipam
docker logs --tail=100 phpipam-web-18898
docker logs --tail=100 phpipam-mariadb-18898
docker logs --tail=100 phpipam-cron-18898
docker port phpipam-web-18898
docker inspect phpipam-web-18898 --format '{{.HostConfig.NetworkMode}}'
curl -I --max-time 10 http://127.0.0.1:18898/
```

Nếu mất toàn bộ kết nối LAN sau khi deploy, **gỡ riêng Stack phpipam-18898** (không xóa volumes), xác minh route của Docker host, không xóa network các ứng dụng khác.

## 8. Sao lưu, cập nhật

- Backup volume `phpipam_18898_db` (DB) và `phpipam_18898_logo` trước khi nâng cấp.
- Portainer > Stacks > **Pull and redeploy** để lấy phiên bản Compose mới; tùy phiên bản Portainer có tùy chọn re-pull image.
- **Không chọn Delete volumes** khi xóa Stack nếu muốn giữ dữ liệu.

## Nguồn tham khảo

- https://github.com/phpipam/phpipam
- https://github.com/phpipam-docker/phpipam-docker
- https://phpipam.net/documents/installation/
- https://phpipam.net/automatic-host-availability-check/
