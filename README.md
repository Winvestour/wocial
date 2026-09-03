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

## Highlights

| | | |
|---|---|---|
| 🧠 **AI brand intelligence — never off-brand** | 🗓️ **Visual calendar, drag & drop** | ⚙️ **Full-auto, semi-auto or manual mode** |
| 🏢 **From one brand to agency scale** | 🧩 **Every major platform, one panel** | ✅ **Reliable scheduling — nothing gets missed** |

Supported platforms: Instagram, TikTok, YouTube, LinkedIn, Facebook, X, Threads, Pinterest, Reddit, Bluesky, Google Business and Discord.

## How it works

1. **Build your brand library** — Upload your website, images and brand identity — AI learns who you are.
2. **AI plans, you approve** — It proposes a weekly content plan and calendar based on your goals and tone.
3. **Content is generated automatically** — Copy, visuals, hashtags — on-brand and adapted per platform.
4. **Fine-tune on the calendar** — Drag and drop to change dates, edit content, or cancel a post.
5. **It publishes everywhere** — Instagram, TikTok, LinkedIn, X and more — right on schedule, automatically.

## Screenshots

<div align="center">
<img src="assets/phone-1.webp" alt="Wocial screenshot 1" width="190">&nbsp;
<img src="assets/phone-2.webp" alt="Wocial screenshot 2" width="190">&nbsp;
<img src="assets/phone-3.webp" alt="Wocial screenshot 3" width="190">&nbsp;
<img src="assets/phone-4.webp" alt="Wocial screenshot 4" width="190">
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

## Frequently asked questions

<details><summary><b>What is social media automation?</b></summary><br>
Social media automation means software handles content creation, scheduling and reporting for you. Wocial covers all three: AI writes the post, schedules it for the best time and measures the result.
</details>

<details><summary><b>Can I put my social media posting on autopilot?</b></summary><br>
Yes. Turn on autopilot and Wocial fills your content calendar itself and can publish without waiting for you. You can also require every post to pass your approval before it goes live.
</details>

<details><summary><b>Which social media platforms are supported?</b></summary><br>
You can auto-post to Instagram, Facebook, X, LinkedIn, TikTok, YouTube, Pinterest, Threads and Telegram from a single dashboard. A version formatted for each platform is prepared automatically.
</details>

<details><summary><b>Does AI create the content?</b></summary><br>
Yes. Describe your business once and Wocial writes the copy, headline and hashtags in your voice, and generates the images too. You can edit anything it produces before publishing.
</details>

<details><summary><b>How does it choose the best time to post?</b></summary><br>
Wocial studies your account's past engagement and calculates the hours that reach the most people on each platform and audience, then places posts in those windows. You can override the schedule manually.
</details>

<details><summary><b>Is there a free way to try automatic posting?</b></summary><br>
You can start Wocial with a free trial and no credit card. After that you pick the Solo, Team or Agency plan that fits your business — every price is published openly on the site.
</details>

More answers on the [Wocial website](https://www.winvestour.com/wocial) and the [Winvestour organization page](https://github.com/Winvestour).

## More from Winvestour

One free account gives you all Winvestour apps.

<table><tr>
<td align="center" width="25%"><a href="https://github.com/Winvestour/winvestour"><img src="https://github.com/Winvestour/.github/raw/main/profile/assets/icon-winvestour.png" width="48" alt=""><br><b>Winvestour</b></a><br><sub><a href="https://www.winvestour.com/winvestour">Website</a></sub></td>
<td align="center" width="25%"><a href="https://github.com/Winvestour/wommerce"><img src="https://github.com/Winvestour/.github/raw/main/profile/assets/icon-wommerce.png" width="48" alt=""><br><b>Wommerce</b></a><br><sub><a href="https://www.winvestour.com/wommerce">Website</a></sub></td>
<td align="center" width="25%"><a href="https://github.com/Winvestour/winfluencers"><img src="https://github.com/Winvestour/.github/raw/main/profile/assets/icon-winfluencers.png" width="48" alt=""><br><b>Winfluencers</b></a><br><sub><a href="https://www.winvestour.com/winfluencers">Website</a></sub></td>
<td align="center" width="25%"><a href="https://github.com/Winvestour/wellers"><img src="https://github.com/Winvestour/.github/raw/main/profile/assets/icon-wellers.png" width="48" alt=""><br><b>Wellers</b></a><br><sub><a href="https://www.winvestour.com/wellers">Website</a></sub></td>
</tr></table>

<div align="center">

### Wocial is free. Start today.

Creating an account and using the app is free. You only pay for the paid services you actually use.

<a href="https://www.winvestour.com/register"><img src="https://img.shields.io/badge/Create_a_free_account-7C3AED?style=for-the-badge" alt="Create a free account" height="36"></a>&nbsp;
<a href="https://github.com/Winvestour/wocial/releases/latest"><img src="https://img.shields.io/badge/Download-7C3AED?style=for-the-badge&logo=github&logoColor=white" alt="Download" height="36"></a>

[Website](https://www.winvestour.com) · [About](https://www.winvestour.com/about) · [Blog](https://www.winvestour.com/blog) · [Contact](https://www.winvestour.com/contact) · [Privacy](https://www.winvestour.com/privacy) · [Terms](https://www.winvestour.com/terms)

[X](https://x.com/winvestour) · [Instagram](https://instagram.com/winvestour) · [LinkedIn](https://www.linkedin.com/in/winvestour-llc-940a6641b/) · [YouTube](https://www.youtube.com/@Winvestour) · [info@winvestour.com](mailto:info@winvestour.com)

</div>

## License

MIT — see [LICENSE](LICENSE).
