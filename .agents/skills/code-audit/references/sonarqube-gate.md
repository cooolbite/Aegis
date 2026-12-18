# SonarQube Quality Gate (Sonar Way) Pre-Flight Rules

Use this reference to catch issues that would fail a **SonarQube Quality Gate (Sonar Way — Clean as You Code)** before code is pushed. Cite `path/to/file.ext:LINE` and Sonar rule ID (`S####`) where applicable.

## 1. Sonar Way Quality Gate Conditions (New Code)

A PR / new-code slice fails the default **Sonar Way** Quality Gate if **any** of these fail:

| Metric (New Code) | Gate Threshold | How to Verify |
|---|---|---|
| **New Issues** (Security / Reliability / Maintainability) | `0` Blocker / Critical / Major (or `0` New Issues under Clean Code) | Source hunt (§2–§4) + local analyzer (§6) |
| **Security Hotspots Reviewed** | `100%` (`0` unreviewed hotspots) | Flag & remediate or justify every hotspot in §4 |
| **Coverage on New Code** | `>= 80%` (lines + branches on executable new code) | Run stack coverage command in §6; never estimate by eye |
| **Duplicated Lines on New Code** | `<= 3.0%` | Check for copy-pasted blocks (`>= 10` lines / repeated token sequences); extract shared helpers |

---

## 2. Reliability Rules (Bugs — High Gate-Failure Rate)

Check every changed file and its callers for these top Sonar Way reliability rules:

- **Async / Promise flaws (`S6544`, `S4123`, `S7059`):** Floating/unawaited promises, `async` function passed where `void` callback is expected, `await` on non-thenables, missing `return await` inside `try/catch` (errors bypass `catch`).
- **Null / Undefined & Collection Safety (`S2259`, `S3699`, `S2583`):** Dereferencing nullable values without guards, using return value of `void` function, always-true/always-false conditions, `typeof x === "null"`, comparing against `NaN` (`x === NaN` instead of `Number.isNaN(x)`).
- **Equality & Operator Traps (`S1440`, `S1226`, `S1656`, `S1764`, `S2757`, `S2871`):** Loose equality (`==`/`!=` in JS/TS), self-assignment (`x = x`), identical expressions on both sides of binary operator (`a === a`, `a && a`), assignment inside `if`/`while` condition (`S1121`), no-space unary minus after `=` (`x=-y` → `x = -y`, `S2757`), and `Array.prototype.sort()` without a comparator (`S2871` — when preserving UTF-16 order for hashes, write a top-level comparator with `if` instead of a nested ternary).
- **Control-Flow & Loop Bugs (`S1751`, `S1763`, `S2189`, `S1994`, `S2681`):** Loops executing at most once (unconditional `break`/`return`), unreachable code after `return`/`throw`/`break`, infinite loops without exit condition, mutating loop counter inside body or wrong direction, and **braceless `if`/`else` followed by another statement on the same line** (`if (cond) return; next();` → `if (cond) { return; } next();`, `S2681`).
- **Resource & Handle Leaks (`S2095`, `S2930`):** Unclosed streams, file descriptors, DB connections, HTTP response bodies, or `IDisposable` objects missing `using`/`try-with-resources`/`with`/`.finally()`.
- **Regex & Format Bugs (`S5856`, `S5842`, `S2631`, `S6324`):** Invalid regex syntax, empty-string-matching loops, unescaped regex metacharacters, format string placeholder mismatches, and **control characters (`\x00`) inside regex literals** (`S6324` — use `codePointAt(0) === 0` / character iteration instead).
- **Exception Handling Bugs (`S1163`, `S1143`, `S3984`):** `return`/`throw` inside `finally` (swallows original exception), instantiating an `Error`/`Exception` without throwing it.

---

## 3. Maintainability Rules (Code Smells — Top Sonar Way Triggers)

- **Cognitive Complexity (`S3776` — Threshold: `<= 15` per function/method):**
  - Every nested `if`, `else if`, `for`, `while`, `switch`, `catch`, ternary, or mixed boolean operator sequence (`a && b || c`) increments complexity (+1 per nesting level).
  - **CRITICAL (SonarJS/TS):** Nested helper functions and inline callbacks defined *inside* a function/component **still add their complexity (+1 nesting penalty) to the outer function**. Always extract helpers and subcomponents to **module/top level** (never just move code into an inner function).
  - **Fix:** Use early returns (guard clauses), extract top-level cohesive helpers/subcomponents, or replace deep `switch`/`if-else` chains with lookup maps.
