---
title: "Show HN: Arden, open-source, local-first personal agent for Mac"
source: "Hacker News Show HN"
url: "https://github.com/arden-hq/arden"
date: "2026-12-16"
topic: "AI dev tools"
type: "article"
read: false
summary: "hey hn, i wanted a personal agent, but i didn't want to spend a whole day setting one up. i also don't think an agent harness alone is something i should be paying a subscription for. so i built my own and open-sourced the entire stack: desktop app, agent harness, iOS app, relay between devices, memory system, etc you can think of it as free (no subscript... (Local summary fallback used.)"
---

hey hn, i wanted a personal agent, but i didn't want to spend a whole day setting one up. i also don't think an agent harness alone is something i should be paying a subscription for. so i built my own and open-sourced the entire stack: desktop app, agent harness, iOS app, relay between devices, memory system, etc you can think of it as free (no subscription for the app itself), opensource alternative to grok bot / dots / claude duet / muse apple silicon only for now, unfortunately architecture is pretty simple: it's an electron app, with bundled agent loop. i also decided to write a couple of libs to work with job queue, pubsub, git-like storage for memory all the data stored locally, in sqlite db and in markdown memory files i also was thinking about safety a lot, so every secret stored in vault, and model can't use it blindly; tool execution rules are strict as well. tested on meta's gaia2-mini vs stock OpenClaw and Hermes: 82.0% untimed (65.6% overall) at ~$0.046/task – on par with both (78.9%/64.4% and 79.7%/63.8%). check benchmarks/ is in the repo. you may connect any model, or use chatgpt sub (in case of any cloud model, your request would be sent to the provider, ofc) would be glad to answer any questions!
