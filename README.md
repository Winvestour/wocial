<p align="center"><img src="assets/banner.png" alt="Wocial: social media, planned and posted." width="100%"></p>

<p align="center"><a href="https://github.com/Winvestour/wocial/releases/latest"><b>Download for Windows or Linux</b></a> &nbsp;·&nbsp; <a href="https://play.google.com/store/apps/details?id=com.winvestour.social"><b>Google Play</b></a> &nbsp;·&nbsp; <a href="https://www.winvestour.com/wocial"><b>Open in the browser</b></a></p>

# Wocial

Wocial plans, writes and publishes your social media posts. It learns your brand from your website and images, proposes a weekly plan, prepares a version of each post for every platform and publishes on schedule. You decide how much it does on its own.

<img src="assets/how-it-works.png" alt="How Wocial works: 1. Build your brand library; 2. Approve the plan; 3. Content is prepared; 4. Posts go out on time" width="100%">

## Inside Wocial

The campaign screen: start from a template for your industry, pick the platforms and a goal, and AI writes the plan for you to approve.

<a href="https://www.winvestour.com/wocial"><img src="assets/create-content.webp" alt="Wocial campaign screen with industry templates and platform selection" width="100%"></a>

## What you get

- **Brand library** built from your website, images and brand identity.
- **Weekly plan and calendar** proposed by AI; drag and drop to move or cancel a post.
- **Copy, headlines, hashtags and images** prepared for each platform.
- **Full-auto, semi-auto or manual** publishing, with optional approval before anything goes live.
- **Posting times** chosen from your account's past engagement.
- **Publishes to** Instagram, Facebook, X, LinkedIn, TikTok, YouTube, Pinterest, Threads and Telegram.

## Pricing

You can start Wocial with a free trial, no credit card needed. Plans go from a single brand to agency scale: the Lite plan covers Instagram and Facebook, the others cover every supported platform. All prices are on the [Wocial page](https://www.winvestour.com/wocial).

## Download

| Platform | How to get it |
|---|---|
| Windows 10/11 | `.exe` or `.msi` from the [latest release](https://github.com/Winvestour/wocial/releases/latest) |
| Linux | `.deb`, `.rpm` or `.AppImage` from the [latest release](https://github.com/Winvestour/wocial/releases/latest) |
| Android | [Google Play](https://play.google.com/store/apps/details?id=com.winvestour.social), or the [direct APK](https://www.winvestour.com/downloads/Wocial.apk) for devices without Play Store |
| Any browser | [winvestour.com/wocial](https://www.winvestour.com/wocial), same account and data |

The Windows installer is not code-signed yet, so Windows may show an "unknown publisher" prompt. It is built in the open from this repository by GitHub Actions, so you can check exactly what you install.

## Questions

<details><summary><b>Can it post on autopilot?</b></summary><br>
Yes. Turn on autopilot and Wocial fills the calendar and publishes on its own. You can also require your approval for every post.
</details>

<details><summary><b>Does AI write the posts?</b></summary><br>
Yes. Describe your business once and Wocial writes the copy, headline and hashtags in your voice and prepares the images. You can edit anything before it goes out.
</details>

<details><summary><b>How does it choose when to post?</b></summary><br>
It looks at your account's past engagement and schedules posts in the hours that reach the most people on each platform. You can always move a post by hand.
</details>

More answers on the [Wocial page](https://www.winvestour.com/wocial).

## About this repository

This is the native desktop app for Wocial: a small [Tauri v2](https://tauri.app) window, about 2 MB, that opens the live Wocial web app. Everything Wocial does (content generation, scheduling, publishing and analytics) runs on the web and is the same on every platform. This repository only holds the native wrapper:

- a branded, frameless purple title bar
- a single instance: opening it again focuses the open window
- window size and position remembered between launches
- no application logic, no telemetry, no bundled secrets

To build it yourself you need [Rust](https://rustup.rs), [Node.js](https://nodejs.org) 20+ and the [Tauri prerequisites](https://tauri.app/start/prerequisites/):

```bash
npm install
npm run tauri build
```

Installers land in `src-tauri/target/release/bundle/`. macOS builds are not planned.

## More from Winvestour

One Winvestour account works across all four apps.

<table><tr>
<td align="center" valign="top" width="33%"><a href="https://github.com/Winvestour/wommerce"><img src="https://github.com/Winvestour/.github/raw/main/profile/assets/icon-wommerce.png" width="48" alt=""><br><b>Wommerce</b></a><br><sub>Online store</sub></td>
<td align="center" valign="top" width="33%"><a href="https://github.com/Winvestour/winfluencers"><img src="https://github.com/Winvestour/.github/raw/main/profile/assets/icon-winfluencers.png" width="48" alt=""><br><b>Winfluencers</b></a><br><sub>Influencer program</sub></td>
<td align="center" valign="top" width="33%"><a href="https://github.com/Winvestour/wellers"><img src="https://github.com/Winvestour/.github/raw/main/profile/assets/icon-wellers.png" width="48" alt=""><br><b>Wellers</b></a><br><sub>Reseller program</sub></td>
</tr></table>

<p align="center"><sub>Made by <a href="https://www.winvestour.com">Winvestour LLC</a>. Keep buzzing.</sub><br><sub><a href="https://www.winvestour.com">Website</a> · <a href="https://www.winvestour.com/contact">Contact</a> · <a href="https://www.winvestour.com/privacy">Privacy</a> · <a href="https://www.winvestour.com/terms">Terms</a> · <a href="https://x.com/winvestour">X</a> · <a href="https://instagram.com/winvestour">Instagram</a> · <a href="https://www.tiktok.com/@winvestour">TikTok</a> · <a href="https://www.youtube.com/@Winvestour">YouTube</a></sub></p>

## Licence

MIT, see [LICENSE](LICENSE).
