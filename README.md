<h1 align="center">Proxy Switch</h1>

<p align="center"><b>A Chrome extension that routes the whole browser profile through a proxy with one click, and blocks the real connection when the proxy is off. HTTP, HTTPS and SOCKS5, with per-profile settings and timezone, language and location matching.</b></p>

<p align="center">
  <b>English</b> ·
  <a href="README.vi.md">Tiếng Việt</a>
</p>

<p align="center">
  <a href="https://github.com/duckmartians/Proxy-Switch/releases/latest/download/proxy-switch.zip"><img alt="Download" src="https://img.shields.io/badge/Download-Chrome%20%2F%20Edge-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white"></a>
</p>

<p align="center">
  Made by <b>duckmartians</b> ·
  <a href="https://duckspace.net">duckspace.net</a> ·
  <a href="https://www.youtube.com/@duckmartians">YouTube</a> ·
  <a href="https://t.me/+eXFkN4vi1Tg3Zjg9">Telegram</a>
</p>

<p align="center"><img src="docs/screenshots/main.webp" alt="Proxy Switch popup" width="380"></p>

---

## Install

1. Download **[proxy-switch.zip](https://github.com/duckmartians/Proxy-Switch/releases/latest/download/proxy-switch.zip)** and unzip it. You get a folder that contains `manifest.json`.
2. Open `chrome://extensions` (Edge: `edge://extensions`) and turn on **Developer mode** (top-right switch).
3. Click **Load unpacked** and pick the unzipped folder.
4. Pin the extension from the puzzle-piece menu so its icon is always visible.

Each Chrome profile keeps its own proxy. Install it in every profile you want to use, and set a proxy per profile.

## How it works

- Flip the big switch to send the whole profile through the proxy. Every tab and incognito window of that profile then goes through it, and the choice stays after you restart Chrome.
- **Block the real connection** (on by default): with the proxy off, pages stop loading instead of using your real IP, and a proxy that goes down never falls back to the real connection.
- Click a proxy to make it active, the pencil to edit it, or **Add proxy** to add one.

<p align="center">
  <img src="docs/screenshots/dark.webp" alt="Dark theme" width="300">
  <img src="docs/screenshots/languages.webp" alt="Languages" width="300">
</p>

## Features

- **One switch for the whole profile** - every tab and incognito window goes through the proxy; the choice survives a restart.
- **Block the real connection** - a kill switch so pages never fall back to your real IP, whether the proxy is off or has gone down.
- **HTTP, HTTPS and SOCKS5** - authenticated HTTP and HTTPS proxies have their username and password filled in automatically.
- **Quick paste** - paste `socks5://host:port`, `host:port:user:pass` or `user:pass@host:port` and the fields fill themselves.
- **Match timezone, language and location to the proxy** - on by default. The extension looks up the proxy's exit once, then makes each page report the proxy's timezone, language and location (and sends a matching `Accept-Language`), so an IP in one country and a clock in another no longer give the profile away. This is JavaScript-level matching: it is not perfect, and a very sophisticated site can still detect it.
- **Block WebRTC leaks** - stops sites from finding your real IP through WebRTC.
- **Check exit IP** - shows the exit IP, country and latency, and warns when the clock would betray the proxy (when matching is off).
- **10 languages** - English, Vietnamese, Simplified Chinese, Japanese, Korean, Spanish, Portuguese (Brazil), Russian, French and Indonesian.
- **Light and dark** - follows the system by default, or pick one in the popup.

## Permissions, and why

| Permission | Why |
|---|---|
| `proxy` | Set the profile's proxy. |
| `privacy` | Turn off WebRTC leaks and network prediction while a proxy is in use. |
| `webRequest`, `webRequestAuthProvider` | Fill in the proxy username and password for HTTP and HTTPS proxies. |
| `scripting`, `webNavigation` | Inject the timezone, language and location matching into pages. |
| `declarativeNetRequest` | Set the `Accept-Language` header to the proxy's language. |
| `browsingData` | When the same proxy host is reused with a different username, drop only that proxy's cached login (website cookies are untouched). |
| `storage` | Remember your proxies and settings for this profile. |
| host access (`<all_urls>`) | A profile-wide proxy, and the matching above, apply to every site. |

## Good to know

- Chrome does not support SOCKS5 proxies with a username and password. Use an HTTP proxy, or a local no-password proxy that forwards to it (for example [VPN Proxy Manager](https://github.com/duckmartians/VPN-Proxy-Manager)).
- Timezone, language and location matching is JavaScript-level spoofing, not a change at the operating-system level. It can be detected and does not hide every trace.
- Turning the extension off, or removing it, clears the proxy setting and the browser goes back to a direct connection.
- Proxy passwords are stored in the profile's `chrome.storage.local`, unencrypted.

## Author

Made by **duckmartians**.

- Homepage: [duckspace.net](https://duckspace.net)
- YouTube: [@duckmartians](https://www.youtube.com/@duckmartians)
- Telegram: [join the group](https://t.me/+eXFkN4vi1Tg3Zjg9)
