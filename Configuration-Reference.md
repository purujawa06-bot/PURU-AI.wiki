# Configuration Reference (`example.config.json`)

> Complete explanation of every key in [`example.config.json`](https://github.com/purujawa06-bot/PURU-AI/blob/main/example.config.json).
> Copy it to your live config, then edit values — never commit secrets.

```bash
# Linux / VPS
curl -fsSL https://raw.githubusercontent.com/purujawa06-bot/PURU-AI/main/example.config.json -o config.json

# Then copy to the live path:
# npm / binary install → ~/.puru/config.json  (/root/.puru/config.json as root)
# Windows            → %USERPROFILE%\.puru\config.json
# Docker volume      → /root/.puru/config.json  (via docker cp)
```

Full template:

```json
{
  "telegram_bot_token": "123456:ABCDEF-replace-with-bot-token",
  "telegram_allowed_users": [],
  "model": {
    "base_url": "https://api.openai.com/v1",
    "api_key": "sk-replace-with-openai-key",
    "model": "gpt-4o-mini",
    "temperature": 0
  },
  "workspace": "/root/.puru/workspace",
  "restrict_workspace": true,
  "max_iterations": 500,
  "history_token_limit": 30000,
  "host": "0.0.0.0",
  "port": 8080,
  "tools_preview": true,
  "loop_delay_seconds": 3,
  "exec_memory_mb": 64,
  "skills_mode": "default",
  "skills_allow": []
}
```

---

## 1. Telegram

### `telegram_bot_token` — `string` · **required**

Bot API token from [@BotFather](https://t.me/BotFather) (`/newbot`).

- Format: `<bot-id>:<secret>` (e.g. `123456:ABCDEF-...`).
- The gateway uses **long-polling** (`getUpdates`), so no webhook, no domain, no inbound port is needed.
- ⚠️ **One running gateway per token.** A second instance produces `Conflict — another instance is using the token` and exits.
- If leaked: `/revoke` in @BotFather, then update the config and restart.

### `telegram_allowed_users` — `number[]` · default `[]`

Allowlist of Telegram user IDs permitted to talk to the bot.

- `[]` (empty) = **everyone** who finds the bot can chat (convenient for personal use, risky for public bots).
- `[123456789]` = only that user. Add more IDs to allow a team.
- How to find your ID: message [@userinfobot](https://t.me/userinfobot) on Telegram.
- Unknown users are ignored silently.

---

## 2. Model (`model.*`) — Any OpenAI-Compatible API

PURU-AI speaks the OpenAI chat-completions protocol, so OpenAI, Azure OpenAI, local Ollama/vLLM/LM Studio, or any compatible gateway works.

### `model.base_url` — `string` · default `"https://api.openai.com/v1"`

Base URL of the chat-completions endpoint (without trailing `/chat/completions`).

| Provider | Example `base_url` |
|----------|--------------------|
| OpenAI | `https://api.openai.com/v1` |
| Ollama (local) | `http://localhost:11434/v1` |
| LM Studio (local) | `http://localhost:1234/v1` |
| vLLM (self-hosted) | `http://your-server:8000/v1` |
| Cloudflare / gateway | Your gateway URL |

### `model.api_key` — `string` · **required**

API key sent as `Bearer` token. For local servers without auth, any non-empty placeholder (e.g. `ollama`) is fine.

### `model.model` — `string` · default `"gpt-4o-mini"`

Model identifier as the provider expects it (e.g. `gpt-4o-mini`, `gpt-4o`, `llama3.1`, `qwen2.5`).

### `model.temperature` — `number` · default `0`

Sampling temperature `0–2`. `0` = deterministic (recommended for tool/agent work); `0.7–1.0` = more creative chat.

---

## 3. Workspace & Security

### `workspace` — `string` · default `"/root/.puru/workspace"`

Root directory for **all** file operations (`read`, `write`, `edit`, `ls`). Layout (Picoclaw-style):

```text
AGENTS.md              # agent identity
SOUL.md                # personality & values
USER.md                # user profile
memory/MEMORY.md       # long-term memory (agent-written)
memory/context/*.md    # auto-summarized history (newest 20)
skills/*/SKILL.md      # skill catalog
```

Change it per install: laptop → `/home/you/.puru/workspace`, Windows → `C:\Users\you\.puru\workspace`.

### `restrict_workspace` — `boolean` · default `true`

- `true` = the agent **cannot** touch files outside `workspace`. Recommended — this is your safety net.
- `false` = full filesystem access. Only for trusted, isolated dev sandboxes.

### `exec_memory_mb` — `integer` · default `64`

Hard RAM cap per shell process (`exec` tool). Over-limit processes are killed. Raise for builds (`256`), lower for tiny VPS (`32`). The main process itself is capped at ~50 MB heap (`GOMEMLIMIT=50MiB` + `debug.SetMemoryLimit`).

---

## 4. Agent Loop Tuning

### `max_iterations` — `integer` · default `500`

Max tool-call steps per single user message before the agent stops. Prevents runaway loops. `100–200` is plenty for chat; keep `500` for long autonomous tasks.

### `history_token_limit` — `integer` · default `30000`

Token budget for conversation history injected into the prompt. Older messages are summarized into `memory/context/*.md` once over budget. Lower it for small-context models (`8000`), raise it for 128k models (`60000+`).

### `loop_delay_seconds` — `integer` · default `3`

Pause between polling/loop cycles. Lower = snappier, slightly more CPU/API calls; higher = calmer on tiny hosts.

### `tools_preview` — `boolean` · default `true`

- `true` = show tool-call previews in Telegram (transparent, great for debugging).
- `false` = silent execution, only final answers shown.

---

## 5. Gateway Network (`host` / `port`)

Only matters with `puru gateway --health --port 8080`. Default gateway needs **no open port** (outbound long-polling only).

### `host` — `string` · default `"0.0.0.0"`

Bind address for the opt-in health endpoint. `0.0.0.0` = reachable from Docker/VPS monitors; `127.0.0.1` = localhost only.

### `port` — `integer` · default `8080`

Port for the opt-in health endpoint. Must match `--port` and any Docker `-p` mapping.

---

## 6. Skills (`skills_mode` / `skills_allow`)

Controls the `skills/*/SKILL.md` catalog.

| `skills_mode` | Behavior |
|---------------|----------|
| `"default"` | Builtin skills (`find-skills`, `skill-creator`) + any skill listed in `AGENTS.md` frontmatter (`skills: [...]`) are active |
| `"off"` | All skill sections dropped from the prompt |
| `"custom"` | Only skills in `skills_allow` are active |

### `skills_allow` — `string[]` · default `[]`

Allowlist used when `skills_mode` is `"custom"`. Example:

```json
{ "skills_mode": "custom", "skills_allow": ["find-skills"] }
```

Per-request activation via `AGENTS.md` frontmatter also works:

```yaml
---
skills: [find-skills]
---
```

Removing a name (or deleting `skills/<name>/`) deactivates it.

---

## 7. Minimal & Production Examples

**Minimal (local Ollama, private bot):**

```json
{
  "telegram_bot_token": "123456:ABCDEF-your-token",
  "telegram_allowed_users": [123456789],
  "model": {
    "base_url": "http://localhost:11434/v1",
    "api_key": "ollama",
    "model": "qwen2.5",
    "temperature": 0
  },
  "workspace": "/home/you/.puru/workspace",
  "restrict_workspace": true
}
```

**Production (VPS + Docker + OpenAI):**

```json
{
  "telegram_bot_token": "123456:ABCDEF-your-token",
  "telegram_allowed_users": [123456789],
  "model": {
    "base_url": "https://api.openai.com/v1",
    "api_key": "sk-your-key",
    "model": "gpt-4o-mini",
    "temperature": 0
  },
  "workspace": "/root/.puru/workspace",
  "restrict_workspace": true,
  "max_iterations": 500,
  "history_token_limit": 30000,
  "host": "0.0.0.0",
  "port": 8080,
  "tools_preview": false,
  "loop_delay_seconds": 3,
  "exec_memory_mb": 64,
  "skills_mode": "default",
  "skills_allow": []
}
```

---

## 8. Troubleshooting Config Issues

| Symptom | Likely key | Fix |
|---------|-----------|-----|
| `unauthorized` from Telegram | `telegram_bot_token` | Regenerate via @BotFather |
| Bot replies to strangers | `telegram_allowed_users` | Set to `[your-id]` |
| `401 / invalid api key` from model | `model.api_key`, `model.base_url` | Match key to endpoint |
| `model not found` | `model.model` | Use exact provider model ID |
| Agent can't see your files | `workspace` | Point to the real path; check `restrict_workspace` |
| OOM / killed | `exec_memory_mb` | Raise to `128`/`256` or add RAM |
| Context too long / truncated | `history_token_limit` | Lower it, or use a bigger-context model |
| Skills missing | `skills_mode`, `skills_allow` | `default`, or `custom` + allowlist |

---

## Next Steps

- [[Installation via Docker|Installation-via-Docker]]
- [[Installation via Binary (Windows & Linux)|Installation-via-Binary-Windows-Linux]]
- [[Installation via npm|Installation-via-npm]]
