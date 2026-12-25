# Ember

**A real native Windows WPF Discord bot hoster (not a web wrapper!) — only ~146 KB, instant launch, live waterfall frosted-glass UI, warm splash chime sound, and zero terminal popup.** Ember runs portably from any folder (with safe fallback so `System32` permission errors never happen), loads keys straight from the website, lets you claim daily streak rewards, pick custom UI themes (`Ember`, `OLED Dark`, `Crimson`, `Emerald`, `Ocean`), manage `DISCORD_TOKEN` / `CLIENT_ID` / `CLIENT_SECRET`, create native `.zip` backups, and stream updates with auto-replace & relaunch.

- **Website:** https://ember-site-3k9.pages.dev
- **Get a free key & Daily Rewards:** https://ember-site-3k9.pages.dev/keys
- **Download:** [latest release](https://github.com/iprovidetheimportance/ember/releases/latest)
- **Live Status:** https://ember-site-3k9.pages.dev/status
- **Video Tutorial & Docs:** https://ember-site-3k9.pages.dev/docs

> This repo holds the README and the Windows release builds (GitHub Releases).

## Platforms

| Platform | Status |
| --- | --- |
| **Windows x64** | **Available (Real Native WPF Exe · Portable)** — Windows 10 or 11 |
| Linux x64 | In progress (computed dynamically from weighted milestones in `lib/linux.ts`) |

## Download

Grab the newest native exe from [Releases](https://github.com/iprovidetheimportance/ember/releases/latest), or run:

```powershell
Invoke-WebRequest `
  -Uri "https://github.com/iprovidetheimportance/ember/releases/download/v2.7.0/ember-2.7.0-win-x64.exe" `
  -OutFile "ember-2.7.0-win-x64.exe"

Get-FileHash .\ember-2.7.0-win-x64.exe -Algorithm SHA256
```

**v2.7.0** — `ember-2.7.0-win-x64.exe` · 149,504 bytes (146.0 KB)

```text
SHA-256  2d078ad03943610240b715e3f6a964cb41cc795818d42091c44b16fcbfaaa986
```

> Built purely with Windows .NET Framework WPF (`csc.exe`) — **zero browser window, zero Chromium download, zero 95 MB bloat**. Because the exe is not code-signed yet, Windows SmartScreen might show a warning the first time ("More info -> Run anyway"). You can verify the SHA-256 code above first.

## What is new in v2.7.0

- **Real Native Windows WPF Desktop App (~146 KB):** Replaces the old browser `--app=` wrapper and 95 MB Node SEA binary with a true native C# WPF executable featuring custom frameless dark glass chrome, minimize/maximize/close controls, and instant startup.
- **Full-Background Cascading Waterfall UI:** Animated vertical waterfall light streams, drifting warm aurora blades, bottom mist basin, and rising ember sparks on **both** the website (`<canvas>`) and the native Windows app!
- **Warm Splash Chime Sound + No-Logo 3-Dot Loading Screen:** Pure black loading splash with sequential `1 → 2 → 3` glowing dots paired with a synthesized crystalline 3-note chime chord (toggleable in Settings).
- **Enhanced Admin Requests & Key Management:** Search, status (`All`/`Open`/`Resolved`), type filters, Copy Key, and 1-click **Unbind & Resolve** directly inside `/key/management`.
- **Everything built in:** Portable storage + `System32` EPERM fix, `127.0.0.1:48721` key bridge + single-instance `ember://` links, 1-day Quick Codes, Daily Streak Rewards (`/api/rewards`), UI Theme Picker (`Ember`, `OLED Dark`, `Crimson`, `Emerald`, `Ocean`), native `.zip` backups, Runtime Checker, Desktop Shortcut creator, Tutorial tab, and streaming self-updater with auto-replace & relaunch.

## Notes

Ember runs Discord bots on your own computer. It is not made by or connected to Discord Inc. See the [Terms](https://ember-site-3k9.pages.dev/terms), [Privacy Policy](https://ember-site-3k9.pages.dev/privacy), and [Disclaimer](https://ember-site-3k9.pages.dev/disclaimer) on the site.
