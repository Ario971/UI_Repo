---
id: "velklish/backslop"
name: "Velklish/backslop"
url: "https://github.com/Velklish/backslop"
date: "2026-12-26"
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
related_articles: [{"title":"Foreseas/Poneglyph","date":"2026-12-13","topic":"AI dev tools","similarity":0.244,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI dev tools/2026-12-13/13-foreseas-poneglyph.md"},{"title":"dingjiai/agent-onboard","date":"2026-12-14","topic":"AI dev tools","similarity":0.242,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI dev tools/2026-12-14/13-dingjiai-agent-onboard.md"},{"title":"dgtlchika/trace-leftover","date":"2026-12-15","topic":"AI dev tools","similarity":0.238,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI dev tools/2026-12-15/10-dgtlchika-trace-leftover.md"}]
pros: ["Recently updated (2026-12-26)","MIT license","GitHub Actions/CI detected","README mentions tests or validation"]
cons: ["README mentions telemetry/analytics"]
readme_quality: 85
has_ci: true
has_tests: true
setup_steps_count: 4
dependency_files: [{"name":"package.json","summary":"deps @types/node, typescript; scripts build, prepare, pretest, typecheck, test, lint, release"}]
install_commands: ["npx --yes github:Velklish/backslop#v2.0.0 init","npx skills add Velklish/backslop","npx --yes github:Velklish/backslop#v2.0.0 upgrade --to 2.0.0","npm ci","npm ci --ignore-scripts","npm run build"]
risk_flags: ["README mentions telemetry/analytics"]
status: "new"
---

# Velklish/backslop

Backlog for your agents slop

URL: https://github.com/Velklish/backslop

## Why it matters
You saved an article on 2026-12-13 about AI dev tools; this candidate overlaps with "Foreseas/Poneglyph" and may turn that reading into a practical workflow improvement.

## Pros
+ Recently updated (2026-12-26)
+ MIT license
+ GitHub Actions/CI detected
+ README mentions tests or validation

## Cons
- README mentions telemetry/analytics

## Repository Inspection
README quality: 85/100
CI detected: yes
Tests mentioned: yes
Setup steps estimate: 4

Dependency files:
- package.json: deps @types/node, typescript; scripts build, prepare, pretest, typecheck, test, lint, release

Install commands found:
- npx --yes github:Velklish/backslop#v2.0.0 init
- npx skills add Velklish/backslop
- npx --yes github:Velklish/backslop#v2.0.0 upgrade --to 2.0.0
- npm ci
- npm ci --ignore-scripts
- npm run build

Risk flags:
- README mentions telemetry/analytics

## Install
Nothing runs automatically. Review the upstream README before running any install command.

## README
# backslop

backslop is a Node.js 26+ CLI that keeps tasks, architectural
decisions and living documentation in a Git repository. It works without a
hosted tracker or agent service.

## Install

From the project root:

```bash
npx --yes github:Velklish/backslop#v2.0.0 init
npx skills add Velklish/backslop
```

Run `npx skills add Velklish/backslop` from the project root without `-g` or
`--global` to install the optional `backslop-writer` documentation review
skill. Project scope keeps the skill in this repository and prevents it from
leaking into projects that do not use backslop. See [INSTALL.md](INSTALL.md)
for the one-time setup and documentation seeding steps. Claude Code users can
add `@AGENTS.md` to `CLAUDE.md` to load the standard project instructions. Add
`--lang ru` to `init` for Russian generated files. A project stores its exact
command in `backslop.json`.

A first `init` writes `"lang": "en"`; later runs preserve the existing choice.

`init` creates `backslop.json`, an `AGENTS.md` managed block, and the
documentation skeleton. It preserves project text outside owned sections.

## v1 to v2

The v1 `upgrade` flow calls the old migration and release-note commands, which
were removed in v2. Existing v1 projects must run the v2 CLI directly:

```bash
npx --yes github:Velklish/backslop#v2.0.0 upgrade --to 2.0.0
```

If v1 already changed `backslop.json`, restore the previous `cli` pin from Git
or edit it temporarily to the v2 command above, run the command, inspect the
diff, and commit the refreshed layout. The v2 `upgrade` finishes by running
`init`; it does not require a separate migration command. After upgrading, run
`<cli> lint`. Replace leftover v1 `` `[TODO]` `` placeholders in
`docs/GLOSSARY.md` and `docs/reference/README.md`, or remove untouched v1
stubs and rerun `init`. Even on the current release, `upgrade` refreshes stale
pins in untouched guides. Fix stale pins in hand-edited guides manually.
An edited journal header blocks a full upgrade before it changes the config.

Use `Code` for the second glossary column. `lint` also accepts its Russian
equivalent or legacy `EN` and requires `Definition` and `Evidence` in English
or Russian. See the [accepted headings](docs/reference/03-lint.md#glossary-columns).
Backticked paths in `Evidence` are file references, separate from identifiers.

## Choose a workflow

- `recommended` is the full worker and approver process.
- `tracker` keeps task records and checks without assigning roles.
- `docs-only` installs documentation, ADRs and the glossary without task
directories.

Select one with `init --workflow`. Existing tracker projects cannot be changed
to `docs-only` by accident. The layout and file contracts are in
[01. Layout and formats](docs/reference/01-layout.md).

## Documentation without task tracking

Run `init --workflow docs-only` for documentation, ADRs and the glossary without
task directories. Use `seed --scan`, `adr` and `lint` in that mode.

## Commands

Use the configured CLI from `backslop.json`:

| Command | Purpose |
|---|---|
| `new`, `mv`, `status` | Create, move and inspect tasks |
| `archive`, `fold`, `show`, `readiness` | Close, publish and retrieve records |
| `adr`, `seed --scan` | Record decisions and inventory documentation |
| `lint` | Check links, docs, glossary and tracker invariants |
| `gates` | Run the configured verification commands |
| `upgrade` | Update the pinned release and refresh owned files |

A symlinked task must resolve to the same file inside the project after
`mv` or `archive`. A dangling link occupies its path for `new` and `archive`.

The [CLI reference](docs/reference/02-cli.md) documents flags, output and
refusals. The [orchestrator contract](docs/reference/05-orchestrator-contract.md)
defines stable output channels, exit codes and JSON shapes.

## Repository development

```bash
npm ci
node dist/bin/backslop.js gates
```

The CLI uses only the Node.js standard library at runtime. The `prepare` script
compiles strict TypeScript 7 from `src/` into the ignored `dist/` directory.
The package entrypoint `bin/backslop.js` loads `dist/bin/backslop.js` when built
and falls back to `src/bin/backslop.ts` via Node.js 26 type stripping when a
Git dependency is installed with `npm ci --ignore-scripts`; `src/` and
`tsconfig.json` are shipped in `"files"` as well.

The repository gates are `npm run build`, `node dist/bin/backslop.js lint` and `npm test`. Read
[AGENTS.md](AGENTS.md), the [module map](docs/reference/06-module-map.md), and
the [documentation index](docs/README.md) before changing the tool.

