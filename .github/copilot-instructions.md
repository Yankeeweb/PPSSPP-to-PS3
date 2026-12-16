# PPSSPP-to-PS3 — instructions for GitHub Copilot

## Mission and current repository state

This repository is for researching and improving the PPSSPP port for PlayStation 3, targeting PS3 HEN on a Super Slim. The user develops from Windows 10 and does not want to install a separate Linux distribution. Prefer Windows-hosted tools and prebuilt Windows SDKs; if building PS3DK from source is necessary, explain that its documented source-build route uses WSL2 and ask before requiring it.

The target port is Calyps0man's PPSSPP PS3 port, publicly associated with tag `ppsspp_for_ps3_0.2_313` and commit `fff7f4d958c3660e8094a6c4aa933a4d5d81abf5`. The installed console build reports build 313, but its embedded `SOURCE_COMMIT.txt` contains `1fe661b75a9ece336349760a008059e8d91c07f7`, which has not been matched to the public history. Treat provenance as unresolved; do not claim the public tag is byte-for-byte the installed build.

Important: this repository has not yet been established as a complete source checkout of the PS3 port. Inspect the current tree before assuming PPSSPP source files exist. Existing logs, settings, and diagnostic archives are evidence artifacts, not source code. Do not delete, rewrite, or regenerate them as part of unrelated work.

## Non-negotiable engineering rules

1. Preserve the PS3-specific renderer, JIT, SPU and platform adaptations unless a measured, reviewed replacement is proven.
2. Never replace the PPC JIT, IR, RSX renderer, texture decoder, MediaEngine, or HLE subsystem wholesale with upstream files. Compare exact revisions, APIs, data layouts, endian assumptions, synchronization, and platform behavior first.
3. Keep three evidence levels explicit in reports: **observed**, **inferred**, and **not yet tested**. Never describe a build, emulator run, or real-console test as completed unless logs/artifacts prove it.
4. Do not commit to `main`. Work on a focused branch and use a pull request. Do not force-push, rewrite history, delete user diagnostics, or merge automatically.
5. Keep changes small and reversible. Before editing, inspect the current file and its callers. Before proposing a patch, identify affected targets, ABI, and regression tests.
6. Do not add game ISOs, CSOs, PKGs, firmware, proprietary SDK files, BIOS data, private keys, or copyrighted game assets. Do not commit raw multi-megabyte logs. Use sanitized, minimal diagnostic excerpts when needed.
7. Preserve upstream license headers and notices. PPSSPP is GPL-2.0-or-later; verify the exact license of every external component before copying code.
8. The user has a modest Windows PC (Sempron 145, 4 GB RAM, GeForce GT 710). Prefer incremental operations, avoid parallel builds by default, and use `JOBS=1` when the project's build scripts support it.

## Port architecture to protect

The port has platform-specific code in areas including:

- PPU PowerPC JIT: `Core/MIPS/PPC/PPCJit.cpp`, `PPCJit.h`, `PPCRegCache.h`, `PPCBuild.h`.
- PS3 RSX renderer: `PS3/rsx/RSXRenderer.cpp` and related PS3 renderer code.
- PS3 build/runtime integration: `PS3/`, including its build scripts and PSL1GHT integration.
- Video path: `Core/HW/MediaEngine.cpp`, `Core/HLE/sceMpeg.cpp`.
- PS3 profiling and diagnostics: `GPU/PS3Profile.h`, renderer stats, perflog/jitsample/stalllog options.

These paths describe the port revision previously audited; verify they exist in the checked-out source before relying on them. The official PPSSPP v2.0 IR/JIT interfaces differ from this port. A wholesale upstream sync is unsafe.

## PS3DK v0.38.70 integration rules

Reference SDK: https://github.com/FirebirdTA01/PS3DK/tree/v0.38.70

The v0.38.70 source tag resolves to commit `5a4949d7e432fadd927204e6da8f3aab6cdaa773`. Read the SDK's own documentation at that exact revision before using its APIs.

### ABI — critical

