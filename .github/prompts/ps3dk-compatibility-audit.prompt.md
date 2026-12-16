---
mode: ask
description: Audit one PPSSPP PS3 port subsystem against PS3DK v0.38.70 without making unsafe changes.
---

Perform a source-grounded compatibility audit of the selected PPSSPP PS3 subsystem against PS3DK v0.38.70.

1. Read `.github/copilot-instructions.md` and the exact relevant source files before forming conclusions.
2. Confirm the current port source revision and whether the required source files actually exist in this repository.
3. Read the matching PS3DK v0.38.70 documentation/source at commit `5a4949d7e432fadd927204e6da8f3aab6cdaa773`.
4. Identify the exact PPU ABI in use: native PS3DK ILP32, PS3DK LP64 (`-mlp64`), or PSL1GHT compatibility (`-mpsl1ght`). Never assume they are interchangeable.
5. Audit compact `.opd` descriptors, callback conversion, relocations, inline assembly, ELF validation, linker/post-link tools, and object/archive ABI compatibility where relevant.
6. Audit runtime dependencies, pthread/TLS assumptions, memory allocation, cache coherency, RSX/SPU interaction, and HEN-specific constraints where relevant.
7. Produce a table with: component, current implementation, PS3DK counterpart, compatibility status, evidence, risk, and minimal next test.
8. Separate **source-proven facts**, **inferences**, and **unverified hardware behavior**.
9. Recommend the smallest reversible experiment. Do not edit files, create commits, or propose a wholesale replacement unless explicitly asked.

Do not infer compatibility from successful compilation alone. Require a runtime test, and distinguish RPCS3 from a real PS3 HEN result.
