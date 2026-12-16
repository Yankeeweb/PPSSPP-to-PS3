# PPSSPP PS3 source snapshot

- Upstream: https://github.com/Calyps0man/ppsspp
- Tag: `ppsspp_for_ps3_0.2_313`
- Commit: `fff7f4d958c3660e8094a6c4aa933a4d5d81abf5`

This directory contains an unmodified, audit-focused subset exported from that
commit. It includes `PS3/cpu-test/`, the PS3 ELF validation/build paths, and
the RSX, thread, audio, diagnostics, and JIT-probe files needed to inventory
descriptor and callback use. The top-level `CMakeLists.txt` is included to
preserve the PS3 target source list and linker-wrap settings.

It is not a complete PPSSPP checkout and is not independently buildable; the
included scripts refer to source files and SDK components outside this subset.

The upstream `LICENSE.TXT` and `PS3/cpu-test/THIRD_PARTY.txt` are retained.
The installed build's provenance remains unresolved; this source snapshot does
not establish that the installed executable was built from this tag.
