# upstream-staging

Bản "hình dạng upstream" của 12 template trong `docker/`, chuẩn bị để gửi PR sang
[`ich777/mos-templates`](https://github.com/ich777/mos-templates). PR đã mở (`#1`) rồi đóng lại
theo yêu cầu giữ repo upstream sạch — thư mục này để không mất công chuẩn hoá.

Khác `docker/` ở chỗ:

- `custom_ip: null` — không mang IP macvlan của fleet (`.2`, `.3`, `.105`, `.201`, …) lên repo công khai
- appdata theo convention upstream: `/mnt/cache/appdata/<app>/`, dữ liệu lớn `/mnt/user/<app>/`
- đường dẫn cá nhân (`/mnt/data/phansonlong/...`) đã bỏ
- mô tả viết trung tính, không nhắc tới node nào

Muốn gửi lại:

```sh
gh repo fork ich777/mos-templates --clone
cp upstream-staging/*.json mos-templates/docker/
# commit + push + PR (base: master)
```

Đã có trong upstream nên bỏ qua: `Chromium`, `HomeAssistant`, `ImmichServer`,
`ImmichMachineLearning`, `ImmichPostgres`.

Icon: PNG, host ở `images/` của repo này (`raw.githubusercontent.com/gnolnos/mos-hub-templates/main/images/<app>.png`).
