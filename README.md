# CapCut Studio — tải về

Tải bản mới nhất tại **[Releases → Latest](https://github.com/lantuyan/capcut-studio-releases/releases/latest)**:

| Máy | File |
|---|---|
| macOS chip Apple (M1/M2/M3…) | [CapCut-Studio-…-mac-arm64.dmg](https://github.com/lantuyan/capcut-studio-releases/releases/latest) |
| macOS chip Intel | [CapCut-Studio-…-mac-x64.dmg](https://github.com/lantuyan/capcut-studio-releases/releases/latest) |
| Windows 10/11 (64-bit) | [CapCut-Studio-…-win-x64-setup.exe](https://github.com/lantuyan/capcut-studio-releases/releases/latest) |

## Cài đặt

**macOS**: mở file `.dmg`, kéo **CapCut Studio** vào **Applications**.

### macOS báo "Apple could not verify “CapCut Studio” is free of malware…"

App chưa ký với Apple (chưa có Apple Developer ID) nên macOS chặn lần mở đầu tiên. App không có hại. Mở bằng **một trong hai cách** dưới đây, chỉ cần làm **một lần**:

**Cách 1: qua Cài đặt hệ thống (không cần Terminal)**

1. Mở app như bình thường. Khi hiện cảnh báo, bấm **Done** (hoặc **OK**). Không bấm *Move to Trash*.
2. Mở **System Settings (Cài đặt hệ thống) → Privacy & Security (Quyền riêng tư & Bảo mật)**.
3. Kéo xuống phần **Security**, sẽ thấy dòng *"CapCut Studio" was blocked to protect your Mac*. Bấm **Open Anyway (Vẫn mở)**.
4. Nhập mật khẩu máy (hoặc Touch ID), rồi bấm **Open Anyway** lần nữa.

> macOS 14 Sonoma trở về trước có thể làm nhanh hơn: **chuột phải (Control + click) vào app → Open → Open**. Từ macOS 15 Sequoia cách này không còn tác dụng, hãy dùng Cách 1 hoặc Cách 2.

**Cách 2: một lệnh Terminal (nhanh nhất, dùng được cho mọi bản macOS)**

Mở **Terminal** (Spotlight → gõ `Terminal`), dán lệnh sau rồi Enter:

```bash
xattr -cr "/Applications/CapCut Studio.app"
```

Sau đó mở app bình thường. Nếu macOS báo *"CapCut Studio" is damaged and can't be opened*, cũng chạy đúng lệnh này.

Các bản cập nhật về sau được app tự tải và tự gỡ chặn, không cần làm lại bước này.

**Windows**: chạy file `setup.exe`. Không cần quyền admin.

### Windows báo "Windows protected your PC" (SmartScreen)

Bấm **More info (Thông tin thêm)** → **Run anyway (Vẫn chạy)**. Nếu trình duyệt (Edge/Chrome) chặn tải file, chọn **Keep (Giữ lại)** → **Keep anyway**.

## Lần đầu mở app

App tự chuẩn bị mọi thứ cần thiết (ffmpeg, Python + OCR, Claude Code), mất vài phút và cần Internet. Bạn chỉ cần:

1. Bấm **Đăng nhập Claude** khi app nhắc (để dùng trợ lý AI).
2. (Tuỳ chọn) Cài [CapCut PC](https://www.capcut.com/download) nếu muốn mở draft ra chỉnh tay trong CapCut. Không có CapCut app vẫn xuất video MP4 bình thường.

## Cập nhật

Khi có bản mới, app hiện thông báo **"Có bản mới"** → bấm **Cập nhật** → **Khởi động lại để cập nhật**. Có thể kiểm tra thủ công trong menu **Kiểm tra cập nhật…** hoặc Cài đặt → Phiên bản & cập nhật.
