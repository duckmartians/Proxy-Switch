<h1 align="center">Proxy Switch: Đổi IP &amp; proxy cho hồ sơ Chrome chỉ với một cú bấm</h1>

<p align="center"><b>Một công tắc cho cả hồ sơ đi qua proxy, chặn kết nối gốc khi tắt - HTTP, HTTPS, SOCKS5, khớp múi giờ và vị trí.</b></p>

<p align="center">
  <a href="README.md">English</a> ·
  <b>Tiếng Việt</b>
</p>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/proxy-switch/nhliapnoaphokpgdbnlkkmjjehcinjag"><img alt="Cài từ Chrome Web Store" src="https://img.shields.io/badge/Chrome%20Web%20Store-Th%C3%AAm%20v%C3%A0o%20Chrome-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white"></a>
  <a href="https://duckspace.net/proxy-switch/"><img alt="Trang web" src="https://img.shields.io/badge/Trang%20web-duckspace.net-E8590C?style=for-the-badge"></a>
</p>

<p align="center"><a href="https://duckspace.net/proxy-switch/"><img alt="Proxy Switch - Đổi IP &amp; proxy cho hồ sơ Chrome chỉ với một cú bấm" src="docs/screenshots/vi/cover.webp" width="860"></a></p>

Tiện ích Chrome miễn phí cho cả hồ sơ Chrome đi qua proxy chỉ với một cú bấm, chặn kết nối gốc, hỗ trợ HTTP/HTTPS/SOCKS5 và khớp múi giờ, ngôn ngữ, vị trí với proxy.

