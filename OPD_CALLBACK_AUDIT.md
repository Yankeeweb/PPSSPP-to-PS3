# Static inventory: PPU function descriptors and callbacks

## Scope and evidence

The port source was searched at tag `ppsspp_for_ps3_0.2_313`
(`fff7f4d958c3660e8094a6c4aa933a4d5d81abf5`). Its `PS3/BUILDING.md` pins
PSL1GHT at `f649a08fd536a9e27c08c7db2d93a2d7ee4c3bbe` and SDL_PSL1GHT at
`b81fbad4489918f5ed9c9c052238d7a25da9bab9`. The minimal relevant upstream
files and license notices are preserved under `source/` and `references/`.
In the table, `PS3/...` paths are relative to the imported PPSSPP snapshot;
PSL1GHT and SDL paths are relative to their pinned `references/` directories.

## Observed in source

| Area | Call path / evidence | Descriptor dependency |
|---|---|---|
| ELF verifier | `source/ppsspp-ps3-0.2_313/PS3/cpu-test/verify-elf.py:27-32` requires a nonempty `.opd` whose size is divisible by 24, then validates each third 64-bit word as the packed entry/TOC pair. | Explicitly requires the legacy 24-byte descriptor with the compact pair at `+16`. |
| RSX command-buffer callback | `PS3/rsx/RSXCore.cpp:60-64,128` installs `CommandBufferCallback` after passing it through `__get_opd32`. | One direct port-side conversion. PSL1GHT's macro at `ppu/include/ppu-asm.h:8` adds 16 bytes. |
| RSX graphics exception handler | `PS3/rsx/RSXCore.cpp:174,194` passes `GraphicsException` to `gcmSetGraphicsHandler`; pinned `ppu/sprx/libgcm_sys/gcm_wrapper.c:50-52` applies `__get_opd32`. | One callback registration through the PSL1GHT compatibility wrapper. |
| System callbacks | The frontend registers `SystemCallback` at `PS3/frontend/Main.cpp:4375`; the diagnostic target does likewise at `PS3/diag/DiagMain.cpp:464`; the CPU test has one at `PS3/cpu-test/main.cpp:98` and its archived test has one at `PS3/cpu-test/archive/test06-main.cpp:116`. Pinned `ppu/sprx/libsysutil/sysutil_wrapper.c:61-63` converts callback arguments with `__get_opd32`. | One active frontend registration, plus separate diagnostic/test binaries and one historical test source. |
| SDL events | The frontend initializes SDL video at `PS3/frontend/Main.cpp:4310`. The pinned SDL video driver calls `PSL1GHT_InitSysEvent` at `src/video/psl1ght/SDL_PSL1GHTvideo.c:85`; `SDL_PSL1GHTevents.c:37,82` registers `eventHandle` with `sysUtilRegisterCallback`; the PSL1GHT wrapper above performs the `+16` conversion. | One additional system callback owned by SDL's PS3 video backend. The PPSSPP frontend polls events; it does not register an SDL audio callback or call `SDL_CreateThread`. |
| LV2 thread entries | The main frontend has five `sysThreadCreate` call sites: event thread (`Main.cpp:776`), stall watcher (`Main.cpp:4481`), audio (`Audio.cpp:176`), RSX watchdog (`RSXCore.cpp:197`), and optional direct-JIT probe (`PS3JitMemory.cpp:98`). The diagnostic target adds an event-thread call (`DiagMain.cpp:466`). Pinned `ppu/sprx/liblv2/thread_wrapper.c:8-10` converts every entry with `__get_opd32`. | Five main-frontend entry sites, plus one diagnostic-target site, all crossing the same PSL1GHT wrapper. |
| C++/pthread threads | The PS3 target includes `PS3/frontend/Threads.cpp` and links with `--wrap=pthread_create` (`CMakeLists.txt:1404,1421`). The wrapper (`Threads.cpp:90-143`) replaces each entry with `ThreadTrampoline` and forwards it to `__real_pthread_create`. Core code starts many `std::thread` workers. | The pinned legacy PSL1GHT runtime is not in the imported source, so its `pthread_create` conversion remains unknown. Separately, the PS3DK candidate runtime has a source-visible `pthread_create` → `pt_trampoline` → `sysThreadCreate` path; see the cross-check below. |
| Internal RSX progress callback | `PS3/rsx/RSXSelfTest.h:12-13` defines `RSXProgressCallback`; the diagnostic target passes `TestProgress` at `PS3/diag/DiagMain.cpp:465`. | Internal same-image function pointer; no explicit `+16` conversion at this call site. |
| Dynamic-code JIT probe | `PS3/jit/MapiJitProbe.cpp:98-105` constructs a three-word `uint64_t` descriptor, copies the TOC from `MapiCoreVersion` at word 1, casts it to `Fn`, and calls it. | A separate explicit ELFv1-style 24-byte assumption in the optional PS3MAPI probe. It is not the PPC JIT or RSX renderer. |

