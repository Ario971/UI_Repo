---
id: "oreydelman/claude-wrapped"
name: "oreydelman/claude-wrapped"
url: "https://github.com/oreydelman/claude-wrapped"
date: "2026-12-09"
source: "GitHub Trending"
category: "github_discovery"
kind: "claude_skill"
compatibility: 93
momentum: 45
risk: 30
integration_effort: 44
expected_gain: 87
composite: 73
replacement_target: ""
related_articles: [{"title":"Show HN: Minimail – A Gmail client for multiple accounts and AI agents","date":"2026-12-08","topic":"AI agents","similarity":0.271,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI agents/2026-12-08/07-show-hn-minimail-a-gmail-client-for-multiple-accounts-and-ai-agents.md"},{"title":"Show HN: Mimzie, an agent-neutral alternative to the Claude Suite/Claude Cowork","date":"2026-11-11","topic":"AI agents","similarity":0.232,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI agents/2026-11-11/09-show-hn-mimzie-an-agent-neutral-alternative-to-the-claude-suite-claude.md"},{"title":"Show HN: Fleetlayer – Framework for running many AI agents on multiple machines","date":"2026-11-28","topic":"AI agents","similarity":0.197,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI agents/2026-11-28/06-show-hn-fleetlayer-framework-for-running-many-ai-agents-on-multiple-ma.md"}]
pros: ["Recently updated (2026-12-09)","MIT license","README mentions tests or validation","README includes install commands"]
cons: ["No obvious v1 warning, still review upstream code before use"]
readme_quality: 85
has_ci: false
has_tests: true
setup_steps_count: 4
dependency_files: []
install_commands: ["git clone https://github.com/oreydelman/claude-wrapped ~/.claude/skills/claude-wrapped","git clone https://github.com/oreydelman/claude-wrapped \"$env:USERPROFILE\\.claude\\skills\\claude-wrapped\"","npm install","npm run studio","npm run render"]
risk_flags: []
status: "new"
---

# oreydelman/claude-wrapped

Claude Wrapped: a Spotify-Wrapped-style story of your year with Claude Code. Local, read-only, tailored per person, with Hebrew.

URL: https://github.com/oreydelman/claude-wrapped

## Why it matters
You saved an article on 2026-12-08 about AI agents; this candidate overlaps with "Show HN: Minimail – A Gmail client for multiple accounts and AI agents" and may turn that reading into a practical workflow improvement.

## Pros
+ Recently updated (2026-12-09)
+ MIT license
+ README mentions tests or validation
+ README includes install commands

## Cons
- No obvious v1 warning, still review upstream code before use

## Repository Inspection
README quality: 85/100
CI detected: no
Tests mentioned: yes
Setup steps estimate: 4

Dependency files:
- none detected

Install commands found:
- git clone https://github.com/oreydelman/claude-wrapped ~/.claude/skills/claude-wrapped
- git clone https://github.com/oreydelman/claude-wrapped "$env:USERPROFILE\.claude\skills\claude-wrapped"
- npm install
- npm run studio
- npm run render

Risk flags:
- none detected

## Install
Nothing runs automatically. Review the upstream README before running any install command.

## README
# Claude Wrapped

Your year with Claude, told like a Wrapped story. Type `/claude-wrapped` in Claude Code and it turns the history already on your computer into a tap-through story with fluid wave visuals and its own music. Your top model lands on a spinning reel, your personality is drawn in a lottery across all 34 types, and at the end you get a card to share.

Everything runs locally and read-only. Nothing is uploaded and the scripts make no network calls.

Unofficial fan project, not affiliated with Anthropic or Spotify.

<p align="center">
  <a href="docs/claude-wrapped-video.mp4"><img src="docs/claude-wrapped-preview.webp" width="300" alt="Preview of the Claude Wrapped video: hours with Claude, top model reel, personality lottery and share card"></a>
  <br>
  <a href="docs/claude-wrapped-video.mp4"><b>▶ Watch the full video with sound</b></a> (48 seconds, made-up data)
</p>

## Install

You need [Claude Code](https://claude.com/claude-code) and Node 18 or newer.

Mac or Linux:

```bash
git clone https://github.com/oreydelman/claude-wrapped ~/.claude/skills/claude-wrapped
```

Windows (PowerShell):

```powershell
git clone https://github.com/oreydelman/claude-wrapped "$env:USERPROFILE\.claude\skills\claude-wrapped"
```

## Run

Start a new Claude Code chat and type `/claude-wrapped`. That's it.

The page opens in your browser and is saved as one file:

- Mac or Linux: `~/claude-wrapped/claude-wrapped-<year>.html`
- Windows: `%USERPROFILE%\claude-wrapped\claude-wrapped-<year>.html`

## Share your card

The last screen is a 1080×1920 card made for stories. Claude picks the layout and colors that fit you, then you can change both: five formats (grid, hero, receipt, stack, poster) and eight colors. Tap **Save image** or **Share**.

The card leaves out your prompts, project folder names and chat titles, so it is safe to post. (The full page does show your first prompt, project names and your longest chat's title, so keep that file to yourself.)

## Claude app chats

Your Claude app chats live on claude.ai. Export them from Settings > Privacy > "Export data", download the zip within 24 hours, and tell Claude where it is when you run the skill. You do not need to unzip it.

## Keep a full year

Claude Code deletes old sessions after 30 days by default, so your story may only cover the last month. The page says exactly which period it could see. To keep more next time, add `{ "cleanupPeriodDays": 400 }` to `~/.claude/settings.json`.

## Options

You can also run it without Claude:

```bash
node ~/.claude/skills/claude-wrapped/scripts/wrapped.mjs
```

| Option | What it does |
| --- | --- |
| `--lang he` | Full right-to-left Hebrew version |
| `--name Alex` | Name shown on the cover |
| `--year 2026` | Which year to wrap |
| `--chat <zip>` | Include a claude.ai chat export |
| `--claude-dir <folder>` | Add history copied from another computer (repeatable) |
| `--no-desktop` | Skip Claude Desktop and Cowork transcripts |
| `--out <folder>` | Where to save the page |
| `--no-open` | Don't open the browser |

Add `?classic=1` to the page URL for the flat look without waves.

## How it differs from the original

This is a heavily modified fork of [nateherkai/claude-wrapped](https://github.com/nateherkai/claude-wrapped) (MIT, see `LICENSE`).

- **Honest coverage.** It tells you which period it can actually see and never claims a full year when the history is partial. It also reads Desktop and Cowork transcripts.
- **A personality Claude chooses.** About 60 behavioral signals are measured; Claude reads them and picks one of 34 personalities, which slides to show, their order and tailored one-liners. Every number still comes from your data, and it works without Claude too.
- **New stats.** How your prompts changed over time, your most repeated mistake, tools and plugins you use (and ones installed but never touched), project timelines and your daily rhythm.
- **A careful "top X%".** Shown as a cautious range with its assumptions listed, not one made-up number.
- **A card that's yours.** Five layouts, eight colors and 21 stat blocks, picked for you and changeable, with one of 34 hand-carved personality symbols.
- **Hebrew.** A full right-to-left version.

## For contributors

- `SKILL.md`: what Claude follows at run time
- `CONTRACT.md`: architecture and rules
- `docs/symbols.md`, `assets/symbols/README.md`: the personality symbols
- `video/`: a Remotion promo video with fake data (`npm install`, then `npm run studio` or `npm run render`)
- Tests: `node --test tests/run.mjs`

## License

MIT. Original work copyright Nate Herk; modifications by the contributors of this fork.

