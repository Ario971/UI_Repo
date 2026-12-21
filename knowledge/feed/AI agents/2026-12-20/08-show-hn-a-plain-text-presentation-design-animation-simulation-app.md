---
title: "Show HN: a plain text presentation/design/animation/simulation app"
source: "Hacker News Top + Show HN"
url: "https://github.com/Shabang-Systems/elucidate"
date: "2026-12-20"
topic: "AI agents"
type: "article"
read: false
summary: "Hey HN! I irresponsibly spent much of NeurIPS and after making Elucidate, a presentation app, after being done with Apple Keynote. Instead of making sequential \"slides\", you make Figma style frames than you connect together. To quickly make animations, a dedicated \"animation mode\" uses Skeuomorphic \"onion peels\" like an old-school Disney animator, so you... (Local summary fallback used.)"
---

Hey HN! I irresponsibly spent much of NeurIPS and after making Elucidate, a presentation app, after being done with Apple Keynote. Instead of making sequential "slides", you make Figma style frames than you connect together. To quickly make animations, a dedicated "animation mode" uses Skeuomorphic "onion peels" like an old-school Disney animator, so you can click and drag and the system will interpolate. You can morph anything-into-anything, like Manim. HTML elements are also supported, with Framer Motion backed animations. Inspired by Ink and Switch's Inkling design system, the app also has a SAT solver and constraints system, so you can make physically-plausible animations by defining handles and locking angles (think, something like a pulley). One nice thing about the app is that the storage format is plain text: an Emacs Org file + a common LISP ish dialect for the layout and keyframes. This allows you to outline a presentation inside Emacs/Logseq, and then have it show up already live in the GUI editor, then you can play with layouts and stuff. One nice consequence of a plain text storage format is that the system can be used by agents essentially for free, by pointing to the presentation bundle + the app's docs. Feel free to give it a whirl, and me know what if you think!
