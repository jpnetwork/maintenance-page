# Maintenance Page

หน้า "กำลังอัพเดทระบบ" สำหรับแสดงแทน Cloudflare 502/503/504 ระหว่าง deploy

## ผังระบบ

```
                        ┌─────────────────────────────────────────────────────┐
  User (Browser)        │  Gateway VM                                         │
       │                │                                                     │
       │  HTTPS         │  ┌─────────────────────────────────────────────┐   │
       └───────────────►│  │  Nginx (port 443)                           │   │
                        │  │                                             │   │
                        │  │  1. proxy_pass → Web VM :3000               │   │
                        │  │                          │                  │   │
                        │  │                          ▼                  │   │
                        │  │               ┌──────────────────┐          │   │
                        │  │               │   Web VM         │          │   │
                        │  │               │  (Next.js :3000) │          │   │
                        │  │               └──────────────────┘          │   │
                        │  │                          │                  │   │
                        │  │         ┌────────────────┴────────────┐     │   │
                        │  │         │ ปกติ                        │ DOWN│   │
                        │  │         ▼                             ▼     │   │
                        │  │   ส่ง response              error_page 502  │   │
                        │  │   กลับ user                 503 504         │   │
                        │  │                                    │        │   │
                        │  │                                    ▼        │   │
                        │  │                     /var/www/maintenance/   │   │
                        │  │                       maintenance.html      │   │
                        │  └─────────────────────────────────────────────┘   │
                        └─────────────────────────────────────────────────────┘
```

**ข้อกำหนด:**
- Nginx ต้องอยู่บน **Gateway VM** (คนละเครื่องกับ Web VM)
- ไฟล์ `maintenance.html` อยู่บน **Gateway VM** ที่ `/var/www/maintenance/`
- nginx config ต้องมี `proxy_intercept_errors on` ใน `location /`

## ไฟล์

```
maintenance/
└── maintenance.html   ← ไฟล์หน้า maintenance (single-file, ไม่มี dependency)
```


## วางไฟล์บน Server

ไฟล์ `maintenance.html` ต้องอยู่ที่ **`/var/www/maintenance/maintenance.html`** บน **Gateway VM** (เครื่องที่รัน nginx)

```bash
# สร้าง directory (ครั้งแรกครั้งเดียว)
sudo mkdir -p /var/www/maintenance

# Copy ไฟล์ขึ้น Gateway VM จาก local machine
scp maintenance.html <user>@<GATEWAY_IP>:/tmp/maintenance.html
ssh <user>@<GATEWAY_IP> "sudo mv /tmp/maintenance.html /var/www/maintenance/"

# ตรวจสอบ
ssh <user>@<GATEWAY_IP> "ls -la /var/www/maintenance/"
```

> ไม่ต้อง copy ซ้ำทุกครั้งที่ deploy — copy ครั้งเดียวใช้ได้เลย

## Nginx Config

เพิ่มใน `server { }` block ของแต่ละ site:

```nginx
# แสดงหน้า maintenance แทน 502/503/504
error_page 502 503 504 =503 /maintenance.html;
location = /maintenance.html {
    root /var/www/maintenance;
    internal;
}

location / {
    proxy_pass http://192.168.1.99:3000;
    proxy_http_version 1.1;
    proxy_set_header Upgrade           $http_upgrade;
    proxy_set_header Connection        "upgrade";
    proxy_set_header Host              $host;
    proxy_set_header X-Real-IP         $remote_addr;
    proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;

    proxy_connect_timeout 10s;
    proxy_send_timeout    60s;
    proxy_read_timeout    60s;

    proxy_intercept_errors on;   # ← สำคัญ: ให้ nginx จัดการ error แทน browser
}
```

> **หมายเหตุ:** `proxy_intercept_errors on` ต้องมีทุกครั้ง มิฉะนั้น `error_page` จะไม่ทำงานกับ proxy error

## Reload Nginx

```bash
sudo nginx -t && sudo systemctl reload nginx
```

