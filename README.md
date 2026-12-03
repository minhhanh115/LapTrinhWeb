# BÀI TẬP LỚN - HỌC PHẦN LẬP TRÌNH WEB

| Thông tin | Chi tiết |
|---|---|
| **Họ và tên** | Nguyễn Minh Hạnh |
| **Mã sinh viên** | `K235480106023` |
| **Lớp** | `K59KMT` |
| **Học phần** | Lập trình Web |
| **Website 1 (Tích hợp API)** | https://hihi.mhanh.id.vn |
| **Website 2 (Trang tĩnh)** | https://haha.mhanh.id.vn |
| **API Endpoint** | https://hihi.mhanh.id.vn/api/dssv |

---


## Tổng quan kiến trúc hệ thống

Hệ thống được xây dựng trên nền tảng **Docker Compose** chạy trong **Ubuntu (WSL2)**, sử dụng **Cloudflare Tunnel (`cloudflared`)** để xuất bản 2 website và dịch vụ REST API ra Internet qua giao thức **HTTPS** mà không cần IP tĩnh hay mở cổng (Port Forwarding) trên router.

```mermaid
flowchart LR
    User["Người dùng (HTTPS)"] --> CF["Cloudflare Tunnel (baitap_laptrinhweb)"]
    CF --> CFD["Container cloudflared"]
    CFD -->|"http://nginx:80"| NGX["Container nginx (Virtual Host & Reverse Proxy)"]
    NGX -->|"Host: haha.mhanh.id.vn"| WEB2["Website 2 (Static HTML)"]
    NGX -->|"Host: hihi.mhanh.id.vn /"| WEB1["Website 1 (HTML + JS Fetch)"]
    NGX -->|"Host: hihi.mhanh.id.vn /api/"| NR["Container nodered:1880 (/api/dssv)"]
    PMA["Container phpmyadmin (127.0.0.1:8080)"] --> DB["Container mariadb:3306"]
```

### Danh sách 5 container trong mạng nội bộ `server_network`

| Service | Image | Cổng ánh xạ (Host → Container) | Vai trò trong hệ thống |
|---|---|---|---|
| `nginx` | `nginx:latest` | `80:80` | Web server phục vụ 2 Virtual Host (`hihi.mhanh.id.vn`, `haha.mhanh.id.vn`) và làm Reverse Proxy chuyển tiếp `/api/` về Node-RED |
| `nodered` | `nodered/node-red:latest` | `127.0.0.1:1880:1880` | Chạy luồng REST API `/api/dssv`; trình soạn thảo chỉ bind về `127.0.0.1` để chỉ truy cập từ máy local |
| `mariadb` | `mariadb:10.11` | `3306/tcp` (nội bộ) | Cơ sở dữ liệu quan hệ MariaDB, lưu dữ liệu bền vững vào volume `mariadb-data` |
| `phpmyadmin` | `phpmyadmin/phpmyadmin:latest` | `127.0.0.1:8080:80` | Giao diện web quản trị MariaDB, chỉ cho phép truy cập nội bộ qua `http://localhost:8080` |
| `cloudflared` | `cloudflare/cloudflared:latest` | Outbound-only | Tạo kết nối đường hầm mã hóa từ mạng nội bộ Docker tới Cloudflare Edge |

---

## Cấu trúc thư mục dự án

```text
BTL_Web_NguyenMinhHanh_K235480106023/
├── docker-compose.yml                     # Khai báo 5 container, volume mariadb-data và mạng server_network
├── .env.example                           # File mẫu các biến môi trường (file .env thật không đẩy lên Git)
├── .gitignore                             # Loại trừ .env và các tệp runtime/credentials của Node-RED
├── README.md                              # Báo cáo chi tiết quy trình thực hiện và ảnh minh chứng
├── nginx/
│   ├── conf.d/
│   │   ├── hihi.conf                      # Virtual Host website 1 (hihi.mhanh.id.vn) + Reverse Proxy /api/
│   │   └── haha.conf                      # Virtual Host website 2 (haha.mhanh.id.vn)
│   └── html/
│       ├── hihi.mhanh.id.vn/index.html    # Giao diện Website 1 (tích hợp gọi API /api/dssv bằng fetch)
│       └── haha.mhanh.id.vn/index.html    # Giao diện Website 2 (trang tĩnh thông tin sinh viên)
├── nodered/
│   └── flows.json                         # Flow Node-RED: http in -> function -> http response
└── images/
    ├── BT1/                               # 9 ảnh minh chứng quá trình thực hiện Bài tập 1
    └── BT2/                               # 9 ảnh minh chứng quá trình thực hiện Bài tập 2
```

---

# BÀI TẬP 1: Xây dựng hạ tầng máy chủ và triển khai đa tên miền

## Bước 1. Cài đặt môi trường Linux (WSL2 - Ubuntu) và Docker

### Cách thực hiện chi tiết

1. **Cài đặt WSL2 với hệ điều hành Ubuntu trên Windows:**
   - Nhấn phím `Windows`, tìm **PowerShell**, nhấp chuột phải chọn **Run as administrator**.
   - Chạy lệnh sau để cài WSL và bản phân phối Ubuntu:
     ```powershell
     wsl --install -d Ubuntu
     ```
   - Khởi động lại máy tính nếu Windows yêu cầu. Sau đó mở ứng dụng **Ubuntu** từ Start Menu, tạo tài khoản Linux (ví dụ: username `mhanh`) và đặt mật khẩu.

2. **Cập nhật hệ thống và cài đặt Docker Engine + Docker Compose:**
   - Trong cửa sổ terminal Ubuntu, cập nhật danh sách gói và cài các công cụ cần thiết (`curl`, `ca-certificates`, `tree`):
     ```bash
     sudo apt update && sudo apt install -y ca-certificates curl tree
     ```
   - Tải và chạy script cài đặt Docker chính thức:
     ```bash
     curl -fsSL https://get.docker.com | sudo sh
     ```
   - Thêm tài khoản hiện tại vào nhóm `docker` để chạy các lệnh `docker` mà không cần gõ `sudo`, sau đó áp dụng ngay nhóm mới:
     ```bash
     sudo usermod -aG docker $USER
     newgrp docker
     ```
   - Đảm bảo dịch vụ Docker đang chạy:
     ```bash
     sudo systemctl enable --now docker
     ```

