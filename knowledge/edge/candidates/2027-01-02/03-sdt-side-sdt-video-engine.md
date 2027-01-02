---
id: "sdt-side/sdt-video-engine"
name: "sdt-side/sdt-video-engine"
url: "https://github.com/sdt-side/sdt-video-engine"
date: "2027-01-02"
source: "GitHub Trending"
category: "github_discovery"
kind: "agent_framework"
compatibility: 75
momentum: 52
risk: 32
integration_effort: 36
expected_gain: 77
composite: 68
replacement_target: ""
related_articles: [{"title":"Show HN: I left AI agents running for 15 days to build a video codec","date":"2026-12-12","topic":"AI agents","similarity":0.231,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI agents/2026-12-12/06-show-hn-i-left-ai-agents-running-for-15-days-to-build-a-video-codec.md"},{"title":"FrontierCutBench: Benchmarking AI Agents for Professional Video Editing and Creation","date":"2026-12-17","topic":"AI agents","similarity":0.186,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI agents/2026-12-17/09-frontiercutbench-benchmarking-ai-agents-for-professional-video-editing.md"}]
pros: ["Recently updated (2027-01-02)","MIT license","2 GitHub stars","GitHub Actions/CI detected"]
cons: ["README mentions credentials or API tokens"]
readme_quality: 100
has_ci: true
has_tests: true
setup_steps_count: 2
dependency_files: []
install_commands: ["npx skills add sdt-side/sdt-video-engine --skill sdt-video-engine","git clone https://github.com/sdt-side/sdt-video-engine.git"]
risk_flags: ["README mentions credentials or API tokens"]
status: "new"
---

# sdt-side/sdt-video-engine

Open, agent-driven video pre-production and prompt compilation. SDT Video Engine Public Edition v0.4.0 (MIT).

URL: https://github.com/sdt-side/sdt-video-engine

## Why it matters
You saved an article on 2026-12-12 about AI agents; this candidate overlaps with "Show HN: I left AI agents running for 15 days to build a video codec" and may turn that reading into a practical workflow improvement.

## Pros
+ Recently updated (2027-01-02)
+ MIT license
+ 2 GitHub stars
+ GitHub Actions/CI detected

## Cons
- README mentions credentials or API tokens

## Repository Inspection
README quality: 100/100
CI detected: yes
Tests mentioned: yes
Setup steps estimate: 2

Dependency files:
- none detected

Install commands found:
- npx skills add sdt-side/sdt-video-engine --skill sdt-video-engine
- git clone https://github.com/sdt-side/sdt-video-engine.git

Risk flags:
- README mentions credentials or API tokens

## Install
Nothing runs automatically. Review the upstream README before running any install command.

## README
# SDT Video Engine

**Open, agent-driven video pre-production and prompt compilation.**

SDT Video Engine turns reusable character, visual style, location, storyboard and script assets into validated, model-aware live-action video prompts. It is a production workflow layer, not a neural video generator.

**Preview v0.6.3 · MIT license** | [日本語](README.ja.md)

## Architecture

```
User / multimodal agent
        ↓
AI Director → specialist roles
        ↓
Versioned assets + script + storyboard + shared direction
        ↓
Static validation → reference inspection (agent)
        ↓
Prompt compiler → profile adapter → manual handoff
        ↓
Human / agent review
```

Engine code stays separate from project files. Explicit project IDs and UUIDs, typed asset folders, content-keyed runs and immutable version references support continuity over multiple episodes. The deterministic CLI checks declared constraints, not visual identity itself.

## Requirements

- Python 3.10 or later; CLI uses only the standard library. No other SDT engine or Python package is required.
- Optional: an agent host with multimodal image understanding, filesystem/tool execution and the ability to load the skill or read its instructions. Video input is useful for reviewing results.
- No connected video service or API key is required. The engine outputs prompts and request records only.
- No specific LLM is required. Codex/ChatGPT, Claude Code or another capable agent are potential hosts if they expose the required capabilities; integrations have not been individually certified.

## Install as an agent skill

Once the repository is available, a compatible skills installer can install it:

```sh
npx skills add sdt-side/sdt-video-engine --skill sdt-video-engine
```

Or clone the repository and point your agent at `skills/sdt-video-engine/SKILL.md`. The standard skill contains the Python scripts, contract, role instructions and a fictional demo.

Example request:

> Use SDT Video Engine to create a new project, register my character and style references, make a 15-second storyboard, validate it, and output a generation prompt. Ask before any paid video generation.

## Run locally without an LLM

```sh
git clone https://github.com/sdt-side/sdt-video-engine.git
cd sdt-video-engine
python3 skills/sdt-video-engine/scripts/sdt.py new-project ./SDT_Workspace observatory --title "Observatory"
python3 skills/sdt-video-engine/scripts/sdt.py init ./SDT_Workspace/projects/observatory --demo
python3 skills/sdt-video-engine/scripts/sdt.py compile ./SDT_Workspace/projects/observatory episodes/demo/episode.json --model manual
python3 skills/sdt-video-engine/scripts/sdt.py new-episode ./SDT_Workspace/projects/observatory ep02
```

