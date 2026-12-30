---
title: "Show HN: VG – A heterogeneous parallel language for CPUs and GPUs"
source: "Hacker News Show HN"
url: "https://github.com/Kaiyao-Ge/vg-api"
date: "2026-12-30"
topic: "AI dev tools"
type: "article"
read: false
summary: "Hi HN, I'm developing a new programming language called VG, which I hope it allows user to comfortably writing both CPU and GPU codes. At very begining I was just tormented by CG homework, because I really don't like the way GL pass data between CPU and GPU. I want a language which can pass data by argument, and easily enough to use, at least easier than... (Local summary fallback used.)"
---

Hi HN, I'm developing a new programming language called VG, which I hope it allows user to comfortably writing both CPU and GPU codes. At very begining I was just tormented by CG homework, because I really don't like the way GL pass data between CPU and GPU. I want a language which can pass data by argument, and easily enough to use, at least easier than vulkan. I really think exiting GPU programming model always ask users to determine something they don't need. VG is tring to make programmer just focus on algorithms, other questions like where needs sync and which datas should keep in VRAM, are more naturally to be answered by the complier. So VG attempt to clearly define parallel semantics to make complier knows what is the best way to organize data storage and execution process. Changing how a matrix is accessed, the compiler can re-evaluate its physical layout; breaking a single function into multiple functions, the compiler can re-combine the underlying computations; using computation results for rendering, the compiler can manage resource binding and sync; repeatedly calling the same function each loop, the compiler can determine which results can be reused. Writing CPU/GPU codes in one language is more like a "Free gift" now. Of course VG is still a long way from fully achieving this goal, sometimes it just perform closly to CUDA or Taichi, sometimes it's even slower. But I am still tring to balance the good habbit of coding an high performance computing, HPC shouldn't be such hard in codes.
