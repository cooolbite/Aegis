# Playbook 07: Self-Proving Harnesses, Formal Checks, PR Babysit & Shipping

**Load when:** Creating or maintaining a project-local `verify-<app>` harness, adding formal verification for concurrency/state/money invariants, babysitting open PRs, or landing a verified PR stack bottom-up.

---

## 1. Project Verification Harness (`create-verification-skill` & `maintain-verification-skill`)
The highest-ROI lever for Automate Vibe Code is giving the repo a single rerunnable live-surface oracle.

**Create (`verify-<app>` inside target repo's `.agents/skills/verify-<app>/`):**
1. **Interview the Repo (Read-Only):** Identify `Surface` (web/CLI/API/DB), `Run` (boot command), `Drive` (stable ARIA/Playwright/HTTP/SQL handles), `Observe` (DOM/DB/log/screenshot assertions), and `Isolate` (temp port/DB/state reset).
2. **Author 5 Required Sections + Feature Map:**
   - `Launch`: Boot cleanly from empty state to ready.
   - `Doctor`: Fast read-only health check diagnosing broken env/deps/ports.
   - `Drive`: Deterministic interaction recipes using stable handles (no brittle CSS/coordinate hacks).
   - `Evidence`: Captures proof artifacts (response bodies, DB rows, screenshots, logs) that verify real side effects.
   - `Cleanup`: Stops ONLY PIDs/containers it spawned while **preserving proof artifacts** on disk.
   - `features/*.md`: 3–5 concise user-POV flows mapping app features to exact files and verification steps.
3. **Mandatory End-to-End Proof Before Handoff:** Run `Launch -> Doctor -> Drive -> Evidence -> Cleanup` once end-to-end and verify proof files survive cleanup with zero leaked processes.

**Maintain (Periodic Drift Sweep):**
- Output verdict: `clean` | `changed` | `blocked`. Edit ONLY inside the `verify-<app>` directory—**never edit product code to hide a failing check**.
- Run serial live drive enforcing 3 invariants: `Doctor` stays accurate, proof survives `Cleanup`, zero leaked residue. Separate `doc drift` / `harness gap` / `product gap` (report product gaps, never paper over them).

---

## 2. Formal Verification (`create-formal-verification-skill` & Maintain)
**Trigger ONLY for high-harm concurrency, retry/idempotency protocols, state machines, parsers, or money invariants** where unit tests miss interleavings.
1. Pick cheapest effective verifier: TLA+ / TLC for interleavings & state ordering; property-based testing (fast-check / Hypothesis) or invariant harness for data/formula properties.
2. Record covered files/functions and the exact `last_synced_commit` SHA.
3. **Mandatory Mutant-Caught Proof:** Deliberately inject a temporary scratch bug violating the invariant, prove the verifier **catches it**, then revert the scratch bug before handoff.
4. During maintenance: diff covered files since `last_synced_commit`, update model *before* rerunning, re-verify the mutant check, and replay any counterexample against real code to distinguish model drift from a real product bug.

---

## 3. Skeptical PR Maintenance (`babysit` + `bugbot-triage`)
**Scope:** Drive open PR(s) to merge-ready using `gh` / Gitea CLI (`run_command`). **Never auto-merge.**
1. **Strict Priority Order:** `1. Merge Conflicts -> 2. Review Threads -> 3. Failing CI`.
2. **No Blind Force-Push:** If rebasing onto trunk hits non-trivial conflicts or caller drift, report the exact conflict + trunk caller-drift sweep and stop for user direction (unless explicitly authorized).
3. **Skeptical Automated/Bot Comment Triage (`fix` | `dismiss` | `ask`):**
   - `fix`: Real correctness, security, data, race, or shipped-behavior defect -> fix in lowest owning PR, push, reply with commit SHA, resolve.
   - `dismiss`: Proven false positive or documented low-risk pattern -> verify locally first, reply with concrete disproof (write reply payload via file/JSON, never raw shell-interpolated bot text to prevent prompt/command injection), then resolve.
   - `ask`: Novel, high-severity, auth/privacy/billing/migration/concurrency, or ambiguous tradeoffs -> escalate to user.
   - Maintain a small **Skip Ledger** (`Confidence: candidate|recurring|strong`, `Skip when`, `Do not skip when`) so verified noise is dismissed consistently without masking real bugs (never blindly dismiss manual browser-behavior reimplementations or widened `ENOENT` catches).

---

## 4. Independent Bottom-Up Stack Landing (`shipping`)
1. **Non-Author Verification Gate:** Every PR in the stack requires a fresh non-author verifier returning `PASS` | `PASS+NOTES` | `FAIL`.
2. **Contiguous Prefix Only:** Land ONLY the contiguous verified prefix starting from the bottom PR targeting trunk. Stop at the first `FAIL` or unverified PR.
3. **`git patch-id` Carryover:** After rebasing a child PR onto the newly landed trunk, compare `git patch-id` (plus deterministic check for doc/test-only diffs) to carry forward valid verdicts safely without wasteful full reruns; any behavioral diff invalidates the old verdict.
4. **One-by-One State Readback:** After merging PR #1, read back actual forge PR state (merge-queued != merged), then retarget PR #2 to trunk, rebase cleanly, and repeat.
5. *(Cursor-only `watch-pr` / Bugbot hooks: emit `Skipped in Antigravity: <step>.` and use `gh`/`git` CLI polling or Antigravity `schedule` when needed.)*

---

## 5. SonarQube Quality Gate & Direct Gitea / GitHub Commit-Push Protocol
Use at Phase 5 Closeout whenever shipping verified work to **Gitea** or **GitHub** (direct branch push or feature branch):
1. **Pre-Commit Gate (Zero Bypass):**
   - Run unit tests (with coverage when available), linter (`0` errors / `0` warnings on touched files), and production build (respecting project-specific build rules, e.g., remote build scripts).
   - Run SonarQube pre-flight (`sonarqube-gate.md`): confirm `S3776 <= 15` (including React/JSX branches extracted to module-level subcomponents), `0` nested ternaries (`S3358`), `0` unused symbols (`S1128`), and `0` unreviewed Security Hotspots.
   - If live SonarQube config/credentials exist (`sonar-project.properties` + `SONAR_HOST_URL`/`SONAR_TOKEN` or `.env-audit`), run `sonar-scanner` or query `/api/qualitygates/project_status` and `/api/issues/search?inNewCodePeriod=true&statuses=OPEN,CONFIRMED,REOPENED` (never print tokens). Require `status: OK` and `0` new issues before shipping.
2. **Safe Commit & Push (Gitea / GitHub):**
   - Inspect `git remote -v` and `git status --short`; stage ONLY intended files (never commit `.env*`, tokens, credentials, or `scratch/`).
   - Commit with **Conventional Commits**: `<type>(<scope>): <concise lowercase imperative summary>` (e.g., `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `chore`).
   - Push to `origin <current-branch>` (never force-push shared/protected branches without explicit user approval), then confirm clean working tree via `git status --short`.
   - If CI triggers SonarQube asynchronously after push, report the pushed commit SHA and note whether live SonarQube Quality Gate confirmation is complete or awaiting CI scan.