The fictional, text-only robot demo has no image files and intentionally warns that image identity is not verified. Read the generated `runs/<episode>/<scene>/<key>/prompt.txt`, `references.json`, `validation.json`, `request.json` and `storyboard.json`. Use real images only after creating your own project.

## Shared Storyboard Engine (v0.5)

```sh
python3 skills/sdt-video-engine/scripts/sdt.py compile ./SDT_Workspace/projects/observatory episodes/demo/episode.json --model seedance-2.5
python3 skills/sdt-video-engine/scripts/sdt.py compile ./SDT_Workspace/projects/observatory episodes/demo/episode.json --model muse-video-2
```

Optional scene direction, shot staging, actor performance, storyboard image references, and camera/transition contradiction checks extend the existing format without migrating old projects. Exact timing stays in the plan; Seedance defaults to ordered shots and Muse to time codes, with a per-scene override. See the [direction contract](skills/sdt-video-engine/references/storyboard-engine.md) and [source-backed adapters](skills/sdt-video-engine/references/adapters.md). The output is a manual handoff, not a rendered storyboard image or a submitted video job.

## Agent responsibilities

| Stage | Responsibility |
| --- | --- |
| Director | Resolve project, approve intent, coordinate work |
| Character / Style | Reuse canonical appearance and visual language |
| Script / Storyboard | Keep exact dialogue, timed beats, camera constraints |
| Continuity | Detect explicit contradictions; inspect images with available visual model |
| Compiler | Convert resolved plan to ordered prompt and reference map + editable storyboard |
| Generation / Review | Manual handoff; inspect user-provided output |

These roles are sequential guidance for a single agent by default, not a required multi-agent service.

## What is tested

```sh
python3 skills/sdt-video-engine/scripts/test_sdt.py
```

Static validation, project isolation, versioned asset resolution, camera and timing constraints, dialogue use, reference integrity, and continuity checks. The manual adapter remains provider-neutral. Tests also exercise the common live-action renderer, reference mapping, timing, conflict screening, model limits and the separation boundary. The old Higgsfield CLI flag is retained as a manual alias; no provider is contacted.

## v0.6.3 — Model Profile Update

Supported provider-specific profiles: Seedance 2.5 and Muse Video 2. Seedance 2.0 has been removed; unsupported model selections fail instead of falling back. Manual and the legacy Higgsfield manual alias remain available. Existing projects and compiled outputs are unchanged.

## v0.6.2 — Standalone Update

The Video Engine operates independently, with its own Storyboard Engine, offline model profiles and validation. No Anime Engine or separate Storyboard Engine installation is needed. Unsupported anime inputs are rejected locally; no automatic handoff or other engine execution occurs.

The regression suite checks imports and runs every CLI command and all supported profiles from an isolated directory with site-packages disabled and an empty home directory.

Check the installed version: `python3 skills/sdt-video-engine/scripts/sdt.py --version`.

## v0.6.1 — Architecture Separation Update

Video Engine is the live-action/offline compiler. The independent SDT Anime Engine v0.3.0 owns animation design, canonical voice/acting, stage-layout continuity, model/cast sheets, planned dual-clock dialogue guides and anime review procedures. The Video Engine no longer implements those extensions. Shared shot/staging/beat performance, ordinary reference roles, continuity checks and offline Seedance/Muse profiles remain.

Legacy anime scene inputs fail validation with an explicit routing message rather than being silently rendered as live action. Source files and existing compiled runs are not migrated or deleted; create an approved copy for Anime Engine and validate against its own frame-based contract. Old anime-only asset performance/layout metadata is omitted from live-action prompts with a warning. The former empty anime field is no longer exported in storyboard.json. Higgsfield remains a manual CLI alias but Anime Studio-specific numeric limits are removed; verify actual live-action capabilities independently. No model connection or provider submission.

## Stability update (v0.5.1)
Unknown storyboard modes and malformed audio now fail both check and compile. Mapping keys are canonicalized without reordering arrays, and run keys cover the complete output and validation record. All scenes are preflighted before any run is written.

## Stability update (v0.5.2)
Sequential camera moves are distinguished from same-phase contradictions. Explicit no-music constraints are checked against music settings. References must pass basic PNG, JPEG, GIF or WebP container screening in addition to SHA-256. This is not pixel decoding or arbitrary prose validation.

## Stability update (v0.5.3)
Multi-cut sequences require at least two shots. Missing or blank beat action emits a non-blocking warning (intentional dialogue-only or stillness is allowed); malformed action types are rejected. Prompt rendering never fills in missing action or changes dialogue.

## Privacy and limits

This public edition contains only generic engine code, documentation and fictional demos. Keep private production rules, project-specific assets and storage defaults in a separate private workspace or personal skill; never synchronize that private content back to this repository.

- Do not commit user projects, image/audio/video references, API tokens, or paid-generation logs to a public repository.
- Prefer project-local references, preserve file hashes, and check user authorization for external uploads. No API keys are bundled.
- Image and video similarity, speech timing, and generated motion are not guaranteed by static checks. A multimodal agent or human must review the actual material.
- Prompt compilation is deterministic for a fixed project and compiler version; external video output is not.
- No official affiliation with any model vendor. The workflow is independently implemented.

