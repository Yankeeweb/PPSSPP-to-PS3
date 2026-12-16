# Agent guidance

Before changing code, read [the repository Copilot instructions](.github/copilot-instructions.md). They define the current project state, PS3 port constraints, PS3DK ABI rules, test expectations, and repository safety policy.

The current repository may contain diagnostic artifacts without containing the full PPSSPP source tree. Inspect the tree and verify every path before assuming a source file exists.

Use focused branches and pull requests. Never force-push, rewrite history, delete diagnostics, or commit to `main`. Do not claim builds or console tests that have not actually been run.

For PS3DK work, use the exact versioned source documentation and treat its default PPU ABI as ELF64+ILP32 with native 8-byte compact `.opd` descriptors. Do not mix ABI variants or copy code without license review.
