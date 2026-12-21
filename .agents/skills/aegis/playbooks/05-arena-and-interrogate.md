# Playbook 05: Arena Fan-Out, Executable Interrogate & Swarm Integrity

**Load when:** High-stakes one-way-door design where a single attempt could lock in the wrong shape (`arena`), a risky/distrusted diff needs adversarial breaking (`interrogate`), or independent parallel slices/races run in fan-out (`swarm`).

*(Rule: Never use `arena` for slice coverage—use parallel waves / `swarm`. Never run `interrogate` on abstract prose plans—run it on real code/diffs where findings can be executed.)*

---

## 1. Arena: Diverge -> Cross-Judge -> Graft -> Verify (`arena`)
Run all 6 phases in order and track each in `STATE.json`:

1. **Phase A — Frame (Contract & Hidden Rubric):**
   - Write the exact candidate prompt (identical across all arms) naming the required artifact and acceptance checks.
   - Author a **hidden 3–6 criterion rubric** stored only in PM state (NEVER shown to candidates so they cannot game it).
2. **Phase B — Fan Out (`N = 2..3` Isolated Arms):**
   - Spawn parallel candidates with `Workspace: "branch"` (isolated clone per arm, citing exact base SHA). Use diverse models/vendors when permitted by the user, or distinct architectural constraints.
   - Require every candidate to return: (a) artifact/diff + verification command output, and (b) **rejected alternatives rationale** (what else it considered and why it rejected it).
3. **Phase C — Cross-Judge (Read-Only):**
   - Dispatch a read-only judge (different model/vendor preferred, `"do not edit files"`) with the hidden rubric and anonymized candidate diffs/outputs (`Candidate A/B/C`, stripping author names).
   - Score each candidate per criterion with concrete code/run evidence.
4. **Phase D — Pick Base (Convergence Rule):**
   - **Consensus / clear winner:** Pick the strongest coherent base architecture.
   - **Wild divergence across arms:** Stop and reframe the specification (`playbooks/01-front-door.md`)—the prompt had an unresolved requirement fork.
5. **Phase E — Hand-Graft:**
   - Manually graft **1–2 clearly superior ideas** from losing arms into the chosen base cleanly (never Frankenstein incompatible designs together).
6. **Phase F — Verify Synthesis:**
   - Run the full verification suite + `code-audit` on the final grafted result. Never run a second arena on the same task.

---

## 2. Interrogate: Executable-Only Adversarial Review (`interrogate`)
**Trigger:** Distrusted diff, critical auth/billing/SQL/concurrency change, or pre-ship stress test.
- **Core Rule:** Adversaries try to break the real code. **A finding survives ONLY when an executed command/repro proves it.** Style nits, naming opinions, and speculative "what-if" prose are banned.
- **Execution:**
  1. Frame the exact target scope (branch diff or named files + uncommitted changes copied cleanly into isolated `Workspace: "branch"`).
  2. Spawn 1–3 read-only adversarial sub-agents (cross-model when permitted) with distinct attack lenses (e.g., *edge/data/formula corruption*, *auth/injection/race conditions*, *blast-radius/caller breakage*).
  3. Adversaries submit ONLY findings containing: `file:line`, exact repro command/script, and verbatim failure output.
  4. **Coordinator Replay & Deduplication:** PM independently replays every submitted repro against stated intent, merges duplicates sharing a root cause, and drops any finding that fails to reproduce or violates stated intent.
  5. **Report Format (No Fixes Applied Here):**
     - `Stated Intent` (1–2 lines)
     - `Verified Findings` (repro command + verbatim failure output + root cause)
     - `Dropped Ledger` (per adversary: count dropped + exact reason each failed replay)

---

## 3. Fan-Out Integrity Rules (`swarm`)
Apply to any parallel multi-worker sweep, test wave, or race:
- **Pre-Declare Mode:** Before launching, state whether the fan-out is `slices` (disjoint targets), `race: first-pass`, `race: rank-all`, or `race: best-of`.
- **Mandatory Echo Proof:** Every worker must echo its exact **base/head commit SHA** and **measurement/command method**. Missing echo -> drop result and respawn at most once.
- **Gap != Pass:** Timed-out, blocked, or unverified slices appear explicitly under `BLOCKED` / `GAPS` in a single compact `PASS | ISSUES | BLOCKED` summary table—never silently counted as green.
