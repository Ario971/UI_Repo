---
title: "Show HN: Recovering your data from an undocumented file format using only vizbin"
source: "Hacker News Show HN"
url: "https://github.com/scottvr/vizbin"
date: "2026-12-22"
topic: "AI dev tools"
type: "article"
read: false
summary: "The 0.7.0 release is now on PyPi so `pip install vizbin` will get you a working copy of vizbin. The code and documentation is on github where linked above. The new features are exercised via a walk-through of a real blind recovery of the data inside an obsolete, proprietary, opaque binary file format, showing how each subcommand is used. There have been l... (Local summary fallback used.)"
---

The 0.7.0 release is now on PyPi so `pip install vizbin` will get you a working copy of vizbin. The code and documentation is on github where linked above. The new features are exercised via a walk-through of a real blind recovery of the data inside an obsolete, proprietary, opaque binary file format, showing how each subcommand is used. There have been lots of Binary Visualizaton Tools discussed here on HN in the past, including multiple similarly-named tools called `binviz`; this is vizbin , and to show that it is not just yet another arbitrary binary file visualizer, a new Case Study walk-through is given at https://github.com/scottvr/vizbin/blob/main/docs/CASE-STUDY.... which, I hope, will not only show the usefulness of vizbin as a tool on its own and not just as an aid in Reverse Engineering, but I'd love to see some of you post success at actually using it as shown to recover your own old data held hostage by obsolete and undocumented file formats, even when the original application cannot be run to generate blank and progressively modified versions of output files which might help in the deductive reasoning process in traditional RE. It is my belief that vizbin is unique in this ability, and to me it is fun to use. Of course, I'm also interested in hearing where vizbin wasn't enough for you to finish your task both here and as feature requests or bug reports as Issues on the github repo. Thanks for checking it out; I hope you (or your agent harness) find it useful!
