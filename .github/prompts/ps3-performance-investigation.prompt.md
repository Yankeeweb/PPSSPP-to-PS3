---
mode: ask
description: Analyze PPSSPP PS3 logs and profiling data without guessing the bottleneck.
---

Investigate the selected game's performance using the available PPSSPP PS3 logs, settings, and profiling data.

1. Read `.github/copilot-instructions.md` and identify the exact game/build/configuration represented by the evidence.
2. Separate measurements by scene/window; do not compare unrelated scenes as if they were one benchmark.
3. Attribute time to PPU/PSP CPU, GE, RSX, video, audio, filesystem, synchronization, and frame pacing only when the counters support it.
4. Treat `MediaEngine::stepVideo()` aggregate timing as the whole video step, not H.264 decode-only time.
5. Compare per-stage video timings (read, send, receive, convert, write), frame counts, averages, maxima, and deblocking/skip behavior.
6. For RSX, inspect flush causes, writeback/download volume, waits/fences, texture decode, framebuffer reuse, and batching before recommending renderer changes.
7. Account for diagnostic overhead from verbose logs and profiling settings. Prefer a low-overhead baseline plus a separate diagnostic capture.
8. Identify the highest-confidence bottleneck and at least one alternative explanation.
9. Return: observed data, interpretation, confidence, missing measurements, and the next minimal experiment.
10. Do not modify settings, logs, source files, or the repository. Never claim a performance improvement without an A/B measurement on the same scene and configuration.
