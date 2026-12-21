---
name: code-audit
description: Use when auditing a codebase, module, or diff for security vulnerabilities, SonarQube Quality Gate readiness, tech debt, architectural decay, bug patterns, or code quality — whether for a full repo audit, a targeted review, or a regression check.
---

# Code Audit

Conduct a source-first, evidence-backed audit combining **engineering health / tech debt** and **security / bug-hunting**. Find what is actually broken or risky, separate confirmed defects from unverified hypotheses, and recommend the smallest scoped fix.

## Operating Modes

- **Focused / Guidance Mode** (default for snippets, PRs/diffs, single modules, or specific questions): Run only the relevant dimensions and triage gates. Return findings inline; do **not** create full-repo report artifacts.
- **Full Repo Audit Mode** (explicit request for a full, comprehensive, or end-to-end codebase audit): Run all phases below, dispatch parallel module subagents if the repo is `>50k` LOC or has `>5` top-level modules, and write `CODE_AUDIT.md` in the repo root (or user-specified output path).

## Non-Negotiable Rules

1. **Orient before judging.** In Full mode, build an architectural mental model and check churn hotspots before flagging findings.
2. **Cite `file:line` for every finding.** Vague claims ("generally messy", "likely vulnerable") do not count. Read surrounding code before judging—a pattern that looks wrong in isolation may be load-bearing.
3. **Require a boundary and result for security findings.** Name the lower-trust principal, untrusted input, crossed trust boundary, affected resource, and concrete result. Do not elevate missing best practices, guessed deployment config, or self-impact into security findings.
4. **Separate certainty from severity.** Only `confirmed` findings receive severity (`Critical` / `High` / `Medium` / `Low` / `Info`). Any claim that depends on unseen runtime, schema, or deployment behavior is `needs_validation` and gets **no severity**.
5. **No sycophancy, no padding, no rewrites.** Skip "overall well-structured" filler. If a category has nothing material, write "Nothing material". Recommend specific, scoped fixes—never full rewrites.
6. **Adversarial Judge stance ("assume it's broken").** Treat the code, design, and any prior AI-written fix as flawed until proven otherwise by concrete evidence. Actively hunt for unsupported claims, logical gaps, silent edge cases, and missing steps. Do not self-grade generously; when auditing work produced by the same model/session, flag it and recommend a cross-model adversarial pass for high-stakes logic (money, billing, formulas, data mutation).

## Pre-Audit Gate: "In Your Own Words"

Before diving into audits or edits that touch **data integrity, formulas/calculations, money/billing/compensation, or irreversible state changes**, state briefly:
1. **Goal (`in your own words`):** One plain sentence restating what must be true (not just echoing the prompt).
2. **3 Key Assumptions:** The top three assumptions about inputs, invariants, or business rules that would break the conclusion if false.
3. **Surface mismatches immediately:** If any assumption is unverified in code or contradicts existing behavior, stop and flag it before editing.

## Phase 1: Orient & Scope (Full Mode)

1. Read `README.md`, package manifests (`package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`), and `/docs` or `/adr`.
2. Map entry points, trust boundaries, auth/session layers, data stores, and hot paths.
3. Run `git log --oneline -200` and `git log --stat --since="6 months ago"`. Cross-reference the top 20 largest files with the 20 highest-churn files—debt and regressions cluster at the intersection.
4. **Repeat-run mode:** If `CODE_AUDIT.md` already exists, read it first. Mark resolved items `RESOLVED`, update stale ones, and tag new findings `NEW`.
5. Write a 1–2 paragraph **Architectural Mental Model** before hunting. If it contradicts the README, flag that as a finding.
6. Record scope boundaries (audited paths, skipped/out-of-scope paths, and stack tools run or unavailable).

*For Focused / Diff Audits:* Read the changed files plus their callers and middleware chain, and check for regressions (bypassed guards, broken invariants, or reverted fixes).

## Phase 2: Hunt Across Dimensions & Bug Classes

Run stack-appropriate static tools in parallel when available (note missing tools and move on—never install globals without permission).

- **Existing SonarQube Project Pre-Fetch (One-Shot Pass):** When `sonar-project.properties` and local audit credentials (e.g. `.env-audit`) exist, query `/api/issues/search?componentKeys=<key>&inNewCodePeriod=true&statuses=OPEN,CONFIRMED,REOPENED` (all severities `BLOCKER`/`CRITICAL`/`HIGH`/`MAJOR`/`MEDIUM`) and `/api/hotspots/search?projectKey=<key>&status=TO_REVIEW` **before** editing, so every gate-blocking issue is fixed in a single pass instead of across multiple CI rounds. Never print tokens or credentials.

| Audit Axis | Reference | When to Apply |
|---|---|---|
| **Tech Debt & Engineering Health** (9 dimensions + stack tooling) | [references/audit-dimensions.md](references/audit-dimensions.md) | Always in Full mode; relevant dimensions in Focused mode |
| **Security & Bug-Hunting Classes** (source-level `hunt-*` + trust boundaries) | [references/vuln-patterns.md](references/vuln-patterns.md) | Any code handling untrusted input, auth, state, files, or external calls |
| **SonarQube Quality Gate (Sonar Way)** (Reliability, Maintainability, Hotspots, Duplication `<=3%`, Coverage `>=80%`) | [references/sonarqube-gate.md](references/sonarqube-gate.md) | Always on PR/diff pre-flight checks, CI gate prep, or Full mode |

