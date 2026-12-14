---
title: "Show HN: TabRetake – Re-record app demos from JSON using Playwright and FFmpeg"
source: "Hacker News Show HN"
url: "https://github.com/gnawbit/tabretake"
date: "2026-12-14"
topic: "AI dev tools"
type: "article"
read: false
summary: "TabRetake: edit a few lines of JSON, or tell Codex or Claude Code in one sentence, and it will automatically re-record a web app demo the way you asked. Whenever the web app I maintain gets an update, I have to re-record the demo materials all over again, and it often takes an afternoon to get it done, so I built this tool with Playwright + ffmpeg. Unlike... (Local summary fallback used.)"
---

TabRetake: edit a few lines of JSON, or tell Codex or Claude Code in one sentence, and it will automatically re-record a web app demo the way you asked. Whenever the web app I maintain gets an update, I have to re-record the demo materials all over again, and it often takes an afternoon to get it done, so I built this tool with Playwright + ffmpeg. Unlike common screen-recording and editing tools, it replays in a real browser, and exports landscape 16:9 and portrait 9:16 GIFs, MP4s and posters from a single timeline. It runs purely locally, is open source and free, and needs no sign-up. Recording currently only supports web apps; existing screen recordings can also be marked up and re-edited, and I will consider more platforms later. To try it: npm i -g @gnawbit/tabretake, then tabretake demo (Node 22 or 24 recommended). Project repo: https://github.com/gnawbit/tabretake
