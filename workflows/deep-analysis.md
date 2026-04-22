---
description: Deep analysis — multi-hypothesis root cause analysis with evidence grading and adversarial verification
---

# Deep Analysis

**Trigger:** Complex bugs, design decisions, or any problem requiring more than a surface-level look

**Purpose:** Find the real root cause through structured multi-hypothesis analysis, not the first plausible explanation.

## Step 1: Problem Classification

| Level | Criteria | Process |
|-------|----------|---------|
| Simple | Single file, obvious cause, low risk | 2 rounds of verification, 90% confidence threshold |
| Complex | Multi-file, unclear cause, or high risk | 3+ rounds of verification, 95% confidence threshold |

## Step 2: Problem Clarification

Before any analysis, define:
- **Symptom:** What exactly is happening?
- **Expected:** What should happen instead?
- **Reproduction:** How to trigger it? (steps, data, environment)
- **Scope:** Which users/features/paths are affected?
- **Frequency:** Always, sometimes, or rare?

If any of these are unclear → ask before proceeding.

## Step 3: Multi-Hypothesis Analysis

Generate **at least 2-3 candidate root causes**. For each:

```
Hypothesis [N]: [description]
├── Supporting evidence: [what makes this likely]
├── Counter-evidence: [what makes this unlikely]
├── Verification method: [how to confirm or eliminate]
└── Priority: [high/medium/low]
```

**Rule:** Do not fixate on the first hypothesis. Force yourself to find alternatives.

## Step 4: Full-Path Tracing

Trace the complete execution path from user action to observable result:

```
User Action → UI Layer → State Management → Business Logic
→ Data Access → External Dependencies → Output/Render
```

At each layer, check:
- Does the data flow correctly?
- Are there unexpected transformations?
- Are there race conditions or timing issues?
- What are the branch conditions?

## Step 5: Multi-Round Verification

### Round 1 — Positive Verification
For the top hypothesis, gather supporting evidence from code reading, logs, tests.

### Round 2 — Adversarial Verification
Actively try to disprove it:
- "If this ISN'T the cause, what else explains the symptom?"
- "If I fix this but the problem persists, what did I miss?"

### Round 3 — Cross-Verification
Check from different angles:
- Timeline: When did this start? What changed?
- Boundaries: Does it happen with different inputs/data?
- Regression: Did this work before? What changed?
- Platform: Is this environment-specific?

## Step 6: Evidence Grading

Every finding must be graded:
- 🟢 `confirmed` — directly verified in code/test/runtime
- 🟡 `inferred` — logical deduction, needs verification
- 🔴 `hypothesis` — unverified assumption

**Gate:** If majority evidence is 🔴, do NOT proceed to fix. Gather more evidence.

## Step 7: Scope Lock

Before implementing any fix:
- List exact files to modify
- List files that must NOT be modified
- Estimate blast radius (≤3 files normal, >5 requires confirmation)

## Output Format

```
DEEP ANALYSIS REPORT
════════════════════════════════
Problem:     [one-line summary]
Level:       Simple / Complex
Confidence:  [X%]

Candidates:
  #1 [hypothesis] — [CONFIRMED / ELIMINATED / OPEN]
  #2 [hypothesis] — [CONFIRMED / ELIMINATED / OPEN]

Root cause:  [confirmed cause with evidence]
Evidence:    [N]🟢 [N]🟡 [N]🔴

Fix scope:   [files to change]
Blast radius: [affected areas]
════════════════════════════════
```

## Cross-Workflow Routing

- Root cause confirmed with ≥95% confidence → `/confidence-gate` → `/step-exec`
- Confidence 80-94% → Continue analysis or run targeted tests
- Multiple valid hypotheses → Prioritize and verify sequentially
- Fix failed twice → `/fix-rethink`

## Anti-Patterns

- Jumping to the first plausible cause without considering alternatives
- Treating inferred evidence as confirmed
- Skipping adversarial verification because "it's obviously X"
- Fixing symptoms instead of root causes
- Analyzing only the crash point without tracing the full path
