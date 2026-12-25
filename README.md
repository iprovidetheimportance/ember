# Ember

**A clean, glassy Discord bot hoster desktop app for Windows — no terminal needed.** Ember opens as its own app window, lets you manage `DISCORD_TOKEN`, `CLIENT_ID`, `CLIENT_SECRET`, and custom `.env` settings with buttons, streams live color-coded logs, restarts crashed bots automatically, and connects straight to the Ember site.

- **Website:** https://ember-site-3k9.pages.dev
- **Get a free key:** https://ember-site-3k9.pages.dev/keys
- **Download:** [latest release](https://github.com/iprovidetheimportance/ember/releases/latest)
- **Live Status:** https://ember-site-3k9.pages.dev/status
- **Docs & Support:** https://ember-site-3k9.pages.dev/docs

> This repo holds the README and the Windows release builds (GitHub Releases).

## Platforms

| Platform | Status |
| --- | --- |
| **Windows x64** | **Available** — Windows 10 or 11 |
| Linux x64 | Coming soon |

## Download

Grab the newest exe from [Releases](https://github.com/iprovidetheimportance/ember/releases/latest), or run:

```powershell
Invoke-WebRequest `
  -Uri "https://github.com/iprovidetheimportance/ember/releases/download/v2.2.0/ember-2.2.0-win-x64.exe" `
  -OutFile "ember-2.2.0-win-x64.exe"

Get-FileHash .\ember-2.2.0-win-x64.exe -Algorithm SHA256
```

**v2.2.0** — `ember-2.2.0-win-x64.exe` · 99,796,480 bytes (95.2 MB)

```text
SHA-256  86775186984327242b655c2274c4a60a101e23b37c638c5a9a2cef13a1087c23
```

> Because the exe is not code-signed, Windows SmartScreen might show a warning the first time ("More info -> Run anyway"). You can verify the SHA-256 code above first.

## What is new in v2.2.0

- **No more terminal:** Double-clicking `ember-2.2.0-win-x64.exe` opens the frosted-glass **Ember Desktop App** window with zero black console popup (Windows GUI subsystem).
- **Env & Tokens Manager:** Add and manage `DISCORD_TOKEN`, `CLIENT_ID`, `CLIENT_SECRET`, `GUILD_ID`, `PUBLIC_KEY`, `WEBHOOK_URL`, `MONGODB_URI`, and custom variables globally (shared across all bots) or per bot — hidden by default, `.env` import/export, and **Save & Restart**.
- **Full Site Integration:** See live status for the site, Cloudflare KV, GitHub Releases, and work.ink right inside the **Key & Site** tab, plus key activation, self-test, support links, and one-click updates.
- **Live Logs & Backups:** Color-coded streaming logs with filters/search, dated zip backups, Explorer quick-open, and Windows folder picker (`Browse`).
- **Clean closing:** Stopping/closing Ember cleanly shuts down child bots (toggleable in Settings) and removes temp profile files.

## Quick start

1. Download and double-click `ember-2.2.0-win-x64.exe`.
2. Open https://ember-site-3k9.pages.dev/keys, finish the quick work.ink step (one free key every 2 hours), and copy your key.
3. In Ember, open **Key & Site**, paste your key, and press **Activate**.
4. In **Bots**, click **+ Add Bot** and pick your folder using **Browse**.
5. In **Env & Tokens**, add `DISCORD_TOKEN`, `CLIENT_ID`, `CLIENT_SECRET`, etc. and click **Save**.
6. Click **Start** — your bot is running!

## Optional flags

You do not need a terminal for Ember, but these still work if you run them:

| Flag | What it does |
| --- | --- |
| `self-test` | Checks version, PC ID, update feed, status feed, and embedded UI. |
| `version` | Prints version, site URL, masked key, and bot count. |
| `update` | Checks and installs the newest GitHub release. |
| `stop` | Stops any running bot processes from saved PIDs. |

## Notes

Ember runs Discord bots on your own computer. It is not made by or connected to Discord Inc. See the [Terms](https://ember-site-3k9.pages.dev/terms), [Privacy Policy](https://ember-site-3k9.pages.dev/privacy), and [Disclaimer](https://ember-site-3k9.pages.dev/disclaimer) on the site.
