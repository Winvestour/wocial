<div align="center">
  <img src="assets/icon.png" width="96" alt="">
</div>

# Wocial Desktop

The native desktop shell for [Wocial](https://www.winvestour.com/download) — Winvestour's AI social media manager. Built with [Tauri v2](https://tauri.app): a small, native window (~2 MB) that opens the live Wocial web app.

**Download the latest release:** see the [Releases](https://github.com/Winvestour/wocial/releases) page for Windows and Linux builds.

<div align="center">

<a href="https://github.com/Winvestour/wocial/releases/latest"><img src="https://img.shields.io/github/v/release/Winvestour/wocial?style=for-the-badge&color=7C3AED&label=latest" alt="Latest release"></a>
<a href="https://github.com/Winvestour/wocial/releases"><img src="https://img.shields.io/github/downloads/Winvestour/wocial/total?style=for-the-badge&color=7C3AED" alt="Downloads"></a>
<img src="https://img.shields.io/badge/platforms-Windows_%C2%B7_Linux-7C3AED?style=for-the-badge" alt="Windows · Linux">
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-7C3AED?style=for-the-badge" alt="MIT license"></a>

<a href="https://github.com/Winvestour/wocial/releases/latest"><img src="https://img.shields.io/badge/Download_for_Windows-.exe_%C2%B7_.msi-7C3AED?style=for-the-badge&logo=windows&logoColor=white" alt="Download for Windows" height="36"></a>&nbsp;
<a href="https://github.com/Winvestour/wocial/releases/latest"><img src="https://img.shields.io/badge/Download_for_Linux-.deb_%C2%B7_.rpm_%C2%B7_.AppImage-7C3AED?style=for-the-badge&logo=linux&logoColor=white" alt="Download for Linux" height="36"></a>&nbsp;
<a href="https://play.google.com/store/apps/details?id=com.winvestour.social"><img src="https://img.shields.io/badge/Google_Play-Android-414141?style=for-the-badge&logo=googleplay&logoColor=white" alt="Get it on Google Play" height="36"></a>

<a href="https://www.winvestour.com/wocial"><b>Website</b></a> · <a href="https://www.winvestour.com/register"><b>Create a free account</b></a> · <a href="https://github.com/Winvestour"><b>All Winvestour apps</b></a>

<img src="assets/hero.webp" alt="" width="760">

<sub>AI social media manager — generate content with AI, schedule it and post everywhere.</sub>

</div>


## What this is

This shell contains **no application logic** — it's a thin native window around `https://www.winvestour.com`. All of Wocial's actual functionality (AI content generation, scheduling, publishing, analytics) lives on the web and is identical across platforms; this repo only ships the native wrapper (window chrome, tray behavior, auto-sizing) so Wocial installs and feels like a real desktop app.

- Branded title bar (frameless window, purple, drag-to-move)
- Single-instance (opening a second time focuses the existing window)
- Window size/position remembered between launches
- No telemetry, no bundled secrets, no local data storage beyond what the browser session already does

## Screenshots

<div align="center">
<img src="assets/desktop-1.webp" alt="Wocial on desktop" width="520">&nbsp;
<img src="assets/tablet-1.webp" alt="Wocial on tablet" width="210">
<br><br>
<img src="assets/phone-1.webp" alt="" width="170">&nbsp;
<img src="assets/phone-2.webp" alt="" width="170">&nbsp;
<img src="assets/phone-3.webp" alt="" width="170">
<br><br>
<a href="https://www.winvestour.com/wocial/screenshots">See all screenshots →</a>
</div>

## Building locally

Prerequisites: [Rust](https://rustup.rs) (stable, MSVC toolchain on Windows), [Node.js](https://nodejs.org) 20+, and platform build tools ([Tauri prerequisites](https://tauri.app/start/prerequisites/)).

```bash
npm install
npm run tauri build
```

Output installers land in `src-tauri/target/release/bundle/`.

## Supported platforms

| Platform | Format | Status |
|---|---|---|
| Windows 10/11 | `.exe` (NSIS), `.msi` | ✅ |
| Linux | `.deb`, `.rpm`, `.AppImage` | ✅ (built via CI) |
| macOS | — | Not planned |

## License

MIT — see [LICENSE](LICENSE).
