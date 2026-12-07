---
id: "marklernrebar/prospect-engine"
name: "MarkLernReBar/prospect-engine"
url: "https://github.com/MarkLernReBar/prospect-engine"
date: "2026-12-07"
source: "GitHub Trending"
category: "github_discovery"
kind: "mcp_server"
compatibility: 92
momentum: 45
risk: 32
integration_effort: 52
expected_gain: 87
composite: 72
replacement_target: ""
related_articles: [{"title":"Show HN: Mantis – AI agents browse 36% faster than with Playwright MCP","date":"2026-11-06","topic":"AI agents","similarity":0.295,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI agents/2026-11-06/06-show-hn-mantis-ai-agents-browse-36-faster-than-with-playwright-mcp.md"},{"title":"Show HN: Memro – Persistent Memory for Claude Code, Cursor and Codex","date":"2026-11-14","topic":"AI agents","similarity":0.258,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI agents/2026-11-14/06-show-hn-memro-persistent-memory-for-claude-code-cursor-and-codex.md"},{"title":"Show HN: Cosh – An open-source AI agent orchestrator","date":"2026-11-10","topic":"AI agents","similarity":0.257,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI agents/2026-11-10/06-show-hn-cosh-an-open-source-ai-agent-orchestrator.md"}]
pros: ["Recently updated (2026-12-07)","MIT license","GitHub Actions/CI detected","README mentions tests or validation"]
cons: ["README mentions credentials or API tokens"]
readme_quality: 100
has_ci: true
has_tests: true
setup_steps_count: 4
dependency_files: [{"name":"pyproject.toml","summary":"python project; deps requires, build-backend, name, version, description, readme, license, authors"}]
install_commands: ["git clone https://github.com/MarkLernReBar/prospect-engine.git","pip install -e .","pip install -e \".[dev]\"","pip install"]
risk_flags: ["README mentions credentials or API tokens"]
status: "new"
---

# MarkLernReBar/prospect-engine

Open-source prospect research, list building, and enrichment engine for AI agents: 8 skills, 10 MCP tools, 1-command IDE installer, and strict proof guards.

URL: https://github.com/MarkLernReBar/prospect-engine

## Why it matters
You saved an article on 2026-11-06 about AI agents; this candidate overlaps with "Show HN: Mantis – AI agents browse 36% faster than with Playwright MCP" and may turn that reading into a practical workflow improvement.

## Pros
+ Recently updated (2026-12-07)
+ MIT license
+ GitHub Actions/CI detected
+ README mentions tests or validation

## Cons
- README mentions credentials or API tokens

## Repository Inspection
README quality: 100/100
CI detected: yes
Tests mentioned: yes
Setup steps estimate: 4

Dependency files:
- pyproject.toml: python project; deps requires, build-backend, name, version, description, readme, license, authors

Install commands found:
- git clone https://github.com/MarkLernReBar/prospect-engine.git
- pip install -e .
- pip install -e ".[dev]"
- pip install

Risk flags:
- README mentions credentials or API tokens

## Install
Nothing runs automatically. Review the upstream README before running any install command.

## README
# prospect-engine

**The open-source prospect research, list building, and enrichment engine for AI agents (Claude, Claude Code, Codex, Cursor, Antigravity, OpenCode, and Hermes) that stops prompts from contradicting each other, burning crawl budgets, or fabricating contact records.** `prospect-engine` pairs five swappable provider ports (`SearchPort`, `FetchPort` with `PageBank`, `JudgePort`, `VerifyPort`, and `SourcePort` plus `SinkPort`) with eight progressive-disclosure skills, ten deterministic stdio MCP tools, a one-command multi-IDE installer, and a Python 3.11+ enforcement library (`PyYAML` only in core).

[![CI](https://github.com/MarkLernReBar/prospect-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/MarkLernReBar/prospect-engine/actions/workflows/ci.yml)
![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue)
![Tests: 56 passed](https://img.shields.io/badge/tests-56%20passed-brightgreen)
![Core deps: PyYAML only](https://img.shields.io/badge/core%20deps-PyYAML%20only-lightgrey)
![Hosts: Claude Code | Codex | Cursor | Antigravity | OpenCode | Hermes](https://img.shields.io/badge/hosts-6%20IDEs%20%2B%2010%20MCP%20tools-black)
![License: MIT](https://img.shields.io/badge/license-MIT-green)

## Why standard approaches break

| Failure mode | What naive setups do | What `prospect-engine` guarantees mechanically |
| --- | --- | --- |
| Policy drift and vendor lock-in | Hardcode search APIs, crawler flags, CRM writers, and conflicting output schemas inside prompts | Five narrow Python ports configured in `providers.yaml` plus one validated 6-status `Envelope` and call-time `icp_contract.yaml` |
| Crawl and credit waste | Re-fetch identical URLs, scrape unqualified sites, and spend credits on catch-all or Null-MX domains | Screens metadata first (`0.10` to `0.20`), banks pages once in 300-page chunks, and pre-probes RFC 7505 Null-MX and catch-all domains |
| Entity, person, and stack hallucinations | Bind wrong companies by substring, extract customer testimonials as owners, and guess tech stacks from blog prose | Enforces `IdentifierSpine` (`>= 1` filing or `>= 2` keys), praise and demo guards, refusal memory, and zero-LLM `prospect_fingerprint_stack` on scripts, iframes, and portal links |
| Outage collapsed into negative findings | Turn HTTP 403 or 429 responses, CAPTCHAs, and timeouts into `not_found` or blank fields | Separates `provider_failure`, `budget_exhausted`, `held`, `insufficient_input`, and `not_found` mechanically |
| Forced-fill and destructive CRM writes | Fabricate contact anecdotes to fill slots and overwrite populated fields with sparse nulls | Zero forced-fill (`held` when thin), merge-only null-stripping upserts, per-row bisect, and live readback reporting |

## Install in one command

Clone the repository, install the package, and install all 8 skills, rules, and MCP server configuration into your agent host with one idempotent command:

```bash
git clone https://github.com/MarkLernReBar/prospect-engine.git
cd prospect-engine
pip install -e .

# Install into all supported hosts at once (or pick one host)
prospect-engine install --host all

# Or target a single host or project-local directory
prospect-engine install --host claude-code
prospect-engine install --host cursor --scope project
prospect-engine install --host codex --dry-run
```

The repository also ships native entrypoints at root so plugin-aware hosts load directly without a build step: [plugin.json](plugin.json), [.claude-plugin/plugin.json](.claude-plugin/plugin.json), [AGENTS.md](AGENTS.md), [.cursor/rules/prospect-engine.mdc](.cursor/rules/prospect-engine.mdc), [rules/prospect-engine.md](rules/prospect-engine.md), and [mcp_config.json](mcp_config.json).

### Host paths installed by `prospect-engine install`

| Host | User scope (`--scope user`) | Project scope (`--scope project`) |
| --- | --- | --- |
| `antigravity` | `~/.gemini/config/plugins/prospect-engine/` (full plugin bundle) | `.agents/skills/`, `.agents/rules/prospect-engine.md`, `.agents/mcp_config.json` |
| `claude-code` | `~/.claude/skills/`, `~/.claude/rules/prospect-engine.md`, `~/.claude/prospect-engine.mcp.json` | `.claude/skills/`, `.claude/rules/prospect-engine.md`, `.mcp.json` (merged) |
| `codex` | `~/.codex/skills/`, `~/.codex/rules/prospect-engine.md`, `~/.codex/prospect-engine.mcp.toml` | `.agents/skills/`, `AGENTS.md` (delimited block), `.codex/prospect-engine.mcp.toml` |
| `cursor` | `~/.cursor/skills/`, `~/.cursor/rules/prospect-engine.mdc`, `~/.cursor/mcp.json` (merged) | `.cursor/skills/`, `.cursor/rules/prospect-engine.mdc`, `.cursor/mcp.json` (merged) |
| `opencode` | `~/.config/opencode/skills/`, `~/.config/opencode/rules/prospect-engine.md`, `~/.config/opencode/prospect-engine.mcp.json` | `.opencode/skills/`, `.opencode/rules/prospect-engine.md`, `.opencode/mcp.json` (merged) |
| `hermes` | `~/.hermes/skills/`, `~/.hermes/rules/prospect-engine.md`, `~/.hermes/prospect-engine.mcp.json` | `.hermes/skills/`, `.hermes/rules/prospect-engine.md`, `.hermes/mcp.json` (merged) |

Use `--target-dir DIR` to stage an isolated install into any directory and `--dry-run` to preview every file action before writing.

### MCP snippet for Claude Desktop, Claude Code, Cursor, and Codex

For Claude Desktop (`claude_desktop_config.json`), Claude Code (`.mcp.json`), or Cursor (`.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "prospect_engine": {
      "command": "prospect-engine-mcp"
    }
  }
}
```

For Codex (`~/.codex/config.toml`):

```toml
[mcp_servers.prospect_engine]
command = "prospect-engine-mcp"
```

When running directly from a checkout without `pip install`, point `command` at `python3`, `args` at `["-m", "prospect_engine.mcp_server"]`, and `env.PYTHONPATH` at `<repo>/src` (printed automatically by `prospect-engine install`).

## Verify in 30 seconds

All tests, CLI checks, and the offline cassette pipeline run locally with zero API keys:

```bash
pip install -e ".[dev]"

# Run the offline 10-guard cassette demonstration
PYTHONPATH=src python3 examples/demo.py

# Audit all 8 SKILL.md files and plugin.json sync
prospect-engine check-skills skills

# Fingerprint an operational tech stack from retained HTML and links
prospect-engine fingerprint-stack \
  --url https://northstarhvac.example/book \
  --html '<iframe src="https://scheduler.servicetitan.com/northstar"></iframe>' \
  --link https://boards.greenhouse.io/northstarhvac

# Compile a semantic QueryIntent into Dialect A and Dialect B
prospect-engine compile-query --intent person_profile --dialect dialect_a \
  --person "Elena Vance" --company "Northstar Cold Storage" --domain northstarcold.example
prospect-engine compile-query --intent person_profile --dialect dialect_b \
  --person "Elena Vance" --company "Northstar Cold Storage" --domain northstarcold.example

# Run linter, static type checker, and the 56-test offline suite
ruff check src tests examples
mypy src --ignore-missing-imports
pytest -q
```

Captured output from `PYTHONPATH=src python3 examples/demo.py`:

```text
Dialect A: site:linkedin.com/in "Elena Vance" "Northstar Industrial HVAC" "VP Operations"
Dialect B: northstarhvac elena vance northstar industrial hvac linkedin

=== Value-First Executive Report (Live Readback) ===
Campaign: regional-industrial-operators
Sink readback rows: 2 | Elapsed: 15 ms

- Harborview Cold Storage (harborviewcold.example) | Size: 28 facilities | DM: Owen Reed (General Manager) | Email: owen.reed@harborviewcold.example [pattern_verified]
- Northstar Industrial HVAC (northstarhvac.example) | Size: 42 vehicles | DM: Elena Vance (VP Operations) | Email: elena.vance@northstarhvac.example [verified]

Guard highlights:
  - PageBank cache hits saved network calls: 1 fetch call(s) across 2 reads
  - Toll-free switchboard rejected: True
  - Directory JSON-LD bridge discovered: ['https://harborviewcold.example/']
  - Generic brand collision held: held
  - Sizing guard extracted: 42 vehicles (rejected year 2018 & ZIP 43215)
  - Testimonial quote refused: ['praise_quote_not_employment', 'praise_quote_not_employment']
  - Demo roster rejected: True
  - Email labels: verified=verified, catch_all=pattern_verified
  - Forced-fill anecdote status: held
  - Spine pass-2 refusal blocked: True
  - Merge-only preserved email after blank upsert: elena.vance@northstarhvac.example
  - Stack fingerprinter detected: ['ServiceTitan', 'Greenhouse', 'Stripe'] (prose-only blog status=not_found)
```

## Four-plane architecture

The architecture enforces one economic rule from production enrichment runs. Judging supplied text costs roughly 100x less than fetching a page, deterministic code extracts counts and tech stacks, and models judge meaning only.

```mermaid
flowchart TB
    subgraph Plane1["Plane 1: Pluggable Provider Ports (providers.yaml)"]
        SP["SearchPort\nAuto-detect Dialect A or B\nQuotebank, Firecrawl, Brave, Serper, Tavily, Exa, SearXNG, MCP"]
        FP["FetchPort + PageBank\nBank once in 300-page chunks\nevidence-web, Quotebank, Firecrawl, Playwright, httpx"]
        JP["JudgePort\nMeaning only, batched probability mass\nTypeSafe Jev, decision-spec, OpenAI-compatible, Deterministic"]
        VP["VerifyPort\nNull-MX + catch-all pre-probe + verdict cache\nmail-oracle DNS, Verifly, HTTP generic, Twilio Lookup"]
        CP["SourcePort and SinkPort\nMerge-only upsert + readback verification\nSQLite, CSV, JSONL, Postgres, Google Sheets"]
    end

    subgraph Plane2["Plane 2: Canonical Data Contract and Enforcement Guards"]
        ENV["Universal 6-Status Envelope + envelope_validator.py"]
        SPINE["Append-Only IdentifierSpine + RefusalReceipt Memory"]
        STACK["Zero-LLM Stack Fingerprinter + Person, Sizing, Email, LinkedIn Guards"]
        CONTRACT["Frozen icp_contract.yaml + meters.json + caps.yaml"]
    end

    subgraph Plane3["Plane 3: Eight Progressive-Disclosure Skills"]
        S0["00-research-core"]
        S1["01-universe-discovery"]
        S2["02-identity-and-domain-binding"]
        S3["03-account-qualification"]
        S4["04-decision-maker-discovery"]
        S5["05-verified-channel-recovery"]
        S6["06-contact-briefs-and-anecdotes"]
        S7["07-tam-campaign-orchestrator"]
    end

    subgraph Plane4["Plane 4: Multi-Host Distribution"]
        PLUG["Native Manifests + 1-Command Installer\nAntigravity, Claude Code, Codex, Cursor, OpenCode, Hermes"]
        CLI["Python Package + prospect-engine CLI + 10-Tool Stdio MCP Server\nOffline cassette replay, PyYAML only in core"]
    end

    Plane1 --> Plane2 --> Plane3 --> Plane4
```

## Swap any provider in three lines

Skills never mention a search vendor, crawler SDK, judge URL, verification API, or database client. Swap any backend in [examples/providers.yaml](examples/providers.yaml) without editing a skill:

```yaml
search:
  provider: cassette           # cassette | quotebank | firecrawl | brave | serper | tavily | exa | searxng | mcp
  dialect: auto                # auto | dialect_a | dialect_b
  max_qps: 2.0

fetch:
  provider: cassette           # cassette | evidence-web | quotebank | firecrawl | playwright | httpx
  page_bank: ./run/pages.sqlite
  chunk_flush_size: 300
  host_pace_seconds: 6.0

judge:
  provider: deterministic      # deterministic | jev | decision-spec | openai-compatible
  model: pinned/v1
  batch_size: 50

verify:
  dns: mail-oracle             # mail-oracle | mock
  email: mock                  # mock | verifly | http-generic | off
  phone: mock                  # mock | twilio-lookup | off
  probe_catch_all_first: true

sink:
  working_store: ./run/ledger.sqlite
  destination: sqlite          # sqlite | csv | jsonl | postgres | google-sheets
```

Campaign policy lives in [examples/icp_contract.yaml](examples/icp_contract.yaml) and is read at call time. That file freezes `universe_axis`, `source_policy` (`first_party_only` vs `allow_pattern_directories`), `hard_gates` (including `sizing_metric.role: filter | correlate`), per-decision probability `thresholds`, `contacts`, `never_infer`, and hard `meters` ceilings.

## Eight composable skills

Each `SKILL.md` stays concise under 15 KB and links to focused reference manuals so agent hosts load details only when needed.

| # | Skill | What it owns | Contradiction or failure mode resolved |
| --- | --- | --- | --- |
| `00` | [00-research-core](skills/00-research-core/SKILL.md) | 6-status `Envelope`, evidence tiers, confidence rubrics, `DialectProber`, `PageBank`, `source_policy` | Eliminates conflicting output schemas, dialect clashes, and silent `provider_failure` drops |
| `01` | [01-universe-discovery](skills/01-universe-discovery/SKILL.md) | Registries before search, roster mining, search-index directory expansion, JSON-LD bridges, throttle-safe maps batching | Stops raw-hit inflation, 403 retry loops, and silent maps throttling |
| `02` | [02-identity-and-domain-binding](skills/02-identity-and-domain-binding/SKILL.md) | Append-only `IdentifierSpine`, local-phone-first website binding, deterministic checks, probability-mass alignment, refusal memory | Eliminates substring brand collisions, domain guessing, toll-free false bindings, and re-admitted rejects |
| `03` | [03-account-qualification](skills/03-account-qualification/SKILL.md) | Metadata screen (`0.10` to `0.20`), 300-page disk-banked fetch, sizing plausibility guards, zero-LLM stack fingerprinting, offline recovery | Prevents fetching unqualified sites, reading years or ZIPs as counts, and guessing tech stacks from prose |
| `04` | [04-decision-maker-discovery](skills/04-decision-maker-discovery/SKILL.md) | Identifier harvest ladder, token-window team parser, given-name prior, praise and demo guards, LinkedIn slug matching, dual `same_firm` plus `person_at_firm` | Prevents client quotes becoming owners, mis-paired titles, guessed slugs, and cross-country namesakes |
| `05` | [05-verified-channel-recovery](skills/05-verified-channel-recovery/SKILL.md) | 3-tier contact ladder, `published_exact` OSINT, 2-coworker domain patterns, RFC 1035 Null-MX plus catch-all pre-probe, cached phone lookup | Resolves directory policy cleanly via `source_policy` and stops catch-all addresses being labeled `verified` |
| `06` | [06-contact-briefs-and-anecdotes](skills/06-contact-briefs-and-anecdotes/SKILL.md) | Evidence-gated personal and professional anecdotes, anti-blurb and safety gates, composite Prospect Knowledge Capsules | Removes forced-fill fabrication (`held` when thin) and stops composites re-researching settled facts |
| `07` | [07-tam-campaign-orchestrator](skills/07-tam-campaign-orchestrator/SKILL.md) | Frozen contract execution across stages 01 to 06, `meters.json`, `caps.yaml`, merge-only sink loading, live-readback reporting | Stops client branches in code, null-overwriting upserts, stale-shard double counting, and hedged reports |

Every skill enforces four mechanical guarantees backed by [rules/prospect-engine.md](rules/prospect-engine.md) and Python validators:

1. **Universal 6-status envelope.** Validated mechanically with `prospect-engine validate-envelope` (exit codes `0` valid, `2` usage, `3` schema error, `4` invariant error). Estimates live only in `estimated_value` with `confidence <= 0.59`, snippet-only evidence caps at `0.65`, and archive-only evidence caps at `0.59`.
2. **Runtime Dialect A vs Dialect B compilation.** `DialectProber` checks `site:iana.org "example domains"` once per search provider and compiles semantic `QueryIntent` objects into operator queries (Dialect A) or 3 to 7 lowercase bag-of-words tokens (Dialect B).
3. **Explicit `source_policy`.** Read at call time from `icp_contract.yaml` (`first_party_only` vs `allow_pattern_directories`) instead of hardcoding contradictory bans.
4. **Zero forced-fill.** Thin contacts emit `held` or partial `slots_filled` counts rather than fabricated personalization.

## Ten deterministic MCP tools

The stdio MCP server ([src/prospect_engine/mcp_server.py](src/prospect_engine/mcp_server.py)) uses Python stdlib plus `PyYAML` only and exposes ten deterministic tools:

| Tool name | Purpose |
| --- | --- |
| `prospect_validate_envelope` | Validate any 6-status `Envelope` payload against schema and invariants |
| `prospect_compile_query` | Compile any of the 9 `QueryIntent` kinds into Dialect A or Dialect B |
| `prospect_bind_website` | Bind an account seed to candidate sites with multi-key corroboration and refusal checks |
| `prospect_extract_people` | Extract grounded decision-makers from retained Markdown with praise and demo guards |
| `prospect_extract_sizing_metric` | Extract conservative sizing counts while rejecting years, postal codes, and contact furniture |
| `prospect_learn_email_pattern` | Learn per-domain coworker email patterns while enforcing `source_policy` |
| `prospect_match_linkedin` | Match LinkedIn search hits with strict slug and employer token disambiguation |
| `prospect_check_spine` | Evaluate `IdentifierSpine` binding rules (`>= 1` filing or `>= 2` independent edges) |
| `prospect_filter_anecdotes` | Filter candidate anecdotes for specificity and safety with zero forced-fill |
| `prospect_fingerprint_stack` | Detect operational portals, booking widgets, payment portals, ATS, CRM, ERP, FSM, EHR, and PMS tools from retained scripts, iframes, and links with zero LLM guessing |

### CLI commands

| Command | Purpose |
| --- | --- |
| `prospect-engine install --host <all\|antigravity\|claude-code\|codex\|cursor\|opencode\|hermes>` | Idempotently install skills, rules, and MCP config into supported agent hosts (`--scope user\|project`, `--target-dir`, `--dry-run`) |
| `prospect-engine fingerprint-stack --url <url>` | Fingerprint operational software stack from retained HTML, Markdown, or outbound links |
| `prospect-engine validate-envelope <path\|->` | Validate a serialized 6-status JSON envelope from a file or stdin |
| `prospect-engine probe-dialect --provider <name>` | Detect Dialect A vs Dialect B for a configured `SearchPort` |
| `prospect-engine compile-query --intent <kind> --dialect <dialect_a\|dialect_b>` | Render a single query or full ordered ladder (`--ladder`) from a `QueryIntent` |
| `prospect-engine check-skills <skills_dir>` | Verify YAML frontmatter, size limits, relative links, forced-fill hygiene, and `plugin.json` sync |
| `prospect-engine run-demo [--output-dir DIR] [--json]` | Run the offline cassette pipeline demonstration |
| `prospect-engine mcp` | Start the stdlib plus `PyYAML` JSON-RPC 2.0 stdio MCP server (`prospect-engine-mcp`) |

## Composition with the Proof-Carrying Agents stack

`prospect-engine` composes seven open-source repositories instead of re-implementing search relays, fetchers, judges, DNS probes, or write guards:

| Layer in `prospect-engine` | Composed repository |
| --- | --- |
| Default zero-API search, R2 page banking, and quote verification | [quotebank](https://github.com/MarkLernReBar/quotebank) |
| Default SSRF-pinned fetch, HTTP 200 CAPTCHA detection, and browser fallback | [evidence-web](https://github.com/MarkLernReBar/evidence-web) |
| Default YAML rubric compiler, probability-mass judge, and calibration | [decision-spec](https://github.com/MarkLernReBar/decision-spec) |
| Default pure-stdlib RFC 1035 DNS topology and email pattern lattice | [mail-oracle](https://github.com/MarkLernReBar/mail-oracle) |
| Default 4-tier SHA-256 cached phone line-type verification waterfall | [mobile-intel-waterfall](https://github.com/MarkLernReBar/mobile-intel-waterfall) |
| Resumable multi-hour batch execution, fencing, and circuit breakers | [durable-agent-kernel](https://github.com/MarkLernReBar/durable-agent-kernel) |
| Merge-only CRM and destination write readback verification | [verified-agent-actions](https://github.com/MarkLernReBar/verified-agent-actions) |

## License

MIT License. See [LICENSE](LICENSE).

<!-- PORTFOLIO_STACK_START -->
## Part of the Proof-Carrying Agents stack

This repository belongs to **Layer 1. Honest perception, prospect intelligence, and grounded decisions** in Mark Lerner's open-source [Proof-Carrying Agents portfolio](https://github.com/MarkLernReBar). Every repository replaces prompt guesswork with a mechanical check you can verify offline.

| Repository | Mechanical guarantee |
| --- | --- |
| **prospect-engine** (this repo) | Provider-agnostic B2B prospect research and enrichment plugin for Claude, Codex, Cursor, and Antigravity (8 skills, 10 MCP tools) |
| [domain-footprint-probe](https://github.com/MarkLernReBar/domain-footprint-probe) | Zero-LLM operational software fingerprinter, static-plus-XHR inventory counter, zero-eval recipe compiler, and public registry clients |
| [localcrawl](https://github.com/MarkLernReBar/localcrawl) | Self-hosted, SSRF-hardened Firecrawl-compatible API, CLI, Python SDK, and MCP server |
| [conformal-discovery-bandit](https://github.com/MarkLernReBar/conformal-discovery-bandit) | Cold-start conformal threshold calibrator, 4-channel SPRT discovery bandit, and ground-truth-free decision-drift ledger |
| [decision-spec](https://github.com/MarkLernReBar/decision-spec) | YAML decision compiler with selection over generation and conformal calibration |
| [evidence-web](https://github.com/MarkLernReBar/evidence-web) | SSRF DNS-pinned web fetch, HTTP 200 CAPTCHA guards, and CDP render checks |
| [quotebank](https://github.com/MarkLernReBar/quotebank) | Zero-AWS TypeScript HMAC search relays, R2 Page Bank, DO pacer, and 0ms quote verification |
| [fact-truth-spine](https://github.com/MarkLernReBar/fact-truth-spine) | Prompt-injection HTML sanitizer, exact-offset UUIDv5 fact spine, 6-stage eligibility DAG, and 9-dim supply safety |
| [mail-oracle](https://github.com/MarkLernReBar/mail-oracle) | Pure-Python RFC 1035 DNS topology, 4-tier email lattice, and zero-false-verified QA |
| [measured-osint-skills](https://github.com/MarkLernReBar/measured-osint-skills) | Holdout-measured OSINT agent skills with explicit refusal contracts |
| [mobile-intel-waterfall](https://github.com/MarkLernReBar/mobile-intel-waterfall) | 4-tier early-stop mobile discovery waterfall with cached Twilio Lookup validation |

Explore all 6 layers and the complete 50-repository architecture map on the [MarkLernReBar profile](https://github.com/MarkLernReBar).
<!-- PORTFOLIO_STACK_END -->

