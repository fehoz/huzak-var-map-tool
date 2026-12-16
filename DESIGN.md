# huzak-var-map-tool design notes

These design notes explain why huzak-var-map-tool keeps its var map report sorted, small and free of runtime dependencies.

Goals: var map for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Variable expansion like ${VAR} is loader-specific, so the parser treats that case explicitly.
