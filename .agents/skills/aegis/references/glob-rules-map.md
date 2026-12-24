# Glob-Scoped Rules Map (Anti-Context-Rot)

Load **only** the rule row(s) matching your assigned `Target Files`. Never preload unrelated domain rules into context. If the target repo also defines `.agents/rules/*.md` with glob headers, apply only those whose globs match `Target Files`.

| File Glob Pattern | Mandatory Scoped Rules (Load Only When Matched) |
|---|---|
| `**/*.sql`, `**/migrations/**`, `**/stored_proc*` | Verify rollback/idempotency safety (`IF EXISTS` / transaction bounds), check index/execution plan on hot queries, confirm zero silent truncation or NULL-join multiplication, and prove result parity against baseline rows. |
| `**/*billing*`, `**/*payroll*`, `**/*payment*`, `**/*invoice*`, `**/*compensation*` | Mandatory `in-your-own-words` + 3 assumptions before editing; exact decimal/rounding discipline (no float drift); idempotency key on retries/duplicate runs; explicit boundary tests for `0`, negative, multi-day/split, and duplicate records. |
| `**/*.tsx`, `**/*.jsx`, `**/*.vue`, `**/*.css` | Enforce React/a11y SonarQube rules (`S6479` no index `key`, `S1082`/`S6819`/`S6847`/`S6853`), clean visual hierarchy (zero AI-slop layout/copy, consistent spacing/states: loading, empty, error), and verify rendered UI on the live surface. |
| `**/auth/**`, `**/middleware/**`, `**/security/**`, `**/routes/**`, `**/controllers/**` | Enforce `vuln-patterns.md` + `security-audit/` escalation: resource-level authorization (`tenant_id`/`owner_id`), middleware registration order, parameterized inputs, `0` SonarQube Security Hotspots. |
| `**/.github/**`, `**/.gitea/**`, `**/sonar-project.properties`, `**/Dockerfile*` | Never print or hardcode tokens/secrets (`S2068`); pin versions/frozen lockfile installs; preserve TLS/cert verification (`S4830`); verify pipeline/container syntax before handoff. |
| `**/android/**`, `**/ios/**`, `**/*.swift`, `**/*.kt`, `**/*.dart` | Must compile/build on the real native toolchain (Web/API green tests never certify mobile code); respect platform safe areas, lifecycle teardown, and accessibility targets. |
