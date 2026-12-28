<h1 align="center">Proxy Switch: Change your Chrome profile IP &amp; proxy in one click</h1>

<p align="center"><b>One switch sends the whole profile through a proxy and blocks the real connection when it is off - HTTP, HTTPS, SOCKS5, timezone and location match.</b></p>

<p align="center">
  <b>English</b> ·
  <a href="README.vi.md">Tiếng Việt</a>
</p>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/proxy-switch/nhliapnoaphokpgdbnlkkmjjehcinjag"><img alt="Get it on the Chrome Web Store" src="https://img.shields.io/badge/Chrome%20Web%20Store-Add%20to%20Chrome-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white"></a>
  <a href="https://duckspace.net/en/proxy-switch/"><img alt="Website" src="https://img.shields.io/badge/Website-duckspace.net-E8590C?style=for-the-badge"></a>
</p>

<p align="center"><a href="https://duckspace.net/en/proxy-switch/"><img alt="Proxy Switch - Change your Chrome profile IP &amp; proxy in one click" src="docs/screenshots/en/cover.webp" width="860"></a></p>

Free Chrome extension that routes your whole Chrome profile through a proxy with one click, blocks the real connection, supports HTTP/HTTPS/SOCKS5 and matches timezone, language and location to the proxy.

**Full guide, screenshots and videos: [duckspace.net/en/proxy-switch](https://duckspace.net/en/proxy-switch/)**

---

## Get started

### Install

[**Add to Chrome**](https://chromewebstore.google.com/detail/proxy-switch/nhliapnoaphokpgdbnlkkmjjehcinjag) from the Chrome Web Store (works in Chrome and Edge). The link goes live once the listing is approved.

Each Chrome profile keeps its own proxy. Install it in every profile you want to use, and set a proxy per profile.

### First steps

1. **Add a proxy** - Click **Add proxy** and paste it in any shape (`socks5://host:port`, `host:port:user:pass` or `user:pass@host:port`) - the fields fill themselves.
2. **Flip the switch** - Flip the big switch and the whole Chrome profile, including incognito windows, goes through the proxy. The choice stays after a restart.
3. **Check the exit** - Click **Check exit IP** to see the IP, country and latency. The kill switch and timezone matching are on by default so the profile does not give itself away.

[Get it on the Chrome Web Store](https://chromewebstore.google.com/detail/proxy-switch/nhliapnoaphokpgdbnlkkmjjehcinjag) · [Watch the video tutorial](https://www.youtube.com/watch?v=U6EV5jZU77w)

---

## Features

The data in these shots is a sample proxy, not a real one.

### One switch for the whole profile

Flip one switch and every tab and incognito window of that profile goes through the proxy; the choice survives a Chrome restart. Each Chrome profile keeps its own proxy, so you can give every profile a different exit. A clear status shows whether you are on the proxy, blocked, or direct.

<img alt="Proxy Switch: One switch for the whole profile" src="docs/screenshots/en/main.webp" width="760">

### Block the real connection (kill switch)

With the proxy off, pages stop loading instead of using your real IP; if the proxy goes down while on, pages fail rather than silently falling back to your real connection. Turn the kill switch off any time if you prefer a normal direct connection when the proxy is off.

<img alt="Proxy Switch: Block the real connection (kill switch)" src="docs/screenshots/en/block.webp" width="760">

### Match timezone, language and location

The extension looks up the exit once, then makes each page report the proxy's timezone, language and location, and sends a matching `Accept-Language` - an IP in one country and a clock in another no longer give the profile away. This is JavaScript-level matching: not perfect, and it never changes what your operating system reports.

<img alt="Proxy Switch: Match timezone, language and location" src="docs/screenshots/en/match.webp" width="760">

### Any proxy, quickly added

HTTP, HTTPS and SOCKS5. Authenticated HTTP and HTTPS proxies have their username and password filled in for you. Paste a proxy in any common shape and the fields fill themselves; keep several proxies and switch between them in one click.

<img alt="Proxy Switch: Any proxy, quickly added" src="docs/screenshots/en/add.webp" width="760">

### Light, dark and 10 languages

Light, dark or following your system; 10 languages (English, Vietnamese, Simplified Chinese, Japanese, Korean, Spanish, Portuguese, Russian, French and Indonesian) switch right in the popup. It also blocks WebRTC from revealing your real IP while a proxy is in use.

<img alt="Proxy Switch: Light, dark and 10 languages" src="docs/screenshots/en/themes.webp" width="760">

---

## Free

No account, no tracking, no analytics, no ads. Your proxies and settings stay on your computer. The only network request the extension makes on its own is a single exit-IP lookup through your proxy, so it can match timezone and location. See the [Privacy policy](https://duckspace.net/privacy.html#en).

- Each Chrome profile keeps its own proxy
- Stores only your proxies and settings, on your machine
- All code is in the package, nothing is loaded from outside

---

## Requirements and details

| | |
|---|---|
| **Browser** | Google Chrome, Microsoft Edge |
| **Proxy types** | HTTP, HTTPS, SOCKS5 (Chrome does not support SOCKS5 with a password) |
| **Main permissions** | `proxy` - set the profile proxy; `privacy` - block WebRTC leaks; `scripting` + `webNavigation` - match timezone, language, location; `declarativeNetRequest` - set Accept-Language; `storage` - remember proxies and options |
| **Scope** | The proxy applies to the whole Chrome profile, including incognito windows |
| **Languages** | 10 languages · light/dark interface |
| **Updates** | Automatic through the Chrome Web Store |

---

## Good to know

- Chrome does not support SOCKS5 proxies with a username and password. Use an HTTP proxy, or a local no-password proxy that forwards to it (for example [VPN Proxy Manager](https://github.com/duckmartians/VPN-Proxy-Manager)).
- Timezone, language and location matching is JavaScript-level spoofing, not a change at the operating-system level. It can be detected and does not hide every trace.
- Turning the extension off, or removing it, clears the proxy setting and the browser goes back to a direct connection.
- Proxy passwords are stored in the profile's `chrome.storage.local`, unencrypted.

---

## Permissions and privacy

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

---

## FAQ

**Is it free?**<br>
Yes. Free, no ads, no account needed.

**Does the proxy apply to one tab or the whole browser?**<br>
The whole Chrome profile: every tab and incognito window goes through the proxy. Chrome has one proxy setting per profile, so it cannot be set per tab. Each Chrome profile keeps its own proxy.

**What is the kill switch?**<br>
With the proxy off, pages will not load instead of using your real IP. If the proxy drops while on, pages stop too rather than going direct. You can turn this off if you want a normal direct connection when the proxy is off.

**Can I use a SOCKS5 proxy with a password?**<br>
Chrome does not support SOCKS5 proxies that need a username and password. Use an HTTP proxy, or a local no-password proxy that forwards to your SOCKS5 proxy (for example [VPN Proxy Manager](https://duckspace.net/en/vpn-proxy-manager/#en)).

**How does timezone and location matching work?**<br>
The extension looks up the proxy exit once, then makes each page report the proxy's timezone, language and location. It is JavaScript-level spoofing: it handles most cases but is not perfect, a very sophisticated site can still detect it, and it never changes what your operating system reports.

**Are my proxy passwords sent anywhere?**<br>
No. Proxies and settings stay on your computer. The extension sends no browsing data anywhere; the only request it makes on its own is one exit-IP lookup through your proxy to match the timezone.

**What happens if I turn the extension off or remove it?**<br>
Chrome clears the proxy setting and goes back to a direct connection. The kill switch no longer applies then.

---

## Documentation

- [Detailed guide](docs/GUIDE.md): every page, option and tip

---

## More tools

- [VPN Proxy Manager](https://duckspace.net/en/vpn-proxy-manager/)
- [Cookie Exporter](https://duckspace.net/en/cookie-exporter/)
- [Mouse Synchronization](https://duckspace.net/en/mouse-sync/)
- [See every app](https://duckspace.net/en/apps/)

---

<p align="center"><a href="https://duckspace.net/en/">duckspace.net</a> · <a href="https://www.youtube.com/@duckmartians">YouTube</a> · <a href="https://t.me/+eXFkN4vi1Tg3Zjg9">Telegram</a></p>

<sub>Proxy Switch is an independent extension. Chrome and the Chrome Web Store are trademarks of Google LLC.</sub>
