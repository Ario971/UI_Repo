---
title: "Show HN: Trained a 2B LLM for multilingual grammar checking"
source: "Hacker News Show HN"
url: "https://github.com/arnaudsm/Relecture"
date: "2026-12-08"
topic: "AI dev tools"
type: "article"
read: false
summary: "Since the popular proofreading apps are moving to the cloud, turning into keyloggers, and getting more expensive, I decided to build my own on-device alternative. I trained a 2B LLM based on Qwen3.5 for context-aware grammar and spell checking, and it works surprisingly well ! I'll write a blog post about it soon. The app is written in Rust with libadwait... (Local summary fallback used.)"
---

Since the popular proofreading apps are moving to the cloud, turning into keyloggers, and getting more expensive, I decided to build my own on-device alternative. I trained a 2B LLM based on Qwen3.5 for context-aware grammar and spell checking, and it works surprisingly well ! I'll write a blog post about it soon. The app is written in Rust with libadwaita (underrated design system imo) to keep it as lightweight as possible. The LLM runs in under 1.7 GB of RAM with llama.cpp, and tries to use hardware acceleration by default to keep battery life decent. It also caches results aggressively at the sentence level to stay fast on large documents. I'm now considering to mayble train a model from scratch to make even lighter. I think 500M params is theoritically possible, has anyone tried that before ?
