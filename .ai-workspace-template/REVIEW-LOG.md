# 5-Axis Executable QA Gate & Audit Log (Single-Writer: PM Reconciled)

> Workers write isolated verdicts to `.ai-workspace/tasks/<TASK_ID>-qa.md`. PM appends reconciled summaries below.

## The 5-Axis Executable Gate
1. **[Axis 1] Spec, Assumptions & Scope Fence:** Matches `TASK-SPEC.md`, `in your own words` + 3 assumptions verified, zero edits outside Target Files or into Non-Goals.
2. **[Axis 2] Correctness, Blast Radius & Behavioral Proof:** Task `Verify Command` + test suite green, Two-Mutation behavioral tests, Load-Bearing Safety Fact proven at Rung 4–5.
3. **[Axis 3] Security & Bug-Hunting (`code-audit` + `security-audit`):** Source-first diff audit + executable repros (`interrogate`) + `0` SonarQube Security Hotspots.
4. **[Axis 4] Performance, Benchmarks & Resource Hygiene:** Zero N+1/leaks/swallowed errors; any perf claim passes 7-question `benchmark-checklist` (else `INCONCLUSIVE`).
5. **[Axis 5] Code Health, SonarQube Gate, Comment Purge & Minimalism:** Sonar Way pre-flight (`S3776 <= 15`, duplication `<= 3%`, coverage `>= 80%`), zero `MUST KILL` comments/suppressions, minimal reader load.

---
## Stateful Review Ledger (Incremental Diff & Decisions)
*(QA retries inspect `git diff <Last Reviewed SHA>..HEAD` first and NEVER re-raise items listed under `Resolved IDs` or `Won't-Fix`.)*

| Task ID | Last Reviewed SHA | Resolved IDs | Won't-Fix (ID + Reason) |
|---|---|---|---|
| — | — | — | — |

---
## Reconciled Review Entries
*(PM appends each reviewed task summary: Task ID, Attempt #, Base/Head SHA, Reviewer Model, 5-Axis PASS/FAIL, Binary Checklist, Confirmed Findings + Repro Proof, Dropped Speculations, Verdict, and Principles Cited if decision changed)*

---
## Post-Run Structural Lessons (`correct` / `reflect` Candidates)
*(PM appends 1–3 durable learnings at COMPLETED or HALTED; do NOT edit skills mid-feature)*
