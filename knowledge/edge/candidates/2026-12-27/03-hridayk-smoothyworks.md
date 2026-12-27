---
id: "hridayk/smoothyworks"
name: "hridayK/smoothyworks"
url: "https://github.com/hridayK/smoothyworks"
date: "2026-12-27"
source: "GitHub Search API"
category: "github_discovery"
kind: "agent_framework"
compatibility: 92
momentum: 45
risk: 32
integration_effort: 52
expected_gain: 77
composite: 69
replacement_target: ""
related_articles: [{"title":"dingjiai/agent-onboard","date":"2026-12-14","topic":"AI dev tools","similarity":0.234,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI dev tools/2026-12-14/13-dingjiai-agent-onboard.md"},{"title":"dgtlchika/trace-leftover","date":"2026-12-15","topic":"AI dev tools","similarity":0.229,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI dev tools/2026-12-15/10-dgtlchika-trace-leftover.md"},{"title":"Show HN: Appstore for your AI (that also checks for malware)","date":"2026-11-29","topic":"AI agents","similarity":0.205,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI agents/2026-11-29/07-show-hn-appstore-for-your-ai-that-also-checks-for-malware.md"}]
pros: ["Recently updated (2026-12-27)","Apache-2.0 license","GitHub Actions/CI detected","README mentions tests or validation"]
cons: ["README mentions credentials or API tokens"]
readme_quality: 100
has_ci: true
has_tests: true
setup_steps_count: 3
dependency_files: [{"name":"package.json","summary":"deps @biomejs/biome, @types/node, typescript, vitest, @playwright/test; scripts start, build, planner, dev, dev:server, dev:web, check, check:types"}]
install_commands: ["pnpm install   # once","pnpm start     # keep this terminal open","pnpm start --lan","pnpm planner init ../my-repository    # safe to run again","pnpm planner check ../my-repository   # works without the server","pnpm planner backup my-backup.json    # works while the server runs"]
risk_flags: ["README mentions credentials or API tokens"]
status: "new"
---

# hridayK/smoothyworks

Attempting to structure AI lead development

URL: https://github.com/hridayK/smoothyworks

## Why it matters
You saved an article on 2026-12-14 about AI dev tools; this candidate overlaps with "dingjiai/agent-onboard" and may turn that reading into a practical workflow improvement.

## Pros
+ Recently updated (2026-12-27)
+ Apache-2.0 license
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
- package.json: deps @biomejs/biome, @types/node, typescript, vitest, @playwright/test; scripts start, build, planner, dev, dev:server, dev:web, check, check:types

Install commands found:
- pnpm install   # once
- pnpm start     # keep this terminal open
- pnpm start --lan
- pnpm planner init ../my-repository    # safe to run again
- pnpm planner check ../my-repository   # works without the server
- pnpm planner backup my-backup.json    # works while the server runs

Risk flags:
- README mentions credentials or API tokens

## Install
Nothing runs automatically. Review the upstream README before running any install command.

## README
# smoothyworks

Attempting to structure AI lead development.

A visual planner for coding agents. An agent drafts a feature as a graph of
components and numbered steps, you edit and approve it in the browser, and a
pull request check shows which steps made it into the code.

The product has no final name yet. The command and packages use `planner`.

**Status:** early development. You can draw, comment on, submit, compare
and approve plans, and keep a glossary for each project. Claude Code can draft
plans and answer comments, and waits for approval before it edits code. The
canvas and a pull request check show which steps are in the code.

## How to use it

You need Git, Node 26, pnpm 12 and Claude Code. There is no installer yet, so
you run it from this repository. Run every `pnpm` command below in this folder.

### 1. Start it

```sh
pnpm install   # once
pnpm start     # keep this terminal open
```

Open the link it prints. The link works once and keeps that browser signed in
until you have not used it for 30 days. Run `pnpm start` again for a new link.
The server can only be reached from your own computer.

**To review plans on your phone**, stop the server and start it with:

```sh
pnpm start --lan
```

It also prints a short address. Type it on your phone, in the same Wi-Fi. It
works for any number of devices until you stop the server. A phone stays signed
in until you have not used it for 30 days, also when the server starts again, so
you can bookmark a plan. If Windows asks, allow Node.js on private networks only.
When several networks are found, choose one with `--lan 192.168.1.5`.

The start page lists every phone that is signed in. Press **Add a phone** there
to see the address again, or **Remove** to sign a phone out at once. Removing one
also changes the address, so that phone cannot use it to come back.

Anyone on your network who has the address can sign in and act as you in the
planner. The connection is not encrypted, so others on the network could also
read it. Only use `--lan` on a network you trust. Agents, command line routes and new tokens keep working only on your
computer.

To look around first, create a project, press **Import** and choose
`examples/notifications.json` from this repository.

### 2. Connect your repository

On the start page, go to **Agent tokens** and press **Create token**. The token is
shown only once, in a command that saves it as an environment variable:

```sh
setx PLANNER_TOKEN "<the token>"      # Windows
export PLANNER_TOKEN="<the token>"    # macOS and Linux, in your shell profile
```

To make it in a terminal instead, run `pnpm planner token create "Claude Code"`.

Then connect the repository you want to build in, from a second terminal:

```sh
pnpm planner init ../my-repository    # safe to run again
```

One repository is one project. `init` adds these files and keeps your other
settings:

| File | What it does | Commit it? |
| --- | --- | --- |
| `planner.json` | Names the project | Yes |
| `.mcp.json` | Lets Claude Code reach the planner | Yes |
| `.claude/skills/visual-plan/` | Teaches Claude Code how to plan | Yes |
| `.claude/settings.local.json` | Holds the hook that blocks edits without a plan | No, it has paths of this computer |

Run `init` again if you move the repository.

### 3. Ask for a feature

Open a **new** terminal in your repository, so it knows the token. Start Claude
Code on a new branch and ask as you normally would:

> Add email notifications when an order ships.

Claude Code drafts a plan, gives you a link and stops. Typos and other very small
fixes need no plan. It declares those as a small patch and makes them right away.

### 4. Review the plan

Each box is a part of the system. Open one to see its steps, which are the things
the code must do. Each step has an ID, such as `orders.EMAIL.1`.

- **To change it yourself**, edit it on the canvas, then press **Submit**.
- **To ask for a change**, select a box, line or step and write a comment. Then
  tell Claude Code to read your comments. Reload the page to see its new version.
- **To ask for a change to the whole plan**, press **Request changes**. The plan
  cannot be approved until there is a new version or you withdraw the request.
- **To see what changed** between two versions, press **Compare**.
- **To remove a plan**, press the back arrow to see all plans, then press
  **Delete**. A plan that was approved before can only be archived, and you can
  restore it later.
- **To remove a project**, press **Delete** next to its name. Nothing changes in
  your repository. Run `init` there again to bring the project back.
- **To look up a word**, point at it when it is a link, or tap it on a phone.
  Follow the link for the whole entry, or open the **Glossary**. Claude Code can
  suggest terms, and you decide which ones to keep.

### 5. Approve it

Press **Approve**, then tell Claude Code to continue. Saying "looks good" in the
chat is not enough. If the plan changes later, edits stop until you approve the
new version.

Approving also saves the plan in your repository. You are warned first when that
repository is public, or when that is not clear. Commit these files with your
code:

| File | Holds |
| --- | --- |
| `.plans/<feature>.yaml` | The approved plan and its signature |
| `.plans/<feature>.accepted.yaml` | The steps you accepted in step 6 |
| `.plans/keys/` | Public keys that prove who approved |
| `.plans/glossary.yaml` | What the words mean |

### 6. Follow the build

Claude Code puts the ID of each step in a comment above its code, and in the name
of a test. Go back to the canvas to see how far each step is:

| State | Meaning |
| --- | --- |
| Planned | No code names the step yet |
| Tagged | A comment in the code names it |
| Tested | A passing test names it too |
| Accepted | You looked at the code and accepted it |
| Needs review | The step or its code changed after you accepted it |

Select a step to read its code or open it in VS Code. Press **Accept this code**
when it does what the step says.

To see Tested, set up your tests to write a JUnit report, and add its path to
`planner.json`. Keep the project ID that is already there:

```json
{ "project": "...", "testReports": ["reports/junit.xml"] }
```

### 7. Check that nothing was missed

```sh
pnpm planner check ../my-repository   # works without the server
```

It fails when a step is missing, when the code names a step that is not in the
plan, or when a plan has no valid signature. It only warns about steps that are
Tagged or Needs review.

To check every pull request on GitHub, add this after the step that runs your
tests:

```yaml
- uses: hridayK/smoothyworks@main
  with:
    reports: reports/junit.xml
```

Merge `planner.json` and `.plans/keys/` into your main branch first. The check
trusts only the keys that are already there, so a pull request cannot approve
itself. The job uses Node 26 from this step on.

### If something goes wrong

| Problem | What to do |
| --- | --- |
| Claude Code has no `planner` tools | Check that `pnpm start` is running and `PLANNER_TOKEN` is set, then restart Claude Code from a new terminal |
| Every edit asks for permission, because the planner is not running | Run `pnpm start` |
| Edits are refused | Approve the newest version of the plan |
| The canvas does not show a new version | Reload the page |
| All steps stay Planned | Run `init` again while the server runs, and check that the code has the step IDs in comments |
| Steps stay Tagged | Run your tests, and check `testReports` in `planner.json` |
| The plan is approved but not saved | Press **Save to repository** |

### What it does not protect against

The hook covers the file editing tools of Claude Code, not files written by shell
commands. Approvals are signed with a key that only your user account can read.
This prevents mistakes, but it does not stop a program that runs as you.

### Your data

Data is kept in your app data folder: `%LOCALAPPDATA%\planner` on Windows,
`~/Library/Application Support/planner` on macOS and `~/.local/share/planner` on
Linux. Set `PLANNER_DATA_DIR` to use another folder.

```sh
pnpm planner backup my-backup.json    # works while the server runs
pnpm planner restore my-backup.json   # only into an empty data folder
```

A backup holds every plan, comment, approval and glossary term as plain records.
Browsers have to sign in again after a restore. The private signing key is left
out unless you add `--include-key`. Without it, old approvals can still be
checked, and a new key is made for new ones. Keep a backup that has the key
somewhere safe, because it can approve plans as you.

The app loads nothing from outside addresses. When you approve a plan, the
server asks the Git host of the connected repository whether it is public. That
sends only the address of the repository.

## Development

```sh
pnpm install
pnpm exec playwright install chromium webkit   # once, for the browser tests
pnpm dev      # run it, with changes to the code shown at once
pnpm planner  # any other command, such as: pnpm planner token list
pnpm check    # type check, lint and tests
pnpm format   # fix formatting and safe lint issues
```

After changing `packages/server/src/tables.ts`, run
`pnpm --filter @planner/server migrations`.

## License

[Apache 2.0](LICENSE)

