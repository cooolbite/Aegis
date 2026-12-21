# Anti-Slop, Comment-Sicko & Technical Writing Standards

---

## 1. Comment-Sicko Purge Protocol (`no-comments`)
AI agents frequently hide skipped requirements, fragile hacks, and type errors behind polite comments. Audit every modified/new file in the diff against this **strict 5-item Keep Allowlist**:

**Keep ONLY:**
1. Legal / license headers required by the repo.
2. External dependency, OS, vendor, or protocol quirks **proven live today** (traceable via code or `git log` / `/why`).
3. `prettier-ignore` and verified-faulty/pedantic style-only lint ignores, or `// NOSONAR: <concrete reason>` where no native construct exists.
4. Public API contract docs (exported interfaces/SDK methods consumed externally).
5. Issue / RFC / ticket links documenting constraints code cannot express.

**Delete Everything Else (never just shorten):**
- Narrating what the code obviously does (`// increment counter`, `// handle error`).
- Commented-out dead code (`S125`).
- Polite AI excuses (`// simplified for now`, `// TODO: handle edge case later`, `// skipped because...`).

**`MUST KILL` Escalation (Delete + Fix Root Cause):**
- Correctness/safety suppressions: `@ts-ignore`, `@ts-expect-error`, `any` escape comments, bug-catching `eslint-disable`, `# type: ignore` hiding real mismatches.
- Internal confessions: `// IMPORTANT:`, `// do not remove`, `// fragile`, `// must stay in this order`.
- **Action:** Verify history via `/why`, then encode the invariant in types, tests, lint rules, or code structure (rename/refactor) so the comment becomes unnecessary.

---

## 2. Output Anti-Slop Filter (`unslop`)
Apply to all PR descriptions, `TASK-SPEC.md`, `REVIEW-LOG.md`, and user replies:
- **Short declarative sentences.** Lead with concrete impact, result, or failure.
- **Zero banned AI vocabulary:** `delve`, `crucial`, `pivotal`, `leverage`, `robust`, `comprehensive`, `seamless`, `streamline`, `tapestry`, `holistic`, `foster`, `underscore`, `showcase`, `realm`, `nuanced`, `game-changer`.
- **Zero abstract filler metaphors:** `substrate`, `flywheel`, `north star`, `paradigm shift`, `at its core`.
- **Zero structural tells:** No em-dashes (`—`) as filler, no `"not just X, but Y"` contrasts, no forced 3-item lists, no `"overall well-structured"` openers, no moralizing closers.
- **Label uncertainty explicitly:** Use `measured` | `inferred` | `guess` when claims aren't direct command outputs.
- **Concrete numbers/mechanisms:** Replace "significantly faster" with `median 420ms -> 85ms (5 runs)`.

---

## 3. Compact PR & Handoff Shape (`technical-writing` / `opening-a-pr`)
- **Commit / PR Title:** `type(scope): subject` naming the load-bearing symbol or behavior.
- **PR Body (<= 40 lines, ready not draft unless automation/WIP):**
  Ordered `##` sections (drop any empty section):
  1. `## Why`
  2. `## What changed`
  3. `## Scope` (and explicit Non-Goals if helpful)
  4. `## Tradeoffs`
  5. `## Blast Radius` (include load-bearing safety fact + proof rung)
  6. `## Verification` (exact commands + verbatim key output)
- Put bulky logs, full diff tables, or traces in files/comments linked from the body—never bloat the summary.
- Separate documentation modes (Diátaxis): never mix Tutorial, How-to, Reference, and Explanation in the same section.
