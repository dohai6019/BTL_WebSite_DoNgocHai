## Họ và tên: Đỗ Ngọc Hải
## Lớp: K59KTP.K01
## MSSV: K235480106019

# BÀI TẬP LỚN LẬP TRÌNH WEB

## BÀI TẬP SỐ 1
### 1. Yêu cầu bài tập
- Xây dựng hạ tầng máy chủ và triển khai đa tên miền (Multi-domain Hosting)
  
- Thiết lập môi trường hệ điều hành: Khởi tạo môi trường ảo hóa Linux OS (lựa chọn một trong các nền tảng: Hyper-V, VirtualBox, VMware hoặc WSL).
  
- Cài đặt công cụ điều phối container: Cài đặt và cấu hình hoàn chỉnh Docker cùng Docker Compose trên hệ điều hành vừa thiết lập.
  
- Triển khai hệ thống dịch vụ (Microservices): Sử dụng docker-compose.yml để khởi chạy đồng thời các dịch vụ: nginx, nodered, mariadb, phpmyadmin và cloudflared (yêu cầu sử dụng tên miền thực tế).
  
- Cấu hình Web Server (Reverse Proxy / Virtual Host): Cấu hình Nginx để vận hành độc lập 02 website tĩnh hoặc động tương ứng với 02 tên miền (hoặc tên miền phụ) khác nhau.
  
### 2. Đăng ký một tên miền 

Sử dụng CCCD để đang ký tên miền trên mắt bão

<img width="605" height="340" alt="image" src="https://github.com/user-attachments/assets/63b18002-54e3-4143-b75d-3c2ff5969add" />

### 3. Bài làm

Thiết lập môi trường hệ điều hành

Khởi tạo môi trường ảo hóa Linux OS sử dụng nền tảng: WSL Sau khi đã cài đặt WLS và Ubutu

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/a1b78b47-6180-4641-83b7-c94858bdb8a7" />

- Cài đặt công cụ điều phối container:
  
Cài đặt và cấu hình hoàn chỉnh Docker cùng Docker Compose trên hệ điều hành vừa thiết lập.

  + Sau khi tải docker desktop

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/18f1ce62-310e-4dcd-8186-8c6b4e7de5cf" />

Bật tích hợp WSL trên docker desktop

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/57e86199-ac31-4601-a83c-faeea7556518" />

Kiểm tra Docker :

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/d55a943c-4f80-4eca-80f2-c2a899978cbb" />


Tạo thư mục dự án: BTL_Web_DoNgocHai

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/ecfb01f3-71c3-41f4-acdc-f9a6e52b7fca" />

Sau khi tạo thư mục dự án xong ta tạo các thư mục khác :

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/ed435e37-73fc-41b0-a27a-953f1a57031a" />

*Tạo website thứ nhất

Website thứ nhất 

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/e4e9bf0e-2c60-45d2-9558-85c24c9afe5a" />

Code:

<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Website 1 - Đỗ Ngọc Hải</title>
    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #102a43, #247ba0);
            color: white;
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .container {
            background: white;
            color: #263238;
            width: 90%;
            max-width: 650px;
            padding: 40px;
            border-radius: 18px;
            text-align: center;
            box-shadow: 0 10px 30px #0004;
        }

        h1 {
            color: #176b87;
        }

        .info {
            text-align: left;
            background: #edf6f9;
            padding: 20px;
            border-radius: 10px;
            line-height: 2;
        }

        .domain {
            color: #176b87;
            font-weight: bold;
        }

        footer {
            margin-top: 25px;
            color: #607d8b;
        }
    </style>
</head>
<body>

