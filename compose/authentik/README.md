# Authentik (MOS stack)

Identity provider tự host: SSO, OAuth2/OIDC, SAML, forward-auth, LDAP/SCIM outpost.

## Thành phần

| Service | Image | Vai trò | Cổng host |
|---|---|---|---|
| `authentik-server` | `ghcr.io/goauthentik/server:<tag>` | Web UI + API + provider endpoints | **9000** (http), 9443 (https) |
| `authentik-worker` | cùng image, `command: worker` | Job nền, blueprint, quản lý outpost | – |
| `authentik-postgresql` | `postgres:16-alpine` | Lưu toàn bộ state (user, flow, app, token) | – |

## Appdata (pool `appdata`)

```
/mnt/appdata/appdata/authentik/
├── database/         PostgreSQL data  ← thứ duy nhất bắt buộc phải backup
├── data/             media, icon, blueprint
├── certs/            chứng chỉ cho outpost (worker)
└── custom-templates/ email/flow template override
```

## Trước khi Start

1. Mở file `.env` của stack và thay 2 giá trị `CHANGE_ME`:
   ```bash
   openssl rand -base64 36 | tr -d '\n'   # -> PG_PASS
   openssl rand -base64 60 | tr -d '\n'   # -> AUTHENTIK_SECRET_KEY
   ```
   Hai giá trị này được ghi vào DB ngay lần boot đầu; đổi sau sẽ phải reset lại.
2. `AUTHENTIK_TAG`: mặc định `2026.11.0` (bản stable hiện tại). Nếu **khôi phục DB cũ** tạo bởi `2026.8.5` thì đặt `AUTHENTIK_TAG=2026.8.5` cho lần boot đầu, sau đó mới nâng tag.
3. Truy cập `http://<IP>:9000/` → đặt mật khẩu cho user `akadmin` (hoặc set `AUTHENTIK_BOOTSTRAP_PASSWORD` trong `.env` để bỏ qua wizard).

## Khôi phục dữ liệu từ stack cũ (HuyenVu, Komodo)

Stack cũ chạy ở `/etc/komodo/stacks/authentik` và dùng **named volume** `authentik_database`; thư mục `/data` cũ nằm trên rootfs đã thay nên chỉ còn DB:

```bash
# trên node còn giữ docker dataset cũ
cp -a /mnt/app/docker/volumes/authentik_database/_data/. /mnt/appdata/appdata/authentik/database/
chown -R 70:70 /mnt/appdata/appdata/authentik/database   # uid/gid postgres trong image alpine
```

Sau đó Start stack với `AUTHENTIK_TAG=2026.8.5`, đăng nhập, rồi mới đổi tag để nâng cấp.
Nếu không cần giữ user/flow cũ: để `database/` trống và làm setup mới — sạch hơn.

## Sau khi chạy

- Reverse proxy: Caddy/nginx trỏ `auth.<domain>` → `http://<IP>:9000`. Đặt `AUTHENTIK_*` cookie domain trong **Admin → System → Settings** cho khớp domain thật.
- Bật 2FA bắt buộc cho `akadmin`, tạo user riêng cho từng dịch vụ.
- Backup: `tar` thư mục `database/` + `data/` là đủ (hoặc `pg_dump`).

## Ghi chú

- Worker mount `/var/run/docker.sock` để tự deploy Outpost bằng Docker. Không dùng outpost Docker thì xoá mount đó (an toàn hơn).
- đừng mount `/etc/localtime` vào container — authentik chạy UTC nội bộ, mount timezone gây lỗi OAuth/SAML.
