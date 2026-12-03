---
title: "Show HN: Rowel – An on-device secrets manager with no account and no server"
source: "Hacker News Show HN"
url: "https://github.com/fwdai/rowel"
date: "2026-12-02"
topic: "AI dev tools"
type: "article"
read: false
summary: "I ditched 1Password back in 2019, moving to my own app that encrypts and stores your sensitive data on your device. This was an app that I was mostly developing for my own needs. But recently I thought I'd take it a bit further, as passwords are not the only secrets I'd love to keep encrypted and stored on my device rather than in the cloud. So this app e... (Local summary fallback used.)"
---

I ditched 1Password back in 2019, moving to my own app that encrypts and stores your sensitive data on your device. This was an app that I was mostly developing for my own needs. But recently I thought I'd take it a bit further, as passwords are not the only secrets I'd love to keep encrypted and stored on my device rather than in the cloud. So this app evolved into Rowel. There is no account and no server. Each lockbox is a SQLCipher database on your disk, and every item's secrets are sealed again inside it with AES-256-GCM. The key comes from your master password through Argon2id. Besides passwords and passkeys, it has item types for SSH keys, API keys, and whole .env files. As well as passports, ID cards, secure notes and attachments. It runs on macOS, Windows, Linux and iPhone. It's GPL-3.0 and free for personal use. The threat model is in the repo, and I'd like to hear where it breaks: https://github.com/fwdai/rowel/blob/main/docs/threat-model.m...
