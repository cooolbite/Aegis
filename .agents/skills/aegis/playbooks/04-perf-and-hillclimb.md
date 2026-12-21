# Playbook 04: Performance Engineering, Benchmark Gate & Hillclimbing

**Load when:** Solving a measured slowness (`perf-issue`), optimizing SQL/API/build/bundle latency, or running an iterative metric optimization loop (`hillclimb`).

---

## 1. The 7 Performance Mantras (Strict Cheapest-First Order)
Stop at the **first mantra** that hits the target—never jump straight to micro-optimization (#7):
1. **Don't do it** — Eliminate unnecessary work, redundant queries, dead renders, or unused serialization.
2. **Don't do it again** — Cache/memoize/deduplicate repeated identical work (with explicit invalidation).
3. **Do it less** — Reduce frequency, batch N+1 into 1 query, paginate/stream, narrow selected columns/indexes.
4. **Do it later** — Lazy-load, defer non-critical work off the critical path.
5. **Do it when nobody's looking** — Precompute, background-refresh, materialize views/caches offline.
6. **Do it concurrently** — Parallelize independent I/O or CPU work cleanly.
7. **Do it cheaper** — Algorithmic upgrade, tighter data structure, zero-copy/low-allocation hot loop.

---

## 2. Mandatory 7-Question Benchmark Gate (`benchmark-checklist`)
Before trusting or reporting ANY performance number (`explain-the-number`), answer all 7 questions with measured evidence:
1. **Why not double? (Limiter):** Off-run profile/EXPLAIN proving what limits speed right now (CPU, I/O, lock, network, GC, query plan).
2. **Both sides production-tuned?** Same build flags, warm caches/JIT, real data volume—no debug-vs-release or cold-vs-warm bias.
3. **Physical-limit sanity check:** Does the speedup respect Amdahl's law, disk/network bandwidth, and row counts?
4. **Zero errors / identical output?** Print error count and verify result equivalence (fast wrong answers fail immediately).
5. **Reproducible spread?** Run **>= 5 alternating A/B runs** (`A, B, A, B...`); report **median + min/max range**, never best-of-N.
6. **End-to-end impact:** What share of real user/system latency does the timed section represent?
7. **Did the work actually run inside the timer?** Rule out dead-code elimination, cached short-circuiting, or async work escaping the timer.

**Verdict Rule:** Strictly classify as `faster` | `slower` | `no measurable difference` | `inconclusive`.
**Force `inconclusive`** (never `APPROVED`) if the limiter is unknown, one side is untuned, or Q4/Q7 were skipped.

---

## 3. Iterative Metric Optimization (`hillclimb`)
**Trigger:** Sustained, scientific loop pushing a metric toward a target (SQL latency, bundle size, test runtime, eval accuracy).
1. **Freeze Sensitivity-Proven Harness First:** Build the benchmark script, prove it detects a known tiny slowdown/speedup above noise, and **freeze the harness** (never mutate it mid-climb).
2. **Stop Predicate + Minimum Attempt Floor:** Pair the target metric with a **minimum iteration floor** (blocks stopping on early lucky noise).
3. **Append-Only Ledger (`.ai-workspace/decisions.tsv`):** Read the ledger every turn so refuted ideas are never retried.
4. **1 Hypothesis Per Iteration (or Parallel Disjoint Worktrees):**
   - State hypothesis grounded in the current profiled limiter + Mantra #1–7.
   - Apply smallest change -> run frozen harness + correctness regression gate.
   - **Keep & commit ONLY if** gain exceeds noise floor AND correctness gate is green; **otherwise `git checkout` / full revert**.
   - Append 1 TSV row (`ts\thillclimb\thypothesis\tlimiter\tartifact_ptr\tkept|reverted + median(range)`).
5. **Plateau Pivot:** After 2–3 flat/reverted hypotheses, re-profile the limiter (`attack-the-premise`) and jump up the 7 Mantras rather than tweaking noise.
6. **Closeout:** Deliver a clean PR/summary citing exact before/after median, range, run count, limiter shifted, and command to reproduce.