Across the PPSSPP source tree, the literal identifiers `__build_opd32`,
`opd32`, and `opd64` do not occur; the only direct `__get_opd32` use is the
RSX callback above. No `.opd` section emission, `.TOC.` reference, or
descriptor-specific inline assembly was found. Other PS3 inline assembly is
for timing, cache coherency, or emitting executable NOP areas.

## Inferences

- The currently pinned PSL1GHT contract is not compatible with native compact
  8-byte `.opd` output without adapting both its `+16` callback wrappers and
  the 24-byte verifier. The direct RSX conversion and the validated executable
  format are independent blockers.
- The main frontend has nine explicit callback/entry handoffs in the source
  inventory: five `sysThreadCreate` entries, two RSX handlers, one
  `SystemCallback`, and SDL's own system-event callback. This is a count of
  handoff sites, not a count of all callback functions or Core worker threads.
- `std::thread` use expands the runtime surface beyond those nine sites. The
  port's wrapper centralizes interception, but does not itself convert the
  function pointer to an LV2 descriptor.

## PS3DK pthread runtime cross-check

This is a separate candidate-runtime audit, not evidence about the legacy
PSL1GHT runtime currently pinned by the port. It was checked against PS3DK
v0.38.70, commit `5a4949d7e432fadd927204e6da8f3aab6cdaa773`.

- `runtime/lv2/librt/pthread.c:2011-2057` stores the supplied
  `start_routine` and argument in the thread slot, then creates the LV2 thread
  with `pt_trampoline` as its entry.
- `runtime/lv2/librt/pthread.c:604-616` calls that stored function pointer
  (`self->start(self->arg)`) using the compiler's indirect-call ABI, then
  performs pthread cleanup and exits the LV2 thread.
- `sdk/liblv2/src/thread_wrapper.c:36-50` converts the `pt_trampoline`
  function pointer with `__get_opd32` before calling `sysThreadCreateEx`.
  PS3DK's `sdk/include/sys/ppu-asm.h` defines that conversion as a
  NULL-preserving identity for compact descriptors; its comments cover both
  ILP32 and LP64 pointer models.
- `docs/sdk/pthreads.md` reports strict builds and probes for both data models,
  plus an RPCS3 pthread sample. These are PS3DK-reported results, not tests
  rerun as part of this audit. The source path establishes how the callback is
  handed off, but does not prove execution of this fixture or PPSSPP under
  PS3DK.

The PS3DK toolchain documentation also clarifies the proposed third fixture
variant: `ppu-gcc` / `-mpsl1ght` selects PSL1GHT compatibility settings and
defaults to LP64, but still targets PS3DK's compact 8-byte descriptors. It is
not the legacy 24-byte PSL1GHT ABI used by the port's pinned verifier and
wrappers. Keep it as a compatibility-mode case; add a separate legacy
PSL1GHT/ps3dev toolchain control if the fixture must exercise the actual
24-byte format.

## Not yet verified

- The exact `pthread_create` implementation and entry conversion in the
  port's pinned legacy PSL1GHT runtime remain unverified. The PS3DK source
  path above applies only if that candidate runtime is selected and linked
  with matching ABI objects.
- No PPU ELF was built or inspected; no callback was invoked under either ABI.
- No RPCS3 or real PS3 HEN run was performed. The installed executable's
  provenance remains unresolved and is not established by this public tag.

## Next test gate

Build separate fixtures for PS3DK native ILP32, native LP64 (`-mlp64`), and
PS3DK PSL1GHT compatibility mode (`ppu-gcc` / `-mpsl1ght`). Treat the last as
an LP64 compatibility-mode case, not as the legacy 24-byte descriptor
baseline; include a separate legacy PSL1GHT/ps3dev control if available.
Inspect ELF class, `.opd` alignment/stride/contents, relocations, generated
indirect calls, and LV2 callback handoffs; invoke one sysutil callback, one
RSX callback, and one thread entry with verifiable results. Run the
ABI-specific static checks first, then RPCS3, then HEN. Do not change the
port's renderer, JIT, or validator until these results identify a viable
compatibility path.