**Hướng dẫn đầy đủ, ảnh và video: [duckspace.net/proxy-switch](https://duckspace.net/proxy-switch/)**

---

## Bắt đầu

### Cài đặt

[**Thêm vào Chrome**](https://chromewebstore.google.com/detail/proxy-switch/nhliapnoaphokpgdbnlkkmjjehcinjag) từ Chrome Web Store (chạy trên Chrome và Edge). Link sẽ hiện khi listing được duyệt.

Mỗi hồ sơ Chrome giữ proxy riêng. Hãy cài vào từng hồ sơ muốn dùng, và đặt proxy cho từng hồ sơ.

### Các bước đầu tiên

1. **Thêm proxy** - Bấm **Thêm proxy** rồi dán theo bất kỳ dạng nào (`socks5://host:cổng`, `host:cổng:tên:mật khẩu` hoặc `tên:mật khẩu@host:cổng`) - các ô tự điền.
2. **Gạt công tắc** - Gạt công tắc lớn là cả hồ sơ Chrome đi qua proxy, kể cả cửa sổ ẩn danh. Lựa chọn vẫn giữ sau khi khởi động lại.
3. **Kiểm tra lối ra** - Bấm **Kiểm tra IP lối ra** để xem IP, quốc gia, độ trễ. Bật sẵn chặn kết nối gốc và khớp múi giờ để không lộ hồ sơ.

[Cài từ Chrome Web Store](https://chromewebstore.google.com/detail/proxy-switch/nhliapnoaphokpgdbnlkkmjjehcinjag) · [Xem video hướng dẫn](https://www.youtube.com/watch?v=U6EV5jZU77w)

---

## Tính năng

Dữ liệu trong ảnh là proxy mẫu, không phải proxy thật.

### Một công tắc cho cả hồ sơ

Gạt một công tắc là mọi thẻ và cửa sổ ẩn danh của hồ sơ đó đi qua proxy; lựa chọn vẫn giữ sau khi khởi động lại Chrome. Mỗi hồ sơ Chrome giữ proxy riêng, nên bạn có thể cho mỗi hồ sơ một lối ra khác nhau. Trạng thái cho biết rõ đang đi qua proxy, đang chặn, hay kết nối trực tiếp.

<img alt="Proxy Switch: Một công tắc cho cả hồ sơ" src="docs/screenshots/vi/main.webp" width="760">

### Chặn kết nối gốc (kill switch)

Khi tắt proxy, trang dừng tải thay vì dùng IP thật; proxy đang bật mà bị rớt thì trang báo lỗi chứ không âm thầm quay về kết nối gốc. Có thể tắt kill switch bất cứ lúc nào nếu bạn muốn kết nối trực tiếp bình thường lúc tắt proxy.

<img alt="Proxy Switch: Chặn kết nối gốc (kill switch)" src="docs/screenshots/vi/block.webp" width="760">

### Khớp múi giờ, ngôn ngữ và vị trí

Extension hỏi IP lối ra một lần rồi cho mỗi trang báo múi giờ, ngôn ngữ và vị trí của proxy, kèm đặt `Accept-Language` khớp - IP một nơi mà đồng hồ một nẻo không còn làm lộ hồ sơ. Đây là khớp ở tầng JavaScript: không hoàn hảo, và không đổi thứ hệ điều hành báo ra.

<img alt="Proxy Switch: Khớp múi giờ, ngôn ngữ và vị trí" src="docs/screenshots/vi/match.webp" width="760">

### Mọi loại proxy, thêm nhanh

HTTP, HTTPS và SOCKS5. Proxy HTTP/HTTPS có mật khẩu thì tự điền tên đăng nhập và mật khẩu. Dán proxy theo bất kỳ dạng quen thuộc nào là các ô tự điền; giữ nhiều proxy và chuyển qua lại chỉ với một cú bấm.

<img alt="Proxy Switch: Mọi loại proxy, thêm nhanh" src="docs/screenshots/vi/add.webp" width="760">

### Sáng, tối và 10 ngôn ngữ

Giao diện sáng, tối hoặc theo hệ thống; 10 ngôn ngữ (English, Tiếng Việt, 简体中文, 日本語, 한국어, Español, Português, Русский, Français, Bahasa Indonesia) đổi ngay trong popup. Thêm chặn WebRTC làm lộ IP thật khi đang dùng proxy.

<img alt="Proxy Switch: Sáng, tối và 10 ngôn ngữ" src="docs/screenshots/vi/themes.webp" width="760">

---

## Miễn phí

Không tài khoản, không theo dõi, không thống kê, không quảng cáo. Proxy và cài đặt nằm trên máy bạn. Yêu cầu mạng duy nhất tiện ích tự gửi là một lần hỏi IP lối ra qua chính proxy của bạn, để khớp múi giờ và vị trí. Xem thêm [Chính sách quyền riêng tư](https://duckspace.net/privacy.html#vi).

- Mỗi hồ sơ Chrome giữ proxy riêng
- Chỉ lưu proxy và tuỳ chọn của bạn, ngay trên máy
- Toàn bộ mã nằm trong gói, không tải mã từ bên ngoài

---

## Yêu cầu và thông tin

| | |
|---|---|
| **Trình duyệt** | Google Chrome, Microsoft Edge |
| **Loại proxy** | HTTP, HTTPS, SOCKS5 (Chrome không hỗ trợ SOCKS5 có mật khẩu) |
| **Quyền chính** | `proxy` - đặt proxy cho hồ sơ; `privacy` - chặn rò rỉ WebRTC; `scripting` + `webNavigation` - khớp múi giờ, ngôn ngữ, vị trí; `declarativeNetRequest` - đặt Accept-Language; `storage` - nhớ proxy và tuỳ chọn |
| **Phạm vi** | Proxy áp cho cả hồ sơ Chrome, gồm cửa sổ ẩn danh |
| **Ngôn ngữ** | 10 ngôn ngữ · giao diện sáng/tối |
| **Cập nhật** | Tự động qua Chrome Web Store |

---

## Cần biết

- Chrome không hỗ trợ proxy SOCKS5 có tên đăng nhập và mật khẩu. Hãy dùng proxy HTTP, hoặc một proxy cục bộ không mật khẩu để chuyển tiếp (ví dụ [VPN Proxy Manager](https://github.com/duckmartians/VPN-Proxy-Manager)).
- Khớp múi giờ, ngôn ngữ và vị trí là giả lập ở tầng JavaScript, không phải đổi ở tầng hệ điều hành. Nó có thể bị phát hiện và không che được mọi dấu vết.
- Tắt hoặc gỡ extension thì cài đặt proxy bị xoá và trình duyệt trở về kết nối trực tiếp.
- Mật khẩu proxy lưu trong `chrome.storage.local` của hồ sơ, không mã hoá.

---

## Quyền truy cập và quyền riêng tư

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

---

## Câu hỏi thường gặp

**Có mất phí không?**<br>
Không. Miễn phí, không quảng cáo, không cần tài khoản.

**Proxy áp cho một thẻ hay cả trình duyệt?**<br>
Cả hồ sơ Chrome: mọi thẻ và cửa sổ ẩn danh đều đi qua proxy. Chrome chỉ có một cấu hình proxy cho mỗi hồ sơ, nên không đặt riêng từng thẻ được. Mỗi hồ sơ Chrome giữ proxy riêng.

**Chặn kết nối gốc là gì?**<br>
Khi tắt proxy, trang sẽ không tải thay vì dùng IP thật. Proxy đang bật mà bị rớt thì trang cũng dừng, không âm thầm đi thẳng. Có thể tắt tính năng này nếu bạn muốn kết nối trực tiếp bình thường lúc tắt proxy.

**Có dùng được SOCKS5 có mật khẩu không?**<br>
Chrome không hỗ trợ proxy SOCKS5 cần tên đăng nhập và mật khẩu. Hãy dùng proxy HTTP, hoặc một proxy cục bộ không mật khẩu chuyển tiếp tới proxy SOCKS5 của bạn (ví dụ [VPN Proxy Manager](https://duckspace.net/vpn-proxy-manager/#vi)).

**Khớp múi giờ và vị trí hoạt động thế nào?**<br>
Extension hỏi IP lối ra của proxy một lần, rồi cho mỗi trang báo múi giờ, ngôn ngữ và vị trí của proxy. Đây là giả lập ở tầng JavaScript: xử lý được phần lớn trường hợp nhưng không hoàn hảo, trang rất tinh vi vẫn có thể phát hiện, và nó không đổi thứ hệ điều hành báo ra.

**Mật khẩu proxy có được gửi đi đâu không?**<br>
Không. Proxy và cài đặt chỉ nằm trên máy bạn. Extension không gửi dữ liệu duyệt web đi đâu; yêu cầu mạng duy nhất nó tự gửi là một lần hỏi IP lối ra qua chính proxy của bạn để khớp múi giờ.

**Tắt hoặc gỡ tiện ích thì sao?**<br>
Chrome bỏ cài đặt proxy và trở về kết nối trực tiếp. Lúc đó không còn chặn kết nối gốc.

---

## Tài liệu

- [Hướng dẫn chi tiết](docs/GUIDE.vi.md): từng trang, từng tuỳ chọn và mẹo dùng

---

## Công cụ khác

- [VPN Proxy Manager](https://duckspace.net/vpn-proxy-manager/)
- [Cookie Exporter](https://duckspace.net/cookie-exporter/)
- [Mouse Synchronization](https://duckspace.net/mouse-sync/)
- [Xem mọi ứng dụng](https://duckspace.net/apps/)

---

<p align="center"><a href="https://duckspace.net/">duckspace.net</a> · <a href="https://www.youtube.com/@duckmartians">YouTube</a> · <a href="https://t.me/+eXFkN4vi1Tg3Zjg9">Telegram</a></p>

<sub>Proxy Switch là tiện ích độc lập. Chrome và Chrome Web Store là thương hiệu của Google LLC.</sub>
