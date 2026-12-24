# Playbook 01: Front-Door Framing, Vocabulary & Throwaway Prototyping

**Load when:** Prompt is vague/ambiguous, touches unfamiliar domain concepts, affects money/data/formulas, or contains an open visual/UX/empirical fork.

---

## 1. The 5-Part Spec Contract (Clarify Missing Pieces Before Coding)
Ensure the brief establishes:
1. **Goal:** Observable outcome required.
2. **Binary Done Predicate:** Pass/fail criterion (never a duration or vague "better").
3. **Proof Artifact:** Concrete output proving completion (command output, DB query, screenshot, profile).
4. **Known Context:** Error logs, IDs, exact repro inputs.
5. **Real Constraints:** `repro first`, `read-only`, `zero behavior change`, `keep legacy edge cases`, etc.

*(Do NOT let an initial human guess about root cause bias the Investigator—treat user cause theories as hypotheses to falsify.)*

---

## 2. Pre-Flight Gate: `in-your-own-words`, Fog-of-War Interview & `GLOSSARY.md`
Mandatory before touching **data integrity, financial/billing/compensation formulas, SQL migrations, or irreversible flows**:
1. Restate the goal in **1 plain sentence** (never parrot the prompt).
2. List the **3 load-bearing assumptions** that would break the solution if wrong.
3. If any assumption is uncertain or conflicts with the codebase, surface it immediately before editing.

**Fog-of-War Interview (`/grill-me` mode):** When product rules, edge cases, or ownership boundaries are ambiguous (e.g., multi-tenant roles, cancellation/refund behavior, multi-day calculations), interview the user **1 targeted question at a time** (with a recommended default) until hidden decisions are resolved—never let parallel Dev agents silently guess business rules.

**Domain Dictionary (`GLOSSARY.md`):** On multi-module repos or parallel waves, check for (or create a compact) `GLOSSARY.md` defining core domain nouns (e.g., `Patient` vs `HN` vs `VN`, `Order` vs `Package`, `User` vs `Member`) so every sub-agent uses identical terminology across code, SQL, and UI.

---

## 3. Domain Upgrade: `reframe` (When Vocabulary Is Vague)
When the user describes a complex system or UX behavior in fuzzy everyday words:
1. Read the user's raw files/spec first.
2. Extract **8–12 ranked domain terms** (plain meaning + how it maps to their system + concrete agent-prompt unlock). *Never fabricate citations or unverified links.*
3. Map **2–3 neighboring analogies** (explicitly stating where the analogy holds AND where it breaks).
4. Surface **blind spots** the vague phrasing hid, then rewrite the spec using crisp technical vocabulary (`exponential easing`, `idempotency key`, `optimistic concurrency`, etc.).

---

## 4. Prompt Hardening: `sharpen` (Before Big / High-Leverage Runs)
When the user asks to sharpen a prompt or design a high-ambition ("10x") push:
1. Ask: *What would a top specialist in this domain add that is missing?*
2. Prefer **raw primary artifacts** (real logs, schemas, queries, traces) over pre-digested summaries.
3. Inject **proven specialist methods/tools** and an **external oracle** proving correctness.
4. Route empirically settleable options to a throwaway prototype; reserve only true product-taste choices for the human.

---

## 5. Throwaway Prototype (`prototype` — Settle Forks Empirically)
**Trigger:** Open UI/UX feel, layout, interaction, or API ergonomics fork with no codebase precedent (`exhaust-the-design-space`).
- **Explicit Rule Inversion:** Temporarily suspend Ponytail/TDD/production-quality rules inside an isolated scratch folder (`<scratch>/proto-<slug>/`). Zero unit tests, zero abstractions, minimal HTML/script.
- **Single-Switcher Comparison:** Put 2–3 genuinely distinct competing options behind **one live toggle/keypress** so the user or visual inspection compares them side-by-side in seconds.
- **Verify & Discard Code:** Verify the prototype runs cleanly (logs/screenshots), capture the **decision** into `TASK-SPEC.md` ADR, and **never copy throwaway prototype code straight into production**—hand the settled decision to `playbooks/03-feature-and-refactor.md`.
