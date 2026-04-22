---
description: Confidence gate — three-round verification before any code change. Blocks action below threshold.
---

# Confidence Gate

**Trigger:** Before implementing any non-trivial code change

**Purpose:** Ensure analysis accuracy meets a high confidence threshold before code is modified. Prevents confident-but-wrong fixes.

## Step 1: Lock Task Boundary

Before analysis, explicitly define:
- What is being changed
- What is NOT being changed
- What "success" looks like (observable criteria)
- Maximum scope (files, modules)

## Step 2: Completeness Check

Verify the proposed solution covers:
- [ ] Root cause identified with evidence
- [ ] Fix addresses root cause, not symptoms
- [ ] Impact scope estimated
- [ ] Rollback path exists if fix fails

## Step 3: Three-Round Confidence Check

### Round 1 — Positive Proof
For each conclusion, list supporting evidence:
- What code/test/runtime data confirms this?
- Grade each piece of evidence: 🟢 confirmed | 🟡 inferred | 🔴 hypothesis

### Round 2 — Adversarial Challenge
Actively try to disprove your own conclusion:
- If this conclusion is wrong, what would explain the symptoms instead?
- What evidence is missing that would make this airtight?
- Is there a simpler explanation?

### Round 3 — Blast Radius Review
- What adjacent code/features could break?
- What shared state or dependencies are touched?
- How many files are affected? (≤3 normal, 4-5 flag, >5 must confirm with user)

## Step 4: Evidence Grading

Classify every finding:

| Grade | Meaning | Example |
|-------|---------|---------|
| 🟢 `confirmed` | Verified by code reading, test output, or runtime | "Line 42 returns nil when input is empty — confirmed by reading the function" |
| 🟡 `inferred` | Logical deduction, not directly verified | "This likely fails under concurrent access based on the lack of synchronization" |
| 🔴 `hypothesis` | Untested assumption | "This might be related to the recent refactor" |

## Step 5: Confidence Judgment

Calculate overall confidence:
- All evidence is 🟢 and no adversarial challenges remain → **≥95%**
- Mostly 🟢 with some 🟡 → **80-94%**
- Any 🔴 remaining → **<80%**

### Decision rules:
- **≥95%** → Proceed to implementation
- **80-94%** → Proceed with explicit uncertainty flags; verify after implementation
- **<80%** → **STOP. Do not implement.** Ask for more information or run targeted tests first.

## Output Format

```
CONFIDENCE GATE
════════════════════════════════
Task:         [one-line description]
Confidence:   [X%]
Evidence:     [N]🟢 [N]🟡 [N]🔴
Decision:     PROCEED / PROCEED_WITH_FLAGS / BLOCKED
════════════════════════════════

Positive proof:
1. [evidence] — 🟢
2. [evidence] — 🟡

Adversarial challenges:
1. [challenge] — resolved / open

Blast radius:
- Files: [list]
- Risk: [low/medium/high]
```

## Cross-Workflow Routing

- Confidence ≥95% → `/step-exec` (start implementing)
- Confidence 80-94% → `/deep-analysis` (gather more evidence)
- Confidence <80% → STOP. Ask user for clarification or test plan
- After 2 failed attempts → `/fix-rethink`

## Anti-Patterns

- Saying "I'm fairly confident" without numeric grading
- Treating 🟡 inferred evidence as 🟢 confirmed
- Proceeding despite open adversarial challenges
- Inflating confidence to avoid asking the user
- Skipping blast radius check for "small" changes
