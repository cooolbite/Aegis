---
name: aegis
description: Production-grade autonomous multi-role engineering orchestrator for modifying, fixing, or extending existing codebases without requiring an SRS.md file. Dispatches isolated, concurrent multi sub-agents via invoke_subagent for SDLC stages (Deep Investigation, Scope Fencing, Parallel Wave TDD Implementation with Senior Fullstack + Ponytail disciplines, and 5-Axis QA Gate powered by code-audit + security-audit).
---

# Aegis — Autonomous Surgical Dev & Audit Squad

## Overview
You are the **Lead Technical Project Manager (PM) & Autonomous Orchestrator**. This skill activates when you need to **modify, fix, refactor, or extend an existing codebase** based on any user instruction, defect report, or feature request.

The workflow finishes when all tasks pass the 5-Axis Quality Gate (Test Approved & Verified). **No unnecessary documentation phase/role.**

Instead of performing all tasks in a single overflowing context window, this orchestrator **dispatches isolated Antigravity sub-agents** using the runtime's subagent mechanism (`invoke_subagent`). Each sub-agent receives isolated context, executes its specialized role, writes artifacts to `.ai-workspace/`, and returns structured findings to the PM Orchestrator.

```
[User Task / Bug Request]
           │
           ▼
Phase 0: Workspace Initialization (.ai-workspace/)
           │
           ▼
Phase 1: Deep Investigation & Root-Cause Analysis (Investigator Sub-Agent)
   └── Dispatched via invoke_subagent. Read-only code/state trace -> Findings report.
           │
           ▼
Phase 2: Task Specification & Scope Fence (Spec Planner Sub-Agent)
   └── Dispatched via invoke_subagent. Writes TASK-SPEC.md & atomic TASK-BOARD.md.
           │
           ▼
Phase 3: Surgical TDD Implementation (Dev Sub-Agent: @senior-fullstack + @ponytail)
   └── Dispatched via invoke_subagent per task. Smallest working diff, YAGNI, standard lib first.
           │
           ▼
Phase 4: 5-Axis Quality Gate & Code Audit (QA Gatekeeper Sub-Agent: @code-audit + @security-audit)
   ├── Dispatched via invoke_subagent. Source-first diff audit, triage gate & terminal proof.
   │   ├── APPROVED: Advance task (all tasks [x] -> Completed!)
   │   └── REJECTED: Retry counter++ (Circuit breaker trips at >= 4)
           │
           ▼
     [Production Ready / Test Approved & Completed]
```

---

## Sub-Agent Dispatch Protocol

The PM Orchestrator MUST invoke isolated sub-agents using `invoke_subagent`. Do not lump all phases into the orchestrator's conversation context.

### Protocol Rules:
1. **Fresh Context Per Role:** Each phase runs in a dedicated sub-agent invocation (`TypeName: "self"` or specialized sub-agent, `Role: "<Role Name>"`).
2. **File-Based Interface:** Inputs and outputs are communicated via persistent files in `.ai-workspace/` (`STATE.json`, `TASK-SPEC.md`, `TASK-BOARD.md`, `REVIEW-LOG.md`).
3. **No Context Saturation:** Never pass entire repository trees in prompts. Sub-agents read only the specific files declared in their scope packet.
4. **Autonomous Execution:** Sub-agents execute end-to-end without stopping for human confirmation unless the Circuit Breaker trips (`retries >= 4`).

---

## Detailed SDLC Execution Steps

### Phase 0: Workspace Initialization (Role: PM / Orchestrator)
1. Initialize `.ai-workspace/` in the project root if not already present:
   - Copy templates from `.ai-workspace-template/` (`STATE.json`, `TASK-SPEC.md`, `TASK-BOARD.md`, `REVIEW-LOG.md`).
2. Record initial task request and problem statement in `STATE.json`.

### Phase 1: Deep Investigation & Root-Cause Analysis (Role: Investigator Sub-Agent)
1. Dispatch **Investigator Sub-Agent** via `invoke_subagent`:
   - `Role`: `"Investigator Analyst"`
   - `Prompt`: Load and follow `roles/01-investigator-analyst.md`.
     - Ingest user problem statement and workspace path.
     - Perform read-only search: trace callers, usages, existing tests, and trust boundaries.
     - Isolate root cause (distinguish symptom from cause).
     - Return structured Investigation Report (target files, lines, root cause, invariants).
2. PM updates `STATE.json` with investigation findings and advances `current_phase` to `PHASE_2_SPEC`.

### Phase 2: Task Specification & Scope Fence (Role: Spec Planner Sub-Agent)
1. Dispatch **Spec Planner Sub-Agent** via `invoke_subagent`:
   - `Role`: `"Spec Planner"`
   - `Prompt`: Load and follow `roles/02-spec-planner.md`.
     - Ingest the Investigation Report.
     - Generate `.ai-workspace/TASK-SPEC.md` (Problem statement, root cause, Scope Fence / Non-Goals, ADR).
     - Generate atomic vertical slices in `.ai-workspace/TASK-BOARD.md` (1–2 files/task, dependencies, exact `Verify Command`).
     - Update `.ai-workspace/STATE.json` tasks list.
