# Aegis — Autonomous Surgical Dev & Audit Squad

Production-grade autonomous multi-role engineering skill pack for modifying, fixing, refactoring, or extending existing codebases **without requiring an `SRS.md`**.

Aegis orchestrates isolated, concurrent Antigravity sub-agents (`invoke_subagent`) in dependency-ordered waves, combining **@senior-fullstack + @ponytail** surgical TDD development with a strict **5-Axis QA Gate** powered by **`code-audit`** and **`security-audit`**.

---

## Included Components

```text
.agents/skills/
├── aegis/                  # Primary orchestrator (SKILL.md + 4 role definitions)
│   ├── SKILL.md
│   └── roles/
│       ├── 01-investigator-analyst.md
│       ├── 02-spec-planner.md
│       ├── 03-dev-agent.md
│       └── 04-tester-gate.md
├── code-audit/             # Source-first diff audit, 9 health dimensions & 4-check triage gate
└── security-audit/         # Cloudflare security audit reference for deep boundary escalation

.ai-workspace-template/     # Persistent state & artifact templates (STATE.json, TASK-SPEC.md, TASK-BOARD.md, REVIEW-LOG.md)
```

---

## Workflow Overview

```text
[User Task / Bug Request]
           │
           ▼
Phase 0: Workspace Init (.ai-workspace/)
           │
           ▼
Phase 1: Deep Investigation & Root-Cause Analysis (Investigator Sub-Agent)
           │
           ▼
Phase 2: Task Spec & Scope Fence (Spec Planner Sub-Agent)
           │
           ▼
Phase 3: Parallel Wave Surgical TDD (Dev Sub-Agents: @senior-fullstack + @ponytail)
           │
           ▼
Phase 4: 5-Axis QA Gate (QA Gatekeeper: @code-audit + @security-audit)
   ├── APPROVED ──► All tasks [x] ──► Completed
   └── REJECTED ──► Retry (Circuit Breaker trips at >= 4)
```

### 5-Axis QA Gate (Phase 4)
1. **Spec Compliance & Scope Fence:** Strict adherence to `TASK-SPEC.md`; zero edits outside target files or into Non-Goals.
2. **Correctness & Zero Regression:** Task `Verify Command` passes with real assertions and full test suite passes 100%.
3. **Security & Bug-Hunting (`code-audit` + `security-audit`):** Source-first diff audit (`vuln-patterns.md` incl. §8 Regression & Diff Hunting), escalating auth/crypto/critical boundaries to `security-audit/`.
4. **Performance & Error Hygiene (`code-audit` §6–§7):** Zero N+1/unbounded queries, memory leaks, unclosed handles, or swallowed exceptions.
5. **Code Health, SonarQube Gate & Simplification (`code-audit` + `sonarqube-gate.md` + Ponytail):** Sonar Way pre-flight (Cognitive Complexity `<= 15`, `0` Security Hotspots, `<= 3%` duplication, `>= 80%` new-code coverage), minimal surgical diff, no dead weight.

Every finding must cite `file:line` and pass the 4-check triage gate (`confirmed` with severity vs. `needs_validation` without severity).

---

## Quick Start

1. Clone this repository:
   ```bash
   git clone https://github.com/cooolbite/Aegis.git
   ```
2. Copy `.agents/` and `.ai-workspace-template/` into your target project root.
3. Invoke in Antigravity:
   ```text
   Use the aegis skill to resolve [task / bug description] autonomously with parallel sub-agents.
   ```