- **Deep Nesting (`S134`):** Control flow nested deeper than 3–4 levels.
- **Too Many Parameters (`S107` — Threshold: `<= 7`):** Functions/constructors with `> 7` parameters → group related parameters into a typed options/DTO object.
- **Nested Ternaries & Nested Template Literals (`S3358`, `S4624`):** Extract into `if/else`, lookup maps, or small top-level helpers (including inside JSX props and `.sort()` comparators).
- **Dead Code & Unused Symbols (`S1481`, `S1854`, `S1128`, `S1172`, `S1144`, `S125`):**
  - Unused local variables, dead stores (value written then overwritten/never read), unused imports, unused parameters (prefix with `_` only where language/rule allows), unused private methods, and **commented-out code blocks** (`S125`).
- **Empty Blocks & Swallowed Exceptions (`S108`, `S2486`, `S1186`):** Empty `if`/`catch`/`finally` blocks or functions without an explanatory comment or deliberate handling.
- **Identical / Redundant Branches (`S1871`, `S3923`, `S1066`, `S1125`):** Two `if`/`else`/`case` branches with identical bodies, all branches returning the same value, collapsible nested `if (a) { if (b) ... }`, redundant boolean literals (`if (flag === true)` or `return cond ? true : false`).
- **Duplication & Magic Constants (`S1192`, `S109`):** Same string literal repeated `>= 3` times in a file → extract a named constant; avoid unexplained magic numbers in business logic.
- **Type, React & Modern Idiom Smells (TS/JS `S3735`, `S6478`, `S6479`, `S6582`, `S6606`, `S4325`, `S6594`, `S7764`; Python `S1192`, `S5754`; C# `S1135`, `S2971`, `S6602`):**
  - Prefer optional chaining (`?.`), nullish coalescing (`??`), default parameters (`fn(x = 'a')` instead of `const v = x || 'a'`), and `globalThis` over `window` (`S7764`).
  - Avoid the `void` operator (`S3735`, especially on callbacks that may already return `void`), avoid object literals as default parameter values (`S6478` — use `param?: T` + `param ?? { ... }`), and avoid redundant type assertions/casts.
  - **React `key` (`S6479`):** Never use array `index` in JSX `key` — **including** template literals referencing `index` (`key={`item-${i}`}` still fails). Use stable IDs/composite keys, or for 1..N sequences generate values first (`Array.from({ length: n }, (_, i) => i + 1).map(num => <option key={num} ...>)`).
- **React Accessibility Rules (`S1082`, `S6819`, `S6847`, `S6848`, `S6853` — Reliability & Maintainability):**
  - Clickable non-interactive elements require a keyboard listener (`S1082`); never put `tabIndex` on non-interactive elements (`<li>`, `role="group"`).
  - Associate `<label>` with a control (`htmlFor` or wrapping input, `S6853`); use `<span id=...>` + `aria-labelledby` for non-input groups (`radiogroup`).
  - Prefer native semantic elements over ARIA roles (`S6819`: `<fieldset>`, `<progress>`, `role="toolbar"` instead of `role="group"`/`role="progressbar"` on `<div>`).
  - Avoid `onClick`/`onKeyDown`/`onDrop` on static `<div>`/`<span>` (`S6847`/`S6848`): use `<button>`/`<a>`, `role="presentation"` on modal/sidebar backdrops, or add an explicit `// NOSONAR: <reason>` on the opening tag **only** when no native HTML equivalent exists (e.g., drag-and-drop dropzone wrapping `<input type="file">`, custom canvas drag/resize overlay).

---

## 4. Security Vulnerabilities & Security Hotspots (`0%` Unreviewed Required)

Every occurrence below in new/modified code triggers a **SonarQube Vulnerability or Security Hotspot** that blocks the Quality Gate until fixed or explicitly reviewed:

| Category | Sonar Rule IDs | What Triggers the Gate | Scoped Fix |
|---|---|---|---|
| **Hardcoded Secrets / IPs** | `S2068`, `S6418`, `S1313` | Passwords, API keys, tokens, JWT secrets, or hardcoded IP addresses in source/tests | Move to env vars / secret manager; use placeholders in docs/mocks |
| **Weak Cryptography & RNG** | `S4790`, `S5547`, `S2245`, `S5542` | `MD5`/`SHA-1` for passwords/signatures, `DES`/`RC4`/ECB mode, `Math.random()`/`random.random()` for tokens/IDs/OTPs | Use `SHA-256+`/`Argon2`/`bcrypt`, AES-GCM, `crypto.randomBytes`/`secrets`/`RandomNumberGenerator` |
| **Injection Sinks** | `S3649`, `S2076`, `S2083`, `S5131`, `S5144`, `S1523` | Unparameterized SQL, shell command interpolation, unsanitized file paths, raw HTML/XSS (`dangerouslySetInnerHTML`, `innerHTML`), SSRF, `eval`/`new Function` | Parameterized queries, `execFile` with arg arrays, canonical path allowlist, strict sanitization/encoding |
| **Regex DoS (ReDoS)** | `S5852`, `S5843` | Nested quantifiers (`(a+)+`), overlapping alternations on untrusted input | Rewrite linear-time regex or use string parsing / length cap |
| **Transport & TLS** | `S5332`, `S4830`, `S5527` | Clear-text `http://` (non-localhost), `rejectUnauthorized: false`, `verify=False`, custom bypass `ServerCertificateCustomValidationCallback` | Enforce HTTPS/TLS 1.2+ with default certificate & hostname verification |
| **Web / Cookie / CORS** | `S5122`, `S2092`, `S3330`, `S4502`, `S5739` | `Access-Control-Allow-Origin: *` (especially with credentials), cookies without `Secure` + `HttpOnly` + `SameSite`, disabled CSRF | Explicit origin allowlist, `Secure; HttpOnly; SameSite=Lax/Strict`, CSRF tokens |
| **Debug / File Permissions** | `S4507`, `S2612`, `S5445` | `DEBUG=True` / dev exception pages in prod, `chmod 777`/`0o777`, insecure temp file creation | Disable debug in prod, least-privilege file modes (`0o600`), atomic temp APIs |

*(Deepen complex auth, multi-tenant, and business-logic vulnerabilities with [vuln-patterns.md](vuln-patterns.md).)*

---

## 5. Duplication & Test Coverage Guardrails

- **Duplication (`<= 3%`):**
  - Never copy-paste validation, mapping, DTO conversion, or error-handling blocks across handlers/components/services.
  - Note: Test files are often excluded from Sonar duplication, but production files (`src/`, `app/`, `Services/`, `Controllers/`) are strictly measured.
- **Coverage (`>= 80%` on New Code):**
  - Every new branch (`if`/`else`, `switch` case, error handler, guard clause) must have at least one unit test exercising both outcomes.
  - Avoid untestable dead branches or defensive code that cannot be reached.

---

## 6. Local Pre-Flight Commands (Run Before Pushing to SonarQube)

Run whichever tools are already installed in the project (never install global packages without permission; note missing tools and continue):

- **TypeScript / JavaScript:**
  - Lint + Sonar rules (if installed): `npx eslint .` *(projects with `eslint-plugin-sonarjs` catch `S3776`, `S1871`, `S1192`, etc. locally)*
  - Typecheck: `npx tsc --noEmit`
  - Coverage: `npx vitest run --coverage` or `npx jest --coverage`
- **Python:**
  - Lint + complexity + security: `ruff check .` *(or `ruff check --select E,F,B,S,C90,SIM,UP .`)*
  - Coverage: `pytest --cov=src --cov-branch --cov-report=term-missing`
- **C# / .NET:**
  - Build + Roslyn / SonarAnalyzer (if referenced): `dotnet build --no-restore /warnaserror`
  - Coverage: `dotnet test --collect:"XPlat Code Coverage"`
- **Go:** `go vet ./...`, `golangci-lint run`, `go test -cover ./...`
- **Java:** `mvn test jacoco:report` or `gradle test jacocoTestReport`

---

## 7. Triage Alignment

- Apply the same `code-audit` discipline: cite `file:line` and rule ID (e.g. `src/auth.ts:42 [S2245]`).
- Label findings that would fail **Sonar Way** as **`Quality Gate Blocker`** (`confirmed` + calibrated severity).
- If coverage or duplication could not be measured because no test/coverage runner is configured, record it under **Needs Validation** (no severity) with the exact command to run.
