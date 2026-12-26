---
id: "yetone/alma"
name: "yetone/alma"
url: "https://github.com/yetone/alma"
date: "2026-12-26"
source: "GitHub Trending"
category: "github_discovery"
kind: "mcp_server"
compatibility: 100
momentum: 100
risk: 22
integration_effort: 44
expected_gain: 95
composite: 90
replacement_target: ""
related_articles: [{"title":"Show HN: AgentKit – Sandboxing AI agents with Linux namespaces","date":"2026-12-02","topic":"AI agents","similarity":0.217,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI agents/2026-12-02/07-show-hn-agentkit-sandboxing-ai-agents-with-linux-namespaces.md"},{"title":"aswin-kevin/orchestrix","date":"2026-11-18","topic":"AI dev tools","similarity":0.214,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI dev tools/2026-11-18/13-aswin-kevin-orchestrix.md"},{"title":"Show HN: Agent Instincts – judgment reflexes for AI coding agents","date":"2026-12-12","topic":"AI agents","similarity":0.203,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI agents/2026-12-12/07-show-hn-agent-instincts-judgment-reflexes-for-ai-coding-agents.md"}]
pros: ["Recently updated (2026-12-26)","MIT license","5730 GitHub stars","GitHub Actions/CI detected"]
cons: ["No obvious v1 warning, still review upstream code before use"]
readme_quality: 85
has_ci: true
has_tests: true
setup_steps_count: 2
dependency_files: [{"name":"package.json","summary":"package metadata could not be parsed"}]
install_commands: ["pnpm install","pnpm build:server              # bin/server.mjs, the alma-server bundle","pnpm exec vitest run                 # Node server and shared TypeScript","pnpm typecheck"]
risk_flags: []
status: "new"
---

# yetone/alma

AI agent harness and the GUI client for herdr on macOS, Windows, Linux, iPhone and Android

URL: https://github.com/yetone/alma

## Why it matters
You saved an article on 2026-12-02 about AI agents; this candidate overlaps with "Show HN: AgentKit – Sandboxing AI agents with Linux namespaces" and may turn that reading into a practical workflow improvement.

## Pros
+ Recently updated (2026-12-26)
+ MIT license
+ 5730 GitHub stars
+ GitHub Actions/CI detected

## Cons
- No obvious v1 warning, still review upstream code before use

## Repository Inspection
README quality: 85/100
CI detected: yes
Tests mentioned: yes
Setup steps estimate: 2

Dependency files:
- package.json: package metadata could not be parsed

Install commands found:
- pnpm install
- pnpm build:server              # bin/server.mjs, the alma-server bundle
- pnpm exec vitest run                 # Node server and shared TypeScript
- pnpm typecheck

Risk flags:
- none detected

## Install
Nothing runs automatically. Review the upstream README before running any install command.

## README
# Alma

Alma is an AI agent harness and the GUI client for [herdr](https://herdr.dev)
on macOS, Windows, Linux, iPhone and Android. It shows every Claude Code, Codex
and pi agent as a chat, tells you which one needs you, and lets you answer from
your desk or your phone. It also has its own agent with every major model
provider, skills, MCP, a built-in browser and local memory.

**Download**: installers for macOS, Windows and Linux, the Android APK and the
iPhone beta (TestFlight) are at [alma.now](https://alma.now/#download). You
don't need to build anything. The docs are there too.

## Repository layout

| Path | What it is |
| --- | --- |
| `desktop-native/` | The desktop app: Go + [Mygo](https://github.com/egoist/mygo) (vendored and patched in `third_party/mygo`), native windows on macOS, Windows and Linux |
| `electron/` | `alma-server`, the headless Node.js backend the desktop app runs as a sidecar: REST + WebSocket API, SQLite (Drizzle), AI SDK providers, channels, relay and push |
| `server-go/` | The Go port of `alma-server`; it owns the port and runs the Node server as a child for what is not ported yet |
| `ios-native/` | iOS / iPadOS app (Swift 6, SwiftUI) |
| `android-native/` | Android app (Kotlin, Jetpack Compose) |
| `relay-server/` | Deployment of the end-to-end encrypted relay that connects phones to a desktop |
| `shared/` | Contracts the backend and the clients share: locales, the thread ledger spec, relay E2E, API types, themes |
| `website/` | alma.now and its docs |
| `postmortem/` | Incident write-ups. Read the related ones before changing an area |

## Building

Requirements: Go (version in `desktop-native/go.mod`), Node.js 22+, pnpm 10.

```sh
pnpm install
pnpm build:server              # bin/server.mjs, the alma-server bundle
cd desktop-native && go run .  # the desktop app; it starts alma-server on 23001+
```

Packaging: `desktop-native/scripts/package.sh` (see `desktop-native/PACKAGING.md`).

Mobile:

```sh
cd ios-native && xcodegen generate && open Alma.xcodeproj
cd android-native && ./gradlew :app:assembleDebug
```

## Tests

```sh
cd desktop-native && go test ./...   # desktop
cd server-go && go test ./...        # Go server
pnpm exec vitest run                 # Node server and shared TypeScript
pnpm typecheck
cd android-native && ./gradlew :app:testDebugUnitTest
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security issues privately as described in [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE). Bundled third-party code keeps its own license: see `desktop-native/THIRD_PARTY_NOTICES.md` and the `LICENSE` files next to vendored code.

