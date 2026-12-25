# Ember

**A simple Discord bot hoster for Windows.** Ember keeps your bots running in one window, saves their logs, restarts them if they crash, and uses a free key system from the website.

- **Website:** https://ember-site-3k9.pages.dev
- **Get a key:** https://ember-site-3k9.pages.dev/keys
- **Download:** [latest release](https://github.com/iprovidetheimportance/ember/releases/latest)
- **Status:** https://ember-site-3k9.pages.dev/status
- **Docs:** https://ember-site-3k9.pages.dev/docs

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
  -Uri "https://github.com/iprovidetheimportance/ember/releases/download/v2.1.0/ember-2.1.0-win-x64.exe" `
  -OutFile "ember-2.1.0-win-x64.exe"

Get-FileHash .\ember-2.1.0-win-x64.exe -Algorithm SHA256
```

**v2.1.0** — `ember-2.1.0-win-x64.exe` · 99,737,600 bytes (95.1 MB)

```text
SHA-256  48cfee0bcddef115cad30b109ea4d04b0944f5687a651df4415f9b8231f992bd
```

The code printed by PowerShell should match the one above. `ember update` checks it automatically before installing anything.

> Because the exe is not code-signed, Windows SmartScreen might show a warning the first time ("More info -> Run anyway"). You can verify the SHA-256 code above first.

## What is new in v2.1.0

- Fixed closing bugs: typing `exit`, `quit`, `close`, pressing Ctrl+C, or closing the console cleanly stops child bot processes without hanging.
- `ember down` can now stop bots started in a different window using saved PIDs.
- Added interactive shell mode (`ember shell`, or just double-click the exe).
- Fixed `ember logs <name> --follow` so it stays open and streams new lines live.
- Improved command parsing for quoted paths and cleaner messages throughout.
- Free key system now uses work.ink (one key every 2 hours).

## Quick start

```powershell
# 1. Get a free key at https://ember-site-3k9.pages.dev/keys, then activate it:
.\ember-2.1.0-win-x64.exe key activate EMB-XXXX-XXXX-XXXX-XXXX

# 2. Add a bot folder
.\ember-2.1.0-win-x64.exe add moderation --dir C:\bots\moderation --cmd "node index.js"

# 3. Save its token (hidden when listed)
.\ember-2.1.0-win-x64.exe env moderation --set DISCORD_TOKEN=your-token-here

# 4. Start your bots
.\ember-2.1.0-win-x64.exe up

# 5. Check bots and logs
.\ember-2.1.0-win-x64.exe list
.\ember-2.1.0-win-x64.exe logs moderation --follow
```

Or just double-click `ember-2.1.0-win-x64.exe` to open the `ember>` window and type `help` or `exit`.

## Commands

| Command | What it does |
| --- | --- |
| `ember key activate <KEY>` | Turn on your key and lock it to this PC. |
| `ember key status` | Check your saved key. |
| `ember key deactivate` | Remove the saved key from this PC. |
| `ember add <name> --dir <folder> [--cmd "..."]` | Add a bot folder. Default command: `node index.js`. |
| `ember remove <name>` | Remove a bot (keeps its log file). |
| `ember up [name...]` | Start your bots. |
| `ember down [name...]` | Stop running bots (even from another window). |
| `ember restart <name>` | Restart one bot. |
| `ember list` | Show status, uptime, restarts, and memory. |
| `ember logs <name> [--follow]` | Show or watch a bot's log. |
| `ember env <name> [--set K=V] [--unset K]` | Manage saved settings (tokens are hidden). |
| `ember backup <name>` | Save a zip backup into `.ember/backups/`. |
| `ember shell` | Open the interactive `ember>` prompt. |
| `ember update [--dry-run] [--force]` | Download and verify the newest build. |
| `ember version` | Show version, key status, and bot count. |
| `ember self-test` | Run quick checks on the PC ID, status, and update feeds. |
| `exit / quit / close` | Close Ember cleanly inside shell mode. |

## Keys

1. Visit https://ember-site-3k9.pages.dev/keys and press **Get Key**.
2. Finish the quick step on work.ink. The page watches for completion, reloads, and shows your key.
3. Limit is **one key every 2 hours** (every other hour) per network.
4. Run `ember key activate <KEY>` to lock it to your PC (your Windows MachineGuid is hashed before sending).
5. Look up any key's status anytime on the Keys page.

## Notes

Ember runs Discord bots that live on your own computer. It is not made by or connected to Discord Inc. See the [Terms](https://ember-site-3k9.pages.dev/terms), [Privacy Policy](https://ember-site-3k9.pages.dev/privacy), and [Disclaimer](https://ember-site-3k9.pages.dev/disclaimer) on the site.
