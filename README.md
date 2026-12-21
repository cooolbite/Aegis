# Aegis v2 — Autonomous Surgical Dev & Audit Squad (Automate Vibe Code)

Production-grade autonomous multi-role engineering orchestrator for **Antigravity** that modifies, fixes, refactors, optimizes, or extends existing codebases **without requiring an `SRS.md`**.

Aegis v2 fuses **Addy Osmani's Spec-Driven & 5-Axis Review**, **Ponytail minimalism**, **`code-audit` + SonarQube Quality Gate**, **Cloudflare `security-audit`**, and the full distilled engineering system of **`cursor/plugins/pstack`** (all 24 principles, 22 playbooks, and 35 operational skills) — **with zero extra top-level skill folders** (lazy-loaded on demand to eliminate skill bloat).

---

## Architecture (Zero Skill Bloat)

```text
.agents/skills/
├── aegis/
│   ├── SKILL.md                          # Slim Master Router, Single-Writer Wave Engine & Circuit Breaker
│   ├── roles/
│   │   ├── 00-worker-contract.md         # Mandatory line-1 contract for all sub-agents (anti-over-gating, base-bug immunity, SHA echo)
│   │   ├── 01-investigator-analyst.md    # /how + /why history + repro-first + 5-rung blast-radius + redesign flag
│   │   ├── 02-spec-planner.md            # in-your-own-words + 2-shape architect + 4-item throughput checkpoint + subtract-before-add
│   │   ├── 03-dev-agent.md               # @senior-fullstack + @ponytail + behavioral TDD + no-comments + Attack-the-Premise (retry >= 2)
│   │   └── 04-tester-gate.md             # 5-Axis Executable Gate + interrogate repros + SonarQube Gate + comment-sicko + Binary Checklist
│   ├── references/
│   │   ├── principles-index.md           # All 24 engineering principles (cite ONLY if decision changed)
│   │   ├── model-and-autonomy.md         # Antigravity role-to-model routing, two-way vs one-way doors, explicit skip contract
│   │   └── anti-slop-and-comments.md     # Compact unslop filter, 5-item comment keep allowlist & MUST KILL suppressions
│   └── playbooks/                        # Lazy-loaded ONLY when task matches
│       ├── 01-front-door.md              # 5-part spec, in-your-own-words, reframe, sharpen, throwaway prototype
│       ├── 02-bug-and-forensics.md       # Scientific bug-fix, live CDP forensics, SQLite trace forensics, benny safety invariants
│       ├── 03-feature-and-refactor.md    # Feature flow, pin-first refactoring, visual-parity anti-tamper, TS best practices
│       ├── 04-perf-and-hillclimb.md      # 7 Performance Mantras, 7-question benchmark-checklist, frozen-harness hillclimb
│       ├── 05-arena-and-interrogate.md   # 6-phase hidden-rubric arena + executable-only multi-model interrogate + swarm integrity
│       ├── 06-autonomous-and-resume.md   # Overnight loop, autopilot-full/stack, show-me-your-work TSV, pause-safely, session-pickup, recall, worktree-cleanup
│       ├── 07-verify-and-ship.md         # verify-<app> harness, formal checks (mutant-caught), skeptical babysit, bottom-up shipping
│       └── 08-learn-and-harden.md        # 4-tier correct ratchet, reflect transcript mining, no-prose ablation, blinded eval, ketchup, teach
├── code-audit/                           # Source-first diff audit, Adversarial Judge, Pre-Audit Gate, Binary Checklist & SonarQube Gate
└── security-audit/                       # Cloudflare security audit reference for deep boundary escalation

.ai-workspace-template/                   # Single-writer PM state + isolated per-task worker handoffs
├── STATE.json
├── TASK-SPEC.md
├── TASK-BOARD.md
├── REVIEW-LOG.md
├── decisions.tsv                         # Append-only show-me-your-work / hillclimb ledger
└── tasks/                                # Isolated <ID>-dev.md and <ID>-qa.md (zero concurrent write races)
```

---

## Core Upgrades in v2

- **Single-Writer State Engine:** Parallel Dev/QA sub-agents run in isolated workspaces (`Workspace: "share"`/`"branch"`) and write only to `.ai-workspace/tasks/<ID>-*.md`. Only the PM reconciles `STATE.json`, `TASK-BOARD.md`, `REVIEW-LOG.md`, and `decisions.tsv`.
- **Attack-the-Premise Gate (`retries == 2`):** Stops blind patch loops before hitting the Circuit Breaker (`retries >= 4`) by forcing a 1-sentence shared premise and direct falsifying test.
- **Executable-Only Adversarial Gate (`interrogate` + `blast-radius`):** Rejections on behavioral/security claims require executed repro proof (speculations logged as `Dropped`), plus Rung 4–5 proof of the load-bearing safety fact outside the diff.
- **Anti-Over-Gating & Base-Bug Immunity (`00-worker-contract.md`):** Sub-agents verify strictly against the kickoff bar and report pre-existing base bugs in 1 line without false blocking.
- **8 Lazy-Loaded Specialist Playbooks:** Covers throwaway prototyping, runtime/SQLite trace forensics, 7-mantra performance hillclimbing, multi-candidate `arena`, overnight `show-me-your-work` runs, `pause-safely`/`session-pickup`, `verify-<app>` harnesses, and 4-tier `correct` mechanical ratchets without bloating idle context.

---

## Quick Start

1. Clone this repository:
   ```bash
   git clone https://github.com/cooolbite/Aegis.git
   ```
2. Copy `.agents/` and `.ai-workspace-template/` into your target project root.
3. Invoke in Antigravity:
   ```text
   Use the aegis skill to resolve [task / bug / feature / perf goal] autonomously.
   ```