<div class="container">

    <h1>WEBSITE GIỚI THIỆU CÁ NHÂN</h1>

    <p>Chào mừng bạn đến với website thứ nhất!</p>

    <div class="info">
        <p><strong>Họ và tên:</strong> Đỗ Ngọc Hải</p>

        <p><strong>Mã sinh viên:</strong> K235480106019</p>

        <p><strong>Lớp:</strong> K59KTP.K01</p>

        <p><strong>Học phần:</strong> Lập trình web</p>

        <p><strong>Website:</strong>
        <span class="domain">www.ngochaido.id.vn</span></p>
    </div>

    <footer>
        Bài tập 1 - Multi-domain Hosting
        <br>
        Docker - Nginx - Cloudflare Tunnel
    </footer>

</div>

</body>
</html>

Website thứ hai

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/cb62076d-b7cc-4c53-881d-e29b69ad8900" />


Code:

<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Website 2 - Đỗ Ngọc Hải</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: #f1f5f9;
            color: #1e293b;
        }

        header {
            background: #7c3aed;
            color: white;
            padding: 50px 20px;
            text-align: center;
        }

        .content {
            max-width: 700px;
            margin: 40px auto;
            padding: 30px;
            background: white;
            border-radius: 15px;
            box-shadow: 0 5px 20px #0002;
        }

        .item {
            padding: 15px;
            margin: 12px 0;
            background: #f3e8ff;
            border-radius: 8px;
        }

        footer {
            text-align: center;
            padding: 20px;
            color: #64748b;
        }
    </style>
</head>

<body>

<header>
    <h1>WEBSITE THỨ HAI</h1>
    <p>Hệ thống Multi-domain Hosting</p>
</header>

<div class="content">

    <h2>Thông tin sinh viên</h2>

    <div class="item">
        <strong>Họ và tên:</strong> Đỗ Ngọc Hải
    </div>

    <div class="item">
        <strong>Mã sinh viên:</strong> K235480106019
    </div>

    <div class="item">
        <strong>Lớp:</strong> K59KTP.K01
    </div>

    <div class="item">
        <strong>Học phần:</strong> Lập trình web
    </div>

    <div class="item">
        <strong>Tên miền:</strong> vang.ngochaido.id.vn
    </div>

    <h3>Thông tin bài tập</h3>

    <p>
        Website được triển khai bằng Docker Compose,
        Nginx Virtual Host và Cloudflare Tunnel.
    </p>

</div>

<footer>
    © 2026 - Đỗ Ngọc Hải
    <br>
    Bài tập 1 - Lập trình web
</footer>

</body>
</html>

* Cấu hình Cấu hình Nginx

Nginx sẽ tiếp nhận yêu cầu HTTP từ Cloudflare Tunnel và tự động xác định website dựa vào tên miền người dùng truy cập.

Tạo tệp nginx.conf

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/4ab42878-cb3f-47d6-b278-5905ff99fd8b" />

Giải thích

listen 80:Nginx nhận yêu cầu HTTP tại cổng 80.

server_name:	Xác định tên miền mà website phục vụ.

root:	Chỉ định thư mục chứa mã nguồn website.

index index.html:	Chọn file mặc định khi truy cập website.

try_files:	Tìm file theo đường dẫn, nếu không có thì trả về lỗi 404.

Nginx không cần tạo hai container riêng. Một container Nginx có thể phục vụ nhiều website thông qua các Virtual Host khác nhau.

Code:

# WEBSITE 1
server {
    listen 80;

    server_name www.ngochaido.id.vn;

    root /usr/share/nginx/html/website1;

    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}


# WEBSITE 2
server {
    listen 80;

    server_name vang.ngochaido.id.vn;

    root /usr/share/nginx/html/website2;

    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}


