---
title: "Show HN: MecoFax – Fax over IP SIP web client written from scratch in Rust"
source: "Hacker News Show HN"
url: "https://github.com/HeyMeco/MecoFax"
date: "2026-12-02"
topic: "AI dev tools"
type: "article"
read: false
summary: "In many jurisdictions FAX is still one of the few actual legal digital ways to transmit information. In the medical field or in government agencies it’s still heavily used even though slowly companies are taking down their fax numbers. For the places that still have them it’s almost like a cheat code to get something expedited without having to send certi... (Local summary fallback used.)"
---

In many jurisdictions FAX is still one of the few actual legal digital ways to transmit information. In the medical field or in government agencies it’s still heavily used even though slowly companies are taking down their fax numbers. For the places that still have them it’s almost like a cheat code to get something expedited without having to send certified mail. So come to my surprise that there aren’t really any (not even speaking of open source) tools available to simply connect your existing IP phone line for this usecase. The thing coming closest is the german router manufacturer AVM who has Fritz!Fax but it has an atrocious UI and can’t handle multi page documents. This led me to create MecoFax which is a simple docker image which can be deployed via compose to x86/arm64 and only needs your SIP information to be ready to use.
