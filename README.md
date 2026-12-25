# Ember

**A portable, frosted-glass Discord bot hoster desktop app for Windows — no terminal needed.** Ember runs from any folder (with safe fallback so `System32` permission errors never happen), loads keys straight from the website, streams updates with auto-replace & relaunch, and lets you manage `DISCORD_TOKEN`, `CLIENT_ID`, `CLIENT_SECRET`, and live logs with buttons.

- **Website:** https://ember-site-3k9.pages.dev
- **Get a free key:** https://ember-site-3k9.pages.dev/keys
- **Download:** [latest release](https://github.com/iprovidetheimportance/ember/releases/latest)
- **Live Status:** https://ember-site-3k9.pages.dev/status
- **Docs & Guide:** https://ember-site-3k9.pages.dev/docs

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
  -Uri "https://github.com/iprovidetheimportance/ember/releases/download/v2.4.0/ember-2.4.0-win-x64.exe" `
  -OutFile "ember-2.4.0-win-x64.exe"

Get-FileHash .\ember-2.4.0-win-x64.exe -Algorithm SHA256
```

**v2.4.0** — `ember-2.4.0-win-x64.exe` · 99,832,320 bytes (95.2 MB)

```text
SHA-256  9d8d5cbd391b8f94f7123d58ad7b7bb470f366817279b070661785a348fe9e22
```

> Because the exe is not code-signed, Windows SmartScreen might show a warning the first time ("More info -> Run anyway"). You can verify the SHA-256 code above first.

## What is new in v2.4.0

- **True Portable Mode + `System32` EPERM fix:** Checks directory writability before creating data files — saves to `ember-data/` next to the exe when writable, or safely falls back to `%LOCALAPPDATA%\Ember` if launched from locked folders like `C:\WINDOWS\system32` or `Program Files`.
- **Load Keys straight from the website:** Claim a key on `/keys` and click **Load in Ember** (local bridge `127.0.0.1:48721`), **Open in Ember** (`ember://` protocol), or generate a 10-minute 6-character **Quick Code** (`EM-XXXXXX`).
- **Streaming Self-Updater + Auto-Replace:** Downloads updates with a live progress bar, hashes SHA-256 while streaming, safely replaces the exe, and relaunches automatically.
- **All-black 3-dot loading splash:** Pure black loading screen with looping `1 -> 2 -> 3` dots on both the site and the desktop app.
- **Cooler UI & extras:** Upgraded floating topbar, smoother modals/animations, real Linux progress bar (42%), bot status filters (`All` / `Running` / `Stopped` / `Errors`), duplicate bot button, command presets (`node`, `npm`, `python`, `bun`), crash error preview lines, and full site rewrite.

## Quick start

1. Drop `ember-2.4.0-win-x64.exe` into any folder and double-click it.
2. Open https://ember-site-3k9.pages.dev/keys, finish the quick work.ink step (one free key every 2 hours), and click **Load in Ember** (or paste your key / Quick Code).
3. In **Bots**, click **+ Add Bot** and pick your folder using **Browse**.
4. In **Env & Tokens**, add `DISCORD_TOKEN`, `CLIENT_ID`, `CLIENT_SECRET`, etc. and click **Save**.
5. Click **Start** — your bot is running!

## Optional flags

| Flag | What it does |
| --- | --- |
| `self-test` | Checks version, storage writability, PC ID, update feed, status feed, and embedded UI. |
| `version` | Prints version, storage mode, data folder path, masked key, and bot count. |
| `update` | Checks and downloads the newest GitHub release with SHA-256 verification. |
| `stop` | Stops any running bot processes from saved PIDs. |

## Notes

Ember runs Discord bots on your own computer. It is not made by or connected to Discord Inc. See the [Terms](https://ember-site-3k9.pages.dev/terms), [Privacy Policy](https://ember-site-3k9.pages.dev/privacy), and [Disclaimer](https://ember-site-3k9.pages.dev/disclaimer) on the site.