### Pre-Commit Diff Anti-Regression Gate (When Applying Fixes)

Before committing fixes for a SonarQube / code-audit pass, inspect `git diff` on every touched file so fixes do not introduce secondary gate failures:
- No nested ternaries (`S3358`) or nested template literals (`S4624`) inside new/edited lines (including `.sort()` comparators and JSX props).
- No single-line `if (...) stmt1; stmt2;` without `{ ... }` braces (`S2681`).
- No nested helper functions left inside a function being refactored for `S3776` — extract helpers to **module/top level**, because nested functions still add their complexity (+1 nesting penalty) to the outer function.
- No `tabIndex` added to non-interactive elements (`<li>`, `role="group"`), no React array-index `key`s (`S6479`), no default object literals (`S6478`), and no `void` operator on void-returning callbacks (`S3735`).
- Verify all newly referenced types/symbols (e.g., `type FormEvent`) are imported cleanly.

## Phase 3: Triage & Validation Gate

Before reporting any finding as `confirmed`, pass every check:

1. **Concrete Path Check:** Can you trace the exact source path (`file:line` → sink/effect) without guessing unseen middleware, DB wrappers, or deployment headers? If not → move to `needs_validation` (no severity).
2. **Layer-Ordering Trap:** A `400` validation error before auth does **not** prove auth bypass; global body/schema parsers often run before auth middleware. Verify middleware registration order.
3. **Authority & Impact Check:** "Admin can do X" is centralization risk, not a privilege escalation—unless a non-admin can reach it. "Technically possible" without a reachable path or real consequence is downgraded or rejected.
4. **Intentionality Check:** Check comments, tests, and callers. If a pattern preserves ordering, concurrency safety, or backwards compatibility, move it to **Things that look bad but are actually fine** or **Open questions**.

### Binary Audit Checklist (Pass / Fail Only)

Replace vague verdicts ("looks clean", "mostly solid") with explicit `YES` / `NO` checks on the deliverable:
- [ ] Every finding cites an exact `file:line`? (`YES` / `NO`)
- [ ] Every security finding names lower-trust principal, untrusted input, trust boundary, and concrete result? (`YES` / `NO` / `N/A`)
- [ ] Are unverified claims placed in `Needs Validation` with **no severity**? (`YES` / `NO`)
- [ ] For data / formula / money logic: were the goal and 3 key assumptions stated `in your own words` before editing? (`YES` / `NO` / `N/A`)
- [ ] Does every proposed fix avoid introducing regressions on boundary/null/zero/duplicate inputs? (`YES` / `NO`)
- [ ] For high-stakes AI-written logic, was an adversarial cross-model review explicitly performed or recommended? (`YES` / `NO` / `N/A`)

### Severity Anchors (`confirmed` findings only)

| Severity | Security Anchor | Tech Debt / Bug Anchor |
|---|---|---|
| **Critical** | Unauthenticated RCE, full data-store read/write, arbitrary account takeover | Guaranteed data loss, silent corruption, or production outage on normal traffic |
| **High** | Defeats an explicit security control (auth bypass, cross-tenant access, stored XSS, auth'd RCE) | Severe reliability/perf failure on hot path, missing critical-path error handling |
| **Medium** | Real boundary violation with limited blast radius or narrow preconditions | Maintainability/type/test debt actively causing bugs or slowing high-churn modules |
| **Low** | Non-secret internal disclosure or minimal-gain defect | Localized duplication, minor dead code, doc drift |
| **Info** | Confirmed prerequisite or observation with no standalone impact | Minor style/hygiene note |

## Phase 4: Deliverable

In **Full Mode**, write `CODE_AUDIT.md` in the repo root. In **Focused Mode**, return the same structure concisely inline (omitting sections that don't apply, except **Coverage / Not Checked** and **Things that look bad but are actually fine** when relevant):

1. **Executive Summary** — max 10 bullets, ranked by impact.
2. **Architectural Mental Model & Coverage** — system summary, audited scope, skipped/out-of-scope areas, and tools run.
3. **Confirmed Findings** — table: `ID | Domain | File:Line | Severity | Effort (S/M/L) | Description | Scoped Fix`. Aim for 30–80 high-signal findings in Full mode; never pad.
4. **Needs Validation** — source-grounded hypotheses blocked on unseen runtime/deployment/schema facts. **No severity.** Include the missing fact and a safe verification step.
5. **Top 5 "If You Fix Nothing Else"** — concrete diff sketches or refactor outlines.
6. **Quick Wins** — checklist of `Effort: S` × `Medium+` severity items.
7. **Things That Look Bad But Are Actually Fine** — **REQUIRED.** Calls you considered flagging and chose not to, with reasoning. If empty, you didn't look hard enough.
8. **Open Questions for the Maintainer** — ambiguous debt vs. intentional trade-offs.

## Common Mistakes

| Mistake | Fix |
|---|---|
| Assigning `High` severity to an unverified assumption ("if multi-tenant...") | Move to `Needs Validation` with **no severity** and state the missing fact |
| Flagging missing best-practice headers/CSP without a reachable exploit path | Drop or note only if a concrete boundary violation exists |
| Auditing large repos (`>50k` LOC) serially in one context | Dispatch parallel subagents per module with `file:line` + 200-finding cap |
| Recommending "rewrite module X" | Specify the narrowest invariant-enforcing edit or refactor |
