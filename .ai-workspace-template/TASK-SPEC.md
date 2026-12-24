# Task Specification & Scope Fence (Spec Planner Artifact)

## 1. Goal (`in your own words`), 3 Key Assumptions & Root Cause
- **Goal (`in your own words`):**
- **Key Assumption 1:**
- **Key Assumption 2:**
- **Key Assumption 3:**
- **Current vs. Desired Behavior:**
- **Root Cause & Historical Intent (`/why`):**

## 2. Data Shape, 2-Shape Architecture Comparison & ADR
- **Core Data Shape & Single State Owner:**
- **Shape A (Chosen):**
- **Shape B (Rejected):**
- **ADR-001 (Context / Decision / Consequences):**

## 3. 4-Item Throughput Checkpoint
*(Write `n/a: <reason>` only for trivial 1-file fixes)*
1. **Blocking steps (Wave 1):**
2. **Independent parallel streams (disjoint files):**
3. **Shared mutable state (split-first plan):**
4. **Smallest viable decomposition:**

## 4. Target Scope, Blast Radius & Load-Bearing Safety Fact
- **Primary files to modify:**
- **Sibling sites / external consumers:**
- **Subtle breakage vectors (beyond grep):**
- **Single Load-Bearing Safety Fact & Required Proof Rung (4–5):**

## 5. Scope Fence (Non-Goals)
*(Explicitly OUT OF SCOPE. QA Gate rejects any task violating these.)*
- Non-Goal 1:
- Non-Goal 2:
- Non-Goal 3:

## 6. Architectural Invariants & Verification Contract
- **Platform Matrix (every touched runtime must build & verify):** `Web | API | DB/SQL | Mobile/Native`
- **Diff Size Cap:** `<= 500` changed LOC per task/PR (state explicit exemption only for generated/migration files)
- **API / DB / Wire Invariants:**
- **Unit / Behavioral Check:**
- **Live-Surface Proof (CLI / API / UI / DB, or `n/a` reason):**
- **Perf / Regression Guard (baseline + fail threshold, or `n/a`):**
