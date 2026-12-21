# 24 Engineering Principles Index (Distilled from `pstack`)

Load on demand for non-trivial design, debugging, concurrency, or verification decisions.
**Citation Rule:** Only cite a principle in your output if it **concretely changed a decision** (`Principle -> Decision changed`). Name-dropping without a decision delta is non-compliance.

---

## Core (1–10)
1. **`attack-the-premise`** — *Trigger:* >=2 fixes sharing one premise fail the same gate. *Action:* Stop patching; write the shared premise in 1 sentence and run a direct falsifying test before attempt 3.
2. **`fix-root-causes`** — *Trigger:* Any bug. *Action:* Reproduce first, trace to the earliest wrong decision, add guards only for legitimate reachable states (never hide impossible states), fix sibling sites, note a cheap always-on signal if digging was deep.
3. **`laziness-protocol`** — *Trigger:* Evaluating diff size or adding layers. *Action:* Consolidate repeated decisions behind 1 source of truth (pass simple flag); bias toward deletion and smallest working diff.
4. **`subtract-before-you-add`** — *Trigger:* Any addition, refactor, or rewrite. *Action:* Delete dead code, stale flags, redundant validators, and unused stubs *before* writing new code on top.
5. **`foundational-thinking`** — *Trigger:* Before writing logic or ordering phases. *Action:* Choose core data types for dominant access patterns first, isolate mutable state when concurrency isn't a no-op, scaffold shared types/tests/CI first.
6. **`redesign-from-first-principles`** — *Trigger:* New requirement straining an existing shape (2nd+ bolt-on hack). *Action:* Read all affected files, design as if the requirement existed on day 1, propagate cleanly, deliver incrementally.
7. **`exhaust-the-design-space`** — *Trigger:* Novel UX feel or architecture with no codebase precedent. *Action:* Build 2–3 cheap competing prototypes and compare side-by-side before committing.
8. **`experience-first`** — *Trigger:* Product, UX, or API-ergonomics tradeoffs. *Action:* Optimize for the consumer (end-user, caller, next maintainer) over implementation convenience; ship fewer polished capabilities.
9. **`build-the-lever`** — *Trigger:* Non-trivial repetitive work (>3 similar sites). *Action:* Verify 1 unit by hand, then build/prove the smallest rerunnable script or codemod; deterministic tools beat agent fan-out.
10. **`encode-lessons-in-structure`** — *Trigger:* Repeating an instruction a 2nd time or seeing recurring mistakes. *Action:* Enforce at highest mechanical tier (`1. Architecture > 2. Types/Lint/CI > 3. Test > 4. Prose rule`) and prove the check catches a past mistake.

## Architecture & Code Shape (11–16)
11. **`boundary-discipline`** — *Trigger:* Wiring validation, parsers, or adapters. *Action:* Parse/validate untrusted external inputs into strict domain types at boundaries; keep internal business functions pure and free of redundant checks.
12. **`type-system-discipline`** — *Trigger:* Designing types/signatures. *Action:* Make illegal states unrepresentable (discriminated unions, branded primitives via verifying guards, exhaustive `never` checks, schema-derived types, `unknown` over `any`).
13. **`model-the-domain`** — *Trigger:* Growing `if/else` chains or synced booleans across files. *Action:* Encode rules in a state machine, discriminated union, or registry; skip abstraction when logic is local and boring.
14. **`minimize-reader-load`** — *Trigger:* Shaping/reviewing hard-to-trace code. *Action:* Inline 1-caller forwarding wrappers and shrink mutable state scope (`return > local > field > module > global`; derive instead of syncing) so tracing "where X comes from / changes" takes <30s.
15. **`migrate-callers-then-delete-legacy-apis`** — *Trigger:* Replacing an internal API with no external compat contract. *Action:* Migrate all callers, update tests, and delete the legacy API + old-detail tests in the same wave (zero rotting shims).
16. **`separate-before-serializing-shared-state`** — *Trigger:* Concurrent actors writing to the same file, branch, or JSON object. *Action:* Give each actor its own file/workspace and merge on read; serialize structurally (single-writer/lock/CAS) only when shared write is an invariant.

## Verification & Execution (17–21)
17. **`prove-it-works`** — *Trigger:* Before marking any task done. *Action:* Verify the real artifact directly (run flow, inspect output/DB/diff) — never trust proxies (timestamps, "it compiles", self-reports); suspect the observation method first when results surprise you.
18. **`test-behavior-not-implementation`** — *Trigger:* Writing or keeping tests. *Action:* Keep a test iff breaking external behavior fails it AND refactoring internals keeps it green; derive expected values from spec, never from code under test.
19. **`explain-the-number`** — *Trigger:* Any perf or eval claim. *Action:* Pre-register decision threshold + noise floor, profile and name the limiter ("why not double?"), rule out confounders, report N runs + median/spread + limiter.
20. **`sequence-verifiable-units`** — *Trigger:* Multi-step migrations, sweeps, or stacked commits. *Action:* Bracket each unit (`known-good -> 1 change -> verify -> advance`); order commits to self-prove (repro->fix, subtract->reshape, baseline->treatment).
21. **`make-operations-idempotent`** — *Trigger:* Scripts, setup, retries, or orchestration restarts. *Action:* Derive steps from current-state vs. goal (delta reconciliation), make stale locks/partials detectable, use temp-file + atomic rename.

## Delegation & Autonomy (22–24)
22. **`guard-the-context-window`** — *Trigger:* Large files, noisy logs, multi-file sweeps, fan-out. *Action:* Offload bulk reads/parsing to sub-agents, keep only compact file-pointed summaries in PM context, cap files and turns per phase.
23. **`never-block-on-the-human`** — *Trigger:* Tempted to ask confirmation on reversible choices. *Action:* Decide reasonably, proceed, self-heal, and report rationale; pause ONLY for irreversible actions or product direction.
24. **`outcome-oriented-execution`** — *Trigger:* Planned multi-phase rewrites with explicit phase boundaries. *Action:* Converge on target architecture without throwaway compat shims; allow declared scoped intermediate breakage and verify 100% green at phase boundary.
