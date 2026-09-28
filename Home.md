# PURU-AI Wiki

Welcome to the official **PURU-AI** documentation.

**PURU-AI** is a lightweight, high-performance AI assistant for Telegram, engineered in Go. It bridges OpenAI-compatible intelligence with a robust local execution engine — a self-hosted workspace operator with local tools, skills, and smart memory.

[![Go Version](https://img.shields.io/badge/Go-1.26+-00ADD8?style=flat&logo=go&logoColor=white)](https://golang.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/purujawa06-bot/PURU-AI/blob/main/LICENSE)
[![Docker Image](https://img.shields.io/badge/Docker-GHCR-blue?logo=docker&logoColor=white)](https://github.com/purujawa06-bot/PURU-AI/pkgs/container/puru-ai)
[![npm](https://img.shields.io/npm/v/@rikipurpur/puru-ai?label=npm&logo=npm)](https://www.npmjs.com/package/@rikipurpur/puru-ai)

---

## ✨ Key Highlights

- ⚡ **Minimalist & Fast** — Single Go binary with ~50 MB heap cap. No heavy runtimes.
- 🛠️ **Local Tool Intelligence** — Native file operations, shell execution, and web navigation.
- 🧠 **Smart Context Management** — Long-term memory via `memory/MEMORY.md` + auto-summarized history in `memory/context/`.
- 🧩 **Skills System** — Picoclaw-style `skills/*/SKILL.md` catalog with `find-skills` + `skill-creator` builtins.
- 🔄 **Async Process Control** — Background tasks with real-time polling and termination.
- 🔒 **Security First** — Workspace restriction and memory-capped execution.
- 🐳 **Cloud Ready** — Pre-configured for Docker and GitHub Container Registry (GHCR).

## 📚 Documentation Index

Choose your installation path, then configure:

| # | Guide | Best for |
|---|-------|----------|
| 1 | [[Installation via Docker\|Installation-via-Docker]] | VPS, homelab, 24/7 hosting — recommended |
| 2 | [[Installation via Binary (Windows & Linux)\|Installation-via-Binary-Windows-Linux]] | Direct binary, no Docker / no Node.js |
| 3 | [[Installation via npm\|Installation-via-npm]] | Easiest on laptop, Termux, dev machines |
| 4 | [[Configuration Reference (example.config.json)\|Configuration-Reference]] | Full explanation of every config key |
| 5 | [[Free Blog API (Simple Tasks)\|Free-Blog-API]] | Free endpoint for simple tasks + function calling |

> **New here?** Start with [[Installation via npm\|Installation-via-npm]] for a 2-minute setup, or [[Installation via Docker\|Installation-via-Docker]] for a permanent server deployment.

## 🚀 60-Second Quick Start

```bash
npm i -g @rikipurpur/puru-ai
puru setup        # interactive wizard → writes ~/.puru/config.json
puru gateway      # run the Telegram bot (long-polling)
```

Then open Telegram, find your bot, and send `/help`.

## 🏗️ How It Works

```mermaid
graph TD
  User[Telegram User] --> Engine(PURU-AI Engine)
  Engine --> LLM{AI Model API}
  Engine --> Workspace[Local Workspace]
  Workspace --- Files[File System]
  Workspace --- Shell[Shell Exec]
  Workspace --- Skills[skills/SKILL.md catalog]
  Engine --- State[memory/MEMORY.md + memory/context + History]
```

1. **Telegram** receives your message via long-polling (no webhook / no inbound port needed).
2. **Engine** builds context from `memory/MEMORY.md` + recent history + active skills.
3. **LLM** (any OpenAI-compatible API) decides the response and tool calls.
4. **Workspace** executes local tools: file read/write/edit, shell, web search/fetch.
5. **Memory** persists what matters for future sessions.

## 🔗 Links

- **Repository:** https://github.com/purujawa06-bot/PURU-AI
- **Releases:** https://github.com/purujawa06-bot/PURU-AI/releases
- **Docker Image:** https://github.com/purujawa06-bot/PURU-AI/pkgs/container/puru-ai
- **npm Package:** https://www.npmjs.com/package/@rikipurpur/puru-ai
- **Issues:** https://github.com/purujawa06-bot/PURU-AI/issues
- **License:** MIT — see [LICENSE](https://github.com/purujawa06-bot/PURU-AI/blob/main/LICENSE)

---
Made with ❤️ by Ricky
