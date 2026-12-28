# Proxy Switch: hướng dẫn chi tiết

[Về README](../README.vi.md) · [duckspace.net/proxy-switch](https://duckspace.net/proxy-switch/)

---

## Cách dùng

- Gạt công tắc lớn để cả hồ sơ đi qua proxy. Khi bật, mọi thẻ và cửa sổ ẩn danh của hồ sơ đó đều đi qua proxy, và lựa chọn vẫn giữ sau khi khởi động lại Chrome.
- **Chặn kết nối gốc** (bật sẵn): khi tắt proxy, trang dừng tải thay vì dùng IP thật; proxy đang bật mà bị rớt cũng không bao giờ quay về kết nối gốc.
- Bấm vào một proxy để chọn làm proxy đang dùng, bấm bút chì để sửa, hoặc **Thêm proxy** để thêm.

<p align="center">
  <img src="screenshots/vi/main.webp" alt="Một công tắc cho cả hồ sơ" width="48%">
  <img src="screenshots/vi/themes.webp" alt="Giao diện tối, mười ngôn ngữ" width="48%">
</p>

---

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
