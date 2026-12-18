---
layout: post
title: "dEQ Eight Alpha v0.05"
date: 2026-12-18 12:00:00 +0100
description: "Changes in dEQ Eight Alpha v0.05: dual-resolution stereo FFT analyzer and threshold tip highlights."
tags: [dEQ, max-for-live, release]
categories: [releases]
---

Changes from v0.04:
- Dual-resolution stereo FFT analyzer: 4096-pt lows/mids (~46.9 fps, 11.7 Hz resolution, 44.6 ms latency) + 1024-pt mids/highs (~93.8 fps, 21.3 ms latency), crossfade 550–1350 Hz, 60 fps drawing, 0.00% DSP CPU when off
- Spectrum tip highlights where signal crosses a band threshold, scaled by Dyn Range, filter shape, and live gain reduction
- DSP, sidechain routing, and preset format (`STATE_VERSION = 3`) unchanged from v0.04

Tested: Ableton Live 12 + Max 9, Windows. macOS and Live 11 untested — reports welcome.
Availability: v0.04 free; v0.05 on Patreon, free release later.

[dEQ Eight](/dEQ/)
