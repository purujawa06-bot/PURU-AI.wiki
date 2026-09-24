# Installation via npm

> **Best for:** Laptops, dev machines, and Termux (Android). Easiest path.
> **Difficulty:** Beginner · **Time:** ~2 minutes
> **Package:** [`@rikipurpur/puru-ai`](https://www.npmjs.com/package/@rikipurpur/puru-ai)

No Go toolchain needed. The npm package is a thin launcher — its `postinstall` script downloads the matching prebuilt `puru` Go binary from [GitHub Releases](https://github.com/purujawa06-bot/PURU-AI/releases) for your OS/arch automatically.

---

## 1. Prerequisites

| Requirement | Notes |
|-------------|-------|
| Node.js 18+ | `node --version` — only for install/launcher |
| Telegram Bot Token | From [@BotFather](https://t.me/BotFather) → `/newbot` |
| OpenAI-compatible API key | OpenAI or any compatible endpoint |

---

## 2. Install

```bash
npm i -g @rikipurpur/puru-ai
```

What happens:

1. npm installs the JS launcher (`bin/puru.js`).
2. `postinstall` (`scripts/install.js`) detects your platform:
   - `win32/x64` → `puru-windows-amd64.exe`
   - `linux/x64` → `puru-linux-amd64`
   - `linux/arm64` → `puru-linux-arm64`
   - `linux/arm` (32-bit, Termux on older phones) → `puru-linux-arm`
   - `darwin/arm64` or `darwin/x64` → matching macOS binary.
3. Downloads from `https://github.com/purujawa06-bot/PURU-AI/releases/download/v<version>/...` into `scripts/vendor/`.
4. Prints: `[puru-ai] OK` + `Next: puru setup → puru gateway`.

Verify:

```bash
puru --help
```

---

## 3. Setup (Interactive Wizard)

```bash
puru setup
```

You will be asked for:

- Telegram Bot Token
- Model base URL (default `https://api.openai.com/v1`)
- API key
- Model name (default `gpt-4o-mini`)

This writes your config to:

- Linux/macOS: `~/.puru/config.json` (`/root/.puru/config.json` as root)
- Windows: `%USERPROFILE%\.puru\config.json`
- Termux: `~/.puru/config.json`

### Non-interactive setup (CI / scripts)

```bash
TELEGRAM_BOT_TOKEN=123456:ABCDEF-your-token \
PURU_BASE_URL=https://api.openai.com/v1 \
PURU_API_KEY=sk-your-key \
PURU_MODEL=gpt-4o-mini \
puru setup --force
```

---

## 4. Run

```bash
# Run the Telegram bot (long-polling, no inbound port needed)
puru gateway

# Opt-in health check for Docker/VPS monitors
puru gateway --health --port 8080

# Local test without Telegram
puru chat "hello"
```

Then open Telegram → your bot → send `/help`.

Available bot commands:

| Command | Effect |
|---------|--------|
| `/help` | List features |
| `/clear` | Reset conversation context |
| `/token` | Token usage & cost |
| `/stop` | Force-kill the active background session |

---

## 5. Termux (Android)

Most 64-bit phones use `puru-linux-arm64`; 32-bit phones use `puru-linux-arm` — the installer picks automatically.

```bash
pkg install nodejs
npm i -g @rikipurpur/puru-ai
puru setup
puru gateway
```

Tips:

- Run under `termux-wake-lock` so the bot survives with the screen off.
- No Node.js? Download the binary directly from [Releases](https://github.com/purujawa06-bot/PURU-AI/releases) (`puru-linux-arm64` or `puru-linux-arm`), then:

```bash
chmod +x puru-linux-arm64
./puru-linux-arm64 setup
./puru-linux-arm64 gateway
```

---

## 6. Installer Environment Variables

| Variable | Purpose | Default |
|----------|---------|---------|
| `PURU_AI_VERSION` | Pin a version (e.g. `v3.0.0` or `3.0.0`) | Package version |
| `PURU_AI_REPO` | Fork/override source repo | `purujawa06-bot/PURU-AI` |
| `PURU_AI_BINARY` | Use a local binary, skip download | — |
| `PURU_AI_SKIP_DOWNLOAD` | `1` = skip download (CI / offline) | — |
| `PURU_AI_CACHE` | Custom binary cache dir | `~/.puru/bin` |

Examples:

```bash
# Install a specific version
PURU_AI_VERSION=v3.0.0 npm i -g @rikipurpur/puru-ai

# Offline / use your own binary
PURU_AI_BINARY=/usr/local/bin/puru npm i -g @rikipurpur/puru-ai
```

---

## 7. Updating & Uninstalling

```bash
# Update
npm update -g @rikipurpur/puru-ai

# Force re-download the binary
npm rebuild -g @rikipurpur/puru-ai

# Uninstall
npm uninstall -g @rikipurpur/puru-ai
```

> Config (`~/.puru/config.json`), memory (`memory/MEMORY.md`), and history are **preserved** across updates.

---

## 8. Troubleshooting

| Symptom | Fix |
|---------|-----|
| `binary not found` | `npm rebuild -g @rikipurpur/puru-ai`, or set `PURU_AI_BINARY=/path/to/puru` |
| `FAILED: ...` during install | Check the release exists at `github.com/purujawa06-bot/PURU-AI/releases`; check network/proxy |
| `Unsupported OS / arch` | See [[Binary installation\|Installation-via-Binary-Windows-Linux]] and download manually |
| `Conflict — another instance is using the token` | Only one `puru gateway` per token |
| `unauthorized` from Telegram | Wrong token — regenerate via @BotFather, re-run `puru setup` |

---

## Next Steps

- [[Configuration Reference (example.config.json)\|Configuration-Reference]] — tune every key.
- [[Installation via Docker\|Installation-via-Docker]] — for 24/7 servers.
