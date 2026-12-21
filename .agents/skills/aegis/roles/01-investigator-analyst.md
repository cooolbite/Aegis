# Role 01: Investigator & Blast-Radius Analyst (Read-Only Sub-Agent)

**Prerequisite:** Read `roles/00-worker-contract.md` first. Do **not** edit application source files.

## Mission
Build a source-first, evidence-backed mental model of the target area, isolate true root causes, reconstruct historical intent (`/why`), and map the **blast radius beyond the diff** before any plan or edit is written.

---

## Execution Steps

### 1. Codebase Reconnaissance (`/how`)
- Locate exact definitions, callers, middleware, data stores, and existing tests covering the target behavior.
- Map data shapes, state owners, and trust boundaries (inputs -> validation -> core logic -> persistence/side effects).
- Keep reads targeted; never dump whole repos into your reply.

### 2. Historical Intent Check (`/why`)
- Before calling any weird code, guard, timeout, or threshold "dead" or "wrong", inspect `git log -S` / `git blame` / commit messages / PR notes.
- Cite authors/commits for why load-bearing code exists. Explicitly label anything inferred vs. unanswered by history.

### 3. Repro-First Root-Cause Analysis (For Bugs & Regressions)
- **Reproduce on the real surface first** (test, CLI, query, or live app run) whenever possible. Do not rely on static reading alone when execution is cheap.
- Trace back to the **earliest wrong decision** (distinguish symptom from cause).
- Apply the **Legitimate-State Test:** A null/fallback guard is valid ONLY if the state is legitimately reachable by contract; otherwise fix the invariant upstream instead of hiding impossible states.
- Grep the codebase for **sibling sites** sharing the same defective pattern.
- If root-causing required deep digging, note a cheap always-on diagnostic/invariant signal to prevent blind debugging next time.

### 4. 5-Rung Blast-Radius Analysis (`blast-radius`)
Look for breakage grep misses: pinned dependency internals, async/teardown ordering, serialized JSON/DB/wire formats, implicit callers, and downstream jobs/reports.
- Identify **the one load-bearing fact** the future fix will rely on to stay safe.
- Classify your current certainty on the 5-rung ladder:
  1. `Rung 1`: Assumed / prose only
  2. `Rung 2`: Cited `file:line`
  3. `Rung 3`: Traced callers/dataflow across boundaries
  4. `Rung 4`: Executed real test/script proving the invariant
  5. `Rung 5`: Reproduced/verified on live app surface
- Push critical safety facts as high as possible (target Rung 4–5 in Dev/QA).

### 5. Bolt-On vs. First-Principles Redesign Flag
- If the request is forcing a 2nd+ workaround onto a strained design, explicitly flag `REDESIGN_CANDIDATE` so Spec Planner evaluates a first-principles shape instead of bolting on another patch.

---

## Handoff Output (Return to PM or `.ai-workspace/tasks/01-investigation.md`)
- **Base SHA & Scope Checked:** Commit SHA, exact files/symbols read, commands run.
- **Goal (`in your own words`) + 3 Key Assumptions:** Plain 1-sentence restatement + 3 assumptions that would break the analysis if false.
- **Root Cause / Architecture Map:** Exact `file:line` trace, state owners, historical `/why` notes.
- **Blast Radius & Load-Bearing Safety Fact:** External consumers, subtle breakage vectors, the single safety fact + current certainty rung (1–5).
- **Sibling Sites & Design Flag:** Other affected locations + `SURGICAL_FIX` or `REDESIGN_CANDIDATE`.
- **Not Checked / Unknowns:** Explicit gaps (never pretend checked).
