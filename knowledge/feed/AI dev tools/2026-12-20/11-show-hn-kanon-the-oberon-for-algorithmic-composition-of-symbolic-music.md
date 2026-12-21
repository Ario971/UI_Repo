---
title: "Show HN: Kanon – the Oberon for algorithmic composition of symbolic music"
source: "Hacker News Show HN"
url: "https://news.ycombinator.com/item?id=50976084"
date: "2026-12-20"
topic: "AI dev tools"
type: "article"
read: false
summary: "I am pleased to present my new Shannon platform and Kanon language for the algorithmic composition of symbolic music. Shannon is in the tradition of systems like Common Music, Nyquist and Max, but uses a statically typed, Oberon derived language instead of Lisp, SAL or graphs. It reflects both my background as a musician having used all kinds of algorithm... (Local summary fallback used.)"
---

I am pleased to present my new Shannon platform and Kanon language for the algorithmic composition of symbolic music. Shannon is in the tradition of systems like Common Music, Nyquist and Max, but uses a statically typed, Oberon derived language instead of Lisp, SAL or graphs. It reflects both my background as a musician having used all kinds of algorithms and tools over the years, and as a software engineer implementing programming languages and compilers. Kanon is designed to let a large composition be organized as a set of statically checked modules and independently evolving musical processes; modules make dependencies explicit and hide implementation details; processes and signals make the points of coordination explicit without forcing the entire score into a single control flow. In contrast to the other mentioned tools, scheduling and random functions are deterministic, so a given piece always plays the same way with a given seed value. The tool is open source and available on Github with documentation, examples and precompiled executables. Repository: https://github.com/rochus-keller/shannon/ Language specification: http://software.rochus-keller.ch/The_Kanon_Algorithmic_Compo... Tutorial: http://software.rochus-keller.ch/The_Kanon_and_Shannon_Prime... Composition to listen to: http://ov-0cc378.infomaniak.ch:8000/kanon_eternal_piano.mp3 , based on this Kanon score: https://github.com/rochus-keller/Shannon/blob/master/example... Note that this is a composition, not a live coding tool.
