---
title: "Show HN: I'm done with GitHub minutes for good. Now I run CI on a spare phone"
source: "Hacker News Show HN"
url: "https://github.com/mission-kit/mini-runner"
date: "2026-12-16"
topic: "AI dev tools"
type: "article"
read: false
summary: "I had this Galaxy A17 sitting in my drawer for decades. Now it's been running part of my CI. 142 runs since Dec 4. 131 passed, 1 failed, 10 cancelled. I didn't manage to root it (One UI 8 removed OEM unlock) so the GitLab and GitHub runners live inside Termux and a proot-distro Ubuntu. GitHub has a problem with payment options (and paying contributors as... (Local summary fallback used.)"
---

I had this Galaxy A17 sitting in my drawer for decades. Now it's been running part of my CI. 142 runs since Dec 4. 131 passed, 1 failed, 10 cancelled. I didn't manage to root it (One UI 8 removed OEM unlock) so the GitLab and GitHub runners live inside Termux and a proot-distro Ubuntu. GitHub has a problem with payment options (and paying contributors as well) and the phone was sitting in a drawer with 8 cores and 7 GB of RAM. It has its limitations tho. My first full builds died on vitest timeout. Lint and small builds are fine. Android kills background processes, so Termux:Boot brings everything back up, runners and board included. I power-cycled it once and didn't have to touch anything ever again. Jobs start with --isolated and won't read your phone's SSH keys. proot only isolates by path so only point it at repos you trust. For public repos, check-repo.sh refuses to start a runner until fork approval is on. The README is written so the dumbest and most bureaucratic coding agent can assist you to install or even do it for you.
