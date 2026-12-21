# Playbook 02: Scientific Bug-Fix, Live Runtime Forensics & Trace Analysis

**Load when:** Fixing a defect, regression, silent data mismatch, live memory leak/CPU spin/UI glitch, or inspecting a captured `.cpuprofile`/heap snapshot/log dump.

---

## 1. Scientific Bug-Fix Loop (`bug-fix`)
1. **Reproduce on the Real Surface First:** Run the failing test, CLI, SQL query, or live UI flow yourself. Never offload reproduction to the user when you can run it.
   - For flaky or UI/state bugs (`benny` invariant): require **2 consecutive clean reproductions** with state reset + state cross-check before trusting the repro.
2. **Binary-Search the Cause:** Trace dataflow back to the earliest wrong decision. Check `/why` (`git log -S` / `git blame`) before altering old guards.
3. **Revert Refuted Hypotheses Immediately:** Never leave speculative edits, extra `try/catch` blocks, or defensive band-aids in place when an experiment disproves a theory.
4. **Legitimate-State Check:** Only add null/default guards for states legitimately allowed by contract; fix impossible states at their origin. Check all **sibling sites** sharing the same pattern.
5. **Cross-Boundary Escalation:** If the root fix crosses module boundaries or ownership, run the 2-shape `architect` check (`roles/02-spec-planner.md`).
6. **Self-Proving Delivery:** Commit or verify the failing behavioral repro first, then apply the minimal surgical fix, then re-run on the **exact same surface** (capture verbatim before/after output + blast-radius smoke check).
7. **Retry >= 2 Rule:** If 2 fix attempts fail the same check, STOP and execute `attack-the-premise` (write the shared 1-sentence premise and falsify it directly).

---

## 2. Live Runtime Forensics (`runtime-forensics` — Read-Only Diagnosis)
**Trigger:** Live memory leak, idle CPU spin, hung worker, browser/Electron UI glitch, or race that static source reading cannot explain.
1. Capture live evidence directly (CPU profile, heap snapshot, Chrome DevTools / CDP trace, PM2/process logs, DB lock/wait stats).
2. **Protect Context Window:** Dispatch a sub-agent to parse bulky dumps—never paste raw megabyte traces into PM context.
3. **Prove Mechanism Live:** Validate the suspected mechanism via live instrumentation, read-only state inspection, or non-destructive probe before changing source files.
4. Map the proven runtime hotspot back to exact `file:symbol:line`, then hand off to **§1 Scientific Bug-Fix** or `playbooks/04-perf-and-hillclimb.md`.

---

## 3. Static Trace / Dump Forensics (`trace-forensics`)
**Trigger:** User provides an existing `.cpuprofile`, `.json.gz`, heap snapshot, event trace, or giant log archive (fixed artifact—do not re-run).
1. **SQLite-First Reduction (in Sub-Agent):** Convert heavy JSON/CSV/profile dumps into a temporary local SQLite database in scratch, then query top hot paths, retainer chains, slow spans, or error distributions with SQL.
2. **Symbol Resolution:** Resolve minified/compiled frames back to exact source `file:line`.
3. **Paired Diff:** If before/after captures exist, diff aggregated SQL tables rather than eyeballing raw entries.
4. Return compact measured findings (`measured` vs `inferred`), exact queries run, and the specific `file:line` fix target.

---

## 4. Automated Issue-Triage & Fix Safety Invariants (Adapted from `benny`)
When running automated bug triage/fix pipelines:
- **Ownership Gate:** Stop immediately if a human already claimed, planned, or delegated the fix, or if an existing fix PR/commit already exists (switch to read-only verification instead).
- **Independent Visual/Artifact Check:** For UI fixes, verify broken state -> fixed state with before/after proof + state cross-check (never rely solely on exit code 0).
- **Credential Isolation & Compensating Rollback:** Never hand production-write/external-messaging credentials to code-edit workers; if a multi-step external update fails halfway, cancel/revert the partial side effect.
