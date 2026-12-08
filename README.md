# Tử Vi Việt Nam

Web lập lá số Tử Vi Đẩu Số + app Android (Capacitor) — cùng một nội dung web.

- **Web:** https://dannyphu123.github.io/tu-vi-viet-nam/
- **App Android:** package `com.dannyphu.tuvivietnam`, version 1.0.0 (versionCode 1)
- **Nguồn web:** `index.html` ở gốc repo (phục vụ GitHub Pages) và `www/index.html`
  (nội dung app Capacitor) — hai file này là CÙNG một nội dung, sửa web thì cập nhật cả hai.

## Build AAB

Vào tab **Actions** → **Build Android AAB** → **Run workflow**.
AAB nằm ở Artifacts của lần chạy (`tu-vi-viet-nam-v1.0.0`).

Build chạy trên GitHub Actions (Node 22, JDK 21), không cần máy local.

## Ký AAB (cần làm trước khi đưa lên Play)

Thêm 4 repo secrets (**Settings → Secrets and variables → Actions**):

| Secret | Nội dung |
|---|---|
| `ANDROID_KEYSTORE_BASE64` | file keystore release, mã base64 |
| `KEYSTORE_PASSWORD` | mật khẩu keystore |
| `KEY_ALIAS` | alias của key (ví dụ `tuvivietnam`) |
| `KEY_PASSWORD` | mật khẩu key |

Chưa có secrets thì workflow vẫn build ra AAB nhưng **CHƯA KÝ** (không đưa lên
Play được). Keystore phải giữ cẩn thận — mất là không cập nhật được app.

## Lên Play Console (Diên làm)

1. Tạo app mới trên Play Console: tên **Tử Vi Việt Nam**, package
   `com.dannyphu.tuvivietnam`, loại app miễn phí.
2. Tải AAB đã ký lên track Closed testing / Alpha.
3. Điền store listing (icon 512x512 ở `store-listing/app-icon-512.png`,
   chính sách quyền riêng tư ở `PRIVACY-POLICY.md`).

## Quyền riêng tư

App không thu thập, không lưu, không chia sẻ dữ liệu cá nhân.
Ngày giờ sinh nhập vào chỉ tính toán trên máy, không gửi đi đâu.
Xem `PRIVACY-POLICY.md`.
