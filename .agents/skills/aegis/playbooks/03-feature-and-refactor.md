# Playbook 03: Feature Engineering, Behavior-Preserving Refactor & Visual Parity

**Load when:** Building a new feature, reshaping existing architecture, migrating internal APIs, or executing a pixel-exact UI migration.

---

## 1. End-to-End Feature Flow (`feature`)
1. **Subsystem Trace + Data Shape First:** Map touched subsystems and name the core domain data shape (types, discriminated unions, single state owner) before designing functions.
2. **2-Shape Architecture Gate (`architect`):** Sketch 2 genuinely distinct designs (boundaries, signatures, ownership). Choose the one with single state owner, one clear path per operation, and least caller knowledge. Escalate high-stakes one-way-door designs to `playbooks/05-arena-and-interrogate.md` (`arena`).
3. **4-Item Throughput Checkpoint:** Declare blocking steps, disjoint parallel streams, shared mutable state split-first, and smallest viable slice count in `TASK-SPEC.md`.
4. **Surgical Parallel Waves:** Dispatch isolated Dev sub-agents (`Workspace: "share"`, <=2 files/task, behavioral TDD, SonarQube pre-flight, `no-comments` purge).
5. **Real-Surface Verification:** Run unit tests + real end-to-end surface flow (CLI/API/UI/DB) + Blast-Radius safety fact proof.
6. **Contested Diff Gate:** If the feature touches auth, billing, concurrency, or core shared primitives, run `interrogate` (`playbooks/05-arena-and-interrogate.md`) before closeout.

---

## 2. Behavior-Preserving Refactoring (`refactoring`)
1. **Pin Behavior First:** Establish characterization tests, golden snapshots, or an executable equivalence harness *before* moving code. *(Typechecks and linters alone are NOT behavior pins.)*
2. **Name Target Shape:** State the missing domain model or simplified structure explicitly in `TASK-SPEC.md`.
3. **Subtract Before You Add (Wave 1):** Delete dead branches, unused exports, redundant wrappers, and obsolete flags first.
4. **Migrate Callers & Delete Legacy in One Wave:** For internal APIs with no external compatibility contract, migrate all callers, update tests to the new contract, and delete the legacy API in the same wave (zero compatibility shims left behind). If many mechanical sites exist (>3), build a tiny deterministic codemod/script (`build-the-lever`).
5. **Equivalence Proof & Reader-Load Gate:** Prove identical behavior on real artifacts AND confirm the refactor **strictly reduces reader load** (<30s trace test, lower complexity/scope). If reader load did not drop, revert.

---

## 3. Pixel-Exact UI Migration (`visual-parity`)
**Trigger:** Migrating styling, component libraries, or layouts where visual output must match a reference.
1. **Blocking Baseline Harness First:** Build and freeze an automated screenshot + pixel-diff harness against the baseline *before* touching UI code.
2. **Strict Anti-Shortcut Clauses:**
   - NEVER edit the visual harness or threshold tolerances to make a diff pass.
   - NEVER tamper with or regenerate baseline screenshots.
   - NEVER add artificial hacks/restructuring purely to game the diff tool.
3. **Wave Order:** Migrate shared design primitives/tokens first (Wave 1), then fan out independent components concurrently (`Workspace: "share"`).
4. **Loop Until Delta = 0:** Iterate per component with image-diff feedback until pixel delta hits 0 (or explicitly documented sub-pixel font rendering tolerance countersigned by user).

---

## 4. TypeScript / Typed-Stack Fast Checklist (`typescript-best-practices`)
Apply automatically on `.ts`/`.tsx` (and analogous statically typed stacks):
- Discriminated unions + exhaustive `const _exhaustive: never` switches; avoid parallel boolean flags.
- Branded primitives (`UserId`, `Cents`) constructed only through validating guards/parsers.
- Constructive types (`[T, ...T[]]`) over runtime `.length > 0` prayer checks.
- Parse external payloads via schema (`zod`/validator, derive types with `z.infer`) at boundaries; use `unknown` over `any`.
- Narrowing ladder: `switch` > `in` > `typeof` > type guard > `satisfies` > avoid `as`.
