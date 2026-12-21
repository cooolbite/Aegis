# Autonomous Modification Task Board (Single-Writer: PM Only)

> **Concurrency Rule:** Parallel Dev and QA sub-agents NEVER edit this file directly. Workers write only to `.ai-workspace/tasks/<TASK_ID>-dev.md` or `.ai-workspace/tasks/<TASK_ID>-qa.md`; only the PM reconciles statuses below.

## Status Legend
- `[ ]` PENDING
- `[~]` IN_PROGRESS
- `[?]` IN_REVIEW (Awaiting 5-Axis Executable QA Gate)
- `[!]` REJECTED (Defect proven -> Retry; at `Retries == 2`, trigger Attack-the-Premise Gate)
- `[x]` APPROVED (Passed 5-Axis Executable Gate)
- `[X]` HALTED (Circuit Breaker tripped at 4 Retries)

## Sequencing Rules
- **Wave 1 (Subtract Before Add):** Delete dead code / stale flags before building new logic.
- **Slice Cap:** Maximum **1–2 Target Files** per task; **0 overlapping Target Files** within the same parallel wave.
- **Verification Mode:** `per_task_green` (default) or declared `phase_boundary` (mark `boundary_task_id` in `STATE.json`).

## Tasks
| Task ID | Wave | Description | Target Files (1-2 max) | Depends On | Verify Command | Status | Retries (Max 4) | Gate Verdict |
|---|---|---|---|---|---|---|---|---|
| T-001 | 1 | Write failing behavioral repro test | `tests/...` | None | `npm test -- path/to/test` | `[ ]` | 0 | Pending |
| T-002 | 2 | Surgical root-cause fix + comment purge | `src/...` | T-001 | `npm test && npm run lint` | `[ ]` | 0 | Pending |
