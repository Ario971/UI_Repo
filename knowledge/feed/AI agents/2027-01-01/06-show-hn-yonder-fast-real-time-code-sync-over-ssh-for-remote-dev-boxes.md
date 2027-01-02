---
title: "Show HN: Yonder – Fast, real-time code sync over SSH for remote dev boxes"
source: "Hacker News Top + Show HN"
url: "https://github.com/calebj0seph/yonder"
date: "2027-01-01"
topic: "AI agents"
type: "article"
read: false
summary: "I built this as I often work on computer graphics-adjacent projects where my agents frequently need to render things on the GPU and capture them, or run tests that involve the GPU. I have my agents offload these tasks to my dev boxes, where they need to sync the changed code on every command. None of the existing tooling for this quite worked for me (rsyn... (Local summary fallback used.)"
---

I built this as I often work on computer graphics-adjacent projects where my agents frequently need to render things on the GPU and capture them, or run tests that involve the GPU. I have my agents offload these tasks to my dev boxes, where they need to sync the changed code on every command. None of the existing tooling for this quite worked for me (rsync not having built-in file watching or good Windows support, Mutagen not being maintained anymore) so I built Yonder. Hope someone else finds it useful!
