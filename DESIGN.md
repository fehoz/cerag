# pokam design notes

These design notes explain why pokam keeps its b64url diff report sorted, small and free of runtime dependencies.

Goals: b64url diff for checksums and digests, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- SRI strings prefix the algorithm name, which plain digests lack, so the parser treats that case explicitly.