# TEN MIEN KHONG HOP LE
server {
    listen 80 default_server;

    server_name _;

    return 404;

* Tạo một file để Docker khởi chạy đồng thời cả 5 dịch vụ.
  
Thư mục gốc: docker-compose.yml

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/4c6e8bc1-5d68-4106-8e7a-683db58d41ab" />

giải thích

nginx:	Phục vụ hai website, phân biệt tên miền

nodered:	Công cụ lập trình trực quan bằng các node

mariadb:	Lưu trữ dữ liệu

phpmyadmin:	Giao diện quản trị MariaDB

cloudflared:	Kết nối máy chủ đến Cloudflare Tunnel

Code:

name: btl_web_dongochai

services:

  # 1. NGINX WEB SERVER
  nginx:
    image: nginx:alpine
    container_name: haido_nginx
    restart: unless-stopped

    ports:
      - "127.0.0.1:8081:80"

    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
      - ./website1:/usr/share/nginx/html/website1:ro
      - ./website2:/usr/share/nginx/html/website2:ro

    networks:
      - haido_network


  # 2. NODE RED
  nodered:
    image: nodered/node-red:latest
    container_name: haido_nodered
    restart: unless-stopped

    ports:
      - "127.0.0.1:1880:1880"

    volumes:
      - ./nodered/data:/data

    networks:
      - haido_network


  # 3. MARIADB
  mariadb:
    image: mariadb:11
    container_name: haido_mariadb
    restart: unless-stopped

    environment:
      MARIADB_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
      MARIADB_DATABASE: web_database
      MARIADB_USER: haido
      MARIADB_PASSWORD: ${DB_PASSWORD}

    volumes:
      - ./mariadb/data:/var/lib/mysql

    networks:
      - haido_network


  # 4. PHPMYADMIN
  phpmyadmin:
    image: phpmyadmin:latest
    container_name: haido_phpmyadmin
    restart: unless-stopped

    ports:
      - "127.0.0.1:8080:80"

    environment:
      PMA_HOST: mariadb
      PMA_PORT: 3306

    depends_on:
      - mariadb

    networks:
      - haido_network


  # 5. CLOUDFLARED
  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: haido_cloudflared
    restart: unless-stopped

    command:
      - tunnel
      - --no-autoupdate
      - run
      - --token
      - ${TUNNEL_TOKEN}

    depends_on:
      - nginx

    networks:
      - haido_network


# DOCKER NETWORK
networks:
  haido_network:
    driver: bridge

* Tạo file cấu hình biến môi trường
* 
Tạo file .env

DB_ROOT_PASSWORD=Haido@

DB_PASSWORD=Haido@

TUNNEL_TOKEN= 

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/8a615604-c99e-40df-af4f-75f2dc5273b4" />

Ở thời điểm này, vẫn chưa có Tunnel Token nên để trống.

Sau khi tạo Tunnel ở bước tiếp theo, sẽ điền token vào đây.

* Đăng ký và cấu hình tên miền thật trên Cloudflare

 Sau khi đã đăng ký và cấu hình tên miền thật trên Cloudflare

 <img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/dfa70828-2a4c-4586-8ed3-d5177c9d0486" />

+ Lấy Tunnel Token
  
<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/094fb11d-6703-4a48-a3ad-eb3a9d971a2e" />

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/5234b216-4f97-47f0-b39f-0733eb10f5cc" />

* Tạo hai Public Hostname
  
Trong Tunnel vừa tạo:

+ Chọn mục Routes
  
+ Tạo tuyến thứ nhất:

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/8e88583d-7a64-4664-8a2a-c26b08b3c132" />

+ Tạo tuyến thứ hai:

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/38762b21-8f7d-4ced-80ea-e6696a6f31b3" />

Sau khi tạo xong:

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/1d302d4f-4b1d-4b0c-a880-938faca32b29" />

Kiểm tra Node-RED và phpMyAdmin

+ Node-RED
  
http://localhost:1882

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/fd0d581a-1aea-4915-bc8c-caafb504413e" />

* Chạy web
  
Website 1:

<img width="605" height="340" alt="image" src="https://github.com/user-attachments/assets/27996197-be1c-4794-9d3e-dfc73841f080" />

Đường link: https://www.ngochaido.id.vn/

Website 2:

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/c691134f-d6ff-4b82-b130-f00d98c0a001" />

Đường link: https://vang.ngochaido.id.vn/

4.	Tổng kết

Kết quả đạt được

Qua quá trình thực hiện bài tập, em đã tìm hiểu và xây dựng được môi trường máy chủ Linux sử dụng WSL trên hệ điều hành Windows. Đồng thời, em đã cài đặt và sử dụng Docker, Docker Compose để tổ chức, quản lý các dịch vụ trong hệ thống.

Cụ thể, các nội dung đã được triển khai bao gồm:

•	Thiết lập môi trường Linux Ubuntu trên WSL.

•	Cài đặt và kiểm tra hoạt động của Docker cùng Docker Compose.

•	Xây dựng cấu trúc dự án phục vụ triển khai hệ thống Multi-domain Hosting.

•	Sử dụng Docker Compose để tổ chức các dịch vụ gồm Nginx, Node-RED, MariaDB, phpMyAdmin và Cloudflare Tunnel.

•	Cấu hình Nginx Virtual Host để vận hành nhiều website độc lập trên cùng một máy chủ.

•	Triển khai hai website với hai tên miền phụ khác nhau, cho phép truy cập và hiển thị nội dung riêng biệt.

•	Cấu hình Nginx Reverse Proxy để định tuyến yêu cầu đến các dịch vụ phù hợp trong hệ thống.

•	Tích hợp Cloudflare Tunnel nhằm đưa các website lên Internet và hỗ trợ truy cập thông qua HTTPS.

•	Hiển thị đầy đủ thông tin cá nhân của sinh viên trên các website theo yêu cầu của đề bài.
Các lỗi kỹ thuật gặp phải và phương pháp khắc phục

Lỗi container Cloudflared liên tục khởi động lại

•	Trong quá trình triển khai, container Cloudflared xuất hiện trạng thái Restarting, khiến hệ thống không thể kết nối ổn định với Cloudflare Tunnel.

•	Nguyên nhân có thể do thông tin xác thực Tunnel, cấu hình kết nối hoặc lỗi mạng giữa các container.

•	Phương pháp xử lý là kiểm tra nhật ký bằng lệnh docker compose logs --tail=100 cloudflared, xác minh Tunnel Token và kiểm tra khả năng kết nối giữa Cloudflared với Nginx.

Lỗi Nginx không trả về phản hồi HTTP

•	Khi kiểm tra bằng lệnh curl -I http://localhost:8083, hệ thống có thể xuất hiện thông báo Empty reply from server.

•	Nguyên nhân có thể liên quan đến trạng thái container, cấu hình ánh xạ cổng Docker hoặc cấu hình máy chủ Nginx.

•	Phương pháp xử lý là sử dụng lệnh docker compose ps -a để kiểm tra trạng thái container, nginx -t để kiểm tra cú pháp cấu hình, nginx -T để xem cấu hình thực tế và curl -v để phân tích quá trình kết nối HTTP.

Khó khăn trong cấu hình định tuyến đa tên miền

•	Trong quá trình triển khai nhiều website trên cùng một máy chủ, việc phân biệt yêu cầu theo từng tên miền đòi hỏi cấu hình Virtual Host chính xác.

•	Nguyên nhân có thể do khai báo sai server_name, chỉ định sai thư mục website hoặc cấu hình các khối server chưa phù hợp.

•	Phương pháp xử lý là khai báo các khối server riêng biệt trong Nginx, sử dụng server_name để xác định tên miền và root để chỉ định thư mục chứa nội dung của từng website.

Bài học kinh nghiệm

Qua bài tập, em hiểu rõ hơn về cách xây dựng môi trường máy chủ Linux bằng WSL, cách cài đặt và quản lý các dịch vụ độc lập thông qua Docker và Docker Compose.

Bên cạnh đó, em nắm được nguyên lý hoạt động của Web Server Nginx, phương pháp cấu hình Virtual Host để triển khai nhiều website trên cùng một máy chủ và vai trò của Cloudflare Tunnel trong việc công khai dịch vụ lên Internet mà không cần mở cổng trực tiếp trên router.

Đặc biệt, em nhận thấy việc kiểm tra nhật ký container, quản lý volume, kiểm tra kết nối giữa các dịch vụ và sao lưu cấu hình trước khi chỉnh sửa là những yếu tố quan trọng để bảo đảm tính ổn định và an toàn của hệ thống.

Hướng phát triển

Trong thời gian tới, hệ thống có thể tiếp tục được mở rộng bằng cách triển khai thêm các tên miền phụ và website độc lập trên cùng một máy chủ. Ngoài ra, có thể tích hợp thêm các dịch vụ Backend API, kết nối cơ sở dữ liệu MariaDB với các website và xây dựng hệ thống giám sát trạng thái container nhằm nâng cao hiệu quả quản lý, khả năng mở rộng và tính ổn định của hạ tầng máy chủ.
 
##Bài tập số 2
### 1. Bài làm

*Tạo Backend API bằng Node-RED Mở Node-RED Cấu hình node HTTP In

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/1b517daa-3944-4d63-8466-b2f305b4c76e" />

*Cấu hình node Function

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/9103d482-1df3-4c34-a731-bd61b9d65df9" />

*Cấu hình HTTP Response

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/bf8d8683-f4ab-4dfb-b7a7-e676755dd568" />

*Deploy Flow

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/b0acd737-3110-4565-8113-0fff0bfde361" />

•	Kiểm tra API bằng trình duyệt

•	Cấu hình Nginx Reverse Proxy cho API

•	Đây là bước kết nối Frontend với Backend.

•	Chúng ta sẽ sử dụng tên miền mới: sieuthi.ngochaido.id.vn Mục tiêu:

•	Khi người dùng truy cập website, Nginx phục vụ giao diện cửa sieuthi.

•	Khi JavaScript gọi /api/sieu, Nginx chuyển tiếp yêu cầu sang Node-RED.

•	Trình duyệt nhận JSON thông qua cùng một hostname HTTPS.

•	Tạo thư mục cửa sieuthi

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/31c5e1ab-49d3-4bd0-a611-5a71c07760e1" />

•	Thêm thư mục sieuthi vào Docker Compose Bổ sung thêm vào NGINX dòng

•	./sieuthi:/usr/share/nginx/html/sieu:ro vào NGINX

•	Sửa cấu hình nginx.conf

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/2b9aa2dd-286a-4722-a244-a729f9e7002e" />

Code: 
# WEBSITE SIEU THI
server {
    listen 80;

    server_name sieuthi.ngochaido.id.vn;

    root /usr/share/nginx/html/website_sieuthi;
    index index.html;

    # API Node-RED
    location = /api/sieu {

        proxy_pass http://nodered:1880/api/sieu;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Giao dien website
    location / {
        try_files $uri $uri/ =404;
    }
}

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/38a78cbc-e82e-474a-ba63-20e5773ccd15" />

*Thiết kế giao diện Frontend quản lý siêu thị

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/41d5f6ef-67e4-47b4-a970-60d0ef46ec45" />

Code:

<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Quản lý siêu thị - Đỗ Ngọc Hải</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background: #f1f5f9;
            color: #1e293b;
            padding: 25px;
        }

        .container {
            max-width: 1000px;
            margin: auto;
        }

        header {
            background: linear-gradient(135deg, #047857, #10b981);
            color: white;
            padding: 35px 20px;
            text-align: center;
            border-radius: 15px;
            margin-bottom: 25px;
        }

        header h1 {
            margin-bottom: 12px;
        }

        .student {
            background: white;
            padding: 22px;
            border-radius: 12px;
            margin-bottom: 25px;
            line-height: 2;
            border-left: 5px solid #059669;
        }

        .student strong {
            color: #047857;
        }

        .dashboard {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 15px;
            margin-bottom: 25px;
        }

        .stat {
            background: white;
            padding: 25px 15px;
            text-align: center;
            border-radius: 12px;
            box-shadow: 0 3px 12px #0000000d;
        }

        .stat h2 {
            color: #059669;
            font-size: 30px;
            margin-bottom: 10px;
        }

        .stat p {
            color: #64748b;
        }

        .table-box {
            background: white;
            padding: 25px;
            border-radius: 12px;
            overflow-x: auto;
        }

        .table-box h2 {
            color: #047857;
            margin-bottom: 20px;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            min-width: 450px;
        }

        th, td {
            padding: 15px;
            text-align: left;
            border-bottom: 1px solid #e2e8f0;
        }

        th {
            background: #ecfdf5;
            color: #047857;
        }

        .money {
            color: #059669;
            font-weight: bold;
        }

        .vip {
            background: #fef3c7;
            color: #92400e;
            padding: 5px 10px;
            border-radius: 20px;
            font-size: 12px;
        }

        .normal {
            background: #e2e8f0;
            color: #475569;
            padding: 5px 10px;
            border-radius: 20px;
            font-size: 12px;
        }

        button {
            background: #059669;
            color: white;
            padding: 12px 22px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            margin-top: 20px;
        }

        button:hover {
            background: #047857;
        }

        #status {
            margin-top: 15px;
            color: #059669;
        }

        footer {
            text-align: center;
            color: #64748b;
            margin-top: 25px;
            font-size: 13px;
        }

        @media(max-width: 650px) {
            .dashboard {
                grid-template-columns: 1fr;
            }

            body {
                padding: 12px;
            }
        }
    </style>
</head>

<body>

<div class="container">

    <header>
        <h1>HỆ THỐNG QUẢN LÝ SIÊU THỊ</h1>
        <p>Backend API - Node-RED - Nginx Reverse Proxy</p>
    </header>

    <div class="student">
        <p><strong>Họ và tên:</strong> Đỗ Ngọc Hải</p>
        <p><strong>Mã sinh viên:</strong> K235480106019</p>
        <p><strong>Lớp:</strong> K59KTP.K01</p>
        <p><strong>Học phần:</strong> Lập trình web</p>
    </div>

    <div class="dashboard">

        <div class="stat">
            <h2 id="soKhach">0</h2>
            <p>Tổng số khách hàng</p>
        </div>

        <div class="stat">
            <h2 id="tongTien">0</h2>
            <p>Tổng tiền mua hàng</p>
        </div>

        <div class="stat">
            <h2 id="khachVIP">0</h2>
            <p>Số khách hàng VIP</p>
        </div>

    </div>

    <div class="table-box">

        <h2>Danh sách khách hàng</h2>

        <table>
            <thead>
                <tr>
                    <th>STT</th>
                    <th>Họ và tên</th>
                    <th>Số tiền</th>
                    <th>Phân loại</th>
                </tr>
            </thead>

            <tbody id="danhSach">
                <tr>
                    <td colspan="4">Đang tải dữ liệu...</td>
                </tr>
            </tbody>
        </table>

        <button onclick="taiDuLieu()">
            Làm mới dữ liệu
        </button>

        <p id="status">Đang kết nối API...</p>

    </div>

    <footer>
        © 2026 - Đỗ Ngọc Hải - K59KTP.K01
    </footer>

</div>

<script>

async function taiDuLieu() {

    const status = document.getElementById("status");

    status.innerText = "Đang tải dữ liệu...";

    try {

        // Goi API Node-RED
        const response = await fetch("/api/sieu", {
            method: "GET",
            headers: {
                "Accept": "application/json"
            }
        });

        // Kiem tra ket qua HTTP
        if (!response.ok) {
            throw new Error("HTTP " + response.status);
        }

        // Chuyen JSON thanh JavaScript object
        const data = await response.json();

        if (data.ok !== 1 || !Array.isArray(data.dssv)) {
            throw new Error("Du lieu API khong hop le");
        }

        // Hien thi thong ke
        document.getElementById("soKhach").innerText =
            data.so_khach_hang ?? data.dssv.length;

        document.getElementById("tongTien").innerText =
            Number(data.tong_tien ?? 0).toLocaleString("vi-VN");

        document.getElementById("khachVIP").innerText =
            data.khach_vip ?? 0;

        // Hien thi danh sach
        const tbody = document.getElementById("danhSach");

        tbody.innerHTML = "";

        data.dssv.forEach((item, index) => {

            const row = document.createElement("tr");

            const stt = document.createElement("td");
            stt.textContent = index + 1;

            const name = document.createElement("td");
            name.textContent = item.name;

            const money = document.createElement("td");
            money.textContent =
                Number(item.money).toLocaleString("vi-VN");
            money.className = "money";

            const type = document.createElement("td");
            const isVIP = Number(item.money) >= 300;

            type.textContent = isVIP ? "VIP" : "Thông thường";
            type.className = isVIP ? "vip" : "normal";

            row.appendChild(stt);
            row.appendChild(name);
            row.appendChild(money);
            row.appendChild(type);

            tbody.appendChild(row);

        });

        status.innerText =
            "Kết nối API thành công: " + data.msg;

    } catch (error) {

        console.error("Lỗi API:", error);

        status.innerText =
            "Không thể tải dữ liệu: " + error.message;

        document.getElementById("danhSach").innerHTML =
            '<tr><td colspan="4">Không tải được dữ liệu</td></tr>';

    }

}

// Tu dong tai du lieu khi mo website
taiDuLieu();

</script>

</body>
</html>

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/9b080e56-538b-4559-9005-45672e7ac7dc" />

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/ff9c2808-6206-46a3-883e-3ec0161ff373" />

Chạy trang web bán hoa Link: https://sieuthi.ngochaido.id.vn/

*Tạo thư mục website siêu thị

Mount website vào Nginx

*Truy cập và kiểm tra hệ thống

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/b26bccd2-46b0-4e4a-b872-08c45c9332b3" />

2.	Tổng kết và bài học kinh nghiệm

Kết quả đạt được

Qua quá trình thực hiện bài tập, em đã tìm hiểu và triển khai các thành phần cơ bản của một hệ thống cung cấp dịch vụ API trên nền tảng hạ tầng 

Docker đã xây dựng ở Bài tập 1.

Các nội dung thực hiện bao gồm:

•	Xây dựng Backend API bằng Node-RED thông qua các node HTTP In, Function và HTTP Response.

•	Thiết kế thuật toán xử lý dữ liệu bằng JavaScript, thực hiện quản lý danh sách khách hàng, tính tổng số tiền mua hàng, thống kê số lượng khách hàng và phân loại khách hàng VIP dựa trên giá trị mua hàng.

•	Cấu hình Nginx Reverse Proxy nhằm định tuyến các yêu cầu API từ phía Client đến dịch vụ Node-RED.

•	Xây dựng giao diện website quản lý siêu thị bằng HTML, CSS và JavaScript, hiển thị thông tin thống kê và danh sách khách hàng.

•	Sử dụng Fetch API để gửi yêu cầu HTTP, tiếp nhận dữ liệu JSON từ Backend và hiển thị thông tin khách hàng lên giao diện website.

•	Tìm hiểu cách tích hợp dịch vụ API với tên miền và hệ thống HTTPS thông qua Cloudflare Tunnel.

Những lỗi kỹ thuật gặp phải và phương pháp khắc phục
Lỗi Cloudflare Tunnel không hoạt động

Hiện tượng: Container haido_cloudflared liên tục khởi động lại, trạng thái hiển thị Restarting (1), khiến người dùng không thể truy cập website thông qua tên miền đã đăng ký.

Nguyên nhân: Có thể xuất phát từ cấu hình Tunnel, thông tin xác thực, kết nối mạng hoặc khả năng kết nối đến dịch vụ Nginx.

Phương pháp kiểm tra và khắc phục:
•	Sử dụng lệnh docker compose logs --tail=100 cloudflared để kiểm tra nhật ký hoạt động.

•	Kiểm tra thông tin cấu hình Cloudflare Tunnel và token xác thực.

•	Kiểm tra kết nối mạng Docker giữa Cloudflared và Nginx.

•	Khởi động lại dịch vụ sau khi xác định và điều chỉnh nguyên nhân lỗi.

Lỗi Nginx không trả về phản hồi HTTP

Hiện tượng: Khi thực hiện lệnh curl -I http://localhost:8083, hệ thống xuất hiện thông báo Empty reply from server.

Nguyên nhân: Nginx chưa trả về phản hồi HTTP hợp lệ. Nguyên nhân cụ thể cần được xác định thông qua nhật ký container, cấu hình cổng và quá trình xử lý yêu cầu.

Phương pháp kiểm tra và khắc phục:

•	Sử dụng docker compose ps -a để kiểm tra trạng thái container.

•	Sử dụng docker compose exec nginx nginx -t để kiểm tra cú pháp cấu hình.

•	Sử dụng docker compose logs --tail=100 nginx để xác định lỗi trong quá trình hoạt động.

•	Kiểm tra cấu hình ánh xạ cổng giữa máy chủ và container Nginx.

•	Kiểm tra cấu hình Reverse Proxy và khả năng kết nối đến Node-RED.

Khó khăn trong quá trình tích hợp Frontend và Backend

Hiện tượng: Giao diện website có thể không hiển thị dữ liệu nếu yêu cầu Fetch API không nhận được phản hồi từ Backend.

Nguyên nhân: Có thể do sai đường dẫn API, Backend chưa hoạt động hoặc Nginx chưa định tuyến chính xác yêu cầu đến Node-RED.

Phương pháp khắc phục:

•	Kiểm tra API trực tiếp trên Node-RED thông qua đường dẫn /api/sieu.

•	Kiểm tra đường dẫn /api/sieu trong cấu hình Nginx để bảo đảm yêu cầu được chuyển tiếp chính xác đến Node-RED.

•	Sử dụng công cụ Developer Tools của trình duyệt để theo dõi yêu cầu trong tab Network và lỗi trong Console.

•	Kiểm tra cấu trúc dữ liệu JSON trả về để bảo đảm JavaScript xử lý đúng các trường thông tin như dssv, tong_tien, so_khach_hang và khach_vip.

Bài học kinh nghiệm

Qua quá trình thực hiện bài tập, em rút ra một số bài học kinh nghiệm:

•	Hiểu rõ hơn về nguyên lý hoạt động của kiến trúc Client – Server và quy trình trao đổi dữ liệu giữa Frontend và Backend thông qua RESTful API.

•	Nắm được cách xây dựng API bằng Node-RED và sử dụng JavaScript để thiết kế thuật toán xử lý, thống kê dữ liệu khách hàng.

•	Hiểu được vai trò của Nginx Reverse Proxy trong việc định tuyến yêu cầu và kết nối các dịch vụ trong hệ thống.

•	Biết cách sử dụng Fetch API để giao tiếp với Backend và hiển thị dữ liệu JSON lên giao diện website.

•	Nâng cao kỹ năng quản lý container, kiểm tra nhật ký hệ thống và xử lý các lỗi phát sinh trong môi trường Docker.

•	Nhận thức được tầm quan trọng của việc kiểm tra từng thành phần độc lập trước khi tích hợp toàn bộ hệ thống.

Hướng phát triển

Trong thời gian tới, hệ thống quản lý siêu thị có thể được mở rộng bằng cách bổ sung chức năng quản lý sản phẩm, tìm kiếm hàng hóa, quản lý giỏ hàng, thanh toán, quản lý đơn hàng và kết nối cơ sở dữ liệu MariaDB để lưu trữ thông tin sản phẩm, khách hàng và giao dịch lâu dài.

Ngoài ra, có thể phát triển thêm các API phục vụ quản lý khách hàng, cập nhật thông tin mua hàng, theo dõi doanh thu, thống kê sản phẩm bán chạy và phân loại khách hàng theo mức chi tiêu nhằm nâng cao tính hoàn thiện và khả năng ứng dụng thực tế của hệ thống.

