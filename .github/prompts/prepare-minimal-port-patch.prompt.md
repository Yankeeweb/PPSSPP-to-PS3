---
mode: ask
description: Design a minimal, testable patch for the PPSSPP PS3 port.
---

Design a minimal patch for the requested PS3 port change.

- Read `.github/copilot-instructions.md` first.
- Locate the exact implementation and all relevant callers before suggesting edits.
- Identify whether the change touches PPU ABI, JIT code generation, instruction-cache coherency, RSX/GCM, SPU DMA, threading/TLS, HLE, media, or filesystem behavior.
- Preserve PS3-specific code and fallbacks. Do not sync upstream files wholesale.
- State the expected behavior before and after the patch.
- Include a minimal host-side or RPCS3 test where possible, plus a separate PS3 HEN validation plan.
- Include build commands only after verifying the toolchain, paths, and options from repository files.
- Keep changes scoped to one concern. Avoid unrelated formatting or refactors.
- Do not commit, push, open a PR, or change branches unless the user explicitly requests those actions.
- Report files to change, risks, tests, and rollback path. Mark any unverified assumption.
