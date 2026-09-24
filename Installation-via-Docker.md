# Installation via Docker

> **Best for:** VPS, homelab, Raspberry Pi, or any 24/7 server.
> **Difficulty:** Beginner · **Time:** ~5 minutes

Docker is the **recommended** way to run PURU-AI in production. The image is published to GitHub Container Registry (GHCR) on every release — lightweight (Alpine-based, ~50 MB heap cap), self-contained, and restart-friendly.

---

## 1. Prerequisites

| Requirement | Notes |
|-------------|-------|
| Docker 24+ | `docker --version` to verify |
| Telegram Bot Token | From [@BotFather](https://t.me/BotFather) → `/newbot` |
| OpenAI-compatible API key | OpenAI, or any compatible endpoint |
| 256 MB RAM minimum | 512 MB recommended |

---

## 2. How the Image Works

From [`Dockerfile`](https://github.com/purujawa06-bot/PURU-AI/blob/main/Dockerfile):

- **Build stage:** `golang:1.26-alpine` compiles a static Go binary with `CGO_ENABLED=0 -trimpath -ldflags="-s -w"`.
- **Runtime stage:** `alpine:3.20` + `ca-certificates` + `tzdata` only. No Node.js, no frontend.
- **Memory profile:** `ENV GOMEMLIMIT=50MiB` plus `debug.SetMemoryLimit` in `main.go`.
- **Persistence:** `VOLUME ["/root/.puru"]` — config, memory, and skills live here.
- **Entrypoint:** `CMD ["/app/puru-ai", "--config", "/root/.puru/config.json"]`.

---

## 3. Quick Start (GHCR Image)

### Step 1 — Create a data volume

```bash
docker volume create puru-data
```

### Step 2 — Run the container

```bash
docker run -d \
  --name puru-ai \
  --restart unless-stopped \
  -e TELEGRAM_BOT_TOKEN="123456:ABCDEF-your-token-here" \
  -v puru-data:/root/.puru \
  ghcr.io/purujawa06-bot/puru-ai:latest
```

### Step 3 — Write your config

The first boot creates `/root/.puru/` inside the volume. Copy your config in:

```bash
# Download the template
curl -fsSL https://raw.githubusercontent.com/purujawa06-bot/PURU-AI/main/example.config.json -o config.json

# Edit telegram_bot_token, model.api_key, etc.
nano config.json

# Copy into the volume
docker cp config.json puru-ai:/root/.puru/config.json

# Restart to apply
docker restart puru-ai
```

### Step 4 — Verify

```bash
docker logs -f puru-ai
```

Expected output: polling started, no `Conflict` errors. Then open Telegram → your bot → send `/help`.

---

## 4. Build from Source (Optional)

```bash
git clone https://github.com/purujawa06-bot/PURU-AI.git
cd PURU-AI
docker build -t puru-ai:local .
docker run -d \
  --name puru-ai \
  --restart unless-stopped \
  -v puru-data:/root/.puru \
  puru-ai:local
```

---

## 5. Health Check (Opt-in)

The gateway uses **long-polling by default** — no inbound port needed. For Docker/VPS monitors, enable the health endpoint:

```bash
docker run -d \
  --name puru-ai \
  --restart unless-stopped \
  -p 8080:8080 \
  -v puru-data:/root/.puru \
  ghcr.io/purujawa06-bot/puru-ai:latest \
  --config /root/.puru/config.json --health --port 8080
```

> Set `"host": "0.0.0.0"` and `"port": 8080` in `config.json`. See [[Configuration Reference|Configuration-Reference]].

---

## 6. Common Operations

```bash
# Follow logs
docker logs -f puru-ai

# Restart
docker restart puru-ai

# Update to latest release
docker pull ghcr.io/purujawa06-bot/puru-ai:latest
docker stop puru-ai && docker rm puru-ai
docker run -d --name puru-ai --restart unless-stopped \
  -v puru-data:/root/.puru \
  ghcr.io/purujawa06-bot/puru-ai:latest

# Open a shell inside
docker exec -it puru-ai sh

# Backup memory + config
docker run --rm -v puru-data:/data -v $(pwd):/backup \
  alpine tar czf /backup/puru-backup.tar.gz -C /data .
```

---

## 7. Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `Conflict 3x — another instance is using the token` | Two bots polling with the same token | Stop the other instance; only one gateway per token |
| `getUpdates: unauthorized` | Wrong `telegram_bot_token` | Regenerate via @BotFather, update `config.json` |
| Config not found | Volume empty | `docker cp config.json puru-ai:/root/.puru/config.json` then restart |
| OOM killed | Host too small | Give at least 256 MB; check `exec_memory_mb` in config |
| Timezone wrong | No TZ set | `-e TZ=Asia/Jakarta` |

---

## Next Steps

- [[Configuration Reference (example.config.json)|Configuration-Reference]] — tune every key.
- [[Installation via Binary|Installation-via-Binary-Windows-Linux]] — run without Docker.
