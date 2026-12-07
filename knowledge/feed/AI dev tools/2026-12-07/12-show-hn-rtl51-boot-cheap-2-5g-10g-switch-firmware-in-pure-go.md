---
title: "Show HN: Rtl51 – Boot cheap 2.5G/10G switch firmware in pure Go"
source: "Hacker News Show HN"
url: "https://github.com/brennoo/rtl51"
date: "2026-12-07"
topic: "AI dev tools"
type: "article"
read: false
summary: "I maintain this terraform provider for HRUI switches. Testing it meant either real hardware or go-vcr cassetes, and both were a pain. Then I started emulating the switch instead. It worked well and I started adding new features like a switching fabric and linking multiple instances and pcapng capture. The provider tests are straightforward: whenever there... (Local summary fallback used.)"
---

I maintain this terraform provider for HRUI switches. Testing it meant either real hardware or go-vcr cassetes, and both were a pain. Then I started emulating the switch instead. It worked well and I started adding new features like a switching fabric and linking multiple instances and pcapng capture. The provider tests are straightforward: whenever there is a new firmware update I just add it to the testing matrix. No root/TAP/Hardware needed. not cycle-accurate nor complete ASIC (yet haha!)
