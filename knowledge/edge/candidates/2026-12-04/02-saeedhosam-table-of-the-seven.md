---
id: "saeedhosam/table-of-the-seven"
name: "saeedhosam/table-of-the-seven"
url: "https://github.com/saeedhosam/table-of-the-seven"
date: "2026-12-04"
source: "GitHub Trending"
category: "github_discovery"
kind: "claude_skill"
compatibility: 79
momentum: 45
risk: 24
integration_effort: 44
expected_gain: 87
composite: 71
replacement_target: ""
related_articles: [{"title":"Show HN: ZTHR – what replaces code review when AI agents write all the code","date":"2026-11-10","topic":"AI agents","similarity":0.352,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI agents/2026-11-10/09-show-hn-zthr-what-replaces-code-review-when-ai-agents-write-all-the-co.md"},{"title":"Who Grades the Agent? Privilege Separation for Coding-Agent Benchmarks","date":"2026-11-20","topic":"AI agents","similarity":0.314,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI agents/2026-11-20/06-who-grades-the-agent-privilege-separation-for-coding-agent-benchmarks.md"},{"title":"Show HN: Gauge – Open-Source CLI to recursively improve your docs","date":"2026-11-04","topic":"AI agents","similarity":0.312,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI agents/2026-11-04/06-show-hn-gauge-open-source-cli-to-recursively-improve-your-docs.md"}]
pros: ["Recently updated (2026-12-04)","MIT license","GitHub Actions/CI detected","README mentions tests or validation"]
cons: ["No obvious v1 warning, still review upstream code before use"]
readme_quality: 100
has_ci: true
has_tests: true
setup_steps_count: 4
dependency_files: []
install_commands: ["npx skills add saeedhosam/table-of-the-seven","npx skills add saeedhosam/table-of-the-seven -a claude-code -g","npx skills add saeedhosam/table-of-the-seven -a codex -g","npx skills add saeedhosam/table-of-the-seven -a opencode -g","npx skills add saeedhosam/table-of-the-seven -a cursor -g","git clone https://github.com/saeedhosam/table-of-the-seven.git /tmp/t7"]
risk_flags: []
status: "new"
---

# saeedhosam/table-of-the-seven

Adversarial 7-seat engineering council skill for AI coding agents with blind audits, scarce-budget voting, and binding vetoes.

URL: https://github.com/saeedhosam/table-of-the-seven

## Why it matters
You saved an article on 2026-11-10 about AI agents; this candidate overlaps with "Show HN: ZTHR – what replaces code review when AI agents write all the code" and may turn that reading into a practical workflow improvement.

## Pros
+ Recently updated (2026-12-04)
+ MIT license
+ GitHub Actions/CI detected
+ README mentions tests or validation

## Cons
- No obvious v1 warning, still review upstream code before use

## Repository Inspection
README quality: 100/100
CI detected: yes
Tests mentioned: yes
Setup steps estimate: 4

Dependency files:
- none detected

Install commands found:
- npx skills add saeedhosam/table-of-the-seven
- npx skills add saeedhosam/table-of-the-seven -a claude-code -g
- npx skills add saeedhosam/table-of-the-seven -a codex -g
- npx skills add saeedhosam/table-of-the-seven -a opencode -g
- npx skills add saeedhosam/table-of-the-seven -a cursor -g
- git clone https://github.com/saeedhosam/table-of-the-seven.git /tmp/t7

Risk flags:
- none detected

## Install
Nothing runs automatically. Review the upstream README before running any install command.

## README
# The Table of the Seven

[![CI](https://github.com/saeedhosam/table-of-the-seven/actions/workflows/ci.yml/badge.svg)](https://github.com/saeedhosam/table-of-the-seven/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/saeedhosam/table-of-the-seven)](https://github.com/saeedhosam/table-of-the-seven/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)
[![Agent Skills](https://img.shields.io/badge/agentskills.io-compatible-brightgreen.svg)](https://agentskills.io)

An adversarial **7-seat engineering council** skill for AI coding agents. Instead of seven agreeable personas rubber-stamping the same answer, **The Table of the Seven** enforces blind audits, structural rivalries, scarce `IMPLEMENT` budgets, mandatory `PERISH` cuts, and binding in-domain vetoes—ending in a crisp **Decree of the Seven** (`Implement Now`, `Postpone`, `Perish from Existence`).

Works natively across **Antigravity**, **Claude Code**, **OpenAI Codex**, **OpenCode**, **Cursor**, **Gemini CLI**, and single-agent sessions with **zero runtime dependencies**.

---

## Why v2.0.0 Exists (Anti-Groupthink by Design)

Standard multi-agent reviews collapse into 7x unanimous agreement because agents see each other's drafts, face zero cost to vote yes, and share generic "good engineering" prompts. **v2.0.0** fixes this mechanically:

1. **Blind Phase 1 Audits:** Seats inspect real files (`path:line`) and submit Opening Statements without reading peer posts—each required to name at least 1 cut, risk, or rejection.
2. **Competing-Option Docket:** The Coordinator preserves real disagreements as split options (`D3a` vs `D3b`) instead of smoothing them away.
3. **No Rubber-Stamping in Debate:** Pure `"+1"` / `"back"` replies are banned. Every seat must challenge at least 1 peer proposal, and the highest-supported item must be stress-tested by its natural rival.
4. **Scarce `IMPLEMENT` Budget + Mandatory `PERISH`:**
   - Each seat can vote `IMPLEMENT` on at most **`ceil(N / 2)`** items (`N <= 5`) or **`ceil(N / 3)`** items (`N >= 6`).
   - Every seat must vote **`PERISH` on at least 1 item** whenever `N >= 4`.
5. **Binding In-Domain `VETO`:** One `VETO` per seat inside its Veto Domain blocks automatic `IMPLEMENT` until the Head of the Table either **Upholds** it or logs an explicit **`VETO_OVERRIDE`** with documented risk acceptance.
6. **Groupthink Check + Quorum Recovery:** If `> 80%` pairwise agreement occurs without dissent, a Rival Stress-Test triggers automatically. Stalled seats trigger 1 retry then proceed cleanly at `6/7` quorum.

---

## The Seven Seats & Structural Tension Matrix

Every persona is **domain-universal** (codebases, CLIs, web apps, APIs, infra, docs, skills, roadmaps) and paired with natural rivals:

| Seat ID | Persona | Mandate & Veto Domain | Natural Rivals |
|---|---|---|---|
| `razor` | **The Razor** | Cuts code, deps, flags, and premature abstractions (`<3` call sites). | `invariant-guard`, `advocate` |
| `invariant-guard` | **The Invariant Guard** | Enforces contracts, schemas, state transitions, and boundary invariants. | `razor`, `pragmatist` |
| `sentinel` | **The Sentinel** | Audits threat models, failure modes, edge cases, and verification gates. | `pragmatist`, `advocate` |
| `advocate` | **The User Advocate** | Owns UX/DX ergonomics, `<60s` onboarding, docs, and human-readable errors. | `razor`, `scope-guard`, `invariant-guard` |
| `scope-guard` | **The Scope Guard** | Protects product focus and real user problem boundaries; kills creep. | `advocate`, `pragmatist` |
| `pragmatist` | **The Pragmatist** | Drives 80/20 leverage, delivery speed, and effort-vs-impact ROI. | `invariant-guard`, `sentinel`, `operator` |
| `operator` | **The Operator** | Owns portability, packaging, CI, observability, and safe upgrades. | `pragmatist`, `razor` |

---

## Quickstart (< 60 Seconds)

### Option 1 — Universal Install (`npx skills add`)

Install for any supported coding agent via the open [agentskills.io](https://agentskills.io) CLI:

```bash
# Interactive multi-agent install
npx skills add saeedhosam/table-of-the-seven

# Or target a specific agent globally (-g)
npx skills add saeedhosam/table-of-the-seven -a claude-code -g
npx skills add saeedhosam/table-of-the-seven -a codex -g
npx skills add saeedhosam/table-of-the-seven -a opencode -g
npx skills add saeedhosam/table-of-the-seven -a cursor -g
```

### Option 2 — Native Plugin / Extension Install

| Agent | Install Command / Path |
|---|---|
| **Gemini CLI** | `gemini extensions install https://github.com/saeedhosam/table-of-the-seven` |
| **Claude Code** | `/plugin marketplace add saeedhosam/table-of-the-seven` then `/plugin install table-of-the-seven` |
| **Cursor** | `/add-plugin` pointing to `saeedhosam/table-of-the-seven` |

### Option 3 — Direct Copy (Zero Tooling)

Clone once and copy `skills/table-of-the-seven` to your agent's skill directory:

```bash
git clone https://github.com/saeedhosam/table-of-the-seven.git /tmp/t7

# Antigravity (global)
mkdir -p ~/.gemini/config/skills && cp -r /tmp/t7/skills/table-of-the-seven ~/.gemini/config/skills/

# Claude Code (global)
mkdir -p ~/.claude/skills && cp -r /tmp/t7/skills/table-of-the-seven ~/.claude/skills/

# OpenAI Codex / Universal cross-agent (global)
mkdir -p ~/.agents/skills && cp -r /tmp/t7/skills/table-of-the-seven ~/.agents/skills/

# OpenCode (global)
mkdir -p ~/.config/opencode/skills && cp -r /tmp/t7/skills/table-of-the-seven ~/.config/opencode/skills/

# Cursor (global)
mkdir -p ~/.cursor/skills && cp -r /tmp/t7/skills/table-of-the-seven ~/.cursor/skills/

# Project-local (shared with your team in any repo)
mkdir -p .agents/skills && cp -r /tmp/t7/skills/table-of-the-seven .agents/skills/
```

---

## How to Summon the Seven

Once installed, prompt your coding agent naturally:

- *"Deploy the table of the seven to audit this repository."*
- *"Convene the table of the seven on my current git diff / PR."*
- *"Summon the seven to critique this architecture RFC and vote on what to build vs cut."*
- *"Run a round table review of our authentication flow."*

### Execution Tiers (Automatic Detection)

| Tier | Runtime | Hosts |
|---|---|---|
| **Tier 1** | Native shared-board swarm / teams | Antigravity (`swarm`), Claude Code (Agent Teams) |
| **Tier 2** | Parallel isolated read-only subagents | Claude Code (`Agent`), OpenAI Codex, OpenCode (`task`), Cursor, Gemini CLI |
| **Tier 3** | Single-agent isolated pillar passes | Any single-agent session without subagent tools |

---

## Example Output (`Decree of the Seven`)

```markdown
### Decision Matrix

| ID | Proposal | Verdict | Tally (`I/Po/Pe/V`) | Key Dissent | Target |
|---|---|---|---|---|---|
| `D1` | Add rate-limit middleware to `/auth` | **IMPLEMENT** | `5 / 2 / 0 / 0` | `razor`: keep config static for now | `src/auth/mod.ts:42` |
| `D2` | Migrate config format to TOML + YAML | **PERISH** | `0 / 1 / 6 / 1` | `scope-guard` (`VETO`): unrequested dual-format creep | `src/config.ts:10` |
| `D3` | Add Redis cluster adapter | **POSTPONE** | `2 / 4 / 1 / 0` | `pragmatist`: single-node memory store suffices today | `src/cache.ts` |
```

---

## Repository Layout

```text
table-of-the-seven/
├── skills/table-of-the-seven/
│   ├── SKILL.md                          # Canonical agentskills.io skill
│   └── references/
│       ├── personas.md                   # 7 seat dossiers + brief template
│       ├── harness-adapters.md           # Tier 1 / 2 / 3 host instructions
│       └── transcript-template.md        # Scannable Decree & transcript template
├── plugin.json                           # Antigravity plugin manifest
├── gemini-extension.json                 # Gemini CLI extension manifest
├── .claude-plugin/                       # Claude Code plugin & marketplace manifests
├── .codex-plugin/                        # OpenAI Codex plugin manifest
├── .cursor-plugin/                       # Cursor plugin manifest
├── scripts/validate-repo.sh              # Static CI validator (frontmatter, JSON, links, parity)
└── .github/workflows/ci.yml              # GitHub Actions CI
```

## Contributing & Validation

See [CONTRIBUTING.md](./CONTRIBUTING.md) and [CHANGELOG.md](./CHANGELOG.md). Run the static repository checks before committing any changes:

```bash
./scripts/validate-repo.sh
```

## License

[MIT](./LICENSE)

