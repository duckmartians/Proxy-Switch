<h1 align="center">Proxy Switch</h1>

<p align="center"><b>Extension Chrome cho cả hồ sơ trình duyệt đi qua proxy chỉ bằng một cú bấm, và chặn kết nối gốc khi tắt proxy. Hỗ trợ HTTP, HTTPS và SOCKS5, cài đặt riêng theo từng hồ sơ, kèm khớp múi giờ, ngôn ngữ và vị trí.</b></p>

<p align="center">
  <a href="README.md">English</a> ·
  <b>Tiếng Việt</b>
</p>

<p align="center">
  <a href="https://github.com/duckmartians/Proxy-Switch/releases/latest/download/proxy-switch.zip"><img alt="Tải về" src="https://img.shields.io/badge/T%E1%BA%A3i%20v%E1%BB%81-Chrome%20%2F%20Edge-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white"></a>
</p>

<p align="center">
  Thực hiện bởi <b>duckmartians</b> ·
  <a href="https://duckspace.net">duckspace.net</a> ·
  <a href="https://www.youtube.com/@duckmartians">YouTube</a> ·
  <a href="https://t.me/+eXFkN4vi1Tg3Zjg9">Telegram</a>
</p>

<p align="center"><img src="docs/screenshots/main.vi.webp" alt="Popup Proxy Switch" width="380"></p>

---

## Cài đặt

1. Tải **[proxy-switch.zip](https://github.com/duckmartians/Proxy-Switch/releases/latest/download/proxy-switch.zip)** rồi giải nén. Bạn sẽ có một thư mục chứa `manifest.json`.
2. Mở `chrome://extensions` (Edge: `edge://extensions`) và bật **Developer mode** (công tắc góc trên bên phải).
3. Bấm **Load unpacked** và chọn thư mục vừa giải nén.
4. Ghim extension từ menu hình mảnh ghép để luôn thấy biểu tượng.

Mỗi hồ sơ Chrome giữ proxy riêng. Hãy cài vào từng hồ sơ muốn dùng, và đặt proxy cho từng hồ sơ.

## Cách dùng

- Gạt công tắc lớn để cả hồ sơ đi qua proxy. Khi bật, mọi thẻ và cửa sổ ẩn danh của hồ sơ đó đều đi qua proxy, và lựa chọn vẫn giữ sau khi khởi động lại Chrome.
- **Chặn kết nối gốc** (bật sẵn): khi tắt proxy, trang dừng tải thay vì dùng IP thật; proxy đang bật mà bị rớt cũng không bao giờ quay về kết nối gốc.
- Bấm vào một proxy để chọn làm proxy đang dùng, bấm bút chì để sửa, hoặc **Thêm proxy** để thêm.

<p align="center">
  <img src="docs/screenshots/dark.webp" alt="Giao diện tối" width="300">
  <img src="docs/screenshots/languages.webp" alt="Ngôn ngữ" width="300">
</p>

## Tính năng

- **Một công tắc cho cả hồ sơ** - mọi thẻ và cửa sổ ẩn danh đều đi qua proxy; lựa chọn vẫn giữ sau khi khởi động lại.
- **Chặn kết nối gốc** - công tắc an toàn để trang không bao giờ quay về IP thật, dù proxy đang tắt hay vừa bị rớt.
- **HTTP, HTTPS và SOCKS5** - proxy HTTP và HTTPS có mật khẩu thì tự điền tên đăng nhập và mật khẩu.
- **Dán nhanh** - dán `socks5://host:cổng`, `host:cổng:tên:mật khẩu` hoặc `tên:mật khẩu@host:cổng` là các ô tự điền.
- **Khớp múi giờ, ngôn ngữ và vị trí với proxy** - bật sẵn. Extension hỏi IP lối ra một lần, rồi cho mỗi trang báo múi giờ, ngôn ngữ và vị trí của proxy (kèm đặt `Accept-Language`), để IP một nơi mà đồng hồ một nẻo không còn làm lộ hồ sơ. Đây là khớp ở tầng JavaScript: không hoàn hảo, trang web rất tinh vi vẫn có thể phát hiện.
- **Chặn rò rỉ WebRTC** - không cho trang web tìm ra IP thật qua WebRTC.
- **Kiểm tra IP lối ra** - hiện IP, quốc gia, độ trễ, và cảnh báo khi đồng hồ làm lộ proxy (lúc tắt khớp múi giờ).
- **10 ngôn ngữ** - English, Tiếng Việt, 简体中文, 日本語, 한국어, Español, Português (Brasil), Русский, Français, Bahasa Indonesia.
- **Sáng và tối** - theo hệ thống, hoặc tự chọn trong popup.

## Các quyền, và vì sao

| Quyền | Để làm gì |
|---|---|
| `proxy` | Đặt proxy cho hồ sơ. |
| `privacy` | Tắt rò rỉ WebRTC và dự đoán mạng khi đang dùng proxy. |
| `webRequest`, `webRequestAuthProvider` | Điền tên đăng nhập và mật khẩu cho proxy HTTP và HTTPS. |
| `scripting`, `webNavigation` | Chèn phần khớp múi giờ, ngôn ngữ và vị trí vào trang. |
| `declarativeNetRequest` | Đặt header `Accept-Language` theo ngôn ngữ của proxy. |
| `browsingData` | Khi một máy chủ proxy được dùng lại với tên đăng nhập khác, chỉ xoá đăng nhập đã lưu của riêng proxy đó (cookie các trang web không bị đụng). |
| `storage` | Nhớ proxy và cài đặt cho hồ sơ này. |
| quyền truy cập trang (`<all_urls>`) | Proxy cho cả hồ sơ và phần khớp ở trên áp dụng cho mọi trang. |

## Cần biết

- Chrome không hỗ trợ proxy SOCKS5 có tên đăng nhập và mật khẩu. Hãy dùng proxy HTTP, hoặc một proxy cục bộ không mật khẩu để chuyển tiếp (ví dụ [VPN Proxy Manager](https://github.com/duckmartians/VPN-Proxy-Manager)).
- Khớp múi giờ, ngôn ngữ và vị trí là giả lập ở tầng JavaScript, không phải đổi ở tầng hệ điều hành. Nó có thể bị phát hiện và không che được mọi dấu vết.
- Tắt hoặc gỡ extension thì cài đặt proxy bị xoá và trình duyệt trở về kết nối trực tiếp.
- Mật khẩu proxy lưu trong `chrome.storage.local` của hồ sơ, không mã hoá.

## Tác giả

Thực hiện bởi **duckmartians**.

- Trang chủ: [duckspace.net](https://duckspace.net)
- YouTube: [@duckmartians](https://www.youtube.com/@duckmartians)
- Telegram: [tham gia nhóm](https://t.me/+eXFkN4vi1Tg3Zjg9)
