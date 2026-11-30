# Bài 3: Bảo mật bằng HTTPS với Let's Encrypt

Domain: `api.my-ecommerce.com` · Hệ điều hành: Ubuntu · Web server: Nginx

## 0. Điều kiện trước khi cài

- Bản ghi DNS **A/AAAA** của `api.my-ecommerce.com` đã trỏ về IP public của VPS.
- Nginx đã có server block cho domain này ở cổng 80 (`server_name api.my-ecommerce.com;`).
- Tường lửa mở cổng 80 và 443:

```bash
sudo ufw allow 'Nginx Full'     # mở 80 và 443
sudo ufw status
```

## 1. Cài đặt Certbot và plugin Nginx

```bash
sudo apt update
sudo apt install -y certbot python3-certbot-nginx
certbot --version               # kiểm tra cài đặt thành công
```

- `certbot`: công cụ xin và gia hạn chứng chỉ từ Let's Encrypt.
- `python3-certbot-nginx`: plugin giúp Certbot **tự đọc và sửa cấu hình Nginx**.

## 2. Cấp phát SSL và tự cấu hình Nginx

```bash
sudo certbot --nginx -d api.my-ecommerce.com
```

Phiên bản không cần trả lời câu hỏi (phù hợp chạy script):

```bash
sudo certbot --nginx -d api.my-ecommerce.com \
  --non-interactive --agree-tos -m admin@my-ecommerce.com --redirect
```

| Tham số | Ý nghĩa |
|---|---|
| `--nginx` | Dùng plugin Nginx: xác thực domain và tự sửa file cấu hình |
| `-d` | Domain cần cấp chứng chỉ (có thể lặp lại cho nhiều domain) |
| `--agree-tos` | Đồng ý điều khoản của Let's Encrypt |
| `-m` | Email nhận thông báo sắp hết hạn |
| `--redirect` | Tự thêm redirect HTTP → HTTPS (301) |
| `--non-interactive` | Không hỏi tương tác |

