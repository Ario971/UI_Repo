---
title: "Show HN: Kavach AI – Local AST security scanner with 0.83% FPR and Git patches"
source: "Hacker News Show HN"
url: "https://github.com/rajrajak99/kavach-ai"
date: "2026-12-15"
topic: "AI dev tools"
type: "article"
read: false
summary: "Hey HN, I built Kavach AI (Apache-2.0, https://github.com/rajrajak99/kavach-ai ) because most SAST tools I tried in CI either took 30-60+ seconds per run, uploaded source code to external clouds, or spammed pull requests with style/false-positive noise so devs muted the bot. What Kavach AI does differently: * Local-first deterministic AST + cross-file tai... (Local summary fallback used.)"
---

Hey HN, I built Kavach AI (Apache-2.0, https://github.com/rajrajak99/kavach-ai ) because most SAST tools I tried in CI either took 30-60+ seconds per run, uploaded source code to external clouds, or spammed pull requests with style/false-positive noise so devs muted the bot. What Kavach AI does differently: * Local-first deterministic AST + cross-file taint analysis across Python, JS/TS, Go, C/C++, and Terraform — no source code leaves your terminal or CI runner (`pip install --upgrade kavach-ai && kavach .`). * Context-preserving .patch diffs and GitHub inline suggestion fixes (`git apply autopatch.patch`, or `--heal --test-cmd "pytest"` with automatic rollback if tests fail). * Low-noise guardrails: On the BenchProctor 2026.12.01 out-of-sample holdout (2,160 unseen Python cases, frozen rules), it scored 0.83% flat FPR and 1.000 CWE naming precision (CWE-78, CWE-89, CWE-502). Scanning its own `core/` (23 files, 9,011 LOC) takes ~2.1s pure AST with 0 findings (`python scripts/benchmark_local.py`). * Zero-install tryout or self-hosted GitHub App: Paste any public repo into https://kavach-security.vercel.app (e.g. `?repo=rajrajak99/kavach-ai`), or deploy the Docker/Railway/Render/Fly webhook daemon (`core/github_app.py`) for org-wide PR Check Runs. Honest tradeoffs: Static AST + regex rules can still miss complex cross-service dataflows or produce edge-case false positives on unusual wrappers — generated patches are reviewable suggestions, not blind auto-merges. Would love feedback on any false positives you hit on your own repos or which language/framework taint sinks we should add next!