3. **Kiểm tra phiên bản Ubuntu, Docker và Docker Compose:**
   ```bash
   lsb_release -a
   docker --version
   docker compose version
   ```

### Kết quả kiểm chứng

Môi trường triển khai đã sẵn sàng với thông số thực tế:
- **Hệ điều hành:** `Ubuntu 26.04.1 LTS` (`Release: 26.04`, `Codename: resolute`)
- **Docker Engine:** `Docker version 29.8.1, build 4a63305`
- **Docker Compose:** `Docker Compose version v5.5.1`

![Kiểm tra môi trường Ubuntu trên WSL, Docker và Docker Compose](images/BT1/01-wsl-ubuntu.png)

---

## Bước 2. Tạo cấu trúc thư mục dự án và thiết lập biến môi trường

### Cách thực hiện chi tiết

1. **Đưa mã nguồn dự án vào hệ thống tệp Linux của WSL:**
   - Nếu tạo mới từ đầu, chạy các lệnh sau trong Ubuntu:
     ```bash
     mkdir -p ~/BTL_Web_NguyenMinhHanh_K235480106023/{images/BT1,images/BT2,nodered,nginx/conf.d,nginx/html/hihi.mhanh.id.vn,nginx/html/haha.mhanh.id.vn}
     cd ~/BTL_Web_NguyenMinhHanh_K235480106023
     ```
   - Trường hợp đã chuẩn bị sẵn thư mục dự án trên ổ `D:` của Windows, sao chép sang thư mục home Linux (`/home/mhanh/...`) để tăng tốc độ đọc/ghi I/O và tránh lỗi phân quyền khi Docker mount volume:
     ```bash
     cp -r /mnt/d/BTL_Web_NguyenMinhHanh_K235480106023 ~/
     cd ~/BTL_Web_NguyenMinhHanh_K235480106023
     ```

2. **Kiểm tra đường dẫn hiện tại và cây thư mục:**
   ```bash
   pwd
   tree -a
   ```
   Kết quả hiển thị đúng thư mục `/home/mhanh/BTL_Web_NguyenMinhHanh_K235480106023` với 8 thư mục và 10 tệp tin gốc.

![Cấu trúc thư mục dự án trong WSL Ubuntu](images/BT1/02-cau-truc-thu-muc.png)

3. **Tạo file biến môi trường `.env` và cấu hình `.gitignore`:**
   - Tạo file `.env` từ mẫu `.env.example` rồi chỉnh sửa bằng `nano`:
     ```bash
     cp .env.example .env
     nano .env
     ```
   - Ý nghĩa các biến trong `.env` (dựa trên `.env.example`):
     ```env
     DB_ROOT_PASSWORD=doi_mat_khau_root         # Mật khẩu tài khoản root của MariaDB
     DB_USER=hanh_user                          # Tên người dùng database thông thường
     DB_PASSWORD=doi_mat_khau_user              # Mật khẩu của DB_USER
     CLOUDFLARE_TUNNEL_TOKEN=dan_token_tunnel   # Token lấy từ Cloudflare Tunnel ở Bước 3
     ```
   - Cấu hình `.gitignore` để ngăn không đẩy mật khẩu, token và các tệp tạm/runtime của Node-RED lên GitHub:
     ```gitignore
     .env
     nodered/node_modules/
     nodered/.npm/
     nodered/*.backup
     nodered/flows_cred.json
     nodered/.config*
     nodered/.runtime*
     nodered/.sessions*
     ```

---

## Bước 3. Tạo Cloudflare Tunnel và cấu hình định tuyến đa tên miền

> **Điều kiện trước:** Tên miền gốc `mhanh.id.vn` đã được thêm vào tài khoản Cloudflare và trỏ Nameserver về Cloudflare DNS.

### Cách thực hiện chi tiết

