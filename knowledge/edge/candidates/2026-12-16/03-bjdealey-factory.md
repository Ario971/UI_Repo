---
id: "bjdealey/factory"
name: "bjdealey/factory"
url: "https://github.com/bjdealey/factory"
date: "2026-12-16"
source: "GitHub Search API"
category: "github_discovery"
kind: "claude_skill"
compatibility: 92
momentum: 45
risk: 32
integration_effort: 44
expected_gain: 87
composite: 73
replacement_target: ""
related_articles: [{"title":"Show HN: Mimzie, an agent-neutral alternative to the Claude Suite/Claude Cowork","date":"2026-11-11","topic":"AI agents","similarity":0.289,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI agents/2026-11-11/09-show-hn-mimzie-an-agent-neutral-alternative-to-the-claude-suite-claude.md"},{"title":"Show HN: Minimail – A Gmail client for multiple accounts and AI agents","date":"2026-12-08","topic":"AI agents","similarity":0.279,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI agents/2026-12-08/07-show-hn-minimail-a-gmail-client-for-multiple-accounts-and-ai-agents.md"},{"title":"aswin-kevin/orchestrix","date":"2026-11-18","topic":"AI dev tools","similarity":0.255,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI dev tools/2026-11-18/13-aswin-kevin-orchestrix.md"}]
pros: ["Recently updated (2026-12-16)","MIT license","GitHub Actions/CI detected","README mentions tests or validation"]
cons: ["README mentions credentials or API tokens"]
readme_quality: 85
has_ci: true
has_tests: true
setup_steps_count: 4
dependency_files: [{"name":"package.json","summary":"deps @eslint/js, @types/node, eslint, globals, prettier, typescript; scripts test, typecheck, lint, format, smoke:guard"}]
install_commands: ["npm ci","npm test","npm run lint","npm run typecheck","claude plugin validate plugins/factory","claude plugin eval"]
risk_flags: ["README mentions credentials or API tokens"]
status: "new"
---

# bjdealey/factory

Claude Code plugin: idea to production with two human gates

URL: https://github.com/bjdealey/factory

## Why it matters
You saved an article on 2026-11-11 about AI agents; this candidate overlaps with "Show HN: Mimzie, an agent-neutral alternative to the Claude Suite/Claude Cowork" and may turn that reading into a practical workflow improvement.

## Pros
+ Recently updated (2026-12-16)
+ MIT license
+ GitHub Actions/CI detected
+ README mentions tests or validation

## Cons
- README mentions credentials or API tokens

## Repository Inspection
README quality: 85/100
CI detected: yes
Tests mentioned: yes
Setup steps estimate: 4

Dependency files:
- package.json: deps @eslint/js, @types/node, eslint, globals, prettier, typescript; scripts test, typecheck, lint, format, smoke:guard

Install commands found:
- npm ci
- npm test
- npm run lint
- npm run typecheck
- claude plugin validate plugins/factory
- claude plugin eval

Risk flags:
- README mentions credentials or API tokens

## Install
Nothing runs automatically. Review the upstream README before running any install command.

## README
# factory

A Claude Code plugin that takes a web product from an idea to production, and keeps it supported afterwards, with only two human decisions:

1. **Gate 1:** you merge the spec PR. That approves the spec, the plan and the tickets together.
2. **Gate 2:** you merge the release PR. That ships to production.

Everything between those gates runs on Claude Code's own features: saved workflows, subagents, hooks and cloud scheduled tasks. It calls the [agent-skills](https://github.com/addyosmani/agent-skills) collection by name, and GitHub, Railway and Sentry do the hosting, CI and monitoring. The plugin is a thin layer of orchestration and guardrails on top.

> **Status: pre-alpha.** Milestone 1 (web products on Railway) is being built. So far there are `/factory:status`, `/factory:doctor`, `/factory:resume` and `/factory:setup`, a short summary at the start of each session in a factory product, the guard and quality-gate hooks, and the scripts that create and protect a product repo. The stage commands (Define, Build, Verify, Ship, Operate) aren't built yet.

## Install

Install both plugins for your user (not just one project), so they load in every product repo:

```text
/plugin marketplace add bjdealey/factory
/plugin install factory@factory
/plugin marketplace add addyosmani/agent-skills
/plugin install agent-skills@addy-agent-skills
```

Then run `/factory:setup`. It checks Node, pnpm, git, the `gh`, Claude and Railway sign-ins and these plugins, and gives one command to fix each thing that's missing.

## Creating a product repo

Define will run this for you once a product has a name. It can also be run by hand:

```text
node <plugin>/bin/new-repo.mjs --name my-product --platforms web,api
```

It creates a **public** GitHub repo (rulesets and environments need GitHub Pro on private repos) with the toolchain, CI, labels, issue forms, the guard hooks and a ledger, and pushes `main` and `develop`. Then run the protection script **yourself**, in your own terminal; the guard won't let Claude run it:

```text
node <plugin>/bin/protect-repo.mjs <owner>/my-product
```

It adds rulesets on `main` (pull request and the `ci` check required, no bypass, not even for you) and `develop` (no force pushes or deletion), a `production` environment deployable only from `main`, and secret scanning with push protection. It's safe to run again: it fixes anything that has drifted. `node <plugin>/bin/setup-check.mjs --product <owner>/my-product` shows what's left.

## How the gates are enforced

Claude Code can act under your own GitHub identity, so a prompt that says "don't merge to main" isn't enough. Each product repo the factory creates carries:

- a **PreToolUse guard hook** that blocks, before they run, merges into `main`, pushes to `main`, production deploys, protection changes and reads of secret files;
- a **quality-gate hook** that won't let Claude finish while typecheck, lint or tests fail;
- **GitHub rulesets with no bypass**, as a backstop.

The hooks live in [`plugins/factory/guard/`](plugins/factory/guard/) and are copied into each product repo as `.factory/hooks/`, registered by the repo's own `.claude/settings.json` (template in [`plugins/factory/templates/common/`](plugins/factory/templates/common/.claude/settings.json)). They run as project hooks, so they also apply in cloud sessions and inside workflow agents, and Claude can't edit them. When the plugin ships a newer guard, `/factory:doctor` says so; update a repo's copy yourself with `node <plugin>/bin/update-hooks.mjs <repo folder>`, then commit it like any other change. The guard reads Bash, PowerShell and cmd syntax, sees through wrappers such as `bash -c`, `pwsh -EncodedCommand`, `npx` and `env`, and blocks anything it can't follow when it mentions a guarded tool. [`tests/guard/cases.json`](tests/guard/cases.json) lists what it allows and blocks.

## Repository layout

```text
.claude-plugin/marketplace.json   the marketplace (lists ./plugins/factory)
plugins/factory/                  the plugin itself
tests/                            node:test suites
```

## Development

Requires Node.js 22 or later.

```text
npm ci
npm test
npm run lint
npm run typecheck
claude plugin validate plugins/factory
```

The plugin has **no runtime dependencies**: hooks and helpers are plain Node.js using only the standard library, so the same code runs on Windows, macOS and Linux cloud runners. This repo is public, so it must never contain secrets, tokens or account-specific values. A test scans every file to enforce this.

**Skill evals.** `plugins/factory/evals/` holds `claude plugin eval` cases for the skills (see its README). On Windows the eval runner won't grant Bash, so they run on Linux or macOS: the `plugin-evals` workflow runs them on Haiku when a skill, its scripts or the evals change.

**Releasing.** `/plugin update` compares the `version` in `plugins/factory/.claude-plugin/plugin.json`. A merge to `main` that doesn't change it never reaches existing installs. Bump it, together with `package.json` (a test checks the two match), in every PR that changes the plugin.

## Licence

MIT. See [LICENSE](LICENSE). Bundled third-party skills keep their own licences (see [plugins/factory/skills/vendor/NOTICE.md](plugins/factory/skills/vendor/NOTICE.md)).

