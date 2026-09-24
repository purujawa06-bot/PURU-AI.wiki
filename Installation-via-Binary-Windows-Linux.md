# Installation via Binary (Windows & Linux)

> **Best for:** Direct execution without Docker or Node.js.
> **Difficulty:** Beginner · **Time:** ~5 minutes

Prebuilt `puru` binaries are published on every [GitHub Release](https://github.com/purujawa06-bot/PURU-AI/releases) — single file, no runtime dependencies.

---

## 1. Available Assets (v3.0.0+)

| Asset | OS | Arch | Notes |
|-------|----|------|-------|
| `puru-linux-amd64` | Linux | x86_64 | Most VPS / laptops |
| `puru-linux-arm64` | Linux | ARM64 | Raspberry Pi 4/5, Ampere, modern phones |
| `puru-linux-arm` | Linux | ARMv7 | 32-bit Android (Termux), older Pi |
| `puru-darwin-amd64` | macOS | Intel | Intel Macs |
| `puru-darwin-arm64` | macOS | Apple Silicon | M1 / M2 / M3 / M4 |
| `puru-windows-amd64.exe` | Windows | x86_64 | Most Windows PCs |
| `puru-windows-arm64.exe` | Windows | ARM64 | Snapdragon / Surface ARM |
| `checksums.txt` | — | — | SHA-256 verification |

---

## 2. Linux Installation

### Step 1 — Download

Replace `v3.0.0` with the [latest release](https://github.com/purujawa06-bot/PURU-AI/releases/latest):

```bash
# AMD64 (most common)
curl -fsSL -o puru \
  https://github.com/purujawa06-bot/PURU-AI/releases/download/v3.0.0/puru-linux-amd64

# ARM64 (Raspberry Pi 4/5, Oracle Ampere, Termux 64-bit)
# curl -fsSL -o puru \
#   https://github.com/purujawa06-bot/PURU-AI/releases/download/v3.0.0/puru-linux-arm64

# ARMv7 (32-bit phones / older Pi)
# curl -fsSL -o puru \
#   https://github.com/purujawa06-bot/PURU-AI/releases/download/v3.0.0/puru-linux-arm
```

### Step 2 — Make executable & verify

```bash
chmod +x puru
./puru --help
```

### Step 3 — Initial setup (interactive wizard)

```bash
./puru setup
```

This asks for your Telegram Bot Token, model endpoint, API key, and model name, then writes `~/.puru/config.json` (or `/root/.puru/config.json` when run as root).

Non-interactive alternative for scripts / CI:

```bash
TELEGRAM_BOT_TOKEN=123456:ABCDEF-your-token \
PURU_BASE_URL=https://api.openai.com/v1 \
PURU_API_KEY=sk-your-key \
PURU_MODEL=gpt-4o-mini \
./puru setup --force
```

### Step 4 — Run the gateway

```bash
./puru gateway
```

Expected: polling starts. Open Telegram → your bot → send `/help`.

Keep it alive after logout:

```bash
nohup ./puru gateway > puru.log 2>&1 &
# or with systemd / tmux / screen
```

Opt-in health endpoint for monitors:

```bash
./puru gateway --health --port 8080
```

### Step 5 — Local test without Telegram

```bash
./puru chat "hello"
```

---

## 3. Windows Installation (PowerShell)

### Step 1 — Download

```powershell
# x64 (most PCs)
Invoke-WebRequest `
  -Uri "https://github.com/purujawa06-bot/PURU-AI/releases/download/v3.0.0/puru-windows-amd64.exe" `
  -OutFile "puru.exe"

# ARM64 (Snapdragon / Surface ARM) — use this instead:
# Invoke-WebRequest `
#   -Uri "https://github.com/purujawa06-bot/PURU-AI/releases/download/v3.0.0/puru-windows-arm64.exe" `
#   -OutFile "puru.exe"
```

Or download manually from the [Releases page](https://github.com/purujawa06-bot/PURU-AI/releases) in your browser.

### Step 2 — Setup

```powershell
.\puru.exe setup
```

This launches the interactive wizard and writes `%USERPROFILE%\.puru\config.json`.

Non-interactive (CI / scripts):

```powershell
$env:TELEGRAM_BOT_TOKEN="123456:ABCDEF-your-token"
$env:PURU_BASE_URL="https://api.openai.com/v1"
$env:PURU_API_KEY="sk-your-key"
$env:PURU_MODEL="gpt-4o-mini"
.\puru.exe setup --force
```

### Step 3 — Run

```powershell
.\puru.exe gateway
```

Keep it running: use Task Scheduler, NSSM, or simply leave the PowerShell window open. For a health endpoint:

```powershell
.\puru.exe gateway --health --port 8080
```

Local test:

```powershell
.\puru.exe chat "hello"
```

> **SmartScreen notice:** Windows may warn about an unsigned binary on first run → *More info → Run anyway*. This is normal for open-source Go binaries.

---

## 4. Verify Checksums (Recommended)

```bash
curl -fsSL https://github.com/purujawa06-bot/PURU-AI/releases/download/v3.0.0/checksums.txt -o checksums.txt
sha256sum -c checksums.txt --ignore-missing
```

On Windows (PowerShell):

```powershell
Invoke-WebRequest -Uri "https://github.com/purujawa06-bot/PURU-AI/releases/download/v3.0.0/checksums.txt" -OutFile "checksums.txt"
Get-FileHash .\puru.exe -Algorithm SHA256
# Compare with the matching line in checksums.txt
```

---

## 5. Updating

1. Download the new binary from the latest release.
2. Replace the old `puru` / `puru.exe`.
3. Restart the gateway. Your config and memory in `~/.puru/` are preserved.

```bash
# Linux example
curl -fsSL -o puru https://github.com/purujawa06-bot/PURU-AI/releases/download/v3.0.0/puru-linux-amd64
chmod +x puru
pkill -f "puru gateway"; nohup ./puru gateway > puru.log 2>&1 &
```

---

## 6. Troubleshooting

| Symptom | Fix |
|---------|-----|
| `permission denied` (Linux) | `chmod +x puru` |
| `cannot execute binary file` | Wrong arch — check `uname -m` (`x86_64` → amd64, `aarch64` → arm64, `armv7l` → arm) |
| `Conflict — another instance is using the token` | Kill the duplicate gateway; one token = one running bot |
| `unauthorized` from Telegram | Wrong token — regenerate via [@BotFather](https://t.me/BotFather) |
| Windows blocks `puru.exe` | *More info → Run anyway* |
| Config not found | Run `puru setup` first; check `~/.puru/config.json` exists |

---

## Next Steps

- [[Configuration Reference (example.config.json)|Configuration-Reference]] — every key explained.
- [[Installation via Docker|Installation-via-Docker]] — for 24/7 servers.