1. **Tạo Tunnel trên Cloudflare Dashboard:**
   - Đăng nhập [Cloudflare Dashboard](https://dash.cloudflare.com) → chọn menu bên trái **Networking → Tunnels** (hoặc **Zero Trust → Networks → Tunnels**).
   - Nhấn nút **+ Create Tunnel** ở góc trên bên phải.
   - Chọn loại connector là **Cloudflared** → nhấn **Next**.
   - Đặt tên tunnel là `baitap_laptrinhweb` → nhấn **Save tunnel**.
   - Tại màn hình hướng dẫn cài đặt connector (chọn môi trường Docker), sao chép giá trị chuỗi **Tunnel Token** (phần chuỗi mã hóa sau tham số `--token`), sau đó mở file `.env` trên WSL và dán vào biến `CLOUDFLARE_TUNNEL_TOKEN`.
   - Sau khi container `cloudflared` khởi chạy ở Bước 6, quay lại danh sách **Tunnels** để xác nhận tunnel `baitap_laptrinhweb` chuyển sang trạng thái **Healthy** (`Replicas: 1`, `Version: 2026.11.2`, `Routes: 2 apps`).

![Danh sách Cloudflare Tunnel với tunnel baitap_laptrinhweb ở trạng thái Healthy](images/BT1/03-cloudflare-tunnel.png)

2. **Cấu hình Routes (Published Applications / Public Hostnames) cho 2 tên miền:**
   - Nhấp vào tên tunnel `baitap_laptrinhweb` → chuyển sang tab **Routes** → nhấn **+ Add route** (loại **Published application**).
   - Khai báo lần lượt 2 tuyến định tuyến sau:

| Thứ tự | Subdomain | Domain | Type | Service URL |
|---|---|---|---|---|
| 1 | `hihi` | `mhanh.id.vn` | `HTTP` | `nginx:80` |
| 2 | `haha` | `mhanh.id.vn` | `HTTP` | `nginx:80` |

   - Nhấn **Save** cho từng tuyến. Cloudflare sẽ tự động tạo 2 bản ghi DNS dạng `CNAME` (trạng thái Proxied) cho `hihi.mhanh.id.vn` và `haha.mhanh.id.vn` cùng chứng chỉ SSL/TLS miễn phí (HTTPS).
   - **Lưu ý quan trọng:** Phải điền Service là `http://nginx:80` (tên service trong `docker-compose.yml`), **không** dùng `localhost:80`, vì bên trong container `cloudflared`, `localhost` trỏ tới chính `cloudflared` chứ không phải `nginx`.

![Cấu hình Routes cho 2 tên miền hihi.mhanh.id.vn và haha.mhanh.id.vn](images/BT1/04-public-hostname.png)

---

## Bước 4. Viết file `docker-compose.yml` điều phối 5 dịch vụ

### Cách thực hiện chi tiết

1. Mở trình soạn thảo để tạo file `docker-compose.yml` tại thư mục gốc dự án:
   ```bash
   nano docker-compose.yml
   ```

2. Nhập đầy đủ nội dung khai báo 5 dịch vụ dùng chung mạng bridge `server_network`:
   - **`nginx`**: Mở cổng `80:80`, mount thư mục `./nginx/conf.d` và `./nginx/html` ở chế độ chỉ đọc (`:ro`) để đảm bảo an toàn; khai báo `depends_on: [nodered]` để Nginx khởi động sau khi có service `nodered`.
   - **`nodered`**: Ánh xạ `127.0.0.1:1880:1880` (chỉ lắng nghe trên máy local, không lộ trình soạn thảo ra mạng ngoài); mount `./nodered:/data` để lưu trực tiếp `flows.json` trên máy host.
   - **`mariadb`**: Dùng image `mariadb:10.11`, đọc thông tin đăng nhập từ `.env` (`${DB_ROOT_PASSWORD}`, `${DB_USER}`, `${DB_PASSWORD}`), khởi tạo sẵn database `my_database` và lưu dữ liệu vào named volume `mariadb-data`.
   - **`phpmyadmin`**: Ánh xạ `127.0.0.1:8080:80`, đặt `PMA_HOST: mariadb` để tự động kết nối tới container MariaDB trong mạng `server_network`.
   - **`cloudflared`**: Chạy lệnh `tunnel --no-autoupdate run`, nhận `TUNNEL_TOKEN: ${CLOUDFLARE_TUNNEL_TOKEN}` từ `.env` và phụ thuộc `depends_on: [nginx]`.
   - Tất cả 5 dịch vụ đều cấu hình `restart: unless-stopped` để tự khởi động lại khi gặp sự cố hoặc sau khi restart Docker.

```yaml
# BTL Lập trình Web - Nguyễn Minh Hạnh - K235480106023 - K59KMT
services:
  nginx:
    image: nginx:latest
    container_name: nginx
    ports:
      - "80:80"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./nginx/html:/usr/share/nginx/html:ro
    depends_on:
      - nodered
    restart: unless-stopped
    networks:
      - server_network

  nodered:
    image: nodered/node-red:latest
    container_name: nodered
    ports:
      - "127.0.0.1:1880:1880"   # chỉ truy cập editor từ máy local
    volumes:
      - ./nodered:/data          # flows.json nằm sẵn trong thư mục này
    restart: unless-stopped
    networks:
      - server_network

  mariadb:
    image: mariadb:10.11
    container_name: mariadb
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
      MYSQL_DATABASE: my_database
      MYSQL_USER: ${DB_USER}
      MYSQL_PASSWORD: ${DB_PASSWORD}
    volumes:
      - mariadb-data:/var/lib/mysql
    restart: unless-stopped
    networks:
      - server_network

  phpmyadmin:
    image: phpmyadmin/phpmyadmin:latest
    container_name: phpmyadmin
    ports:
      - "127.0.0.1:8080:80"
    environment:
      PMA_HOST: mariadb
    depends_on:
      - mariadb
    restart: unless-stopped
    networks:
      - server_network

  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: cloudflared
    command: tunnel --no-autoupdate run
    environment:
      TUNNEL_TOKEN: ${CLOUDFLARE_TUNNEL_TOKEN}
    depends_on:
      - nginx
    restart: unless-stopped
    networks:
      - server_network

volumes:
  mariadb-data:

networks:
  server_network:
    driver: bridge
```

3. Kiểm tra lại nội dung và tính hợp lệ cú pháp YAML của file:
   ```bash
   cat docker-compose.yml
   docker compose config -q && echo "Cấu hình hợp lệ"
   ```

![Nội dung file cấu hình docker-compose.yml](images/BT1/05--docker-compose.png)

---

## Bước 5. Cấu hình Nginx Virtual Host và viết mã nguồn 2 website

### Nguyên lý hoạt động

Khi có yêu cầu gửi tới `nginx:80`, Nginx đọc HTTP Header `Host` (ví dụ `hihi.mhanh.id.vn` hoặc `haha.mhanh.id.vn`) và so khớp với chỉ thị `server_name` trong các tệp `.conf` nằm ở `/etc/nginx/conf.d/` để phục vụ đúng thư mục `root` tương ứng.

### Cách thực hiện chi tiết

1. **Tạo file cấu hình cho Website 1 (`nginx/conf.d/hihi.conf`):**
   ```bash
   nano nginx/conf.d/hihi.conf
   ```
   ```nginx
   # Website 1 + API: hihi.mhanh.id.vn
   server {
       listen 80;
       server_name hihi.mhanh.id.vn;

       location / {
           root /usr/share/nginx/html/hihi.mhanh.id.vn;
           index index.html;
       }

       # Reverse proxy: /api/... -> Node-RED (cùng origin nên không dính CORS / Mixed Content)
       location /api/ {
           proxy_pass http://nodered:1880/api/;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
           proxy_set_header X-Forwarded-Proto $http_x_forwarded_proto;
       }
   }
   ```

2. **Tạo file cấu hình cho Website 2 (`nginx/conf.d/haha.conf`):**
   ```bash
   nano nginx/conf.d/haha.conf
   ```
   ```nginx
   # Website 2: haha.mhanh.id.vn
   server {
       listen 80;
       server_name haha.mhanh.id.vn;

       location / {
           root /usr/share/nginx/html/haha.mhanh.id.vn;
           index index.html;
       }
   }
   ```

3. **Viết mã nguồn HTML cho 2 website:**
   - **Website 2 (`nginx/html/haha.mhanh.id.vn/index.html`)** — trang tĩnh tông hồng đỏ hiển thị thông tin sinh viên:
     ```html
     <!DOCTYPE html>
     <html lang="vi">
     <head>
     <meta charset="UTF-8">
     <meta name="viewport" content="width=device-width, initial-scale=1.0">
     <title>Website 2 - haha.mhanh.id.vn</title>
     <style>
       body{margin:0;min-height:100vh;display:flex;align-items:center;justify-content:center;font-family:'Segoe UI',Tahoma,sans-serif;background:linear-gradient(135deg,#ff9a9e,#fecfef);color:#333}
       .card{background:#fff;padding:40px;border-radius:20px;box-shadow:0 15px 35px rgba(255,154,158,.35);max-width:520px;width:90%}
       h1{color:#e53e3e;margin-top:0}
       table{width:100%;border-collapse:collapse;margin-top:16px}
       td{padding:8px 10px;border-bottom:1px solid #eee}
       td:first-child{font-weight:600;width:40%;color:#c53030}
       .tag{display:inline-block;background:#fff5f5;color:#c53030;padding:4px 14px;border-radius:20px;font-weight:bold;font-size:.85em}
     </style>
     </head>
     <body>
     <div class="card">
       <span class="tag">Website 2 - Trang tĩnh</span>
       <h1>BÀI TẬP LỚN LẬP TRÌNH WEB</h1>
       <p>Trang chạy trên tên miền <b>haha.mhanh.id.vn</b> (Nginx virtual host + Cloudflare Tunnel).</p>
       <table>
         <tr><td>Họ và tên</td><td>Nguyễn Minh Hạnh</td></tr>
         <tr><td>Mã sinh viên</td><td>K235480106023</td></tr>
         <tr><td>Lớp</td><td>K59KMT</td></tr>
         <tr><td>Học phần</td><td>Lập trình Web</td></tr>
       </table>
     </div>
     </body>
     </html>
     ```
   - **Website 1 (`nginx/html/hihi.mhanh.id.vn/index.html`)**: Ở giai đoạn Bài tập 1 thiết kế trang tĩnh tông xanh tím hiển thị thông tin sinh viên và tên miền `hihi.mhanh.id.vn`; sang Bài tập 2 nâng cấp thêm biểu mẫu gọi API `/api/dssv` bằng JavaScript `fetch()`.

4. **Kiểm tra đồng thời cả 2 file cấu hình Nginx:**
   ```bash
   cat nginx/conf.d/hihi.conf nginx/conf.d/haha.conf
   ```

![Nội dung cấu hình Virtual Host Nginx cho hihi.mhanh.id.vn và haha.mhanh.id.vn](images/BT1/06-nginx-conf.png)

---

## Bước 6. Khởi chạy hệ thống và kiểm tra trạng thái các container

### Cách thực hiện chi tiết

1. **Khởi chạy toàn bộ 5 container ở chế độ chạy nền (`-d`):**
   ```bash
   docker compose up -d
   ```
   Docker sẽ tự động tải các image cần thiết (lần đầu), tạo mạng bridge `btl_web_nguyenminhhanh_k235480106023_server_network`, tạo volume `mariadb-data` và khởi chạy lần lượt `mariadb`, `nodered`, `phpmyadmin`, `nginx`, `cloudflared`.

2. **Kiểm tra trạng thái và cổng ánh xạ của tất cả container:**
   ```bash
   docker compose ps
   ```
   Xác minh cột **STATUS** của cả 5 container đều là `Up` và các cổng ánh xạ đúng như thiết kế:
   - `nginx`: `0.0.0.0:80->80/tcp, [::]:80->80/tcp`
   - `nodered`: `127.0.0.1:1880->1880/tcp`
   - `phpmyadmin`: `127.0.0.1:8080->80/tcp`
   - `mariadb`: `3306/tcp` (chỉ mở trong mạng nội bộ Docker)
   - `cloudflared`: không cần mở cổng inbound (chỉ kết nối outbound ra Cloudflare)

3. **Lệnh theo dõi log khi cần kiểm tra sự cố:**
   ```bash
   docker compose logs -f cloudflared   # Kiểm tra trạng thái kết nối tunnel
   docker compose logs nginx            # Kiểm tra log truy cập và lỗi cấu hình Nginx
   ```

![Khởi chạy và kiểm tra trạng thái 5 container bằng docker compose up -d và docker compose ps](images/BT1/08-docker-ps.png)

---

## Bước 7. Kiểm thử truy cập 2 website qua tên miền thật (HTTPS)

### Cách thực hiện chi tiết

Mở trình duyệt Chrome trên Windows (hoặc bất kỳ thiết bị nào có Internet) và truy cập lần lượt hai tên miền đã cấu hình:

1. **Truy cập Website 1:** `https://hihi.mhanh.id.vn`
   - Kiểm tra kết nối HTTPS hợp lệ trên thanh địa chỉ.
   - Xác nhận trang hiển thị giao diện tông xanh tím, nhãn **Website 1 - Trang tĩnh**, tên miền `hihi.mhanh.id.vn` và đầy đủ thông tin sinh viên Nguyễn Minh Hạnh (`K235480106023`, lớp `K59KMT`).

![Kết quả truy cập Website 1 tại https://hihi.mhanh.id.vn](images/BT1/9-web%201.png)

2. **Truy cập Website 2:** `https://haha.mhanh.id.vn`
   - Kiểm tra kết nối HTTPS hợp lệ trên thanh địa chỉ.
   - Xác nhận trang hiển thị giao diện tông hồng đỏ, nhãn **Website 2 - Trang tĩnh**, tên miền `haha.mhanh.id.vn`, tách biệt hoàn toàn với Website 1 dù dùng chung 1 container Nginx và 1 Cloudflare Tunnel.

![Kết quả truy cập Website 2 tại https://haha.mhanh.id.vn](images/BT1/10-web2.png)

3. **Kiểm tra nhanh các dịch vụ quản trị nội bộ (tùy chọn):**
   - Node-RED editor: `http://localhost:1880`
   - phpMyAdmin: `http://localhost:8080` (đăng nhập bằng `root` / `DB_ROOT_PASSWORD` hoặc `DB_USER` / `DB_PASSWORD` trong `.env`)

---

## Tổng kết và bài học kinh nghiệm (Bài tập 1)

### Các lỗi thường gặp và cách khắc phục

| Lỗi gặp phải | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `docker: permission denied` | User Linux chưa thuộc nhóm `docker` | Chạy `sudo usermod -aG docker $USER && newgrp docker`, hoặc mở lại terminal WSL |
| Mở domain báo lỗi `502 Bad Gateway` / `1033` | Container `cloudflared` chưa chạy, sai token trong `.env`, hoặc Nginx chưa sẵn sàng | Chạy `docker compose logs cloudflared`, kiểm tra lại `CLOUDFLARE_TUNNEL_TOKEN` trong `.env` |
| Cấu hình Service `http://localhost:80` không vào được web | Trong container `cloudflared`, `localhost` là chính nó, không phải `nginx` | Đổi Service trong Cloudflare Routes thành `http://nginx:80` |
| Cả 2 domain hiện cùng một nội dung | Sai hoặc trùng `server_name` khiến Nginx fallback về server block đầu tiên | Kiểm tra lại `server_name` và `root` trong `nginx/conf.d/*.conf`, rồi chạy `docker compose restart nginx` |

### Kiến thức rút ra

- Nắm vững quy trình đóng gói, liên kết và vận hành hệ thống đa dịch vụ bằng **Docker Compose** trên môi trường **Ubuntu WSL2**, đồng thời tách biệt cấu hình nhạy cảm qua `.env` và `.gitignore`.
- Hiểu cách thức hoạt động của **Cloudflare Tunnel** (kết nối outbound mã hóa, tự động cấu hình DNS CNAME và SSL/TLS) giúp xuất bản ứng dụng web local ra Internet an toàn mà không cần mở port modem.
- Hiểu và cấu hình thành thạo **Nginx Name-based Virtual Host** để chạy nhiều website độc lập trên cùng một cổng `80`.

---

# BÀI TẬP 2: Xây dựng dịch vụ API bằng Node-RED và tích hợp Frontend

## Bước 1. Thiết kế và xây dựng luồng (Flow) API trong Node-RED

### Cách thực hiện chi tiết

1. **Mở trình soạn thảo Node-RED và tạo luồng mới:**
   - Trên trình duyệt, truy cập `http://localhost:1880`.
   - Nhấp đúp vào tên tab flow ở thanh trên cùng, đổi tên thành `BTL_API_NguyenMinhHanh` (ID `tab1`) → nhấn **Done**.
   - Từ khung **Palette** bên trái (tìm từ khóa `http` và `function`), kéo 3 node sau vào vùng làm việc:
     1. **`http in`** (nhóm *network*): tiếp nhận yêu cầu HTTP từ client.
     2. **`function`** (nhóm *function*): thực thi thuật toán JavaScript xử lý dữ liệu.
     3. **`http response`** (nhóm *network*): đóng gói header và trả phản hồi HTTP về client.
   - Kéo dây nối tuần tự từ cổng đầu ra của node trước vào cổng đầu vào của node sau:
     `http in` → `function` → `http response`.

![Luồng xử lý API BTL_API_NguyenMinhHanh trong Node-RED](images/BT2/01-nodered-flow.png)

2. **Cấu hình node `http in`:**
   - Nhấp đúp vào node `http in` để mở hộp thoại **Edit http in node**.
   - Thiết lập các trường:
     - **Method:** `GET`
     - **URL:** `/api/dssv`
     - **Name:** `GET /api/dssv`
   - Nhấn **Done**. Khi có request gửi tới `/api/dssv?min=300&sort=desc`, Node-RED sẽ tự động phân tích các tham số query vào đối tượng `msg.req.query`.

![Cấu hình node http in nhận request GET /api/dssv](images/BT2/02-http-in.png.png)

3. **Cài đặt thuật toán xử lý trong node `function`:**
   - Nhấp đúp vào node `function`, đặt **Name** là `Xu ly danh sach SV`, chọn tab **On Message**.
   - Viết thuật toán JavaScript thực hiện tuần tự 5 bước:
     1. **Khai báo dữ liệu mẫu** gồm 6 sinh viên: `Cốp (123)`, `David (456)`, `Hạnh (789)`, `Lan (250)`, `Minh (90)`, `Tuấn (530)`.
     2. **Đọc & kiểm tra hợp lệ tham số đầu vào (`msg.req.query`)**:
        - `min`: mặc định `0` nếu không truyền hoặc rỗng; chuyển sang kiểu `Number`. Nếu `isNaN(min)` hoặc `min < 0`, gán `msg.statusCode = 400`, trả về `{ ok: 0, msg: "Tham số min không hợp lệ", dssv: [] }`.
        - `sort`: nhận `"asc"` (tăng dần), mọi giá trị khác mặc định là `"desc"` (giảm dần).
     3. **Lọc và sắp xếp**: dùng `.filter(s => s.money >= min)` và `.sort(...)` theo chiều `sort`.
     4. **Đánh thứ hạng và phân loại**: duyệt `.map((s, i) => ...)` để gán `rank = i + 1` và phân hạng theo ngưỡng:
        - `money >= 500` → `level: "Giàu"`, `level_key: "Giau"`
        - `200 <= money < 500` → `level: "Khá"`, `level_key: "Kha"`
        - `money < 200` → `level: "Trung bình"`, `level_key: "TB"`
     5. **Tính tổng & trung bình**: cộng dồn `tong`, tính `trung_binh = ds.length ? Math.round(tong / ds.length) : 0`, gán `msg.statusCode = 200` và trả `msg`.

   Mã nguồn đầy đủ trong node `function` (lưu tại `nodered/flows.json`):

   ```javascript
   // Thuật toán: lọc theo money tối thiểu -> sắp xếp -> đánh số hạng -> phân loại -> thống kê
   const data = [
     {name: "Cốp",   money: 123},
     {name: "David", money: 456},
     {name: "Hạnh",  money: 789},
     {name: "Lan",   money: 250},
     {name: "Minh",  money: 90},
     {name: "Tuấn",  money: 530}
   ];

   const min  = (msg.req.query.min === undefined || msg.req.query.min === "") ? 0 : Number(msg.req.query.min);
   const sort = msg.req.query.sort === "asc" ? "asc" : "desc";

   if (isNaN(min) || min < 0) {
     msg.statusCode = 400;
     msg.payload = { ok: 0, msg: "Tham số min không hợp lệ", dssv: [] };
     return msg;
   }

   let ds = data.filter(s => s.money >= min);
   ds.sort((a, b) => sort === "asc" ? a.money - b.money : b.money - a.money);

   let tong = 0;
   ds = ds.map((s, i) => {
     tong += s.money;
     let level = "Trung bình", key = "TB";
     if (s.money >= 500)      { level = "Giàu"; key = "Giau"; }
     else if (s.money >= 200) { level = "Khá";  key = "Kha"; }
     return { rank: i + 1, name: s.name, money: s.money, level: level, level_key: key };
   });

   msg.statusCode = 200;
   msg.payload = {
     ok: 1,
     msg: "thành công",
     dssv: ds,
     tong: tong,
     trung_binh: ds.length ? Math.round(tong / ds.length) : 0
   };
   return msg;
   ```

   Nhấn **Done** để lưu node `function`.

![Mã nguồn thuật toán xử lý trong node function Xu ly danh sach SV](images/BT2/03-function.png)

4. **Cấu hình node `http response`:**
   - Nhấp đúp vào node `http response`, đặt **Name** là `Tra JSON`.
   - Để trống ô **Status code** (để node tự dùng `msg.statusCode` đã gán ở node `function`: `200` khi thành công, `400` khi tham số lỗi).
   - Tại mục **Headers**, nhấn **+ add**, thêm cặp:
     - Key: `content-type`
     - Value: `application/json; charset=utf-8`
   - Nhấn **Done**. Toàn bộ cấu hình flow sẽ tự động được ghi xuống file `nodered/flows.json` trên máy host nhờ volume `./nodered:/data`.

---

## Bước 2. Deploy và kiểm thử API nội bộ bằng `curl`

### Cách thực hiện chi tiết

1. Nhấn nút **Deploy** (màu đỏ ở góc trên bên phải Node-RED) để kích hoạt luồng API vừa tạo.
2. Mở terminal Ubuntu (WSL) và chạy lệnh `curl` gọi trực tiếp vào cổng nội bộ `1880` của Node-RED:

```bash
# Kiểm thử mặc định (min=0, sort=desc)
curl http://localhost:1880/api/dssv

# Kiểm thử kèm tham số lọc và sắp xếp tăng dần
curl "http://localhost:1880/api/dssv?min=300&sort=asc"

# Kiểm thử bắt lỗi khi truyền min âm (trả HTTP 400 và ok=0)
curl -i "http://localhost:1880/api/dssv?min=-5"
```

![Kiểm thử API nội bộ bằng lệnh curl tới localhost:1880/api/dssv](images/BT2/04-curl-loca.png)

### Đặc tả API `/api/dssv`

**Tham số truy vấn (Query Parameters):**

| Tham số | Kiểu | Mặc định | Mô tả |
|---|---|---|---|
| `min` | `number` (`>= 0`) | `0` | Ngưỡng `money` tối thiểu để lọc sinh viên; sai định dạng hoặc `< 0` trả về HTTP `400` |
| `sort` | `asc` \| `desc` | `desc` | Chiều sắp xếp theo `money` (`asc`: tăng dần, `desc`: giảm dần) |

**Mẫu JSON trả về khi thành công (HTTP `200 OK`):**

```json
{
  "ok": 1,
  "msg": "thành công",
  "dssv": [
    { "rank": 1, "name": "Hạnh",  "money": 789, "level": "Giàu",       "level_key": "Giau" },
    { "rank": 2, "name": "Tuấn",  "money": 530, "level": "Giàu",       "level_key": "Giau" },
    { "rank": 3, "name": "David", "money": 456, "level": "Khá",        "level_key": "Kha"  },
    { "rank": 4, "name": "Lan",   "money": 250, "level": "Khá",        "level_key": "Kha"  },
    { "rank": 5, "name": "Cốp",   "money": 123, "level": "Trung bình", "level_key": "TB"   },
    { "rank": 6, "name": "Minh",  "money": 90,  "level": "Trung bình", "level_key": "TB"   }
  ],
  "tong": 2238,
  "trung_binh": 373
}
```

**Mẫu JSON trả về khi tham số không hợp lệ (HTTP `400 Bad Request`):**

```json
{
  "ok": 0,
  "msg": "Tham số min không hợp lệ",
  "dssv": []
}
```

---

## Bước 3. Cấu hình Nginx Reverse Proxy định tuyến `/api/` về Node-RED

### Vì sao cần cấu hình Reverse Proxy qua Nginx?

- **Bảo mật:** Không mở cổng `1880` của Node-RED ra Internet; chỉ các đường dẫn bắt đầu bằng `/api/` mới được chuyển tiếp từ Nginx sang Node-RED, còn trình soạn thảo Node-RED vẫn bị khóa nội bộ ở `127.0.0.1:1880`.
- **Không bị lỗi CORS:** Giao diện web (`https://hihi.mhanh.id.vn`) và API (`https://hihi.mhanh.id.vn/api/dssv`) dùng chung một origin.
- **Không bị lỗi Mixed Content:** Trình duyệt không cho phép trang HTTPS gọi API qua HTTP thuần; đi qua Nginx + Cloudflare Tunnel giúp API tự động chạy trên HTTPS.

### Cách thực hiện chi tiết

1. **Chỉnh sửa file `nginx/conf.d/hihi.conf`** (`nano nginx/conf.d/hihi.conf`), thêm block `location /api/` bên trong block `server` của `hihi.mhanh.id.vn`:

```nginx
    # Reverse proxy: /api/... -> Node-RED (cùng origin nên không dính CORS / Mixed Content)
    location /api/ {
        proxy_pass http://nodered:1880/api/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-Proto $http_x_forwarded_proto;
    }
```

   Giải thích các chỉ thị:
   - `proxy_pass http://nodered:1880/api/;`: chuyển tiếp mọi yêu cầu khớp tiền tố `/api/` tới container `nodered` cổng `1880` trên mạng `server_network` (dấu `/` ở cuối giữ nguyên phần đường dẫn phía sau như `dssv` và toàn bộ query string).
   - `proxy_set_header Host $host;`: giữ nguyên tên miền gốc client gọi tới.
   - `proxy_set_header X-Real-IP $remote_addr;` và `X-Forwarded-Proto`: truyền lại IP thực và giao thức gốc (`https`) cho backend.

2. **Kiểm tra cú pháp cấu hình Nginx và khởi động lại container `nginx`:**
   ```bash
   cat nginx/conf.d/hihi.conf
   docker compose exec nginx nginx -t
   docker compose restart nginx
   ```
   Cần thấy đủ 2 dòng xác nhận:
   - `nginx: the configuration file /etc/nginx/nginx.conf syntax is ok`
   - `nginx: configuration file /etc/nginx/nginx.conf test is successful`

![Kiểm tra cấu hình reverse proxy location /api/ và chạy nginx -t thành công](images/BT2/05-nginx-proxy.png)

3. **Đối chiếu lại toàn bộ cấu hình của cả 2 virtual host (`hihi.conf` và `haha.conf`):**
   ```bash
   cat nginx/conf.d/hihi.conf nginx/conf.d/haha.conf
   ```

![Toàn bộ cấu hình Nginx của hai virtual host hihi.conf và haha.conf](images/BT2/06-nginx-conf.png)

---

## Bước 4. Kiểm thử API trực tiếp qua tên miền công khai (HTTPS)

### Cách thực hiện chi tiết

1. Mở tab mới trên trình duyệt và truy cập trực tiếp URL công khai:
   ```text
   https://hihi.mhanh.id.vn/api/dssv
   ```
2. Luồng xử lý diễn ra theo chuỗi:
   `Trình duyệt (HTTPS) → Cloudflare Edge → Cloudflare Tunnel (baitap_laptrinhweb) → container cloudflared → container nginx:80 (khớp location /api/) → container nodered:1880/api/dssv → JSON response`.
3. Xác nhận trình duyệt hiển thị chính xác chuỗi JSON với đầy đủ 6 sinh viên, tiếng Việt UTF-8 không lỗi font, `tong: 2238`, `trung_binh: 373`.

![Kiểm tra kết quả JSON trả về trực tiếp qua tên miền https://hihi.mhanh.id.vn/api/dssv](images/BT2/07-js-fetch.png)

---

## Bước 5. Xây dựng giao diện Frontend và tích hợp API bằng `fetch()`

### Cách thực hiện chi tiết

1. **Mở file `nginx/html/hihi.mhanh.id.vn/index.html`** (`nano nginx/html/hihi.mhanh.id.vn/index.html`) và nâng cấp giao diện Website 1 gồm 3 phần:
   - **Phần HTML (Giao diện người dùng):**
     - Khối `.info` hiển thị thông tin sinh viên và tên miền `hihi.mhanh.id.vn`.
     - Khối `.controls` gồm ô nhập số tiền tối thiểu `<input id="min" type="number" value="0" min="0">`, hộp chọn chiều sắp xếp `<select id="sort">` (`Giảm dần` / `Tăng dần`) và nút `<button id="btn">Gọi API</button>`.
     - Khối `#msg` hiển thị trạng thái thành công/lỗi, khối `#result` chứa bảng kết quả kèm biểu đồ thanh, và thẻ `<details>` chứa `<pre id="raw">` cho phép mở rộng để xem dữ liệu JSON thô trả về từ server.
   - **Phần CSS:**
     - Định kiểu màu sắc phân biệt theo `level_key` trả về từ API: `.Giau` (vàng nâu đậm), `.Kha` (xanh dương đậm), `.TB` (xám).
     - Lớp `.bar` (`height: 10px; background: #667eea; border-radius: 5px`) vẽ thanh biểu đồ ngang trực quan theo tỷ lệ `s.money / max * 100%`.
   - **Phần JavaScript (`fetch` + `async/await`):**
     - Ghép URL tương đối `/api/dssv?min=...&sort=...` (dùng `encodeURIComponent` cho giá trị `min`) để đảm bảo cùng origin HTTPS.
     - Gọi `await fetch(url)` → đọc `await res.json()` → in JSON đẹp vào `#raw`.
     - Nếu `data.ok !== 1`: hiển thị thông báo lỗi màu đỏ (`.err`) và xóa bảng cũ.
     - Nếu `data.ok === 1`: hiển thị thống kê tổng hợp màu xanh (`.ok`), tính giá trị lớn nhất `max` để chuẩn hóa chiều dài thanh biểu đồ, sau đó render động bảng HTML vào `#result`.
     - Bọc `try / catch` để xử lý lỗi mất kết nối, gắn sự kiện `click` cho nút `Gọi API`, và gọi `goiAPI()` ngay khi tải trang.

```javascript
const $ = id => document.getElementById(id);

async function goiAPI() {
  $('msg').className = 'msg';
  $('msg').textContent = 'Đang gọi API...';

  // Đường dẫn tương đối -> cùng domain/https với trang -> không lỗi CORS, không lỗi Mixed Content
  const url = '/api/dssv?min=' + encodeURIComponent($('min').value) + '&sort=' + $('sort').value;
  try {
    const res = await fetch(url);
    const data = await res.json();
    $('raw').textContent = JSON.stringify(data, null, 2);

    if (data.ok !== 1) {
      $('msg').className = 'msg err';
      $('msg').textContent = data.msg;
      $('result').innerHTML = '';
      return;
    }

    $('msg').className = 'msg ok';
    $('msg').textContent = data.msg + ' - ' + data.dssv.length + ' sinh viên, tổng: ' + data.tong + ', trung bình: ' + data.trung_binh;

    const max = Math.max(...data.dssv.map(s => s.money), 1);
    $('result').innerHTML =
      '<table><tr><th>#</th><th>Tên</th><th>Money</th><th>Xếp loại</th><th style="width:30%"></th></tr>' +
      data.dssv.map(s =>
        `<tr><td>${s.rank}</td><td>${s.name}</td><td>${s.money}</td>` +
        `<td class="${s.level_key}">${s.level}</td>` +
        `<td><div class="bar" style="width:${s.money / max * 100}%"></div></td></tr>`
      ).join('') + '</table>';
  } catch (e) {
    $('msg').className = 'msg err';
    $('msg').textContent = 'Lỗi gọi API: ' + e.message;
  }
}

$('btn').addEventListener('click', goiAPI);
goiAPI();
```

2. **Áp dụng thay đổi:** Do thư mục `./nginx/html` được mount trực tiếp vào container `nginx`, chỉ cần lưu file và tải lại trang bằng `Ctrl + F5` (Hard Reload) mà không cần khởi động lại container.

---

## Bước 6. Kiểm thử hiển thị dữ liệu và tính năng lọc trên trình duyệt

### Kịch bản 1: Tải trang mặc định (`Số tiền tối thiểu = 0`, `Sắp xếp: Giảm dần`)

- **Thao tác:** Truy cập `https://hihi.mhanh.id.vn`. Trình duyệt tự động gửi request `GET /api/dssv?min=0&sort=desc`.
- **Kết quả đạt được:**
  - Dòng trạng thái hiển thị: **`thành công - 6 sinh viên, tổng: 2238, trung bình: 373`**.
  - Bảng hiển thị đầy đủ 6 sinh viên xếp hạng từ `1` đến `6` (`Hạnh: 789 - Giàu`, `Tuấn: 530 - Giàu`, `David: 456 - Khá`, `Lan: 250 - Khá`, `Cốp: 123 - Trung bình`, `Minh: 90 - Trung bình`) kèm thanh biểu đồ tỷ lệ chính xác.

![Kết quả hiển thị toàn bộ 6 sinh viên từ API trên https://hihi.mhanh.id.vn](images/BT2/08-ket-qua.png)

### Kịch bản 2: Lọc dữ liệu theo điều kiện (`Số tiền tối thiểu = 300`, `Sắp xếp: Giảm dần`)

- **Thao tác:** Nhập `300` vào ô **Số tiền tối thiểu**, giữ **Sắp xếp: Giảm dần** rồi nhấn nút **Gọi API** (gửi request `GET /api/dssv?min=300&sort=desc`).
- **Kết quả đạt được:**
  - Dòng trạng thái cập nhật động: **`thành công - 3 sinh viên, tổng: 1775, trung bình: 592`**.
  - Bảng lọc chính xác còn 3 sinh viên có `money >= 300`:
    1. **Hạnh** — `789` (`Giàu`)
    2. **Tuấn** — `530` (`Giàu`)
    3. **David** — `456` (`Khá`)

![Kết quả sau khi lọc với số tiền tối thiểu 300 và sắp xếp giảm dần](images/BT2/09-ket-qua-loc.png)

> **Kiểm thử mở rộng:** Người dùng có thể chuyển **Sắp xếp** sang `Tăng dần` để đảo thứ tự danh sách, nhấp vào mục **Xem JSON thô** để đối chiếu trực tiếp dữ liệu phản hồi, hoặc mở **DevTools (`F12`) → tab Network** để quan sát request `/api/dssv` trả về mã trạng thái `200 OK`.

---

## Tổng kết và bài học kinh nghiệm (Bài tập 2)

### Các lỗi thường gặp và cách khắc phục

| Lỗi gặp phải | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Gọi `/api/dssv` bị lỗi `404 Not Found` | Quên nhấn **Deploy** trong Node-RED hoặc URL trong `http in` không khớp với `location /api/` | Nhấn **Deploy** và kiểm tra khớp chính xác đường dẫn `/api/dssv` giữa Node-RED và Nginx |
| Trả về `502 Bad Gateway` | Khai báo `proxy_pass http://localhost:1880` thay vì tên container, hoặc `nodered` chưa chạy | Sửa thành `proxy_pass http://nodered:1880/api/;` và kiểm tra container `nodered` đang `Up` |
| Trình duyệt chặn request (`CORS` / `Mixed Content`) | Frontend trên `https://` gọi trực tiếp `http://localhost:1880/...` | Định tuyến API qua Nginx Reverse Proxy và gọi bằng đường dẫn tương đối `/api/dssv` |
| Giao diện không thay đổi sau khi sửa `index.html` | Trình duyệt hoặc Cloudflare lưu bản cache cũ | Nhấn `Ctrl + F5` (Hard Reload) hoặc Purge Cache trong Cloudflare |

### Kiến thức rút ra

- Biết cách thiết kế và triển khai REST API nhanh chóng bằng **Node-RED** (`http in → function → http response`), xử lý tham số query string, kiểm tra tính hợp lệ đầu vào, thiết lập HTTP status code (`200` / `400`) và định dạng JSON UTF-8.
- Hiểu rõ vai trò thực tế của **Nginx Reverse Proxy** trong việc hợp nhất Frontend và Backend về cùng một tên miền HTTPS, giải quyết triệt để vấn đề CORS, Mixed Content và bảo vệ cổng dịch vụ nội bộ.
- Vận dụng tốt **Fetch API (`async/await`)** ở phía Frontend để gọi dữ liệu bất đồng bộ, bắt lỗi an toàn và cập nhật giao diện động theo thao tác lọc/sắp xếp của người dùng.

---

## Hướng dẫn triển khai lại nhanh (Quick Start)

```bash
# 1. Di chuyển vào thư mục dự án trong WSL Ubuntu
cd ~/BTL_Web_NguyenMinhHanh_K235480106023

# 2. Tạo file biến môi trường và điền mật khẩu MariaDB + Cloudflare Tunnel Token
cp .env.example .env
nano .env

# 3. Khởi chạy toàn bộ 5 container
docker compose up -d

# 4. Kiểm tra trạng thái container và cấu hình Nginx
docker compose ps
docker compose exec nginx nginx -t

# 5. Kiểm thử nhanh API nội bộ và API công khai
curl "http://localhost:1880/api/dssv?min=300&sort=desc"
curl "https://hihi.mhanh.id.vn/api/dssv"

# 6. Dừng toàn bộ hệ thống khi không sử dụng
docker compose down
```
