# 📶 Free WiFi QR Code Generator

**Turn your WiFi credentials into a scannable QR code - one HTML file, zero dependencies, 100% offline.**

Guests open their camera, scan the code, and join your network. No typing passwords, no reading them out loud, no apps to install.

[![License: MIT](https://img.shields.io/github/license/khdxsohee/free-wifi-qr-code-generator?style=flat-square&color=22d3ee)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/khdxsohee/free-wifi-qr-code-generator?style=flat-square&color=4f7cff)](https://github.com/khdxsohee/free-wifi-qr-code-generator/commits/main)
[![Stars](https://img.shields.io/github/stars/khdxsohee/free-wifi-qr-code-generator?style=flat-square&color=a3e635)](https://github.com/khdxsohee/free-wifi-qr-code-generator/stargazers)
![Zero dependencies](https://img.shields.io/badge/dependencies-0-a3e635?style=flat-square)
![Works offline](https://img.shields.io/badge/works-100%25%20offline-22d3ee?style=flat-square)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-ff3da6?style=flat-square)](#-contributing)

<!-- Uncomment after adding a screenshot to the repo:
<p align="center"><img src="docs/screenshot.png" alt="WiFi QR Studio screenshot" width="820"></p>
-->

---
## Live Demo
[Click Here to see demo](https://khdxsohee.web.app/projects/qrcodegen.html)

## Screenshot
<img width="1358" height="768" alt="image" src="https://github.com/user-attachments/assets/c5b3c88a-21a4-46b3-b5d5-73b53d8e5aad" />

## What is this?

A polished, single-file web app that generates **WiFi join QR codes** (the `WIFI:` format understood by iOS and Android cameras). Type your **SSID** and **password**, and the code builds live as you type. Style it, drop in your own background photo, then export it as **PNG**, **SVG**, or a **print-ready card**.

Everything - including the QR encoder itself - lives inside `index.html`. There is no build step, no framework, no CDN library, and no server. Your credentials never leave your device.

## ✨ Features

### Generator
- ⚡ **Live preview** - the QR rebuilds as you type, with a manual **Generate** button (scan-line + burst feedback)
- 🔐 **WPA / WPA2 / WPA3**, **WEP**, and **Open** networks, plus a **Hidden network** (non-broadcast SSID) toggle
- 👁 Password show/hide, live **strength meter**, character counters (32-char SSID / 63-char password, per spec)
- 🧠 Smart validation: empty-field states, WEP/WPA warnings, and a guided one-click fix if data exceeds QR capacity

### Style studio
- 🎨 Three dot styles - **Square**, **Rounded**, **Dots** - with styled finder eyes
- 🌈 Any QR foreground/background color (picker + hex input) with **contrast & inverted-color warnings**
- 🎯 Error correction **L / M / Q / H**, quiet-zone margin **0–8 modules**, export size **256–2048 px**
- 📡 Optional **center WiFi logo** (auto-switches ECC to H for scan safety) and an SSID caption toggle
- 🎲 **Random style** (curated high-contrast palettes) and **Reset**

### Your background
- 🖼 Auto-loads **`background.jpg`** from the same folder - with a live status indicator in the header
- 🌌 Graceful animated aurora fallback when the file isn't there (the app still looks great)
- 🎚 **Blur** (0–24 px) and **dim/overlay** (0–90%) sliders, applied live and remembered
- 📂 Pick any local image for an instant preview (no upload - it never leaves your machine)

### Export & share
- 🖼 **PNG** download at your chosen resolution
- ✒️ **SVG** vector export (crisp at any size, great for print shops)
- 🖨 **Print card** - a clean black-on-white sheet with the network name and scan instructions
- 📋 One-click **payload copy**, with live byte/version/ECC/mask metadata

### Saved networks & UX
- 💾 Save up to **8 networks** locally, load them from chips, delete with **Undo**
- 🔔 Toast notifications, subtle **WebAudio sound effects** with a visible mute toggle
- ⌨️ Keyboard shortcut: `Ctrl / ⌘ + Enter` to generate
- 📱 Fully responsive (sticky live preview on desktop), scroll-spy navigation, `prefers-reduced-motion` support
- 🔒 Settings persist in `localStorage`; no analytics, no tracking, no accounts

## 🚀 Quick start

No install. No build. No server required.

```bash
git clone https://github.com/khdxsohee/free-wifi-qr-code-generator.git
cd free-wifi-qr-code-generator
```

Then **open `index.html` in any modern browser** (double-click works - it runs straight from `file://`).

Prefer a local server? Optional:

```bash
python -m http.server 8000
# → http://localhost:8000
```

Or just [download the ZIP](https://github.com/khdxsohee/free-wifi-qr-code-generator/archive/refs/heads/main.zip) and open `index.html`.

## 🖼 Using your own background

1. Choose any photo and rename it to **`background.jpg`**.
2. Put it in the **same folder as `index.html`**.
3. Reload the page - it fades in automatically, and the header chip turns green.
4. Tune **Blur** and **Dim** in the *Background* panel so the UI stays readable.

Notes:
- No `background.jpg`? The app falls back to a built-in animated gradient - nothing breaks.
- The **Choose image** button previews any picture instantly, but it's session-only; naming it `background.jpg` makes it permanent.
- Want a different filename? Search for `background.jpg` inside `index.html` and replace it (it appears in the CSS and in the loader script).
- Hosting the app online? Commit `background.jpg` to the repo so it ships with the site.

## 📱 How scanning works

| Device | What to do |
| --- | --- |
| **iPhone / iPad** | Open the **Camera** app, point it at the QR, tap the "Join Network" banner. |
| **Android** | Open the **Camera** or the built-in **WiFi/QR scanner** (Quick Settings → Scan QR), then tap Join. |

The QR encodes the standard payload:

```text
WIFI:T:WPA;S:HomeNet_5G;P:coffee-and-wifi-2026;;
```

- `T:` security (`WPA`, `WEP`, or `nopass`), `S:` SSID, `P:` password, `H:true` for hidden networks
- Special characters `\ ; , : "` are escaped automatically per the format spec
- ⚠️ **The QR contains your password in plain text.** Share it only with people you'd give the password to.

## ⚙️ Settings reference

| Control | Options | Default |
| --- | --- | --- |
| Dot shape | Square / Rounded / Dots | Rounded |
| QR color / background | Any color (picker + hex) | `#0B1020` on `#FFFFFF` |
| Error correction | L 7% · M 15% · Q 25% · H 30% | H |
| Export size (PNG) | 256–2048 px | 1024 px |
| Quiet zone margin | 0–8 modules | 4 |
| Center WiFi logo | On / Off (auto-sets ECC H) | On |
| SSID caption | On / Off | On |
| Background blur | 0–24 px | 6 px |
| Background dim | 0–90% | 62% |
| Sound effects | On / Off | On |

## 🔬 Under the hood

- **Self-contained QR encoder** written in vanilla JS - byte mode, versions **1–10**, all four ECC levels, Reed–Solomon error correction over **GF(256)**, full ISO/IEC 18004 matrix layout (finders, timing, alignment, format/version info) and **automatic mask selection** via penalty scoring. No external QR library.
- **Dual renderer**: a DPR-aware `<canvas>` for the live preview and PNG export, plus a matching **SVG builder** for vector output - both support the three dot styles, rounded finder eyes, and the center logo.
- **WebAudio** synthesizes all sound effects in-code (no audio files).
- **localStorage** persists style/scene settings and saved networks; QR generation itself makes **zero network requests**.
- Google Fonts (Space Grotesk / Inter / JetBrains Mono) are a progressive enhancement - offline, the app falls back to system fonts and works identically.

### Capacity

Maximum payload size (UTF-8 bytes, including the `WIFI:` wrapper) at version 10:

| ECC | Max bytes |
| --- | --- |
| L | 271 |
| M | 213 |
| Q | 151 |
| H | 119 |

Real-world SSIDs (≤32 chars) and passwords (≤63 chars) fit comfortably. In the rare worst case (many escaped special characters at ECC H), the app shows a clear error with a **one-click "Fix it - ECC L"** action.

## 🔒 Privacy & security

- Credentials are processed **entirely in your browser** - nothing is uploaded, logged, or sent anywhere.
- Saved networks live in `localStorage` **in plain text** on that device. On a shared computer, delete them (with the × on each chip) when you're done.
- No cookies, no analytics, no third-party scripts. The only optional external request is the font stylesheet.

## 🌐 Browser support

Works in current **Chrome, Edge, Firefox, and Safari** (desktop & mobile). JavaScript and `<canvas>` are required; clipboard, `ResizeObserver`, and `IntersectionObserver` all have graceful fallbacks.

## 📁 Project structure

```text
free-wifi-qr-code-generator/
├── index.html      # The entire app - UI, styles, and QR engine
├── background.jpg  # Optional - your own background image (you add this)
├── README.md
└── LICENSE         # MIT
```

## ☁️ Deploy your own demo (GitHub Pages/Any Other)

1. Go to **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **`main`** and folder **`/ (root)`**, then **Save**.
4. In about a minute your site is live at:

   ```text
   (https://khdxsohee.web.app/projects/qrcodegen.html)
   ```

Because it's a static file, it also drops straight onto **Netlify, Vercel, Cloudflare Pages**, or any web server - no configuration needed.

## ❓ FAQ

**The QR won't scan. What do I check?**
Keep strong contrast (dark code on light background), a margin of **4+ modules**, and ECC **H** when the center logo is on. The Style panel warns you about all three.

**Does it work on iPhone?**
Yes - the native Camera app reads `WIFI:` codes and offers to join the network directly.

**Is the center logo safe?**
Yes. It covers only ~6–7% of the code, and the app switches error correction to **H (30% recovery)** when the logo is enabled.

**Where are my saved passwords stored?**
In your browser's `localStorage`, on your device only. Clearing site data removes them.

**Can I use a PNG instead of JPG for the background?**
Yes - either rename your file to `background.jpg` (browsers sniff the actual format), or edit the `background.jpg` references inside `index.html`.

## 🗺 Roadmap ideas

- [ ] Batch generation from a CSV of networks
- [ ] Custom center-logo image upload
- [ ] More curated theme presets
- [ ] QR versions beyond 10 for extra-long payloads
- [ ] Interface translations

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the repository
2. Create a branch: `git checkout -b feature/my-feature`
3. Commit your changes: `git commit -m "Add my feature"`
4. Push: `git push origin feature/my-feature`
5. Open a Pull Request

Since the whole app is one file, keep changes dependency-free and test in at least two browsers.

## 📄 License

Distributed under the **MIT License** - see [`LICENSE`](LICENSE) for details.

## 👤 Author

**Khalid | Halcyonx** - [@khdxsohee](https://github.com/khdxsohee)

If this saved you from spelling out a WiFi password ever again, consider giving the repo a ⭐ - it helps others find it.

---

<p align="center"><sub>QR layout follows ISO/IEC 18004 · WiFi payload format as popularized by ZXing · Built with vanilla HTML, CSS & JavaScript</sub></p>
