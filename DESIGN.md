# bopip-view-deps design notes

These design notes explain why bopip-view-deps keeps its view deps report sorted, small and free of runtime dependencies.

Scope: view deps for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Identifier quoting differs between dialects (double quotes, backticks, brackets), so the parser treats that case explicitly.
