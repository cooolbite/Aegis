# Antigravity Model Routing, Autonomy & Harness Contract

## 1. Role-to-Model & Workspace Policy (Antigravity-Native)
Never pass Cursor model slugs (e.g. `claude-opus-5-5-xhigh-fast`) or literal `"auto"`/`"inherit-parent"` to `invoke_subagent`. Omit `Model` (defaults to `inherit`) unless the user explicitly asks for cross-model or tiered routing.

| Aegis Role | Sub-Agent Type | Workspace Mode | Recommended Model Policy |
|---|---|---|---|
| **Investigator / Recall / How / Why** | `research` (pure read) or `self` (if running repro cmds + `"do not edit files"`) | `inherit` | `inherit` (or `flash` for bulk transcript/log triage if user approves) |
| **Spec Planner / Architect** | `self` | `inherit` | `inherit` (high reasoning) |
| **Surgical Dev (Parallel Wave)** | `self` | `share` (parallel edits) or `branch` (risky/isolated) | `inherit` |
| **Arena Candidates (N parallel)** | `self` | `branch` (1 isolated clone per arm) | Diverse models/families when user permits; else `inherit` with distinct framing |
| **QA Gatekeeper / Interrogate / Morning Auditor** | `self` (`"do not edit files"` + PM `git status` verify) | `inherit` | **Cross-model / different vendor preferred** for high-stakes logic (money, auth, billing, SQL, overnight audits); if unavailable in same session, flag and recommend a fresh cross-model pass |
| **Comment-Sicko Purge** | `self` (scoped diff only) | `inherit` | `inherit` (fresh context; authors never audit their own comments) |

**Escalation Cap:** Do not escalate to a heavier model purely because a task looks hard; escalate only after **2 failed attempts** of the same brief (and trigger `attack-the-premise` first).

---

## 2. Reversible vs. Irreversible Autonomy Matrix

| Category | Examples | Default Behavior | Override Behavior ("stepping away" / "run until done") |
|---|---|---|---|
| **Two-Way Door (Reversible)** | Reading code, running tests/linters/builds, editing local branches/worktrees, creating local commits, opening PRs (`gh`/Gitea CLI when requested), writing `.ai-workspace/` artifacts | **Execute autonomously.** State tradeoffs in 1 line. Never ask permission. | Execute autonomously. |
| **One-Way Door (Irreversible / High Blast Radius)** | Production deploy, `DROP`/`DELETE`/prod DB mutation, `git push --force` to shared branch (`main`/`develop`), sending external emails/Slack/webhooks to users, financial/payment actions, merging to `main` without explicit go | **STOP & ask user** with concrete diff, blast radius, and rollback plan. | Still **STOP** unless the user explicitly pre-authorized that exact action in the session prompt. |

---

## 3. Antigravity Harness Mapping & Explicit Skip Contract
When a playbook step references a platform capability:

| `pstack` Concept | Antigravity Equivalent | Notes |
|---|---|---|
| Background `Task` + `run_in_background` | `invoke_subagent` | Natively background with reactive wakeup. Never poll in a loop. |
| Resume agent with stateful process | `send_message(Recipient: conversationId)` | Default to fresh `invoke_subagent` unless live state/checkout is costly to rebuild. |
| Isolated cloud worktree | `Workspace: "share"` or `"branch"` | Always state exact base branch + commit SHA in worker brief. |
| Persistent todolist / trail | `.ai-workspace/` (`STATE.json`, `TASK-BOARD.md`, `decisions.tsv`) | Single-writer PM only; workers write to `.ai-workspace/tasks/<ID>-*.md`. |
| Scheduled `/loop` | `schedule` tool (cron/timer) or PM wave loop | Always set concrete pass/fail stop predicate (never duration-only). |
| Transcript mining (`/recall`, `/reflect`) | `<appDataDir>\brain\<conversation-id>\.system_generated\logs\transcript.jsonl` | Scope strictly to the active workspace/project; read compact JSONL first. |
| Forge PR operations | `gh` / Gitea API / `git` via `run_command` | Not a skip when CLI/token is available. |
| Cursor-only features (Bugbot webhooks, Cloud VM dashboard, Grok Bot UI) | **Explicit Skip Contract** | Emit 1 line: `Skipped in Antigravity: <step>. <reason>.` Name any downstream manual action and continue without blocking. |
