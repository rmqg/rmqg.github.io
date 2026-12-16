---
title: 2026-12-16 Random Thoughts
description: A brief rant on how modern computer and network abstractions break down under high-performance distributed workloads like LLM training and inference, and how protocols like BGP run on decades of patches.

date: 2026-12-16T12:33:40+08:00
lastmod: 2026-12-16T12:33:40+08:00
draft: false
showTitle: false

categories:
  - Tech
  - Essays
tags:
  - AI Infrastructure
  - Computer Networking
  - BGP
---

Feels like modern computer and network architecture is basically built like this: people before us spent decades stacking abstraction layers into a framework that works, only for high-performance distributed computing (like LLM training and inference) to force everyone back down to dig through the mess for optimizations.
Look a bit closer under the hood and it feels like everything everywhere is pretty makeshift.
Take BGP, which was literally sketched on napkins back then — for decades every time something went wrong they just stacked another patch on top, piling up IRR, RPKI, and ASPA, while the underlying foundation still can't be changed.
Honestly it's all just a makeshift show — as long as it runs.
