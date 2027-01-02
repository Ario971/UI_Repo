---
id: "chenyaqiang1123/dsh-agent-factory"
name: "chenyaqiang1123/dsh-agent-factory"
url: "https://github.com/chenyaqiang1123/dsh-agent-factory"
date: "2027-01-02"
source: "GitHub Trending"
category: "github_discovery"
kind: "mcp_server"
compatibility: 92
momentum: 45
risk: 24
integration_effort: 52
expected_gain: 87
composite: 73
replacement_target: ""
related_articles: [{"title":"Intervened partial replay for multi-turn agent trajectory repair","date":"2026-12-10","topic":"AI agents","similarity":0.322,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI agents/2026-12-10/08-intervened-partial-replay-for-multi-turn-agent-trajectory-repair.md"},{"title":"zingi603/contract-evidence-agent","date":"2026-11-30","topic":"AI dev tools","similarity":0.294,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI dev tools/2026-11-30/13-zingi603-contract-evidence-agent.md"},{"title":"Show HN: Arden, open-source, local-first personal agent for Mac","date":"2026-12-16","topic":"AI dev tools","similarity":0.241,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI dev tools/2026-12-16/10-show-hn-arden-open-source-local-first-personal-agent-for-mac.md"}]
pros: ["Recently updated (2027-01-02)","MIT license","GitHub Actions/CI detected","README mentions tests or validation"]
cons: ["No obvious v1 warning, still review upstream code before use"]
readme_quality: 100
has_ci: true
has_tests: true
setup_steps_count: 1
dependency_files: [{"name":"pyproject.toml","summary":"python project; deps requires, build-backend, name, version, description, readme, requires-python, license"}]
install_commands: ["git clone https://github.com/chenyaqiang1123/dsh-agent-factory.git","pip install -e \".[ui]\"          # optional extra: playwright"]
risk_flags: []
status: "new"
---

# chenyaqiang1123/dsh-agent-factory

Evidence-gated multi-agent software factory on DeepSeek Harness: task ledger, Codex/WorkBuddy workers, frozen checks, review verdicts, MergeGate merges, UI evidence, attention digest, measured metrics, and paired experiments.

URL: https://github.com/chenyaqiang1123/dsh-agent-factory

## Why it matters
You saved an article on 2026-12-10 about AI agents; this candidate overlaps with "Intervened partial replay for multi-turn agent trajectory repair" and may turn that reading into a practical workflow improvement.

## Pros
+ Recently updated (2027-01-02)
+ MIT license
+ GitHub Actions/CI detected
+ README mentions tests or validation

## Cons
- No obvious v1 warning, still review upstream code before use

## Repository Inspection
README quality: 100/100
CI detected: yes
Tests mentioned: yes
Setup steps estimate: 1

Dependency files:
- pyproject.toml: python project; deps requires, build-backend, name, version, description, readme, requires-python, license

Install commands found:
- git clone https://github.com/chenyaqiang1123/dsh-agent-factory.git
- pip install -e ".[ui]"          # optional extra: playwright

Risk flags:
- none detected

## Install
Nothing runs automatically. Review the upstream README before running any install command.

## README
# DSH Agent Factory

[![CI](https://github.com/chenyaqiang1123/dsh-agent-factory/actions/workflows/ci.yml/badge.svg)](https://github.com/chenyaqiang1123/dsh-agent-factory/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](pyproject.toml)

**An evidence-gated, multi-agent software factory built on DeepSeek Harness (DSH).**

DSH Agent Factory gives an LLM leader a deterministic control plane: a SQLite task
ledger, isolated workers (Codex, WorkBuddy, and a manual CUA lane), frozen
acceptance checks, independent review verdicts, a MergeGate that merges only after
explicit human approval, and a UI verification harness that produces reviewable
video/screenshot evidence.

English · [简体中文](README.zh-CN.md)

> **Scope note.** This repository is the Agent Factory **control plane** and its
> documentation, examples, and tests. It is independent of any research project
> that uses it; those projects, their experiments, and their check catalogs live
> in their own repositories.

> **Naming.** The merge gate is called **MergeGate** — our own module/role name.
> It lives in `leaderctl/merge_gate.py` and is invoked as `leaderctl merge`; it
> replaces the earlier role label that came from a reference project. The
> project name `DSH Agent Factory`, the control plane `Agent Leader`, the CLI
> `leaderctl`, and the external spec name `OpenFactory` are unchanged.

## Why

Long-running agent work fails in predictable ways: chat history becomes the
source of truth, workers report success without evidence, a reviewer edits the
checks that judge it, and merges happen through the same identity that wrote the
code. DSH Agent Factory addresses those failure modes with ordinary code:

- **One ledger, one writer.** Tasks, attempts, checks, evidence, approvals, and
  events live in `ledger.sqlite`. Chat and worker memory are not state.
- **Model proposes, controller constrains.** The leader decides what to do
  next; deterministic code decides whether a task may run, retry, stall, or
  wait for a human.
- **Evidence over self-report.** A worker saying "done" only starts verification.
  The checks catalog is human-maintained, frozen by SHA-256, and run by the
  controller — never invented by the model at verification time.
- **Review is a gate, not a comment.** Review tasks carry `--review-of` and an
  explicit `Verdict: ACCEPT|ACCEPT_WITH_FIXES|REJECT`. The MergeGate refuses to
  merge without a fresh `ACCEPT` verdict, green CI, and the exact reviewed SHA.
- **External side effects need a person.** `merge`, `deploy`, `delete`,
  `access`, `spend`, `prod`, and `checks_change` are human actions in
  `policy.json`; `--confirm` records explicit approval.
- **Runtime evidence for UI.** `leaderctl ui-verify` drives the real page,
  records one video per feature, collects page/console/network errors, binds
  hashes, and leaves the final judgement to a fresh verifier who watches the
  video and screenshots.

## How it fits together

```mermaid
flowchart LR
    H["Human owner<br/>goals · approvals · merge confirm"] --> L["DeepSeek Leader<br/>(DSH session)"]
    L --> C["Agent Leader control plane<br/>ledger · state machine · leases · budgets"]
    C --> CX["Codex worker<br/>isolated git worktree"]
    C --> WB["WorkBuddy worker<br/>gateway / CLI / manual CUA lane"]
    C --> CK["Checks catalog (frozen)<br/>command · diff_scope · file<br/>review_verdict · ui_evidence"]
    CX --> E["Evidence<br/>diff · logs · files · UI bundle"]
    WB --> E
    E --> CK
    CK --> R["Independent review<br/>review_of + Verdict"]
    R --> D["deliver<br/>agent branch / PR"]
    D --> MG["MergeGate<br/>exact SHA · CI · review ACCEPT · human confirm"]
    MG --> M["main"]
    M --> MET["report / watch / goals"]
```

DSH supplies the agent session, tools, and optional MCP bundle. Agent Factory is
a standalone Python package/CLI (`leaderctl`) plus an optional DSH MCP bundle;
it does not patch DSH itself. See [docs/design/architecture.md](docs/design/architecture.md)
for the full component model, data model, and state machine.

## Features

| Area | What is in this repository |
|---|---|
| Control plane | SQLite ledger (`leaderctl/db.py`), deterministic controller with leases, bounded retry/backoff, reconcile, concurrency slots (1 Codex + 1 WorkBuddy, CUA occupies the WorkBuddy slot), append-only events |
| Workers | Codex adapter (git worktree), WorkBuddy gateway/CLI adapter, manual CUA lane (`leaderctl cua start/finish` with nonce-bound outbox contract), SSH remote verification (`ssh:<host>`) |
| Evidence gates | Five check kinds: `command` (local or SSH), `diff_scope`, `file`, `review_verdict`, `ui_evidence` |
| Governance | `policy.json` (agent/human/forbidden), `checks.json` + `checks.lock.json` SHA-256 freeze, human re-lock, review verdict protocol, `review_of` linkage |
| MergeGate | `leaderctl merge`: batch ≤ 3, exact SHA, required CI, linked review `ACCEPT`, human approval bound to commits, binary split/ejection on failure, `merged` events, `--dry-run` |
| Delivery | `leaderctl deliver`: commit worker diff to a branch and push; separate `push_branch` approval; never touches `main` |
| Metrics | `report` / `watch`: to-merge, merge-wait, repairs, taken-back, check-time, worker tokens from adapter usage (coverage disclosed), human-touches; lightweight `goals` validation |
| Attention & dispatch | `leaderctl digest`: deterministic L0/L1/L2 brief (≤450 chars, one recommended next action); `task create --verbatim` copies the user's own words into the brief; depth-1 dispatch rule in brief and worker prompts |
| Paired experiments | `leaderctl experiment`: nine simulated delivery boxes, each mechanism against its own control on the same fresh games and a matched budget; one run per bar; `--out` JSON and `--svg` paired-bar chart; results in [experiments/results.svg](experiments/results.svg) |
| UI verification | Declarative feature maps → real browser → per-feature `.webm`, step screenshots, error/network assertions, hashes, fresh-verifier workflow |
| DSH integration | stdio MCP server with 12 `leader_*` tools, including read-only report/watch/digest; an optional DSH bundle template in `plugin/`; autotick ticker |
| OpenFactory | Canonical `factory/` roles/workflows, `AGENTS.md`, `.openfactory.json`; the repository follows the same "factory in the repo" pattern it documents |
| Tests | 13 self-contained test scripts: governance, MergeGate, report, metrics, attention, experiments, hardening, delivery, concurrency, CUA lane, MCP smoke/autotick, UI verification |

## Repository layout

```text
.
├── leaderctl/                  # Python package and CLI (stdlib only; Playwright optional)
│   ├── controller.py           # task state machine, dispatch, ticks, reconcile, approvals
│   ├── checks.py               # five evidence-check kinds
│   ├── catalog.py              # load/validate/lock the checks catalog
│   ├── policy.py               # agent / human / forbidden policy gates
│   ├── merge_gate.py                 # MergeGate: exact-SHA, CI, review ACCEPT, human gate, batches
│   ├── delivery.py             # branch commit + push
│   ├── report.py               # report / watch / goals
│   ├── experiment.py           # paired experiments: own control, matched budget, fresh games
│   ├── digest.py               # attention-aware L0/L1/L2 digest (≤450 chars)
│   ├── uiverify.py             # feature-map runner and evidence validator
│   ├── cua_lane.py             # manual CUA lane helpers
│   └── adapters/               # Codex and WorkBuddy adapters
├── tests/                      # runnable test scripts (no real worker/network needed)
├── examples/
│   └── inkworks-ai-training/   # self-contained UI verification demo + evidence
├── factory/                    # canonical OpenFactory roles and workflows
├── plugin/                     # optional DSH MCP bundle template
├── docs/                       # architecture, governance, user guide, CLI/checks/ops
├── checks.json / checks.lock.json / policy.json / watch.json / experiments.json
├── experiments/                # generated paired-experiment results (json + svg)
├── goals/                      # example goal file
├── AGENTS.md / .openfactory.json
└── CHANGELOG.md / CONTRIBUTING.md / SECURITY.md / LICENSE
```

## Quick start

Requirements: Python 3.10+ and git. Core tests need no network and no model
credentials. Playwright + a Chrome/Chromium browser are needed only for the UI
verification test and example.

```sh
git clone https://github.com/chenyaqiang1123/dsh-agent-factory.git
cd dsh-agent-factory

python3 -m venv .venv
. .venv/bin/activate
pip install -e ".[ui]"          # optional extra: playwright

# Offline control-plane checks
python3 -B -m leaderctl.cli checks verify
python3 -B -m leaderctl.cli goals --json
python3 -B -m leaderctl.cli status
python3 -B -m leaderctl.cli digest
python3 -B -m leaderctl.cli experiment run --id checks   # paired simulation, not real workers

# Test suites (the live WorkBuddy test skips itself if its desktop gateway is absent)
make test
```

Run the UI evidence demo against its local static server:

```sh
python3 -B -m leaderctl.cli ui-verify \
  examples/inkworks-ai-training/feature-map.json \
  --out /tmp/inkworks-evidence --verifier example-run
```

Typical governed task flow (after setting up a worker and a real target repo;
see the [user guide](docs/user-guide.md) and [checks reference](docs/checks.md)):

```sh
# 1. define a task in the ledger                                     (leader)
python3 -B -m leaderctl.cli task create --task-id t-demo --project demo \
  --actor codex --repo /path/to/repo --title "Change X" --brief brief.md \
  --check no-conflict-markers

# 2. deterministic dispatch + verification                           (controller)
python3 -B -m leaderctl.cli tick --once

# 3. review verdict linked to the implementation task                 (fresh reviewer)
python3 -B -m leaderctl.cli task create --task-id t-demo-review --project demo \
  --actor cua --title "Review t-demo" --review-of t-demo \
  --check review-verdict

# 4. record evidence decisions / push branch                          (agent)
python3 -B -m leaderctl.cli approve t-demo --decision accept --by agent-leader
python3 -B -m leaderctl.cli deliver t-demo --by agent-leader
#    then open a pull request for the pushed branch (e.g. `gh pr create`)

# 5. merge: dry-run first, then explicit human confirmation            (owner)
python3 -B -m leaderctl.cli merge t-demo --by jason.chen --dry-run
python3 -B -m leaderctl.cli merge t-demo --by jason.chen --confirm
```

`ui-verify` and the governance/MergeGate/MCP tests run offline. Real Codex,
WorkBuddy, `gh`, and SSH runs require the corresponding local setup; the test
suite substitutes fake workers and temporary ledgers.

## Documentation

| Document | What it covers |
|---|---|
| [Self-hosting (English)](docs/design/self-hosting.md) / [自托管（中文）](docs/zh/self-hosting.md) | DSH deployment, concurrent self-development, measured RSI loop and human merge gate |
| [docs/design/architecture.md](docs/design/architecture.md) | Components, data model, state machine, scheduling, adapters, delivery, MergeGate, metrics, DSH integration |
| [docs/design/attention.md](docs/design/attention.md) | How we applied MiniMax Bunny's attention ideas: L0/L1/L2 digest, verbatim dispatch, depth 1, what we did not copy |
| [docs/design/experiments.md](docs/design/experiments.md) | Paired experiments: own control per mechanism, matched budget, simulation model and assumptions, results, what is not claimed |
| [docs/design/governance.md](docs/design/governance.md) | Policy gates, frozen checks, review verdicts, MergeGate rules, audit trail, honest metrics, open boundaries |
| [docs/design/ui-verification.md](docs/design/ui-verification.md) | Feature maps, per-feature video, error/network assertions, evidence schema, fresh-verifier protocol, known limits |
| [docs/design/openfactory.md](docs/design/openfactory.md) | OpenFactory mapping, `factory/`, `AGENTS.md`, `.openfactory.json`, audit caveats |
| [docs/design/security-model.md](docs/design/security-model.md) | Trust boundaries, what the policy gate is and is not, hardening checklist |
| [docs/user-guide.md](docs/user-guide.md) | Installation, configuration, first task, workers, MCP bundle, UI verification, FAQ |
| [docs/cli-reference.md](docs/cli-reference.md) | Every subcommand and option |
| [docs/checks.md](docs/checks.md) | Check catalog schema, all five kinds, templates, locking |
| [docs/operations.md](docs/operations.md) | Continuous ticks, leases, CUA lane rules, recovery, backups, monitoring |
| [docs/troubleshooting.md](docs/troubleshooting.md) | Common errors and fixes |
| [README.zh-CN.md](README.zh-CN.md) / [docs/zh/](docs/zh/) | Chinese README, design, user guide, checks reference, attention notes |
| [CHANGELOG.md](CHANGELOG.md) | Release history |

## Status and limits

**Implemented and exercised by tests in this repository:** ledger/controller,
policy gates, checks lock, review verdict and `review_of`, MergeGate,
delivery, report/watch/goals, paired experiments (simulated), UI verification,
MCP server, and OpenFactory files.

**Deliberately not claimed:**

- The shipped code is a **policy gate**, not a cryptographic signature. The
  hard boundary against an agent writing `main` is a GitHub ruleset plus a
  separate MergeGate identity; that repository administration is deployment-specific
  and not configured by this repository.
- `tokens` measures adapter-reported worker usage per merged change (currently
  Codex); the Leader/DSH context and adapters that return no usage are excluded
  and coverage is printed in the fact note. `to-merge`, `merge-wait`, `repairs`,
  `check-time`, and `human-touches` are explicitly labelled proxies in `report`.
  A real-worker A/B and blind 2×2 review are not done; `leaderctl experiment`
  is a paired **simulation** harness over nine experiment boxes (own
  control, matched budget, fresh games, one run per bar) and is not a
  measurement of model or worker quality.
- WorkBuddy gateway/CLI and the manual CUA lane depend on a local desktop
  installation. Codex runs require the Codex CLI. `gh` and SSH checks require
  the corresponding credentials and network.
- `ui_evidence` validates hashes, metadata, and bound feature-map/app digests;
  it does not validate pixels or video semantics. A fresh verifier must still
  run the map and inspect the screenshots/video. Known P2 residuals are listed
  in [docs/design/ui-verification.md](docs/design/ui-verification.md).
- The control plane is a local/controlled-environment tool. It is not a
  sandbox, a multi-tenant service, or a production security boundary.

## Contributing

Contributions are welcome. Start with [CONTRIBUTING.md](CONTRIBUTING.md); report
vulnerabilities privately as described in [SECURITY.md](SECURITY.md), and follow
the [Code of Conduct](CODE_OF_CONDUCT.md). AI agents working in this repository
should read [AGENTS.md](AGENTS.md) first.

## License

[MIT](LICENSE) © 2026–2027 Jason.chen

