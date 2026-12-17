---
id: "xqcherry/codex-webui"
name: "xqcherry/Codex-WebUI"
url: "https://github.com/xqcherry/Codex-WebUI"
date: "2026-12-17"
source: "GitHub Trending"
category: "github_discovery"
kind: "mcp_server"
compatibility: 92
momentum: 58
risk: 32
integration_effort: 44
expected_gain: 87
composite: 75
replacement_target: ""
related_articles: [{"title":"dingjiai/agent-onboard","date":"2026-12-14","topic":"AI dev tools","similarity":0.276,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI dev tools/2026-12-14/13-dingjiai-agent-onboard.md"},{"title":"Show HN: Minimail – A Gmail client for multiple accounts and AI agents","date":"2026-12-08","topic":"AI agents","similarity":0.228,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI agents/2026-12-08/07-show-hn-minimail-a-gmail-client-for-multiple-accounts-and-ai-agents.md"},{"title":"I ran the same Halloween animation prompt through five coding agents on one local Qwen model","date":"2026-11-13","topic":"Local LLMs","similarity":0.205,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/Local LLMs/2026-11-13/15-i-ran-the-same-halloween-animation-prompt-through-five-coding-agents-o.md"}]
pros: ["Recently updated (2026-12-17)","MIT license","4 GitHub stars","GitHub Actions/CI detected"]
cons: ["May require elevated privileges"]
readme_quality: 100
has_ci: true
has_tests: true
setup_steps_count: 2
dependency_files: [{"name":"package.json","summary":"deps @fastify/cookie, @fastify/static, @xmldom/xmldom, fastify, node-pty, smol-toml, zod, @radix-ui/react-dialog; scripts build, start, open, dev, verify, test:continuity, test:isolated, test:e2e"}]
install_commands: ["docker compose build","docker compose run --rm --entrypoint codex codex-webui login --device-auth","docker compose up -d","docker compose exec codex-webui node apps/bff/open.mts --link"]
risk_flags: ["May require elevated privileges"]
status: "new"
---

# xqcherry/Codex-WebUI

A local-only web UI for Codex CLI that uses the same sessions stored on your machine. Your conversations stay local—no account sync, cloud tasks, or shared history. Includes a desktop-style interface with approvals, diffs, file previews, and read-only Git.

URL: https://github.com/xqcherry/Codex-WebUI

## Why it matters
You saved an article on 2026-12-14 about AI dev tools; this candidate overlaps with "dingjiai/agent-onboard" and may turn that reading into a practical workflow improvement.

## Pros
+ Recently updated (2026-12-17)
+ MIT license
+ 4 GitHub stars
+ GitHub Actions/CI detected

## Cons
- May require elevated privileges

## Repository Inspection
README quality: 100/100
CI detected: yes
Tests mentioned: yes
Setup steps estimate: 2

Dependency files:
- package.json: deps @fastify/cookie, @fastify/static, @xmldom/xmldom, fastify, node-pty, smol-toml, zod, @radix-ui/react-dialog; scripts build, start, open, dev, verify, test:continuity, test:isolated, test:e2e

Install commands found:
- docker compose build
- docker compose run --rm --entrypoint codex codex-webui login --device-auth
- docker compose up -d
- docker compose exec codex-webui node apps/bff/open.mts --link

Risk flags:
- May require elevated privileges

## Install
Nothing runs automatically. Review the upstream README before running any install command.

## README
# Codex Web UI

**An open-source web workspace for Codex CLI.**

[![GitHub Releases](https://img.shields.io/badge/GitHub-Releases-24292f?logo=github)](https://github.com/xqcherry/Codex-WebUI/releases)
[![Platform: Linux x64](https://img.shields.io/badge/platform-Linux%20x64-2563eb?logo=linux&logoColor=white)](#quick-start)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

**English** · [简体中文](README.zh-CN.md)

Codex Web UI brings Codex CLI to the browser on Linux. Chat with Codex, edit files, run tests, review diffs and commit changes without leaving the workspace.

The service runs on the Linux machine that hosts your project and uses its existing Codex CLI login, configuration and conversation history. For remote development, connect through SSH port forwarding while your code and terminal stay on the server.

- **Development tools** — Browse and edit files, run an interactive terminal, review Git diffs and stage individual hunks.
- **Parallel work** — Manage conversations and subagents, isolate changes with Git worktrees and schedule recurring tasks.
- **Models and extensions** — Switch models, manage permissions, use Skills and MCP, and browse 54 slash commands.

[Overview](docs/overview.md) · [Features](docs/features.md) · [Commands](docs/commands.md) · [Architecture](docs/architecture.md) (中文)

## Quick start

**Requirements:** Linux x86_64, Node.js 24.12+, an authenticated Codex CLI, system Python 3 with PyGObject and GTK 3, `flock`, `curl`, and a default browser. Git integration also needs Git, bubblewrap, and unprivileged user namespaces.

Install as your regular user, without sudo:

```sh
(tmp=$(mktemp) && trap 'rm -f -- "$tmp"' EXIT && curl -fsSL https://github.com/xqcherry/Codex-WebUI/releases/latest/download/install-codex-webui.sh -o "$tmp" && bash "$tmp")
```

Open **Codex Web UI** from the application menu. Change the language in **Settings → Appearance & Interaction → Language**.

**Offline:** Download the archive, SHA-256 file and installer from [one release](https://github.com/xqcherry/Codex-WebUI/releases/latest). Run `bash install-codex-webui.sh --from-dir .` in the download directory.

### Docker Compose

Run from the repository root on Linux x64 with Docker Engine and Compose v2:

```sh
cp .env.example .env    # optional
docker compose build
docker compose run --rm --entrypoint codex codex-webui login --device-auth
docker compose up -d
docker compose exec codex-webui node apps/bff/open.mts --link
```

Open the local URL printed by the last command. Set `CODEX_WEBUI_PORT` in `.env` to override port `43101`.

## Screenshots

![Project sidebar, conversation and model picker](docs/screenshots/workspace.png)

| Review the Git diff | Browse commands with `/` |
| :---: | :---: |
| ![Review the Git diff](docs/screenshots/review.png) | ![Browse commands with `/`](docs/screenshots/commands.png) |

### Tasks and project tools

| Task center · `/agents` | Syntax preview · `/theme` |
| :---: | :---: |
| ![Task center · `/agents`](docs/screenshots/agents.png) | ![Syntax preview · `/theme`](docs/screenshots/theme.png) |

| Migration sources · `/import` | Create a preset · `/presets` |
| :---: | :---: |
| ![Migration sources · `/import`](docs/screenshots/import.png) | ![Create a preset · `/presets`](docs/screenshots/presets.png) |

### Mobile · Dark mode

| Arrange title fields | Migration steps | Code themes |
| :---: | :---: | :---: |
| ![Arrange title fields](docs/screenshots/title-mobile.png) | ![Migration steps](docs/screenshots/import-mobile.png) | ![Code themes](docs/screenshots/theme-mobile.png) |

---

[Docker](docs/docker.md) · [Installation and maintenance](docs/installation.md) · [MIT License](LICENSE)