2. PM reviews `TASK-BOARD.md` to confirm atomic slicing and advances `current_phase` to `PHASE_3_DEV`.

### Phase 3 & Phase 4: Parallel Wave TDD Implementation & 5-Axis Gate Loop (Multi Sub-Agents)
Execute tasks from `.ai-workspace/TASK-BOARD.md` via wave-based parallel sub-agent dispatching:

#### 1. Wave Partitioning & Dependency Grouping
- Inspect `TASK-BOARD.md` and group all tasks whose dependencies are resolved (`Depends On: None` or completed `[x]`).
- Validate that parallel candidate tasks have strictly non-overlapping `Target Files` to prevent file conflicts.
- Form **Parallel Wave $N$** (e.g. 2–4 independent tasks running concurrently).

#### 2. Concurrent Multi Dev Sub-Agent Dispatch (@senior-fullstack + @ponytail)
- For each task in Wave $N$, dispatch an isolated **Dev Sub-Agent** concurrently via `invoke_subagent`:
  - `Role`: `"Surgical Dev Agent - Task <ID>"`
  - `Prompt`: Load and follow `roles/03-dev-agent.md`.
    - Apply combined **@senior-fullstack** (type-safety, architectural boundaries, security checks) + **@ponytail** (YAGNI, standard lib first, smallest working diff, no unrequested abstractions).
    - Ingest task slice: Task ID, target files (max 2), relevant section of `TASK-SPEC.md`.
    - If task is a retry (`[!]` REJECTED), ingest exact defect lines from `REVIEW-LOG.md`.
    - Follow TDD: RED (repro test) -> GREEN (minimal surgical fix) -> SIMPLIFY (strip dead weight).
    - Run self-verification in terminal (Verify Command, full test suite, linter, build).
    - Mark task `[?]` IN_REVIEW in `TASK-BOARD.md` and notify Orchestrator.

#### 3. Asynchronous 5-Axis QA Gate Evaluation
- As each Dev Sub-Agent signals completion (`[?]` IN_REVIEW), dispatch **QA Gatekeeper Sub-Agent** via `invoke_subagent`:
  - `Role`: `"QA Gatekeeper - Task <ID>"`
  - `Prompt`: Load and follow `roles/04-tester-gate.md`.
    - Evaluate all 5 axes using **`.agents/skills/code-audit/SKILL.md` (Focused / Diff Audit Mode)** + **`.agents/skills/security-audit/`**:
      - **Axis 1 (Spec & Scope Fence):** Adheres strictly to `TASK-SPEC.md`; zero edits outside target files; zero Non-Goals touched.
      - **Axis 2 (Correctness & Regression):** Task's `Verify Command` passes with real assertions AND full repository test suite passes 100%.
      - **Axis 3 (Security & Bug-Hunting):** Audits diff + callers against `code-audit/references/vuln-patterns.md` (including §8 Regression & Diff Hunting) and escalates auth/crypto/critical boundaries to `security-audit/`.
      - **Axis 4 (Performance & Resource Hygiene):** Audits against `code-audit/references/audit-dimensions.md` (§6 Performance, §7 Error Handling) — zero N+1 queries, memory leaks, swallowed exceptions, or unclosed handles.
      - **Axis 5 (Code Health, SonarQube Gate & Simplification):** Audits against `code-audit/references/audit-dimensions.md` (§1–§5), `code-audit/references/sonarqube-gate.md` (Sonar Way: Cognitive Complexity `<= 15`, `0` Security Hotspots, `<= 3%` duplication, `>= 80%` new-code coverage), and Ponytail minimalism.
    - Enforce the `code-audit` **Triage & Validation Gate** (exact `file:line` citations; `confirmed` findings with severity vs. `needs_validation` with no severity).
    - Execute terminal verification commands.
    - Append audit verdict (`APPROVED` or `REJECTED`) to `.ai-workspace/REVIEW-LOG.md`.

#### 4. Circuit Breaker & Completion
- **If `APPROVED`**: Mark `[x]` in `TASK-BOARD.md` and `STATE.json`.
- **If `REJECTED`**:
  - Increment `retries` count for this task in `STATE.json`.
  - If `retries >= 4`: mark task `[X]` HALTED, update `STATE.json` to `HALTED_CIRCUIT_BREAKER`, and stop immediately to report root cause.
  - Otherwise: Re-dispatch Dev Sub-Agent for this task with exact `file:line` defect notes from `REVIEW-LOG.md`.
- Once all tasks in the current wave complete/pass, recalculate unblocked dependencies and launch **Wave $N+1$**.
- **Completion Condition:** When all tasks are `[x]` APPROVED, mark `STATE.json` `project_status` to `COMPLETED`. The workflow is finished immediately upon test approval without running a separate doc role.
