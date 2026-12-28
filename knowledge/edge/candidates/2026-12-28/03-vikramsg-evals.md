---
id: "vikramsg/evals"
name: "vikramsg/evals"
url: "https://github.com/vikramsg/evals"
date: "2026-12-28"
source: "GitHub Trending"
category: "github_discovery"
kind: "agent_framework"
compatibility: 92
momentum: 45
risk: 32
integration_effort: 52
expected_gain: 77
composite: 69
replacement_target: ""
related_articles: [{"title":"Show HN: Coevon – Zero-LLM repo map and scope guard for AI coding agents","date":"2026-12-27","topic":"AI agents","similarity":0.348,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI agents/2026-12-27/06-show-hn-coevon-zero-llm-repo-map-and-scope-guard-for-ai-coding-agents.md"},{"title":"Show HN: I built an RPG where AI coding agents fight each other over MCP","date":"2026-12-22","topic":"AI agents","similarity":0.334,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI agents/2026-12-22/06-show-hn-i-built-an-rpg-where-ai-coding-agents-fight-each-other-over-mc.md"},{"title":"Show HN: Agent Instincts – judgment reflexes for AI coding agents","date":"2026-12-12","topic":"AI agents","similarity":0.32,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI agents/2026-12-12/07-show-hn-agent-instincts-judgment-reflexes-for-ai-coding-agents.md"}]
pros: ["Recently updated (2026-12-28)","MIT license","GitHub Actions/CI detected","README mentions tests or validation"]
cons: ["README mentions credentials or API tokens"]
readme_quality: 100
has_ci: true
has_tests: true
setup_steps_count: 3
dependency_files: [{"name":"package.json","summary":"deps @anthropic-ai/claude-agent-sdk, @anthropic-ai/sandbox-runtime, @opencode/sdk, commander, pino, undici, zod, @cloudflare/oxlint-config; scripts build, prepack, lint, typecheck, test, test:real"}]
install_commands: ["pnpm typecheck","pnpm lint","pnpm test        # fast, in-process fakes","pnpm test:real   # real SRT and embedded OpenCode against a fake model; no paid calls","pnpm add -D @vikramsg/evals","pnpm install"]
risk_flags: ["README mentions credentials or API tokens"]
status: "new"
---

# vikramsg/evals

Blind-judged context evaluations for coding agents in isolated sandboxes

URL: https://github.com/vikramsg/evals

## Why it matters
You saved an article on 2026-12-27 about AI agents; this candidate overlaps with "Show HN: Coevon – Zero-LLM repo map and scope guard for AI coding agents" and may turn that reading into a practical workflow improvement.

## Pros
+ Recently updated (2026-12-28)
+ MIT license
+ GitHub Actions/CI detected
+ README mentions tests or validation

## Cons
- README mentions credentials or API tokens

## Repository Inspection
README quality: 100/100
CI detected: yes
Tests mentioned: yes
Setup steps estimate: 3

Dependency files:
- package.json: deps @anthropic-ai/claude-agent-sdk, @anthropic-ai/sandbox-runtime, @opencode/sdk, commander, pino, undici, zod, @cloudflare/oxlint-config; scripts build, prepack, lint, typecheck, test, test:real

Install commands found:
- pnpm typecheck
- pnpm lint
- pnpm test        # fast, in-process fakes
- pnpm test:real   # real SRT and embedded OpenCode against a fake model; no paid calls
- pnpm add -D @vikramsg/evals
- pnpm install

Risk flags:
- README mentions credentials or API tokens

## Install
Nothing runs automatically. Review the upstream README before running any install command.

## README
# Evals

Tests whether changing only an agent's context, such as one `AGENTS.md` paragraph, makes fresh OpenCode sessions pass a task more often. Each experiment runs the starting context and one or more candidate contexts in fresh sandboxes, has a blind judge score every outcome and compares each candidate's pass rate with the starting context's. The [evaluation contract](docs/EVALS_CONTRACT.md) defines the method and the [glossary](GLOSSARY.md) its terms.

Task sessions use [Anthropic's sandbox runtime](https://github.com/anthropics/sandbox-runtime) (SRT), with `sandbox-exec` on macOS and bubblewrap on Linux.

## Set up

Requires Node.js >= 26.8.1 and pnpm >= 12.29.0 (see [`package.json`](package.json)).

- **In a project:** Run `pnpm add -D @vikramsg/evals` to install the `evals` command and its TypeScript types.
- **From a clone of this repository:** Run `pnpm install`, then `pnpm exec node src/cli.ts <command>` wherever this page says `evals <command>`.

On Linux, task sessions and real tests need `bwrap`, `socat` and `rg` in system tool directories on `PATH`, such as `/usr/bin`. Bubblewrap needs permission to create unprivileged user namespaces.

### Credentials

Run `opencode auth login` for the provider of `model`, and of `sessionModel` unless it is `claude-agent`. Provider settings, such as an Azure `resourceName` or `baseURL`, come from your global OpenCode config, `~/.config/opencode/opencode.json` or `opencode.jsonc` (under `$XDG_CONFIG_HOME` if it is set to an absolute path). Judge and optimizer calls accept any OpenCode sign-in, including subscriptions.

Task sessions sign in by the provider of their model:

- **`claude-agent`:** Claude Code's sign-in on this machine, from macOS Keychain or `~/.claude/.credentials.json` on Linux; OpenCode needs no `claude-agent` sign-in. The access token is read once and needs more than five minutes left. For a longer run, set `EVALS_CLAUDE_CODE_OAUTH_TOKEN` to a long-lived token from `claude setup-token`.
- **Any other provider:** An API key stored in OpenCode; an OAuth sign-in is refused. A session reaches only the provider's `baseURL`, else its Azure resource host.

## Test

```sh
pnpm typecheck
pnpm lint
pnpm test        # fast, in-process fakes
pnpm test:real   # real SRT and embedded OpenCode against a fake model; no paid calls
```

## Run an experiment

An experiment definition is a module whose default export takes a `Git` function for the fixture repository and returns the definition. Import `DefinitionInput` and `Git` from `@vikramsg/evals` to typecheck definitions while omitting settings the CLI fills in.

| Section | Holds |
| --- | --- |
| `environment` | `model`: the OpenCode model every judge and optimizer call runs on, as `{ "providerID", "id", "variant"? }`, such as `{ "providerID": "azure", "id": "gpt-6.2-sol", "variant": "high" }`. `sessionModel`, optional: the model task sessions run on instead of `model`, such as `{ "providerID": "claude-agent", "id": "opus", "variant": "medium" }` for Claude Opus on a Claude subscription |
| `execution` | The task sessions' agent and permissions, and the fixture source: base and change commits, excluded paths, base edits and, optionally, upstream repositories |
| `judgment` | When there is one, a judge-only reference such as the accepted commit |
| `search`, `holdout` | Optional: one search across several tasks and the tasks whose pooled result decides acceptance; see [`DefinitionSearch` and `Holdout`](src/models.ts) |
| `tasks.<id>.execution` | The prompt, the withheld paths, the outcome to capture and the `candidates`; optionally a `stopCondition`, the task's own `fixture`, a `seed`, a `bin` directory and `simulationErrorPaths`, described below |
| `tasks.<id>.execution.candidates` | The candidate contexts by name, such as `manual` and `gepa`. Each is a `contextChange`, an `optimization` that searches for one, or `{ "search": "definition" }` to run the change the definition's `search` selects |
| `tasks.<id>.judgment` | The rubric: the task as the judge sees it, its materials, its checks and an example |
| `tasks.<id>.experiment` | Trials per variant and the target pass rate |

Every candidate of a task is compared with the same baseline trials, and each gets its own decision.

Running it calls the session model for every trial, and `model` for every judgment and optimizer model call. Each call is billed at the cost OpenCode reports. A model OpenCode has no price for, such as a subscription model or an unpriced custom deployment, reports $0, so its calls never count toward `--budget-usd`.

```sh
evals run ./example/experiment.ts --repo /path/to/worktree --budget-usd 15
```

By default, `run` uses the current Git worktree and writes to `.evals/runs/<run-id>` inside it. Use `--repo <path>` to select a worktree or `--out <dir>` to select a runs directory. The definition path is relative to the working directory.

- `--only <task id>` runs one task. If a selected candidate needs a shared search whose tasks are missing, use `--baseline-only` or select a candidate that does not need it. A holdout is pooled only when all of its tasks run.
- `--trials <n>` overrides the trials per variant for a pilot.
- `--candidate <name>`, repeatable, compares only the named candidates with the baseline; every selected task must have at least one of them. `--baseline-only` runs no candidate, to measure the baseline's pass rate before writing or searching for a change. Neither runs a search that no remaining candidate needs.
- `--concurrency <n>` sets how many sessions and judgments run at once: by default 2 for `claude-agent` sessions, which share one subscription's rate limits, and 3 otherwise.
- `--budget-usd` is an admission threshold, not a cap: once the recorded cost passes it, no new session, judgment or optimizer model call starts, and work already running finishes. The comparison is then incomplete, even when every outcome was captured but some are unjudged. Recorded cost covers sessions that wrote a report, judge calls that answered, including replies that were not a valid verdict, and optimizer model calls; a failed session's or failed judge call's usage is not counted, so the limits below bound it.
- Each session is stopped after 30 minutes and each judgment after 15. The harness agent takes at most 200 model steps per prompt.

### Stop a session early

A task session runs until the agent finishes, unless the task's `stopCondition` says otherwise. The runner checks for the condition about every quarter second, interrupts the session once it holds, and captures the outcome after the session has stopped.

- `{"kind": "file-created", "path": …}` stops the session once that fixture file is a regular file.
  - Nothing may exist at the path when the session starts.
  - The stop lags the file by up to a quarter second plus the interrupt, and the outcome is read afterwards, not at the moment the file appeared. A file written in several steps, or changed during that lag, can be captured part-written or changed. Have whatever writes the file publish it complete and only once, for example by writing a temporary file and hard-linking it into place.
- `{"kind": "question"}` stops the session at the first question the agent raises to the user with OpenCode's question tool. The outcome records that question's text, options and whether several or a custom answer are allowed, and the judge sees it under "Question raised to the user". The harness must not deny the `question` permission.

A session that ends by itself, with or without its stop condition met, is captured as usual. One that ended by itself without succeeding is an error, never a stop.

### Continue a conversation

A task's `seed` holds earlier turns, `{"role": "user" | "assistant", "text": …}`, alternating and starting with a user turn and ending with an assistant turn. The session starts as that conversation, on the session's model, and `prompt` is the next user turn. The turns are text only; for a longer real conversation, write each tool call into its turn as text.

### Simulate commands

A task's `bin` names a fixture directory, such as `stand-ins`, that is put first on the session's `PATH`, so a stand-in script there runs in place of a real command. Add a stand-in with a base edit `{"kind": "add", "path": …, "content": …, "executable": true}`.

A stand-in can log each call to a fixture file, and a response outcome can capture that file with `{"kind": "response", "paths": […]}`, so the judge sees what the agent ran beside what it said. When a stand-in meets a call it does not simulate, it writes one of the task's `simulationErrorPaths`; a trial after which such a file exists has no outcome, because the agent worked in a world other than the one the task describes, though its cost still counts toward the budget. The comparison is then incomplete, rather than the agent failing.

### Give task sessions an upstream repository

When a task needs another project's history, such as the tool a change updates, add the repository with its pinned refs to the fixture source's `upstreamRepositories`, and say in the task's prompt where it is. [`UpstreamRepository`](src/models.ts) describes what each session gets.

### Search for a context change

A candidate can use an `optimization` to search for a context change. Set the editable files and the limits on proposals and trials per proposal. Editable files cannot overlap outcome or withheld paths in the tasks that use the change.

- **GEPA** (default) rewrites one or more editable files.
- **ACE** (`optimizer: "ace"`) appends learned guidance to one editable file. Set `ace` to override the [playbook settings](src/models.ts).

Search uses the task's blind rubric and selects the best proposal that improves on the starting context under the [search score](docs/EVALS_CONTRACT.md#searching-for-δ). A proposal that introduces a changed, withheld or scored task path is refused. Search stops when a context passes every trial, or stops without a selected change if a trial or model call fails or the budget runs out. When no proposal improves on the starting context, the candidate is `not-accepted` without comparison trials.

## Output

`run.json` records the definition path, resolved configuration and totals, including cost and stop status. `run.log` holds the same JSON-line progress events sent to stderr.

| File | Holds |
| --- | --- |
| `<task>/outcome-<trial>.json` | The captured files or response, session summary and stop reason, or a trial error |
| `<task>/judgments.json` | Judgments by blind ID, saved before unblinding |
| `<task>/assignment.json` | Trial start order and the blind ID mapping |
| `<task>/result.json` | Pass rates and decisions |
| `<task>/<candidate>/optimization.json` | Search scores, feedback, refused proposals, selected change and search cost |
| `<task>/<candidate>/search/` | Search outcomes, judgments and blind assignments by proposal, task and trial slots |

A definition's `search` writes the same files to `shared-search/` at the top, and its `holdout` decision goes to `holdout.json`.

## What a session can reach

- **Files:** Sessions work in a fresh workspace, home and state. They see the fixture's instructions, skills and configuration, permitted runtime files and any pinned read-only upstream. The host checkout and sibling sessions are denied. System paths such as `/usr` and `/etc` remain readable; on Linux, a write into a masked directory can succeed inside the sandbox without persisting on the host.
- **Network:** Only the session model's API host is reachable through SRT's proxy. Sessions cannot connect directly to host loopback.
- **Credentials:** Tools inside the session can read the session's own provider credential. A captured outcome or runner error containing that credential becomes an error without the credential text.

## Inspect a run

`evals api get /api/doc` lists the routes and their JSON Schemas.

```sh
evals api get /api/run
evals api get /api/run/2026-12-26T120000Z
evals api get /api/run/2026-12-26T120000Z/result --out /path/to/runs
```

Inspection uses the same [runs directory settings](#set-a-default-worktree-or-runs-directory) as `run`. Use `--out <dir>` to read another directory. A stopped run may have only some task results and no holdout result.

### Set a default worktree or runs directory

Both `run` and inspection read `~/.config/evals/config.json` (under `$XDG_CONFIG_HOME` if it is set to an absolute path). Add either or both settings:

```json
{ "repo": "/path/to/worktree", "runsDir": "artifacts" }
```

Paths in the file are relative to its directory. Select a different file with `evals --config <file> …` or `EVALS_CONFIG`. `EVALS_REPO` and `EVALS_RUNS_DIR` override file values; command flags take precedence. Relative paths in flags and environment variables use the working directory.

## Calibrate a judge

Run `evals api post /api/judge --data @calibration.json` to judge a known submission against a rubric before running an experiment. See `evals api get /api/doc` for the schemas. Pass JSON directly, use `@file` for a path relative to the current directory, or use `-` to read from stdin.

Calibration uses the same [OpenCode credentials](#credentials) and paid judge calls as a run. A scored judgment includes the answer and reason for each check and reports usage and cost. A failed judgment reports the error and any invalid replies.

## Use the bundled skill

Run `evals skill install agent-eval` to install the skill and its references in `.agents/skills` in the current directory. Use `--global` for `~/.agents/skills` or `--dir <path>` for another skills directory. Replacing an existing install requires `--force`.

Use `evals skill list` to see what's bundled, `evals skill show agent-eval` to read the skill, or `evals skill path agent-eval` to find the bundled directory.

