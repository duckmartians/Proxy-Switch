# Proxy Switch: detailed guide

[Back to the README](../README.md) · [duckspace.net/en/proxy-switch](https://duckspace.net/en/proxy-switch/)

---

## How it works

- Flip the big switch to send the whole profile through the proxy. Every tab and incognito window of that profile then goes through it, and the choice stays after you restart Chrome.
- **Block the real connection** (on by default): with the proxy off, pages stop loading instead of using your real IP, and a proxy that goes down never falls back to the real connection.
- Click a proxy to make it active, the pencil to edit it, or **Add proxy** to add one.

<p align="center">
  <img src="screenshots/en/main.webp" alt="One switch for the whole profile" width="48%">
  <img src="screenshots/en/themes.webp" alt="Dark theme, ten languages" width="48%">
</p>

---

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
