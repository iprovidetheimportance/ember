# Ember

**A portable, frosted-glass Discord bot hoster desktop app for Windows — no terminal needed.** Ember runs from any folder (with safe fallback so `System32` permission errors never happen), loads keys straight from the website, checks and installs runtimes (`Node.js LTS`, `npm`, `Python`, `tar`, `winget`), streams updates with auto-replace & relaunch, and lets you manage `DISCORD_TOKEN`, `CLIENT_ID`, `CLIENT_SECRET`, and live logs with glowing rounded buttons.

- **Website:** https://ember-site-3k9.pages.dev
- **Get a free key:** https://ember-site-3k9.pages.dev/keys
- **Download:** [latest release](https://github.com/iprovidetheimportance/ember/releases/latest)
- **Live Status:** https://ember-site-3k9.pages.dev/status
- **Video Tutorial & Docs:** https://ember-site-3k9.pages.dev/docs

> This repo holds the README and the Windows release builds (GitHub Releases).

## Platforms

| Platform | Status |
| --- | --- |
| **Windows x64** | **Available (Portable)** — Windows 10 or 11 |
| Linux x64 | In progress (42% — Glass window & AppImage) |

## Download

Grab the newest portable exe from [Releases](https://github.com/iprovidetheimportance/ember/releases/latest), or run:

```powershell
Invoke-WebRequest `
  -Uri "https://github.com/iprovidetheimportance/ember/releases/download/v2.5.0/ember-2.5.0-win-x64.exe" `
  -OutFile "ember-2.5.0-win-x64.exe"

Get-FileHash .\ember-2.5.0-win-x64.exe -Algorithm SHA256
```

**v2.5.0** — `ember-2.5.0-win-x64.exe` · 99,847,680 bytes (95.2 MB)

```text
SHA-256  7706cfcac7ccbdbb382571d89d99b205a77eb5681f508a4ce9fdde24ebe995f9
```

> Because the exe is not code-signed, Windows SmartScreen might show a warning the first time ("More info -> Run anyway"). You can verify the SHA-256 code above first.

## What is new in v2.5.0

- **Pure black 3-dot loading splash (no logo):** Minimal `1 -> 2 -> 3` looping white glow dots on both the site and the desktop app.
- **Runtime Installer & App Tools:** Built-in checks for `Node.js`, `npm`, `Python`, `tar`, `winget`, and `ember://`, plus 1-click **Install Node.js LTS**, **Install Deps** button on bot cards, **Create Desktop Shortcut**, and **Repair ember:// Link**.
- **1-day Quick Codes (24 hours):** Quick Codes (`EM-XXXXXX`) now stay valid for a full 24 hours alongside **Load in Ember** (`127.0.0.1:48721` bridge) and `ember://` links.
- **Interactive Video Tutorial & Checklist:** Chaptered walkthrough player with scrubber, speed toggle (`1x`/`1.5x`), and saved setup checklist on `/docs` plus a built-in **Tutorial** tab inside Ember.
- **Upgraded work.ink modal:** Circular SVG progress ring around the work.ink logo, live elapsed timer, check counter, shimmer bar, and Copy Link button.
- **Admin Requests system:** Users can send HWID reset, key help, bug, or feature requests straight from the site or inside Ember to `/key/management` via `/api/requests`.
- **Glowing rounded UI, live status sparklines & Easter eggs:** Pill buttons with soft glows, real recorded latency sparkline bars on `/status`, PWA `manifest.json`, and hidden Overdrive easter eggs (Konami code or click the logo/version 5×).

## Quick start

1. Drop `ember-2.5.0-win-x64.exe` into any folder and double-click it.
2. Open https://ember-site-3k9.pages.dev/keys, finish the quick work.ink step (one free key every 2 hours), and click **Load in Ember** (or paste your key / 1-day Quick Code).
3. In **Bots**, click **+ Add Bot** and pick your folder using **Browse**.
4. In **Env & Tokens**, add `DISCORD_TOKEN`, `CLIENT_ID`, `CLIENT_SECRET`, etc. and click **Save**.
5. Click **Install Deps** (if your bot has `package.json`), then click **Start**!

## Notes

Ember runs Discord bots on your own computer. It is not made by or connected to Discord Inc. See the [Terms](https://ember-site-3k9.pages.dev/terms), [Privacy Policy](https://ember-site-3k9.pages.dev/privacy), and [Disclaimer](https://ember-site-3k9.pages.dev/disclaimer) on the site.
