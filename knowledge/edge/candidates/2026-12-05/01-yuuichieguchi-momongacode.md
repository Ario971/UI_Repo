---
id: "yuuichieguchi/momongacode"
name: "yuuichieguchi/MomongaCode"
url: "https://github.com/yuuichieguchi/MomongaCode"
date: "2026-12-05"
source: "GitHub Trending"
category: "github_discovery"
kind: "mcp_server"
compatibility: 100
momentum: 56
risk: 40
integration_effort: 52
expected_gain: 87
composite: 75
replacement_target: ""
related_articles: [{"title":"Show HN: Cosh – An open-source AI agent orchestrator","date":"2026-11-10","topic":"AI agents","similarity":0.305,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI agents/2026-11-10/06-show-hn-cosh-an-open-source-ai-agent-orchestrator.md"},{"title":"aswin-kevin/orchestrix","date":"2026-11-18","topic":"AI dev tools","similarity":0.301,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI dev tools/2026-11-18/13-aswin-kevin-orchestrix.md"},{"title":"Show HN: Mimzie, an agent-neutral alternative to the Claude Suite/Claude Cowork","date":"2026-11-11","topic":"AI agents","similarity":0.288,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI agents/2026-11-11/09-show-hn-mimzie-an-agent-neutral-alternative-to-the-claude-suite-claude.md"}]
pros: ["Recently updated (2026-12-05)","MIT license","3 GitHub stars","GitHub Actions/CI detected"]
cons: ["No clear install command found in README","README includes remote script execution pattern","README mentions credentials or API tokens"]
readme_quality: 85
has_ci: true
has_tests: true
setup_steps_count: 1
dependency_files: [{"name":"package.json","summary":"deps typescript, @types/node, @types/react, vitest, vite, rolldown, esbuild, ink-testing-library; scripts test, test:reuse, test:tlc-deep, test:setup, test:load, test:e2e, test:packaging, calibrate:offloop"}]
install_commands: []
risk_flags: ["README includes remote script execution pattern","README mentions credentials or API tokens"]
status: "new"
---

# yuuichieguchi/MomongaCode

An open-source AI coding agent designed to unlock the full potential of LLMs through intelligent context management, adaptive memory, and efficient tool use.

URL: https://github.com/yuuichieguchi/MomongaCode

## Why it matters
You saved an article on 2026-11-10 about AI agents; this candidate overlaps with "Show HN: Cosh – An open-source AI agent orchestrator" and may turn that reading into a practical workflow improvement.

## Pros
+ Recently updated (2026-12-05)
+ MIT license
+ 3 GitHub stars
+ GitHub Actions/CI detected

## Cons
- No clear install command found in README
- README includes remote script execution pattern
- README mentions credentials or API tokens

## Repository Inspection
README quality: 85/100
CI detected: yes
Tests mentioned: yes
Setup steps estimate: 1

Dependency files:
- package.json: deps typescript, @types/node, @types/react, vitest, vite, rolldown, esbuild, ink-testing-library; scripts test, test:reuse, test:tlc-deep, test:setup, test:load, test:e2e, test:packaging, calibrate:offloop

Install commands found:
- none detected

Risk flags:
- README includes remote script execution pattern
- README mentions credentials or API tokens

## Install
Nothing runs automatically. Review the upstream README before running any install command.

## README
# MomongaCode

MomongaCode is an open-source coding agent for the terminal built around **verifiable boundaries**: a built-in **Z3 SMT solver** (WASM), **44 TLA+ specifications** (`284M+` TLC states checked), and an **OS-enforced sandbox with an SNI-verifying egress proxy**. It runs with local or hosted models and lets you inspect every prompt token live with `/inspect`. The command is `momonga`.

![MomongaCode demo](docs/assets/momongacode-demo.gif)

## Try it in 30 seconds (no API key required)

Start `momonga` in any folder to run Z3 permission proofs—including Claude Code `.claude/settings.json` and OpenCode `opencode.json`—or test your OS sandbox boundaries live on this host without configuring a model:

```sh
momonga
```

Inside the terminal UI:

```text
/policy verify --file .claude/settings.json
/policy verify --file opencode.jsonc --format opencode-json
/sandbox check
```

## Installation

macOS and Linux:

```sh
curl -fsSL https://momongacode.com/install.sh | bash
```

Windows, in PowerShell:

```powershell
irm https://momongacode.com/install.ps1 | iex
```

Both installers verify release checksums against an embedded Ed25519 public key before installing. Prebuilt binaries are also available on [GitHub Releases](https://github.com/yuuichieguchi/MomongaCode/releases); see [CONTRIBUTING.md](CONTRIBUTING.md) to build from source.

Open an interactive session with `momonga`, or run a one-shot prompt with `momonga -p "explain what this repository does"`. See [Getting Started](https://momongacode.com/docs/getting-started) to connect a local server, subscription account, or API key—including `Use Google Antigravity` in `/login` to run sessions through your local Antigravity CLI (`agy`, also exposed to editors via `momonga acp`).

## Why MomongaCode?

- **Built-in Z3 & TLA+ verification.** Prove permission rules, skill contracts, and taint reachability with Z3 (`/policy verify`, including offline `--file` checks for external settings and counterexample replay against the real TypeScript decision function), backed by `44` TLA+ specs (`579` configurations, `284,320,150` TLC states). See [Formal verification](https://momongacode.com/docs/formal-verification) for real defects caught by verification.
- **OS-enforced sandbox & honest threat model.** Seatbelt (macOS), bubblewrap (Linux), and Windows MXC (`PowerShell` tool), paired with a per-command SNI-verifying egress proxy, HMAC-chained execution ledgers (`/trace verify`), and live host checks (`/sandbox check`). See [Threat model](https://momongacode.com/docs/threat-model) for what is enforced and what is accepted by design.
- **Runtime security & local guard models.** Enforce VIGIL trace contracts and SkillGuard dynamic confinement (`/skills inspect`), run built-in local classifiers for `auto` mode (`/auto-mode`) and automatic memory review (`/memory auto model`), and use choice-only judging models (`system-one`) with post-turn completion conditions.
- **Live token & cache inspection.** Prompt cache prefix stability, tool deferral, and concise output formatters are on by default. Inspect wire-level prompt-cache prefix diffs live with `/inspect` (`Ctrl+X i`), or measure runs with `momonga eval`.
- **Provenance-sealed memory & capability-aware prompts.** Taint-tracked, HMAC-sealed memories (`/memory verify`) decay automatically and check freshness against bound files and commits. System prompts adapt deterministically to each server and model's capabilities without model-name branches.
- **A real terminal inside the session.** Run `/terminal` to open your `$SHELL` in the lower half of the fullscreen UI, switch focus with `ctrl+x t` (`ctrl+x ctrl+x` sends `ctrl+x`, `ctrl+x c` copies selection), and close it with `/terminal close`. Each new terminal states its boundary when opened: `Your permission rules do not apply to commands typed in this terminal; the product's home and your keychains stay protected.` (macOS and Linux fullscreen mode; not available on Windows or in screen-reader mode.)
- **macOS Desktop Computer Use (`/computer-use`).** Off by default; run `/computer-use on` inside an interactive session to drive GUI-only macOS apps via Accessibility APIs and a dedicated live viewer window (`ScreenCaptureKit`), with per-app approvals, `Take control` / `Resume`, ephemeral screenshots, and instant `/computer-use stop` / `Esc`.
- **Hooks, MCP & inter-session messaging.** Install integration files in `~/.momonga/hooks/` (13 hook events, including `PermissionRequest` and `async` hooks) and `~/.momonga/mcp/` (`headersHelper`, server instructions, deferred tools), inspected via `/hooks` and `/mcp`. Discover and message live peer sessions via `/sessions`, `/rename`, and `/sessions send`, or tune writing clarity with `/style` and `/polish`.

## Documentation

Full guides and reference documentation live on the official website:

- [Documentation & Guide](https://momongacode.com/docs/)
- [Formal verification](https://momongacode.com/docs/formal-verification)
- [Configuration](https://momongacode.com/docs/configuration)
- [Judging models](https://momongacode.com/docs/judging-models)
- [CLI & Settings Reference](https://momongacode.com/docs/reference/)
- [Threat model](https://momongacode.com/docs/threat-model)

## Contributing

Pull requests on GitHub are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for source build and test instructions, and [SECURITY.md](SECURITY.md) for reporting vulnerabilities.

## License

MomongaCode is open source under the MIT License; see [`LICENSE`](LICENSE).

Release builds bundle ripgrep (MIT or Unlicense); see [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md).

## Disclaimer

MomongaCode is provided "as is", without warranty of any kind. It executes commands and modifies files on your machine, and sends prompts, file contents, and tool outputs to the model servers you configure.

You are responsible for the models, permission rules, sandbox settings, and permission modes you choose, for any hosted model costs, and for reviewing the agent's actions. Models can make mistakes—do not enable `bypassPermissions` or `"sandbox": "none"` on machines or folders where an unintended command could cause irreversible harm.

