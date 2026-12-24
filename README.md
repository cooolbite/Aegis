<div align="center">

# 🛡️ Aegis

### Autonomous Surgical Dev & Audit Squad for Antigravity

*Turn a single prompt into an isolated, self-verifying multi-agent engineering team — without an `SRS.md`, without skill bloat, and without AI slop.*

[![Runtime](https://img.shields.io/badge/Antigravity-Native-6366f1?style=for-the-badge)](#quick-start)
[![Top-Level Skills](https://img.shields.io/badge/Top--Level%20Skills-3%20(Zero%20Bloat)-10b981?style=for-the-badge)](#architecture)
[![Quality Gate](https://img.shields.io/badge/QA%20Gate-5--Axis%20%2B%20SonarQube-f59e0b?style=for-the-badge)](#the-5-axis-executable-qa-gate)

</div>

---

## ✨ Why Aegis?

Most autonomous coding setups fail in predictable ways: overflowing a single context window, letting parallel agents overwrite shared state files, blindly retrying broken assumptions, or rubber-stamping their own diffs.

**Aegis** combines **Spec-Driven Atomic Planning**, **Ponytail minimalism**, **`code-audit` + SonarQube Quality Gate**, **Cloudflare `security-audit`**, and the distilled engineering system of **`cursor/plugins/pstack`** (all 24 principles, 22 playbooks, and 35 operational skills) into a single, lean Antigravity orchestrator.

| Pillar | What Aegis Enforces |
| :--- | :--- |
| **Zero Skill Bloat** | Only **3** top-level skills (`aegis`, `code-audit`, `security-audit`). `aegis/SKILL.md` is ~100 lines; all 8 playbooks & 4 references (including Glob-Scoped Rules) lazy-load only when matched. |
| **Single-Writer Concurrency** | Parallel Dev & QA sub-agents run in isolated workspaces (`share` / `branch`) and write only to `.ai-workspace/tasks/<ID>-*.md`. Only the PM reconciles shared state. |
| **Attack-the-Premise Gate** | If a task fails the same gate **2 times**, Dev must stop patching, write the shared 1-sentence premise, and falsify it directly before attempt 3 (Circuit Breaker at 4). |
| **Executable-Only Review** | Behavioral & security rejections require real executed repros (`interrogate`) and Rung 4–5 Blast-Radius proof — speculative prose goes to `Dropped`. |
| **Anti-Slop & Comment Purge** | Enforces a strict 5-item comment allowlist (`comment-sicko`), bans excuse comments and `@ts-ignore` / bug-hiding suppressions (`MUST KILL`), and strips AI prose filler. |
| **Built-In SonarQube Gate** | Pre-flights Cognitive Complexity `<= 15` (`S3776`), `0` Security Hotspots, `<= 3%` duplication, `>= 80%` new-code coverage, and diff anti-regression rules. |

---

## 🔄 Execution Pipeline

```mermaid
flowchart TD
    A["User Request (Bug / Feature / Refactor / Perf / Overnight)"] --> B["Phase 0: PM Init & Playbook Router"]
    B --> C["Phase 1: Investigator Sub-Agent<br/>(/how + /why + Repro + 5-Rung Blast Radius)"]
    C --> D["Phase 2: Spec Planner Sub-Agent<br/>(in-your-own-words + 2-Shape Architect + Scope Fence)"]
    D --> E["Phase 3: Parallel Dev Wave (Workspace: share)<br/>(Surgical TDD + Ponytail + Comment Purge -> tasks/ID-dev.md)"]
    E --> F["Phase 4: Adversarial QA Gatekeeper<br/>(5-Axis Gate + code-audit + security-audit + Interrogate -> tasks/ID-qa.md)"]
    F -->|"APPROVED"| G["PM Reconciles STATE.json & TASK-BOARD.md"]
    F -->|"REJECTED (retries == 2)"| H["Attack-the-Premise Gate<br/>(Write 1-sentence premise + falsifying test)"]
    H --> E
    F -->|"REJECTED (retries == 1 or 3)"| E
    F -->|"REJECTED (retries >= 4)"| I["Circuit Breaker: HALTED + Evidence Report"]
    G -->|"More Waves"| E
    G -->|"All Tasks [x]"| J["Phase 5: Final Verification, decisions.tsv Audit & Closeout"]
```

---

## 📚 8 Lazy-Loaded Playbooks

Aegis routes your prompt on turn 1 and loads **only** the playbook(s) needed for that task:

| # | Playbook | When It Activates | Key Mechanics |
| :-: | :--- | :--- | :--- |
| **01** | [`01-front-door.md`](.agents/skills/aegis/playbooks/01-front-door.md) | Vague prompt, unfamiliar domain, visual/UX fork | 5-part spec, `in-your-own-words`, `/grill-me` interview, `GLOSSARY.md`, `reframe`, `sharpen`, throwaway `prototype` |
| **02** | [`02-bug-and-forensics.md`](.agents/skills/aegis/playbooks/02-bug-and-forensics.md) | Bug, regression, live leak/spin, static profile | Repro-first binary search, live CDP forensics, SQLite-first trace analysis, dual-run repros |
| **03** | [`03-feature-and-refactor.md`](.agents/skills/aegis/playbooks/03-feature-and-refactor.md) | New feature, refactor, pixel-exact UI migration | 2-shape `architect`, 4-item throughput checkpoint, pin-first refactor, anti-tamper `visual-parity` |
| **04** | [`04-perf-and-hillclimb.md`](.agents/skills/aegis/playbooks/04-perf-and-hillclimb.md) | Slowness or iterative metric optimization | 7 Performance Mantras, 7-question `benchmark-checklist` (`inconclusive` gate), frozen-harness `hillclimb` |
| **05** | [`05-arena-and-interrogate.md`](.agents/skills/aegis/playbooks/05-arena-and-interrogate.md) | One-way-door design or distrusted high-stakes diff | 6-phase hidden-rubric `arena` (fan-out -> cross-judge -> graft) & executable-only `interrogate` |
| **06** | [`06-autonomous-and-resume.md`](.agents/skills/aegis/playbooks/06-autonomous-and-resume.md) | Overnight run, pause, cold pickup, stale worktrees | `figure-it-out` loop, `git patch-id` carryover, `show-me-your-work` TSV, `pause-safely`, `session-pickup`, `recall`, `worktree-cleanup` |
| **07** | [`07-verify-and-ship.md`](.agents/skills/aegis/playbooks/07-verify-and-ship.md) | Repo harness, formal checks, PR babysit, shipping | `verify-<app>` (`Launch/Doctor/Drive/Evidence/Cleanup`), mutant-caught formal checks, skeptical `babysit`, bottom-up `shipping` |
| **08** | [`08-learn-and-harden.md`](.agents/skills/aegis/playbooks/08-learn-and-harden.md) | Recurring bugs, skill drift, prose bloat, catch-up | 4-tier `correct` ratchet, `reflect` transcript mining, `no-prose` ablation, blinded `eval`, `ketchup`, `teach` |

---

## 🎯 The 5-Axis Executable QA Gate

Every completed slice is evaluated by a fresh **Adversarial QA Gatekeeper** (`roles/04-tester-gate.md`) that assumes the diff is broken until proven otherwise:

1. **Axis 1 — Spec, Assumptions, Diff Cap & Scope Fence:** Strictly matches `TASK-SPEC.md`; verifies `in your own words` goal + 3 assumptions on data/formula/money logic; zero edits outside assigned 1–2 target files, `<= 500` changed LOC cap, and zero Non-Goals touched.
2. **Axis 2 — Correctness, Platform Matrix, Blast Radius & Behavioral Proof:** Task `Verify Command` + test suite pass; every touched platform in the `Platform Matrix` built & verified; tests pass the Two-Mutation Filter; single load-bearing safety fact proven at Rung 4–5.
3. **Axis 3 — Security & Bug-Hunting (`code-audit` + `security-audit`):** Source-first diff & caller audit (`vuln-patterns.md` §8), executable repros (`interrogate`), and `0` unreviewed SonarQube Security Hotspots.
4. **Axis 4 — Performance, Benchmarks & Resource Hygiene:** Zero N+1/unbounded queries, leaks, or swallowed exceptions; perf claims must pass all 7 `benchmark-checklist` gates (else `INCONCLUSIVE`).
5. **Axis 5 — Code Health, SonarQube Gate & Comment Purge:** Sonar Way pre-flight (`S3776 <= 15`, params `<= 7`, duplication `<= 3%`, coverage `>= 80%`), zero `MUST KILL` comments/suppressions, and minimal reader load.

Every QA verdict ends with an explicit **Binary Audit Checklist (`YES` / `NO` / `N/A`)** — never vague praise.

---

## 🏗️ Architecture

<details>
<summary><strong>Click to expand full repository structure</strong></summary>

```text
.agents/skills/
├── aegis/
│   ├── SKILL.md                          # Slim Master Router (99 lines), Wave Engine & Circuit Breaker
│   ├── roles/
│   │   ├── 00-worker-contract.md         # Mandatory line-1 contract for all sub-agents
│   │   ├── 01-investigator-analyst.md    # /how + /why + repro-first + 5-rung blast-radius
│   │   ├── 02-spec-planner.md            # in-your-own-words + 2-shape architect + throughput checkpoint
│   │   ├── 03-dev-agent.md               # @senior-fullstack + @ponytail + TDD + Attack-the-Premise
│   │   └── 04-tester-gate.md             # 5-Axis Executable Gate + interrogate + SonarQube + Binary Checklist
│   ├── references/
│   │   ├── principles-index.md           # All 24 engineering principles (cite only when decision changed)
│   │   ├── model-and-autonomy.md         # Antigravity model/workspace routing & two-way/one-way doors
│   │   ├── anti-slop-and-comments.md     # unslop filter, 5-item comment keep allowlist & PR body format
│   │   └── glob-rules-map.md             # Glob-scoped domain rules (load only when Target Files match)
│   └── playbooks/
│       ├── 01-front-door.md
│       ├── 02-bug-and-forensics.md
│       ├── 03-feature-and-refactor.md
│       ├── 04-perf-and-hillclimb.md
│       ├── 05-arena-and-interrogate.md
│       ├── 06-autonomous-and-resume.md
│       ├── 07-verify-and-ship.md
│       └── 08-learn-and-harden.md
├── code-audit/                           # Source-first diff audit, Adversarial Judge & SonarQube Gate
└── security-audit/                       # Cloudflare security audit reference for critical boundaries

.ai-workspace-template/                   # Single-writer PM state + isolated worker handoffs
├── STATE.json                            # Orchestrator state (playbook, verification_mode, premise gate, checkpoint)
├── TASK-SPEC.md                          # Goal, 3 assumptions, 2 shapes, throughput checkpoint, Scope Fence
├── TASK-BOARD.md                         # Single-writer atomic wave board (1–2 files/task)
├── REVIEW-LOG.md                         # Reconciled 5-Axis verdicts & post-run structural lessons
├── decisions.tsv                         # Append-only show-me-your-work / hillclimb ledger
└── tasks/                                # Per-task isolated <ID>-dev.md and <ID>-qa.md reports
```

</details>

---

## 🚀 Quick Start

### 1. Install into your project

```bash
git clone https://github.com/cooolbite/Aegis.git
```

Copy `.agents/` and `.ai-workspace-template/` into the root of your target repository.

### 2. Run in Antigravity

Give Aegis a clear **goal**, **binary done-check**, and **constraints** — omit the "how" and let it route the right playbook:

```text
# Surgical bug fix (auto-routes: 02-bug-and-forensics)
Use the aegis skill to reproduce and fix the T.2 compensation mismatch for multi-day training records.
Done when the regression test passes and all existing payroll calculations match expected totals.
```

```text
# Feature with SonarQube gate (auto-routes: 03-feature-and-refactor)
Use the aegis skill to add MTD year-over-year revenue comparison to NursingBI.
Must pass unit tests, build, and SonarQube Quality Gate with zero new issues.
```

```text
# Performance hillclimb (auto-routes: 04-perf-and-hillclimb)
Use the aegis skill to optimize the stored procedure pRepCSPatientPrescriptionThai until median query time drops below 200ms over 5 alternating runs with identical result rows.
```

```text
# High-stakes adversarial review (auto-routes: 05-arena-and-interrogate)
Use the aegis skill to interrogate our current branch diff on the billing module. Report only findings proven by an executed repro command.
```

---

## 🛡️ Autonomy & Safety Boundaries

- **Two-Way Doors (Reversible):** Code reads, tests, builds, linters, local branch edits, and `.ai-workspace/` updates run autonomously without stalling on confirmation.
- **One-Way Doors (Irreversible):** Production deploys, destructive DB/data deletion, `git push --force` to shared branches, external messages/emails, and merges to `main` **always pause for explicit human approval**.
- **Base-Bug Immunity:** Pre-existing failures on your base branch are logged in 1 line and never falsely block your task.
