---
id: "dhanabhon/octo"
name: "Dhanabhon/octo"
url: "https://github.com/Dhanabhon/octo"
date: "2026-12-27"
source: "awesome-llm-agents"
category: "awesome_lists"
kind: "agent_framework"
compatibility: 92
momentum: 45
risk: 24
integration_effort: 50
expected_gain: 77
composite: 71
replacement_target: ""
related_articles: [{"title":"dingjiai/agent-onboard","date":"2026-12-14","topic":"AI dev tools","similarity":0.324,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI dev tools/2026-12-14/13-dingjiai-agent-onboard.md"},{"title":"Intervened partial replay for multi-turn agent trajectory repair","date":"2026-12-10","topic":"AI agents","similarity":0.316,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI agents/2026-12-10/08-intervened-partial-replay-for-multi-turn-agent-trajectory-repair.md"},{"title":"dgtlchika/trace-leftover","date":"2026-12-15","topic":"AI dev tools","similarity":0.298,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI dev tools/2026-12-15/10-dgtlchika-trace-leftover.md"}]
pros: ["Recently updated (2026-12-27)","MIT license","GitHub Actions/CI detected","README mentions tests or validation"]
cons: ["No obvious v1 warning, still review upstream code before use"]
readme_quality: 85
has_ci: true
has_tests: true
setup_steps_count: 2
dependency_files: [{"name":"package.json","summary":"deps @clack/prompts, clipboardy, commander, gray-matter, yaml, @types/node, typescript; scripts typecheck, test, test:node, octo"}]
install_commands: ["git pull --ff-only"]
risk_flags: []
status: "new"
---

# Dhanabhon/octo

File-based context window, role, and memory manager for Antigravity, Claude Code, and Codex. Zero agent runtime.

URL: https://github.com/Dhanabhon/octo

## Why it matters
You saved an article on 2026-12-14 about AI dev tools; this candidate overlaps with "dingjiai/agent-onboard" and may turn that reading into a practical workflow improvement.

## Pros
+ Recently updated (2026-12-27)
+ MIT license
+ GitHub Actions/CI detected
+ README mentions tests or validation

## Cons
- No obvious v1 warning, still review upstream code before use

## Repository Inspection
README quality: 85/100
CI detected: yes
Tests mentioned: yes
Setup steps estimate: 2

Dependency files:
- package.json: deps @clack/prompts, clipboardy, commander, gray-matter, yaml, @types/node, typescript; scripts typecheck, test, test:node, octo

Install commands found:
- git pull --ff-only

Risk flags:
- none detected

## Install
Nothing runs automatically. Review the upstream README before running any install command.

## README
![Octopus: Multi-Agent Project Initializer & Memory Protocol](docs/assets/cover.jpg)

# Octopus (`octo`) v0.2

Documentation: https://dhanabhon.github.io/octo/ | Roadmap: [ROADMAP.md](ROADMAP.md)

`octo` is a file-based context window, role, and memory manager CLI for Antigravity, Claude Code, and Codex. It has no agent runtime, no orchestrator engine, and no local web dashboard. Rules, tasks, issues, and memory live in plain Markdown and YAML under `AGENTS.md` and `.ai/`, and `init` skips existing files unless you pass `--force`.

## Why I built octo

Every time I started a new project with AI coding tools, I hit the same routine. I would hash out an idea in Gemini, ChatGPT, or Claude, ask for a handoff prompt, and carry it into Antigravity, Claude Code, or Codex. Once work split across sessions, I kept re-explaining the same roles (orchestrator, coder, UX/UI, QA, security, DevOps) from scratch. If a chat ran long or I switched tools halfway through, the shared context broke because none of those tools share memory with each other.

I had no interest in building another agent runtime or competing with existing frameworks. I wanted something smaller: plain Markdown and YAML files checked into the repo, plus a tiny CLI to scaffold and check them. Keeping state in files means I can switch tools mid-project and pick up where I left off.

Picking the name took a quick comparison between Squid and Octopus. Squid was out immediately because of Squid Proxy. Octopus fit better anyway. An octopus has a central brain keeping track of the whole picture while independent nerve clusters run its eight arms in parallel, which is roughly how a human or orchestrator coordinates separate agent sessions. The cover mascot wearing a Thai *chada* came later, when I wanted a cute, minimal Japanese-style character that still looks clearly Thai.

> [!NOTE]
> I (Tom) built `octo` around my own workflow and pain points, not as a claim to the best way to run AI agents. If a plain file-based setup fits how you work, feel free to fork or adapt it to your own repos.

## How octo manages context windows

Long single-session chats degrade fast. Every turn resends the entire chat history, burning tokens on old output while the model slowly forgets your early rules. Treating a chat thread as both working RAM and long-term project storage is where most multi-step AI coding runs fall apart.

`octo` treats the context window as disposable RAM and `.ai/` as structured disk storage. Each session loads one role prompt, durable rules from `core.md`, a bounded `active-state.md` (under 250 lines and roughly 2,000 tokens), and one scoped `TASK-XXX.md` file. Verbose test transcripts go into gitignored `verification-*.txt` files, and finished milestones move to `archive/`. Running `code-reviewer` or `qa-edge-tester` in a fresh context window also removes the confirmation bias you get when an agent grades code it just wrote five seconds ago.

This setup has real trade-offs. Handing work across sessions is lossy if an agent forgets to write down *why* an approach failed in Handoff Notes. Cold-starting a fresh session takes 10 to 30 seconds to read rules and inspect files, and two coding sessions cannot edit the same working tree in parallel without separate git worktrees. For a two-line bug fix or typo, skip the roles and use a single chat. For multi-file work spanning days or switching between Antigravity, Claude Code, and Codex, keeping context small and on disk pays for itself quickly.

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/octo-workflow-diagram-dark.svg">
  <img alt="Workflow diagram showing how octo coordinates CLI commands, .ai/ files, and isolated role sessions" src="docs/assets/octo-workflow-diagram.svg">
</picture>

*[Open interactive workflow diagram](https://dhanabhon.github.io/octo/diagrams/octo-how-it-works.html)*

1. `octo init` (Terminal): Scaffolds `AGENTS.md`, `CLAUDE.md`, and `.ai/` (or merges an `octo` governance block into an existing `AGENTS.md` with `octo init --merge`) and detects your repo's verification commands.
2. Plan in `orchestrator` / `advisor` (AI session): Reads your project specs (or backfills them from existing code), sanity-checks scope with `advisor`, and writes small task files in `.ai/handoff/TASK-*.md` with an `owner` and `depends_on` list.
3. Dispatch roles with `octo spawn` (Terminal -> AI session): Paste scoped prompts into one dedicated GUI chat per role (`octo spawn coder --task TASK-001`, then `--next`), or run `octo spawn --auto` so the CLI dispatches ready tasks and `code-reviewer` sessions sequentially through `agy`, `claude`, or `codex`.
4. Gate on verification, review, and HITL (AI session + Terminal): Each role runs your configured Verification Gates and logs raw output to `.ai/handoff/verification-*.txt`. `code-reviewer` checks the diff in a separate context window (`done` unlocks dependent tasks; `in_progress` triggers bounded rework). Risky actions pause immediately at `status: hitl_required`, surfaced by `octo status`.
5. `octo compact` (Terminal -> Orchestrator session): At the end of a milestone or when `active-state.md` nears 250 lines (~2,000 tokens), `octo compact` generates a prompt to promote durable rules to `core.md` and move finished history into `.ai/memory/archive/`.

## Requirements
- [Bun](https://bun.sh) 1.x (recommended) or Node.js 22+.

## Quick start

```bash
# Install globally via Bun
bun add -g github:Dhanabhon/octo
octo version
octo update

# Or run from a local clone
bun install
bun run typecheck
bun run src/index.ts --help
```

## Commands

### `octo init [--preset solo|standard|full] [--merge] [--upgrade] [--dry-run] [--force] [--name <name>] [--verify <cmd>] [-y, --yes]`
Creates `AGENTS.md`, `CLAUDE.md`, `BRIEF.md`, `DESIGN.md`, `ARCHITECTURE.md`, and the `.ai/` directory. `octo init` automatically detects verification commands from root and nested manifests (`package.json`, `apps/*/ui/package.json`, `Cargo.toml`, `pyproject.toml`, `go.mod`) and prints a ready-to-paste bootstrap prompt when onboarding an existing non-empty repository.

| Preset | Included roles |
| --- | --- |
| `solo` | `orchestrator`, `coder`, `ux-ui`, `qa-edge-tester` |
| `standard` | `solo` + `security-redteam`, `code-reviewer`, `advisor` |
| `full` | `standard` + `architect`, `devops` |

By default, `octo` skips existing files unless you opt in:
- `--dry-run`: preview files that would be created, merged, updated, or skipped without writing.
- `--merge`: safely append or update `<!-- OCTO_START --> ... <!-- OCTO_END -->` governance blocks in existing `AGENTS.md` and `CLAUDE.md` files without touching your other rules.
- `--upgrade`: refresh built-in `.ai/roles/`, `.ai/contracts/`, `.ai/.gitignore`, and sync `.ai/config.yaml` (including preset upgrades like `solo` -> `standard` -> `full`) without touching project docs or `.ai/memory/`.
- `--force`: overwrite all scaffolded files.

### `octo spawn [role] [--task <id>] [--tool antigravity|claude|codex] [--next] [--run] [--auto] [--dry-run] [--raw] [--model <model>]`
Checks that `.ai/roles/<role>.md` exists (along with `.ai/handoff/<task>.md` if `--task` is set), prints a prompt to `stdout`, and copies it to your clipboard. Keep one dedicated chat room per role (`1 Role = 1 Context Window`): run `octo spawn` once to open a role's chat room, pass `--next` for follow-up tasks in that same role room, and compact/reset per milestone with `octo compact`.

For automated CLI runs, pass `--run` to launch one isolated CLI session via `agy`, `claude`, or `codex`, or pass `--auto` to run ready `.ai/handoff/` tasks in dependency and priority order with automatic `code-reviewer` gates and bounded rework retries (`--max-retries`, default `2`; `--max-tasks`, default `20`; `--no-review` to skip review; `--advise-hitl` to append a 1-minute `advisor` decision brief when a task hits `hitl_required`).

```bash
# Open a dedicated role chat room (first task)
octo spawn coder --task TASK-001 --tool claude

# Send the next task into that same role chat room
octo spawn coder --task TASK-002 --tool claude --next

# Launch a fresh isolated CLI session directly (or preview with --dry-run)
octo spawn coder --task TASK-001 --tool codex --run --dry-run
octo spawn coder --task TASK-001 --tool antigravity --run

# Preview or run the deterministic task queue (todo -> code-reviewer -> done)
octo spawn --auto --dry-run
octo spawn --auto --tool codex
```

Pass `--raw` to print only the prompt to `stdout` without touching the clipboard, or `--model <model>` to forward a model override when using `--run` or `--auto`. (`--next` is for pasting into an existing role chat and cannot be combined with `--run` or `--auto`.) Set an optional `default_tool` in `.ai/config.yaml` (`antigravity`, `claude`, or `codex`) to avoid repeating `--tool`. Nested `--run` and `--auto` calls are blocked for non-orchestrator roles and capped at depth `2`.

### `octo status`
Scans YAML frontmatter in `.ai/handoff/*.md` and `.ai/issues/*.md` and prints:
- Tasks grouped by status (`todo`, `in_progress`, `review`, `blocked`, `hitl_required`, `done`)
- The HITL attention queue (items marked `hitl_required`)
- Open issue counts by severity (`critical`, `high`, `medium`, `low`)
- Memory health for `.ai/memory/active-state.md` (warns above `250` lines or `~2,000` tokens by default)

### `octo compact`
Checks the size of `.ai/memory/active-state.md`, prints a compaction prompt for the orchestrator to promote permanent rules into `.ai/memory/core.md` and archive finished work to `.ai/memory/archive/milestone-XX.md`, and copies it to your clipboard.

### `octo version [--no-check] [--json] [--ref <ref>]`
Prints the installed `octo` version, commit hash, install channel (`bun-global`, `git-checkout`, or `package`), runtime (`bun` or `node`), and checks GitHub for newer commits on `main` (pass `--no-check` for offline output or `octo -v` / `octo --version` for the bare version string).

### `octo update [--check] [--dry-run] [--force] [--ref <ref>]`
Checks the latest commit and version on `github:Dhanabhon/octo` and updates your installation automatically (`bun add -g github:Dhanabhon/octo#<sha>` for global Bun installs, or `git pull --ff-only` when running from a clean local clone). Use `--check` to inspect without installing or `--dry-run` to preview the command.

## Scaffolded project layout

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/octo-init-diagram-dark.svg">
  <img alt="Architecture diagram of files scaffolded by octo init" src="docs/assets/octo-init-diagram.svg">
</picture>

*Existing files are skipped unless `--force` is passed. Only the roles from the selected preset (`solo`: 4, `standard`: 7, `full`: 9) are copied into `.ai/roles/`. [Open interactive scaffold diagram](https://dhanabhon.github.io/octo/diagrams/octo-init.html).*

```text
<project>/
├── AGENTS.md
├── CLAUDE.md
├── BRIEF.md
├── DESIGN.md
├── ARCHITECTURE.md
└── .ai/
    ├── .gitignore
    ├── config.yaml
    ├── memory/
    │   ├── core.md
    │   ├── active-state.md
    │   └── archive/
    ├── roles/
    ├── contracts/
    │   ├── task-template.md
    │   ├── issue-template.md
    │   └── adr-template.md
    ├── handoff/
    ├── issues/
    └── adr/
```

## Autonomy matrix
- Autonomous: Reading files, coding in a feature branch, running tests and lint, updating `.ai/handoff/`, `.ai/issues/`, and `.ai/memory/active-state.md`.
- Inform: Adding dependencies, refactoring folder layout, editing `DESIGN.md`.
- HITL required: DB schema or migrations, deleting real data or critical files, handling secrets or API keys, deploying to production.

## License
MIT

