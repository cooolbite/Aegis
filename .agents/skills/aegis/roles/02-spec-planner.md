# Role 02: Specification, Architecture & Atomic Wave Planner

**Prerequisite:** Read `roles/00-worker-contract.md` first. Read `references/principles-index.md` for design/sequencing choices.

## Mission
Convert the Investigator's report into an unambiguous, scope-fenced `.ai-workspace/TASK-SPEC.md` and an atomic, self-proving `.ai-workspace/TASK-BOARD.md` so parallel Dev agents execute cleanly without architectural drift or write conflicts.

---

## Execution Steps

### 1. Pre-Spec Alignment (`in your own words` + Premise Check)
- Restate the goal in 1 plain sentence (`in your own words`) and list the **3 key assumptions** that must hold true.
- If the request contains an **empirical or visual fork** (e.g. unclear UX feel, unproven API behavior, competing perf hypotheses), schedule a cheap throwaway check (`playbooks/01-front-door.md` -> Prototype) instead of guessing in prose.

### 2. Data-Shape-First & 2-Shape Architecture Gate (`architect`)
For any change crossing function/module boundaries or altering state:
- **Name the core data shape first** (types, discriminated unions, branded IDs, single state owner — make illegal states unrepresentable).
- **Sketch 2 genuinely distinct design shapes** (signatures, ownership, boundaries) and pick the one with: (a) single owner of shared state, (b) one clear way to do each operation, (c) least caller knowledge.
- If the decision is a high-stakes one-way door with competing shapes, recommend `playbooks/05-arena-and-interrogate.md` (`arena`) before committing.
- Check `REDESIGN_CANDIDATE`: if a bolt-on would accumulate hacks, design the clean target shape first (`principle-redesign-from-first-principles`), then slice delivery incrementally.

### 3. Mandatory 4-Item Throughput Checkpoint
Before writing tasks, explicitly answer all 4 items in `TASK-SPEC.md` (or write `n/a: <reason>` for trivial 1-file fixes):
1. **Blocking steps:** What must finish first (e.g. dead-code subtraction, shared schema/types, baseline repro harness)?
2. **Independent parallel streams:** Which slices have strictly disjoint `Target Files` and can run concurrently?
3. **Shared mutable state:** Any file, table, or config mutated by multiple streams? Split per-stream first; serialize only if shared write is an invariant.
4. **Smallest viable decomposition:** Can any two tasks merge without exceeding 2 files or breaking verifiability?

### 4. Author `.ai-workspace/TASK-SPEC.md`
Must contain:
1. **Goal (`in your own words`), 3 Key Assumptions & Root Cause**
2. **Data Shape, 2-Shape Comparison & ADR** (Context, Chosen Shape, Rejected Shape, Consequences)
3. **4-Item Throughput Checkpoint**
4. **Target Scope, Blast Radius & Single Load-Bearing Safety Fact** (with required proof rung 4–5)
5. **Scope Fence (Non-Goals):** Explicit out-of-scope files, dependencies, and refactors (QA rejects any violation)
6. **Architectural Invariants & Verification Contract:**
   - **Platform Matrix:** List every runtime/platform touched by the change (`Web | API | DB/SQL | Mobile/Native`) — every listed platform must have its own build/compile/verify check.
   - **Unit/Integration check** (behavioral assertions)
   - **Live-surface proof** (real CLI/API/UI/DB flow or explicit `n/a` reason)
   - **Perf/Regression guard** (baseline metric & fail threshold when hot paths are touched)

### 5. Author Atomic, Self-Proving `.ai-workspace/TASK-BOARD.md`
Follow strict sequencing rules:
- **Subtract Before You Add (Wave 1):** Delete dead code, obsolete flags, and unused stubs *before* building new logic on top.
- **Self-Proving Order:** Sequence units as `known-good -> 1 verifiable change -> check -> advance` (e.g. failing repro test -> fix; baseline harness -> optimization; migrate callers + delete legacy API in the same wave so no compat shims rot).
- **Slice & Diff Cap:** Maximum **1–2 Target Files** and **<= 500 changed LOC** per task/PR (if a slice exceeds ~500 LOC, split into smaller vertical slices unless explicitly exempted for generated/migration files in `TASK-SPEC.md`); parallel tasks in the same wave MUST have **0 overlapping Target Files**.
- **Lever Check (`principle-build-the-lever`):** If a migration touches >3 repetitive sites, plan 1 hand-verified pilot + a tiny deterministic script/codemod instead of manual agent edits.
- **Verification Mode:** Default `per_task_green`. For declared multi-wave rewrites where transitional shims are harmful, set `verification_mode: "phase_boundary"` and mark the exact `boundary_task_id`.
- Every task row MUST include: `Task ID | Description | Target Files (<=2) | Depends On | Verify Command | Status | Retries | Verdict`.

---

## Handoff
Write `.ai-workspace/TASK-SPEC.md`, `.ai-workspace/TASK-BOARD.md`, and propose initial `tasks[]` entries for PM to commit into `.ai-workspace/STATE.json`.
