# Ember

**A portable, themeable frosted-glass Discord bot hoster desktop app for Windows — no terminal needed.** Ember runs from any folder (with safe fallback so `System32` permission errors never happen), loads keys straight from the website, lets you claim daily streak rewards, pick custom UI themes (`Ember`, `OLED Dark`, `Crimson`, `Emerald`, `Ocean`), install runtimes (`Node.js LTS`, `npm`, `Python`, `tar`, `winget`), and stream updates with auto-replace & relaunch.

- **Website:** https://ember-site-3k9.pages.dev
- **Get a free key & Daily Rewards:** https://ember-site-3k9.pages.dev/keys
- **Download:** [latest release](https://github.com/iprovidetheimportance/ember/releases/latest)
- **Live Status:** https://ember-site-3k9.pages.dev/status
- **Video Tutorial & Docs:** https://ember-site-3k9.pages.dev/docs

> This repo holds the README and the Windows release builds (GitHub Releases).

## Platforms

| Platform | Status |
| --- | --- |
| **Windows x64** | **Available (Portable)** — Windows 10 or 11 |
| Linux x64 | In progress (computed dynamically from weighted milestones in `lib/linux.ts`) |

## Download

Grab the newest portable exe from [Releases](https://github.com/iprovidetheimportance/ember/releases/latest), or run:

```powershell
Invoke-WebRequest `
  -Uri "https://github.com/iprovidetheimportance/ember/releases/download/v2.6.0/ember-2.6.0-win-x64.exe" `
  -OutFile "ember-2.6.0-win-x64.exe"

Get-FileHash .\ember-2.6.0-win-x64.exe -Algorithm SHA256
```

**v2.6.0** — `ember-2.6.0-win-x64.exe` · 99,859,456 bytes (95.2 MB)

```text
SHA-256  981508b83f466c3f7a9e2dc7c24c6b4e0519a85919f481da445112ccab3ffa4a
```

> Because the exe is not code-signed, Windows SmartScreen might show a warning the first time ("More info -> Run anyway"). You can verify the SHA-256 code above first.

## What is new in v2.6.0

- **Real Linux progress tracker:** Computed from weighted milestones (`lib/linux.ts`) instead of a hardcoded number, exposed live on `/api/version`, `/`, `/features`, and `/download`.
- **Daily Streak Rewards (`/api/rewards` + Rewards tab):** Claim daily bonuses (`+6h` → `+12h` → `+1d` → `+36h` → `+2d` at 7-day streak) on `/keys` or inside Ember's new **Rewards** tab.
- **UI Theme Picker & OLED Dark Theme:** Switch between `Ember`, `OLED Dark`, `Crimson`, `Emerald`, and `Ocean` on both the website and the desktop app, plus **Compact layout** and **Reduced motion** toggles.
- **Fixed `ember://` Link Handling:** Forwards keys cleanly to an already-running Ember window (`127.0.0.1:48721`) before launching a new instance, eliminating duplicate windows and broken quote parsing.
- **Real Installable PWA & Security:** Added `/sw.js` service worker, upgraded `manifest.json`, glowing **Install App** button, and hardened HSTS / COOP / Permissions-Policy headers.
- **Scroll Animations & Upgraded Key Modal:** Added smooth IntersectionObserver scroll-reveal sections, top scroll progress bar, security fingerprint badges in the key claim modal, and glowing rounded controls everywhere.

## Notes

Ember runs Discord bots on your own computer. It is not made by or connected to Discord Inc. See the [Terms](https://ember-site-3k9.pages.dev/terms), [Privacy Policy](https://ember-site-3k9.pages.dev/privacy), and [Disclaimer](https://ember-site-3k9.pages.dev/disclaimer) on the site.
