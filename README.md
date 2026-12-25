# Ember

**A terminal hoster for Discord bots on Windows.** Ember keeps every bot running as a supervised
process, streams its logs to disk, restarts it when it crashes, and gates the whole fleet behind a
license key issued by the Ember site.

- **Website:** https://ember-site-3k9.pages.dev
- **Get a key:** https://ember-site-3k9.pages.dev/keys
- **Download:** [latest release](https://github.com/iprovidetheimportance/ember/releases/latest)
- **Docs:** https://ember-site-3k9.pages.dev/docs

> This repository ships the README and the release binaries (GitHub Releases). The website lives at
> the URL above; the source is not published here.

## Platforms

| Platform | Status |
| --- | --- |
| **Windows x64** | **Available** — Windows 10 1809 or later |
| Linux x64 | Coming soon — glibc 2.31+ |
| macOS | Not available, and not planned |

## Download

Grab the latest build from [Releases](https://github.com/iprovidetheimportance/ember/releases/latest),
or directly:

```powershell
Invoke-WebRequest `
  -Uri "https://github.com/iprovidetheimportance/ember/releases/download/v2.0.0/ember-2.0.0-win-x64.exe" `
  -OutFile "ember-2.0.0-win-x64.exe"

Get-FileHash .\ember-2.0.0-win-x64.exe -Algorithm SHA256
```

**v2.0.0** — `ember-2.0.0-win-x64.exe` · 99,736,064 bytes (95.1 MB)

```text
SHA-256  81df02e9d6098bd389193bb2a6abb20262f8814b28a2a94d8c36a6e80ba0077d
```

The hash printed by PowerShell must match the digest above character for character. `ember update`
performs the same check automatically and refuses to install anything that does not match.

> The binary is not code-signed, so Windows SmartScreen may warn on first launch
> ("More info → Run anyway"). Verify the SHA-256 before running it.

## Quick start

```powershell
# 1. Get a key at https://ember-site-3k9.pages.dev/keys, then bind it to this machine:
.\ember-2.0.0-win-x64.exe key activate EMB-XXXX-XXXX-XXXX-XXXX

# 2. Register a bot
.\ember-2.0.0-win-x64.exe add moderation --dir C:\bots\moderation --cmd "node index.js"

# 3. Give it its token (stored locally, masked in every listing)
.\ember-2.0.0-win-x64.exe env moderation --set DISCORD_TOKEN=your-token-here

# 4. Start everything under supervision
.\ember-2.0.0-win-x64.exe up

# 5. Watch the fleet
.\ember-2.0.0-win-x64.exe list
.\ember-2.0.0-win-x64.exe logs moderation --follow
```

Rename `ember-2.0.0-win-x64.exe` to `ember.exe` (and add its folder to `PATH`) if you want the
short `ember …` commands shown below.

## Commands

| Command | What it does |
| --- | --- |
| `ember key activate <KEY>` | Bind a license key to this machine (first activation wins). |
| `ember key status` | Show state, tier, machine fingerprint and last use. |
| `ember key deactivate` | Drop the locally stored key. |
| `ember add <name> --dir <path> [--cmd "..."]` | Register a bot. Default command: `node index.js`. |
| `ember remove <name>` | Unregister a bot (its log file is kept). |
| `ember up [name…]` | Start bots under supervision — all registered bots by default. |
| `ember down [name…]` | Stop running bots. |
| `ember restart <name>` | Stop and start one bot. |
| `ember list` | Dashboard: state, uptime, restarts, directory, host stats. |
| `ember logs <name> [--follow]` | Print or tail a bot's log. |
| `ember env <name> [--set K=V] [--unset K]` | Inspect or edit a bot's environment (values masked). |
| `ember backup <name>` | Zip the bot folder into `.ember/backups/<name>-<timestamp>.zip`. |
| `ember update [--dry-run] [--force]` | Self-update from GitHub Releases (see below). |
| `ember version` | Build, manifest source, state, key and fleet summary. |
| `ember self-test` | Verify the manifest, status feed and a full key round-trip. |
| `ember help` | Command list. |

Aliases: `start` = `up`, `stop` = `down`, `ls` / `status` = `list`, `rm` = `remove`.

### Supervision

- Each bot runs as its own child process with stdout/stderr captured to `.ember/logs/<name>.log`.
- A bot that exits is restarted with backoff (2s → 4s → 8s … capped at 30s) for up to
  **10 restarts** per crash window; after that Ember stops looping and prints the last log lines.
- PIDs are persisted to `.ember/state.json`, so `ember list` from another terminal sees bots
  started by a supervisor running elsewhere.
- `ember down` shuts down the supervisor and its children cleanly.

## License keys

Keys are issued by the website and validated by the exe against the same API — the two ends share
one key store (Workers KV in production).

1. Open https://ember-site-3k9.pages.dev/keys and request a key (one email → one `EMB-…` key,
   rate-limited to 5 keys per hour per address; currently free, starter tier).
2. `ember key activate <KEY>` reads a stable machine id (Windows `MachineGuid`, hashed with SHA-256
   before it leaves your machine) and sends it with the key.
3. **First activation binds the key to that machine.** Any other machine is refused with
   `hwid-mismatch`. The site's key lookup shows the binding fingerprint and activation checkpoints.
4. Fleet commands re-validate the key against the site (5-minute cache), so a revoked key stops
   working without reinstalling.
5. Keys are personal and non-transferable. Use `ember key deactivate` before moving a key — the
   binding is server-side, so a bound key stays bound to the first machine.

Check any key's status at https://ember-site-3k9.pages.dev/keys without signing in.

## Updates — via GitHub Releases

`ember update` pulls updates straight from this repository's **GitHub Releases**:

1. It reads `GET https://api.github.com/repos/iprovidetheimportance/ember/releases/latest`
   (tag `vX.Y.Z`, asset `ember-*-win-x64.exe`, and the asset's SHA-256 digest).
   If GitHub is unreachable it falls back to the site manifest
   `GET https://ember-site-3k9.pages.dev/api/version`, which points at the same asset and digest.
2. The asset is downloaded and its SHA-256 recomputed. A mismatch — or a release without a digest —
   aborts with **exit code 2** and nothing is installed.
3. The verified binary is saved to `.ember/artifacts/`. Because Windows cannot overwrite a running
   exe, Ember stages `ember-….exe.new` beside the current binary and spawns a detached helper that
   swaps it in after the process exits.
4. Restart Ember and the new version is live.

```powershell
ember update --dry-run   # show what would be installed (no download)
ember update             # download -> verify SHA-256 -> stage swap
ember update --force     # reinstall the latest release in place (repair)
ember version            # build, manifest source, state, key, fleet
```

> `--force` re-downloads the latest release even if you are already on that version. It is the
> quickest way to repair a damaged install.

Publishing a release (maintainers): `updater/publish.mjs` hashes the exe, rewrites the site's
release manifest (`lib/releases.ts`) and creates/updates the GitHub release `v<version>` with the
artifact attached:

```powershell
node updater/publish.mjs dist\ember-2.0.0-win-x64.exe --notes "What changed in this release."
```

## Environment variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `EMBER_MANIFEST` | `https://ember-site-3k9.pages.dev` | Site base URL used for key validation and as the update fallback. |
| `EMBER_GITHUB` | `iprovidetheimportance/ember` | Repository whose latest GitHub Release is the primary update source. |
| `EMBER_HOME` | `./.ember` | State directory (`state.json`, `hwid.json`, `logs/`, `backups/`, `artifacts/`). |

## State layout

```text
.ember/
  state.json          key binding + registered bots + restart counters + pids
  hwid.json           hashed machine id (the raw value never leaves the machine)
  logs/<name>.log     per-bot stdout/stderr, timestamped
  backups/            ember backup output (*.zip)
  artifacts/          verified update downloads
```

Delete `.ember/` to reset the hoster; your bot folders and their files on disk are untouched.

## Site & API

The website (https://ember-site-3k9.pages.dev) is a static Next.js export on Cloudflare Pages with
Pages Functions for the API:

| Endpoint | Returns |
| --- | --- |
| `GET /api/version?channel=stable&current=2.0.0` | `latest`, `artifactUrl` (GitHub Releases asset), `sha256`, `sizeBytes`, `notes`, `updateAvailable`, `updateKind` |
| `GET /api/status` | Overall health, per-service status, 90-day uptime history, incidents |
| `GET /api/key?key=EMB-…` | Key status: tier, bound/unbound/revoked, machine fingerprint, activation checkpoints |
| `POST /api/key` `{ "action": "create", "email": "…" }` | Issues a new key |
| `POST /api/key` `{ "action": "validate", "key": "…", "hwid": "…", "version": "…" }` | Validates/binds a key for the exe |

All key routes are `Cache-Control: no-store`.

## Scope & legal

Ember is a **process supervisor for Discord bots that you run and own**. It does not inject into
other processes, bypass platform security, or interfere with software you do not own, and it is not
affiliated with, endorsed by, or sponsored by Discord Inc. There is no support channel or support
email — see the site's
[Terms](https://ember-site-3k9.pages.dev/terms),
[Privacy Policy](https://ember-site-3k9.pages.dev/privacy) and
[Disclaimer](https://ember-site-3k9.pages.dev/disclaimer) for the rules that apply to the site,
the exe and keys.