Certbot sẽ:
1. Xác thực quyền sở hữu domain qua **HTTP-01 challenge** (Let's Encrypt gọi tới `http://api.my-ecommerce.com/.well-known/acme-challenge/...`).
2. Lưu chứng chỉ vào `/etc/letsencrypt/live/api.my-ecommerce.com/`.
3. Thêm `listen 443 ssl`, `ssl_certificate`, `ssl_certificate_key` và redirect vào server block.
4. Reload Nginx.

Kiểm tra chứng chỉ đã cấp:

```bash
sudo certbot certificates
```

## 3. Cấu hình Nginx HTTPS viết tay

File [`api.my-ecommerce.com.conf`](./api.my-ecommerce.com.conf):

```nginx
# 1. HTTP (80): chuyển hướng toàn bộ sang HTTPS
server {
    listen 80;
    listen [::]:80;
    server_name api.my-ecommerce.com;

    # Cho phép Let's Encrypt xác thực domain (HTTP-01 challenge) khi gia hạn
    location /.well-known/acme-challenge/ {
        root /var/www/html;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

# 2. HTTPS (443)
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name api.my-ecommerce.com;

    # Chứng chỉ do Certbot cấp
    ssl_certificate     /etc/letsencrypt/live/api.my-ecommerce.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.my-ecommerce.com/privkey.pem;

    # Tham số SSL khuyến nghị (file do Certbot tạo sẵn)
    include     /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    # HSTS: trình duyệt chỉ dùng HTTPS cho domain này trong 1 năm
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Trỏ tới chứng chỉ

| Chỉ thị | File | Nội dung |
|---|---|---|
| `ssl_certificate` | `/etc/letsencrypt/live/<domain>/fullchain.pem` | Chứng chỉ của domain **+ chứng chỉ trung gian** (intermediate CA) |
| `ssl_certificate_key` | `/etc/letsencrypt/live/<domain>/privkey.pem` | **Private key**, tuyệt đối không chia sẻ |

Lưu ý:
- Dùng **`fullchain.pem`**, không dùng `cert.pem`. `cert.pem` thiếu chứng chỉ trung gian, nên một số trình duyệt, ứng dụng mobile và `curl` sẽ báo lỗi chuỗi chứng chỉ.
- Các file trong `live/` là **symlink** tới bản mới nhất trong `archive/`. Khi gia hạn, Certbot cập nhật symlink nên **không cần sửa cấu hình Nginx**.

### Redirect HTTP → HTTPS

`return 301 https://$host$request_uri;` chuyển hướng vĩnh viễn, giữ nguyên domain và đường dẫn. Ví dụ `http://api.my-ecommerce.com/api/products?page=2` → `https://api.my-ecommerce.com/api/products?page=2`. Mã 301 cũng giúp Google chuyển toàn bộ thứ hạng SEO sang bản HTTPS.

Áp dụng cấu hình viết tay:

```bash
sudo ln -s /etc/nginx/sites-available/api.my-ecommerce.com /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

## 4. Bẫy: Tự động gia hạn chứng chỉ (hạn 90 ngày)

`certbot renew` chỉ gia hạn những chứng chỉ **còn dưới 30 ngày** sử dụng, nên có thể chạy hằng ngày mà không lo bị Let's Encrypt giới hạn số lần cấp.

### Cách 1: systemd timer (mặc định khi cài bằng apt, khuyến nghị)

Gói `certbot` trên Ubuntu tự tạo `certbot.timer`, chạy `certbot renew` **2 lần mỗi ngày**. Chỉ cần kiểm tra timer đang bật:

```bash
sudo systemctl status certbot.timer
sudo systemctl list-timers | grep certbot

# Nếu chưa bật:
sudo systemctl enable --now certbot.timer
```

Thêm hook để Nginx nạp chứng chỉ mới sau khi gia hạn:

```bash
sudo tee /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh > /dev/null <<'EOF'
#!/bin/sh
systemctl reload nginx
EOF
sudo chmod +x /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
```

> Plugin `--nginx` thường đã tự reload Nginx khi gia hạn. Hook này đảm bảo chắc chắn, kể cả khi chứng chỉ được cấp bằng cách khác (ví dụ `--webroot`).

### Cách 2: Cronjob (khi cài Certbot bằng snap hoặc hệ thống không dùng systemd)

```bash
sudo crontab -e
```

Thêm dòng:

```cron
0 3,15 * * * certbot renew --quiet --deploy-hook "systemctl reload nginx" >> /var/log/certbot-renew.log 2>&1
```

| Thành phần | Ý nghĩa |
|---|---|
| `0 3,15 * * *` | Chạy lúc 03:00 và 15:00 mỗi ngày |
| `certbot renew` | Gia hạn mọi chứng chỉ sắp hết hạn |
| `--quiet` | Không in output nếu không có lỗi |
| `--deploy-hook "systemctl reload nginx"` | Chỉ reload Nginx **khi thực sự có chứng chỉ được gia hạn** |
| `>> /var/log/certbot-renew.log 2>&1` | Ghi log để kiểm tra khi có sự cố |

> Chỉ dùng **một** trong hai cách. Không cần chạy cả timer lẫn cron.

### Kiểm thử quá trình gia hạn

```bash
sudo certbot renew --dry-run
```

Lệnh này mô phỏng gia hạn với máy chủ staging của Let's Encrypt, không cấp chứng chỉ thật. Thấy `Congratulations, all simulated renewals succeeded` là đạt.

## 5. Kiểm chứng kết quả

```bash
# HTTP phải chuyển hướng 301 sang HTTPS
curl -I http://api.my-ecommerce.com
# HTTP/1.1 301 Moved Permanently
# Location: https://api.my-ecommerce.com/

# HTTPS hoạt động, có header HSTS
curl -I https://api.my-ecommerce.com

# Xem thông tin và ngày hết hạn của chứng chỉ
echo | openssl s_client -connect api.my-ecommerce.com:443 -servername api.my-ecommerce.com 2>/dev/null \
  | openssl x509 -noout -issuer -dates
```

Có thể kiểm tra thêm bằng SSL Labs (`https://www.ssllabs.com/ssltest/`), mục tiêu là hạng **A** trở lên.

## 6. Tóm tắt

| Yêu cầu | Lời giải |
|---|---|
| Cài đặt | `sudo apt install -y certbot python3-certbot-nginx` |
| Cấp SSL và tự cấu hình | `sudo certbot --nginx -d api.my-ecommerce.com` |
| Cấu hình tay | `ssl_certificate .../fullchain.pem;` + `ssl_certificate_key .../privkey.pem;` |
| Redirect | `return 301 https://$host$request_uri;` |
| Tự gia hạn | `certbot.timer` (systemd) hoặc cron `certbot renew --quiet --deploy-hook "systemctl reload nginx"` |
| Kiểm thử gia hạn | `sudo certbot renew --dry-run` |
