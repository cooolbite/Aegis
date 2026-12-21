# Playbook 06: Overnight Autonomous Runs, Audit Trail, Pause & Safe Cleanup

**Load when:** Running an unattended/overnight task (`autonomous-run`, `figure-it-out`, `autopilot-full`/`stack`), pausing mid-run (`pause-safely`), resuming a cold/compacted session (`session-pickup`, `recall`), or reclaiming stale worktrees (`worktree-cleanup`).

---

## 1. Four Trust Prerequisites (Check Before Any Unattended Loop)
Never start an autonomous overnight loop unless all 4 hold:
1. You (or the user) have done at least 1 unit of this work interactively and observed its failure modes.
2. The agent has a **real executable verification/profiling oracle** (tests, `verify-<app>`, query check, or frozen harness).
3. Every stage proves its work on real artifacts and can **stop the line** on bad output.
4. Explicit **pass/fail exit predicate** is written in `STATE.json` (**never a wall-clock duration**), paired with a stuck escape hatch (stop and explain why—never weaken the predicate).

---

## 2. Unattended Loop (`figure-it-out` / `autonomous-run`)
1. **Baseline First:** Run and record the baseline check before touching any code.
2. **Rigor Scales with Risk:** Small two-way-door slice -> fast TDD + Verify; high blast-radius / one-way-door -> add `blast-radius` + `interrogate`.
3. **Atomic Per-Iteration Invariant:**
   `Check exit predicate -> smallest justified delta -> verify real artifact -> commit win OR revert loss -> append 1 row to .ai-workspace/decisions.tsv`.
4. **Strict Status Classification:** `VERIFIED` | `NOT VERIFIED` | `INCONCLUSIVE` (`INCONCLUSIVE` never passes).
5. **Plateau Rule:** 2–3 non-improving iterations -> pivot strategy (`attack-the-premise`); never relax the exit predicate.
6. **Multi-PR Queue (`autopilot-full` / `autopilot-stack`):**
   - 1 owner sub-agent per PR off trunk (stack only when a PR strictly builds on parent).
   - **Author/Verifier Separation:** An author never certifies its own PR; dispatch a fresh non-author verifier.
   - **Side-Effect Liveness Probing:** Judge background workers by concrete side effects (commits, `tasks/<ID>-*.md`, `decisions.tsv` rows) against a task-class `stuck-after` budget—never trust prose status updates. Replace stuck workers cleanly.
   - **Trunk-Drift Guard:** Cap trunk rebases at **3**; on the 3rd collision, stop rebasing and serialize conflicting PRs. Bind verdicts to `git patch-id` so clean rebases carry verification forward without redundant reruns.
   - **`autopilot-stack` No-Merge Lock:** Re-assert `"do not merge"` on every loop tick; stop at verified handoff.

---

## 3. Auditable Decision Spine (`show-me-your-work`)
Maintain `.ai-workspace/decisions.tsv` (`ts\tphase\tdecision\twhy\tevidence\tresult`):
- **Append-Only:** Never edit or delete prior rows. Supersede mistakes by appending a correcting row.
- **Pointers Only:** Put file paths, commit SHAs, or command log paths in `evidence` (never raw log dumps). Escape leading `=`, `+`, `-`, `@` to prevent spreadsheet formula injection.
- **End-of-Run 2-Stage Audit (Mandatory for Overnight / Long Runs):**
  1. **Self-Audit:** Cross-check `decisions.tsv` rows against actual `git log` and conversation transcript; append superseding rows for any discrepancies.
  2. **Independent Review:** Have a fresh read-only auditor (different model/vendor preferred) inspect `decisions.tsv` + transcript and open the final reply with an **`Attention`** block (`reviewed by <model>` + every flagged/risky/unverified row first).

---

## 4. Graceful Pause (`pause-safely`) & Authoritative Resume (`session-pickup` / `recall`)
- **`pause-safely` (on explicit stop or impending compaction):**
  1. Finish or cleanly back out the current atomic edit.
  2. Cancel running background sub-agents (`manage_subagents`) so nothing mutates files after pause.
  3. Zero irreversible writes; optionally commit a local `wip:` checkpoint (explicitly note if build/tests are broken).
  4. Update `.ai-workspace/STATE.json` (`last_checkpoint`) with exact disk-vs-HEAD inventory and the **single first command** to resume.
- **`session-pickup` (cold-start resume):**
  1. Read `.ai-workspace/STATE.json`, `TASK-BOARD.md`, and `decisions.tsv` (plus active workspace `transcript.jsonl` via sub-agent if needed—never glob unrelated projects).
  2. Treat completed `[x]` trails as **authoritative** (ban "re-verify everything from scratch"), but spot-check inherited claims against `git status` / `git log` before advancing.
- **`recall` (cross-session incident/feature memory):**
  - Fuse (a) workspace chat transcripts (`transcript.jsonl` topic-grepped in sub-agent) with (b) live shared records (`git log`, PRs, issues, error logs).
  - Return strict 4-part brief: `Capsule` (<=5 bullets), `Threads` (status tags: `[open PR #N]`, `[reverted #N]`, `[merged]`), `Problems` (<=5 recurring/reverted traps), `Next move` (1 action).

---

## 5. Safe Worktree Cleanup (`worktree-cleanup`)
1. Audit disk (`df -h` / drive free space) and list worktrees ONLY via `git worktree list` (never hand-typed paths).
2. Cross-check against active sub-agents (`manage_subagents list`) and recent workspace transcripts so sibling workers' worktrees are never deleted mid-run.
3. Classify every worktree: `clean/merged` (safe to auto-remove via `git worktree remove --force` + `git worktree prune`) vs. `wip:N` (tracked uncommitted edits -> **STOP and ask user** before deleting).
