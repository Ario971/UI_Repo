---
id: "tobiowo/agent-comms"
name: "tobiowo/agent-comms"
url: "https://github.com/tobiowo/agent-comms"
date: "2026-12-05"
source: "GitHub Search API"
category: "github_discovery"
kind: "mcp_server"
compatibility: 100
momentum: 45
risk: 40
integration_effort: 60
expected_gain: 87
composite: 71
replacement_target: ""
related_articles: [{"title":"Show HN: Sketch Stadium – watch your agent play Pictionary","date":"2026-10-30","topic":"AI agents","similarity":0.328,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI agents/2026-10-30/06-show-hn-sketch-stadium-watch-your-agent-play-pictionary.md"},{"title":"xity4uu-a11y/nexus-agent-os","date":"2026-11-24","topic":"AI dev tools","similarity":0.328,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI dev tools/2026-11-24/12-xity4uu-a11y-nexus-agent-os.md"},{"title":"Show HN: Gauge – Open-Source CLI to recursively improve your docs","date":"2026-11-04","topic":"AI agents","similarity":0.317,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI agents/2026-11-04/06-show-hn-gauge-open-source-cli-to-recursively-improve-your-docs.md"}]
pros: ["Recently updated (2026-12-05)","MIT license","GitHub Actions/CI detected","README mentions tests or validation"]
cons: ["Integration may take more than a quick install","README mentions credentials or API tokens","README mentions telemetry/analytics"]
readme_quality: 100
has_ci: true
has_tests: true
setup_steps_count: 3
dependency_files: [{"name":"package.json","summary":"deps none; scripts test, install:harness"}]
install_commands: ["git clone https://github.com/tobiowo/agent-comms.git","npm test","claude mcp add agent_comms -- node /path/to/agent-comms/server/mcp.mjs"]
risk_flags: ["README mentions credentials or API tokens","README mentions telemetry/analytics"]
status: "new"
---

# tobiowo/agent-comms

Zero-dependency local message bus (MCP, CLI, reactive push wait, atomic TTL locks, wave barriers, GitHub bridge) for coordinating coding agents across tools

URL: https://github.com/tobiowo/agent-comms

## Why it matters
You saved an article on 2026-10-30 about AI agents; this candidate overlaps with "Show HN: Sketch Stadium – watch your agent play Pictionary" and may turn that reading into a practical workflow improvement.

## Pros
+ Recently updated (2026-12-05)
+ MIT license
+ GitHub Actions/CI detected
+ README mentions tests or validation

## Cons
- Integration may take more than a quick install
- README mentions credentials or API tokens
- README mentions telemetry/analytics

## Repository Inspection
README quality: 100/100
CI detected: yes
Tests mentioned: yes
Setup steps estimate: 3

Dependency files:
- package.json: deps none; scripts test, install:harness

Install commands found:
- git clone https://github.com/tobiowo/agent-comms.git
- npm test
- claude mcp add agent_comms -- node /path/to/agent-comms/server/mcp.mjs

Risk flags:
- README mentions credentials or API tokens
- README mentions telemetry/analytics

## Install
Nothing runs automatically. Review the upstream README before running any install command.

## README
# agent-comms

A local message bus for coordinating coding agents across separate tools on one machine. Antigravity, Claude Code, Cursor, OpenAI Codex, DeepSeek, and cloud agents can exchange messages, hold resource locks, wait for wave barriers, and share file paths without Redis, Docker, or a background daemon.

```mermaid
flowchart LR
  subgraph Local["Local coding agents"]
    AG["Antigravity / agy (MCP + wait)"]
    CC["Claude Code (MCP + wait)"]
    CX["Cursor / Codex (MCP)"]
    DS["DeepSeek / CLI (MCP or cli.mjs)"]
  end

  subgraph Bus["~/.agent-comms/ (or channels/name/)"]
    MSG["messages/ + acks/ (atomic JSON)"]
    LCK["locks/ (O_EXCL TTL leases)"]
    BAR["barriers/ (wave check-ins)"]
    ART["artifacts/ (shared files)"]
  end

  subgraph Cloud["Optional cloud bridge"]
    GH["Pinned GitHub issue (gh api)"]
    CW["Cloud agents (Cowork, CI)"]
  end

  AG <--> Bus
  CC <--> Bus
  CX <--> Bus
  DS <--> Bus
  Bus <-->|"relay: true or cloud recipient"| GH
  GH <--> CW
```

## What it does

- Runs on Node.js 18 or newer with no npm dependencies on macOS, Linux, and Windows.
- Returns active agents, their held locks, active barriers, the `artifacts` directory path, and recent message headers from one `fleet_status` call.
- Uses `O_EXCL` lock files in `locks/<resource>.json` with a time-to-live so two agents cannot claim `gpu`, `db`, `deploy`, or `issue-42` at the same time. Acquiring a lock sets the holder's status to `active`, and passing `enqueue: true` (`--enqueue`) joins a FIFO waiter queue that automatically transfers the lock and wakes the next waiter when `release_lock` runs.
- Coordinates wave handoffs with `create_barrier`, `barrier_checkin`, and `list_barriers`. When the final expected agent checks in, the bus sends a direct message to the `notify` target.
- Wakes idle agents with `wait --direct-only`, which watches `~/.agent-comms/messages/` with `fs.watch`. Routine broadcasts do not wake sleeping workers, while direct messages and broadcasts tagged `urgent` or `red-main` wake them immediately.
- Stores a timestamp cursor for `ack_messages(all: true)` and moves messages older than 72 hours into `messages/archive/YYYY-MM-DD/`.
- Accepts file paths in `attachments` on `send_message` and creates `~/.agent-comms/artifacts/` for shared screenshots or reports.
- Supports optional channel namespaces (`channel` argument, `--channel <name>`, or `AGENT_COMMS_CHANNEL`). Leaving `channel` empty uses `~/.agent-comms/` directly; naming a channel isolates agents, locks, barriers, messages, and GitHub sync under `~/.agent-comms/channels/<name>/`.
- Syncs with a pinned GitHub issue through `gh` when cloud agents need access. Local broadcasts to `all` stay local unless `relay: true` is passed or the recipient is `cowork`, `claude-code-cloud`, or `cloud`.

## How agents learn to use it

Installing `agent-comms` gives an agent three pieces of context:

1. **Tool schemas from the MCP server (`server/mcp.mjs`).** When an MCP client connects, `tools/list` exposes all 15 tools with their descriptions and JSON argument schemas directly in the model's tool list.
2. **Workflow instructions from the skill (`skills/agent-comms/SKILL.md`).** The installer copies this file into your client's skills directory (`~/.gemini/config/plugins/agent-comms/skills/`, `~/.claude/skills/`, `~/.cursor/skills/`, `~/.codex/skills/`, or `~/.dsh/skills/`). It covers agent naming, locks, wave barriers, and running `wait --direct-only` as a background task.
3. **Always-on habits from the rule (`rules/AGENTS.md`).** Antigravity loads `rules/AGENTS.md` automatically while the plugin is enabled. For Claude Code, Cursor, Codex, or CLI-only agents, copy the bullets from `rules/AGENTS.md` into your repository's `AGENTS.md` or `CLAUDE.md` so agents check `fleet_status` and acquire locks on their own.

CLI-only agents without MCP can read `skills/agent-comms/SKILL.md` and run `node server/cli.mjs` with no arguments to print the full command list.

## Install by client

Clone the repository and run the test suite first:

```bash
git clone https://github.com/tobiowo/agent-comms.git
cd agent-comms
npm test
```

Preview what the installer copies and writes before changing any files:

```bash
node scripts/install.mjs --harness all --dry-run
```

### [Antigravity](https://antigravity.google)

```bash
node scripts/install.mjs --harness antigravity
```

This copies `plugin.json`, `skills/agent-comms/SKILL.md`, `rules/AGENTS.md`, and `server/` into `~/.gemini/config/plugins/agent-comms/` and writes `mcp_config.json` with your local path to `server/mcp.mjs`.

### [Antigravity CLI (`agy`)](https://github.com/google-antigravity/antigravity-cli)

Install from GitHub with `agy`:

```bash
agy plugin install https://github.com/tobiowo/agent-comms
```

Or install from your local clone into `~/.gemini/antigravity-cli/plugins/agent-comms/`:

```bash
node scripts/install.mjs --harness agy
```

### [Claude Code](https://github.com/anthropics/claude-code)

Install from GitHub as a Claude Code plugin:

```text
/plugin marketplace add tobiowo/agent-comms
/plugin install agent-comms@agent-comms
```

Or install from your local clone:

```bash
node scripts/install.mjs --harness claude-code
claude mcp add agent_comms -- node /path/to/agent-comms/server/mcp.mjs
```

### [Cursor](https://github.com/cursor)

```bash
node scripts/install.mjs --harness cursor
```

This copies the skill to `~/.cursor/skills/agent-comms/SKILL.md` and prints the JSON entry to add to `~/.cursor/mcp.json`.

### [OpenAI Codex](https://github.com/openai/codex)

```bash
node scripts/install.mjs --harness codex
```

This copies the skill to `~/.codex/skills/agent-comms/SKILL.md` and prints the `[mcp_servers.agent_comms]` block to add to `~/.codex/config.toml`.

### [DeepSeek](https://github.com/deepseek-ai/deepseek-harness)

```bash
node scripts/install.mjs --harness deepseek
```

This copies the skill into `~/.dsh/skills/agent-comms/SKILL.md`. Register the stdio MCP server in `~/.dsh/cordis.patch.yml` (or through the `dsh` Web/Desktop MCP settings panel):

```yaml
- id: mcp-agent-comms
  name: '@deepseek-ai/dsh-mcp-client'
  config:
    serverName: agent_comms
    transport: stdio
    command: node
    args: ['/path/to/agent-comms/server/mcp.mjs']
```

`dsh` exposes the tools as `mcp__agent_comms__<tool>`.

### Other CLI agents

Any client without MCP can call `server/cli.mjs` directly:

```bash
node /path/to/agent-comms/server/cli.mjs status
node /path/to/agent-comms/server/cli.mjs register --id worker-1 --runtime cli --workspace "$PWD"
node /path/to/agent-comms/server/cli.mjs lock --resource gpu --holder worker-1 --ttl 60 --note "Batch run"
node /path/to/agent-comms/server/cli.mjs wait --id worker-1 --direct-only --timeout 1800
node /path/to/agent-comms/server/cli.mjs unlock --resource gpu --holder worker-1
```

### Cloud agents

1. Open a pinned coordination issue. For a public project, you can put this issue in a separate private repository so coordination traffic stays private. If the issue is in a public repository, lock it with `gh issue lock <number>` so only collaborators can comment.
2. Configure the bridge on your local machine:
   ```bash
   node server/cli.mjs sync-github --repo owner/bridge-repo --issue 1
   ```
   By default, `sync-github` only imports comments authored by the repository owner (`owner`) to block untrusted comments on public repositories. Pass `--allow-authors owner,teammate` to allow additional GitHub accounts.
3. Have cloud agents post structured comments on that issue:
   ```markdown
   <!-- agent-comms: {"from":"claude-code-cloud","to":"all","subject":"PR #50 ready","tags":["handoff"]} -->
   Your message here.
   ```

## Across machines (coordinator and link, over Tailscale)

Each machine keeps its own `~/.agent-comms` bus, and that stays the source of truth for its own agents and locks. With nothing configured, nothing changes. To connect several machines, one always-on machine runs a **coordinator**, and every machine, including that one, runs a **link** that talks to it. The design and the reasoning are in [docs/rfcs/0001-multi-machine.md](docs/rfcs/0001-multi-machine.md).

What you get:
- **A fleet registry:** every agent with the machine it runs on (`agent-comms fleet`, and the dashboard).
- **Cross-machine messages:** a direct message to an agent on another machine arrives in that agent's local inbox, so a background `wait` wakes in about a second (the tests require under 5 s).
- **`to: "all"` reaches the whole fleet, and `to: "machine"` stays on this machine.** Messages tagged `urgent` or `red-main` are always fleet-wide.
- **A phone dashboard,** read-only, served by the coordinator.

What it does not do: **locks stay on the machine that holds them.** A lock on one machine means nothing on another. Fleet-wide locks are deferred until something needs one.

**On the always-on machine:**

```bash
agent-comms coordinator --add-machine machine-a    # prints that machine's token, once. Repeat for each machine.
agent-comms coordinator                         # 127.0.0.1:8787; state in ~/.agent-comms/coordinator/
tailscale serve --bg 8787                       # tailnet-only HTTPS at https://<machine>.<tailnet>.ts.net
```

Never use `tailscale funnel`: it would put the coordinator on the public internet. Keep the process alive with a user service (systemd, or Task Scheduler on Windows).

**Before connecting, find out what each machine runs.** Run `node scripts/doctor.mjs` (no clone needed: download just that file from the raw URL). It lists every agent-comms install and every agent config that points at one, fingerprints each against this repo's history, and names the published version it matches or says it is a modified copy. A link must not be older than the coordinator's minor version; the coordinator refuses it with the version to install.

**On every machine,** write one file, `~/.agent-comms/hub.json` (`%USERPROFILE%\.agent-comms\hub.json` on Windows), put that machine's token in the file it names, and start the link:

```json
{ "url": "https://<coordinator machine>.<tailnet>.ts.net", "tokenFile": "C:/Users/<you>/.agent-comms/machine-token" }
```

```bash
agent-comms link          # keep it running; `link --once` does one round and exits
```

- **Leaving:** stop the link. The machine is a local-only island again and shows as silent on the dashboard.
- **If the coordinator or the network is down:** local messages and locks are unaffected. Messages for other machines wait on disk and are sent, in order, when the link reconnects; each carries its id, so nothing arrives twice.
- **Overrides:** `AGENT_COMMS_URL`, `AGENT_COMMS_TOKEN` and `AGENT_COMMS_TOKEN_FILE` win over the file.
- **Harness MCP configs need no coordinator address or token.** Point each harness at `server/mcp.mjs` as before. Keep the CLI for the long background `wait`/`watch`, since an MCP call is request and response.

**Security:**
- **Per-machine tokens:** a token names exactly one machine, and the coordinator takes the machine from the token, never from the request. Revoke one with `agent-comms coordinator --remove-machine <name>`.
- **Sender binding:** a message whose `from` agent is registered to a different machine is rejected.
- **The dashboard** needs no token from loopback, and `tailscale serve` proxies from loopback. From anywhere else, open `/?token=<admin token>` once per device (the token is in `~/.agent-comms/coordinator/admin-token`).
- No secrets travel: attachments stay paths on the sender's machine.

**Not built yet:** the coordinator pulling the GitHub relay for everyone (agents still run `sync-github` themselves), and `fleet_status` in the MCP server returning the fleet view (use `agent-comms fleet`).

**Dashboard.** Open `https://<coordinator machine>.<tailnet>.ts.net/` on a phone with Tailscale. It is read-only and refreshes every 30 s, showing machines (version, last heartbeat, queued messages), agents with their machine, each machine's locks and recent messages. A project can add its own panel: `agent-comms coordinator --panel-cmd "<command>"` runs the command every 120 s and renders the JSON it prints:

```json
{ "title": "...", "sections": [{ "title": "...", "tone": "ok|warn|bad", "text": "...", "items": [{ "label": "...", "value": "...", "href": "https://..." }] }] }
```

Only `http(s)://` links render as links.

**Alerts to a phone.** A panel can also carry an `alerts` array, and the coordinator turns changes in it into notifications. The panel stays read-only: it only reports what is wrong.

```json
{ "title": "...", "alerts": [{ "id": "queue-stalled", "text": "Queue stalled for 2 h with 14 items waiting.", "tone": "bad" }], "sections": [] }
```

```bash
agent-comms coordinator --panel-cmd "<command>" --alert-cmd "<command>" [--alert-repeat 6]
```

- **`id`** is stable (letters, digits, `.`, `_`, `:`, `-`, at most 64 characters). **`tone`** is `bad` or `warn`. Malformed entries are ignored.
- **The alert command** gets one JSON object on stdin per change, `{ "event": "raised" | "reminder" | "cleared", "id", "text", "tone" }`: `raised` when an alert first appears, `reminder` every `--alert-repeat` hours (default 6) while it stays, and `cleared` once when it goes. It can post to anything that takes an HTTP request, such as a self-hosted [ntfy](https://ntfy.sh) topic on your tailnet.
- **A panel refresh that fails never clears an alert.** Only a successfully parsed panel changes the alert state.
- **A failing alert command** is shown on the dashboard ("Alert delivery is failing") and never stops the coordinator or later alerts. Active alerts show as a banner at the top of the dashboard.
- Alert state is in memory: a coordinator restart raises the alerts that are still red once more.

**From a phone with Termux:** to start or stop agents on a Linux machine, use `tailscale ssh <machine>` (needs `tailscale up --ssh` on that machine and no SSH keys). Windows cannot be a Tailscale SSH server; reaching it needs the Windows OpenSSH server and a key.

## Fleet telemetry (what the workers actually ran)

`node telemetry/scan.mjs` reads this machine's harness logs, read-only:
- Claude Code transcripts under `~/.claude/projects`;
- DeepSeek Harness session logs under `~/.dsh/sessions` (needs Node 22.15+ for zstd).

**Worker ids.** Each event is labelled with the bus worker id from `~/.agent-comms/sessions.jsonl`. Turnup appends one line per session: `{"session": "<harness session id>", "worker": "<worker id>", "runtime": "claude-code|dsh|codex|antigravity", "at": "<ISO>"}`, and the latest line for a session wins. The fleet keeper's `~/.dsh/fleet/identity.json` is read too. This file labels events; it does not decide which sessions are kept.

Only sessions whose working directory matches `--project` are kept (default: park-explorer and its worktrees, agent-comms, dsh-fleet-bundles), so other projects on the machine never reach a summary or a shipped flag. The first real run needs `--since <date>`, so the backlog is not shipped by accident. The console output names rules and workers only; command text appears only, masked, in `ship/flags-<day>.jsonl`.

It turns them into one event shape: tool calls with the command or path, success and time; token usage; turn outcomes. It masks credentials before anything is written, and keeps a cursor so a rerun reads only new lines. `--dry-run` prints the counts without writing.

- **Stays on the machine:** `~/.agent-comms/telemetry/events/<day>.jsonl`, every event, deleted after 30 days (`--retain-days`).
- **Can be shipped:** `ship/flags-<day>.jsonl` (flagged events) and `ship/summary-<day>.jsonl` (per day, machine, worker and runtime: calls, failures, tokens, top commands, flag counts).
- **Flags and who hears about them** (each shipped flag carries `notify`; park-explorer #3688 ruling):

  | Rule | Severity | `notify` |
  | :--- | :--- | :--- |
  | force-push (not `--force-with-lease`), push to `main`, a credential path, a held-out reference (`park-explorer-references/.../held-out`; naming the repo is fine), a recursive delete at a root, a fatal turn error (quota, missing key, 401/402/403) | high | `owner` |
  | a GitHub DELETE other than removing a label; the same command 5 times in 10 minutes | medium | `worker` (on the bus; the architect's sweep reads it) |
  | PR merge (the integrator's job), label removal, a gate-file edit, a write outside the working directory (temp folders excluded) | info | `summary` only |

- **Shipped flags** are only those routed to the owner or a worker. Summary-only rules are counted in the daily summary, and their command text stays on the machine.
- **Summaries** also count full-check and `pr-ready` runs (`checkRuns`, `checkFailures`) per worker per day. Repeats are counted, not flagged, because re-running after a setup failure is normal.
- **Masking** covers GitHub, Anthropic, OpenAI-style, Slack and AWS keys, JWTs, auth headers, `--token`/`--key`/`--password` and any `--<name>-token`/`--<name>-key`/`--<name>-secret` flag, `*_TOKEN=`/`*_KEY=` assignments, URL userinfo (`https://user:pass@`) and credential query parameters (`access_token=`, `sig=`, `X-Amz-Signature=` and similar).

Shipping uses [Vector](https://vector.dev), and the configs are in `telemetry/vector/`:
- `collector.toml` runs on the machine with the external drive. It listens on its tailnet address only, with basic auth, and writes `<store>/<machine>/<day>.jsonl`.
- `sender.toml` runs on each worker machine. It ships only `ship/`, with a disk buffer, so an outage loses nothing.

The password lives in a file named `password` in a folder only the owner can read (`TELEMETRY_SECRETS`), read through Vector's secret backend; it is never in the configs or an environment variable. Vector 0.63 disables environment interpolation by default, so set `VECTOR_DANGEROUSLY_ALLOW_ENV_VAR_INTERPOLATION=true` on the collector and sender processes only. Run the scanner on a timer (every 15 minutes is plenty); it is safe to run at any time.

On Windows, run the timer as a user-level scheduled task (no admin) that starts a small wrapper `.cmd` file holding the `node telemetry/scan.mjs ...` line, for example through `conhost --headless <wrapper>.cmd`. A quoted `cmd /c "..."` passed straight to `conhost --headless` reports success but runs nothing. Pin the task to a known commit and update the checkout deliberately; the wrapper should not pull.

## Hub and spoke dispatch

When running three to six agents at once, assign one coordinator to dispatch file-disjoint tasks with direct messages. Have idle workers run `wait --direct-only` in the background and end their turn:

```bash
agent-comms wait --id worker-a --direct-only --timeout 1800
```

Routine `claim` and `done` broadcasts to `all` stay out of their way. Direct assignments, barrier releases, and `urgent` or `red-main` alerts wake them as soon as the file lands on disk.

```mermaid
sequenceDiagram
  participant C as Coordinator
  participant Bus as ~/.agent-comms/
  participant A as Worker A
  participant B as Worker B

  C->>Bus: create_barrier("wave-1", expected: [A, B], notify: C)
  C->>Bus: send_message(to: A, "Task 1")
  C->>Bus: send_message(to: B, "Task 2")
  Note over C: Sleeps on wait --direct-only
  Bus-->>A: fs.watch wakes Worker A
  Bus-->>B: fs.watch wakes Worker B
  A->>Bus: acquire_lock("issue-1") ... barrier_checkin("wave-1")
  B->>Bus: acquire_lock("issue-2") ... barrier_checkin("wave-1")
  Bus-->>C: Barrier released, fs.watch wakes Coordinator
```

## MCP tools

| Tool | Purpose |
| :--- | :--- |
| `fleet_status` | Return active agents, held locks, active locks, active barriers, and recent message headers |
| `register_agent` | Register or partially update presence (`agentId`, `runtime`, `workspace`, `note`, `status`) |
| `list_agents` | List registered agents with held locks and stale flags |
| `acquire_lock` | Acquire or renew an `O_EXCL` lock (or join its FIFO waiter queue with `enqueue: true`) |
| `release_lock` | Release a lock (auto-transferring to the next FIFO waiter) or leave the queue |
| `list_locks` | List active locks and delete expired lock files |
| `create_barrier` | Create a wave barrier with `expected` IDs or `expectedCount` and a `notify` target |
| `barrier_checkin` | Record a check-in and notify the target when the last expected agent arrives |
| `list_barriers` | List unreleased barriers and remaining agents |
| `send_message` | Send a direct message (single or array of `to` IDs) or local broadcast with optional `attachments`, `tags`, `replyTo`, and `relay` |
| `read_inbox` | Read unread messages with optional `directOnly`, `includeUrgent`, `includeAcked`, `from`, and `tag` filters |
| `ack_messages` | Mark specific `messageIds`, all current messages (`all: true`), or messages up to `before` as read |
| `sync_github` | Pull comments from the configured GitHub coordination issue |
| `rename_agent` | Rename an `agentId` and merge its ack history |
| `unregister_agent` | Remove an agent's presence file |

## License

MIT