- PS3DK's default PPU ABI is **ELF64 + ILP32**: ELFCLASS64, big-endian, EM_PPC64, but 32-bit C pointers/longs. It is the default CellOS Lv-2 data model.
- `-mlp64` selects the separate LP64 multilib.
- `-mpsl1ght` is a compatibility mode; it is not interchangeable with native ILP32.
- Never mix ILP32, LP64, and PSL1GHT-compatibility objects or static archives in one link. Record the actual compiler executable, flags, and ABI of every object/archive.
- PS3DK's native compact `.opd` function descriptors are **8 bytes** (two 32-bit effective addresses, entry and TOC), aligned to 4. This differs from legacy PPC64 ELFv1 24-byte descriptors and the transitional 24-byte-plus-packed form. A concrete incompatibility is already confirmed in the public Calyps0man tag `ppsspp_for_ps3_0.2_313`: `PS3/cpu-test/verify-elf.py` requires `.opd` size divisible by 24 and validates the packed native descriptor in the third 64-bit word at offset +16. PS3DK's native compact output is not accepted by that validator. The PS3DK `sprx-linker` supports both formats but leaves native 8-byte descriptors untouched; its legacy fallback does not convert compact descriptors back to 24-byte form. No documented `-mno-ps3-opd-compact` escape switch was found in the v0.38.70 sources. Therefore treat `.opd` as a migration blocker: audit all callback consumers, inline assembly, function-pointer conversions, CRT/startfiles, and packaging before choosing a compatibility route. Do not merely disable the validator or add/remove the historical +16 callback offset.
- PS3DK's default PPU CMake toolchain enables `--gc-sections`. Old callback tables or symbols referenced indirectly may need explicit validation; compare a diagnostic build with `PS3_NO_GC_SECTIONS=ON` if symbols appear missing.
- PS3DK v0.38.70 release notes report a PPU ILP32 first-`malloc` failure for certain allocation sizes (4061–4076 bytes); treat this as a known release caveat and test allocator behavior before production use.

### Threads and runtime

- PS3DK places its pthread shim in `librt.a`; it is not equivalent to a fully hosted POSIX implementation.
- Documented limits include 32 thread slots and 32 thread-specific-data keys, a 64 KiB default stack, no real pthread cancellation, and `pthread_t` as a table index rather than an LV2 thread ID.
- Condition variables bind to the mutex used on the first wait. `pthread_once` serializes unrelated once-controls process-wide. `pthread_mutex_trylock` returns POSIX `EBUSY`, which can differ from a redefined CellOS `EBUSY` macro in other headers.
- TLS in PRX modules and TLS in newly created threads on real hardware remain documented limitations. RPCS3 success does not prove HEN hardware success.
- Do not enable FFmpeg threading or move hot paths to worker threads until a dedicated pthread probe passes on the target HEN console. Begin with one worker and explicit stack/TLS/error checks.

### Build and deployment

- PS3DK's prebuilt Windows SDK zip is intended for Windows-hosted cross-compilation. Its source build is documented for Linux or WSL2; do not claim a native Windows source build is supported.
- Use PS3DK's official CMake toolchain files rather than creating a duplicate until compatibility gaps are demonstrated.
- Test in stages: compiler/ABI probe → minimal PPU sample → RPCS3 → PS3 HEN. Keep these results separate.
- Do not assume a `.fake.self`, `.self`, or package made for CFW is automatically valid on HEN. Verify packaging and launch on the actual target.
- PS3DK pthread, profiler, SPU and RSX features are candidates for staged experiments, not drop-in replacements for the port's current runtime.

## Performance and diagnostics policy

- Attribute bottlenecks from measured stage timings, not from the largest-looking subsystem.
- Distinguish PPU CPU time, GE/vertex work, RSX waits/transfers, video decode/read/convert/write, audio, filesystem, and synchronization.
- In the video path, `MediaEngine::stepVideo()` aggregate time is not decoder-only time. Preserve per-stage timings (read/send/receive/convert/write) and compare frame counts, averages, maxima, and skipped/deblocked frames.
- In RSX work, preserve the port's existing stats and flush/writeback reason counters. A low RSX/GE time alongside high PSP CPU time is not evidence that the renderer is the bottleneck.
- `StartGameLogs()` may clear previous logs for the same game; copy logs from the console before starting a repeat run.
- Settings that enable detailed logging/profiling can perturb performance. Compare a low-overhead baseline with a diagnostic run.

## Expected response and code-review style

When analyzing or changing code:
- Name exact files, symbols, and call paths.
- Cite source paths and line numbers where possible.
- State what is proven by source, what is a hypothesis, and what requires a real-console test.
- Explain ABI and runtime implications before recommending migration.
- Prefer a minimal proof-of-concept and a regression test over a broad refactor.
- Never invent a function, build option, PS3 SDK API, test result, or repository path. Search the source tree or authoritative SDK documentation first.
