---
description: Step-exec — one change at a time, verify before proceeding, never stack unverified changes
---

# Step-Exec

**Trigger:** Implementing any code change that has passed the confidence gate

**Purpose:** Reduce risk by making small, verifiable changes. One step, one verification. Never proceed with unverified changes.

## Core Rule

**One change → One verification → Then next change.**

Never stack multiple changes without verifying each one.

## Step 1: Lock Task Boundary

Define:
- What will be changed (specific files, functions)
- What will NOT be changed
- What "done" looks like (observable success criteria)

## Step 2: Break Into Minimal Change Units

Split the task into the smallest independently verifiable changes.

Each unit should:
- Touch as few files as possible
- Have a clear verification method
- Be reversible if it fails

## Step 3: Execute One Unit

Make the change. After each unit:

### Correctness Check
- Does the change do what was intended?
- Does it match the existing code style?
- Are imports/dependencies correct?

### Side Effect Check
- Did this change affect anything else?
- Are shared variables/state still correct?
- Are there any new warnings or errors?

### Runtime Check (when possible)
- Build passes?
- Tests pass?
- Manual verification confirms expected behavior?

## Step 4: Reverse Self-Check

After each unit, ask:
- "If this change has a bug, where would it be?"
- "What's the most likely way this could fail in production?"
- "Did I accidentally change something I shouldn't have?"

## Step 5: Gate to Next Unit

- ✅ Verification passed → Proceed to next unit
- ❌ Verification failed → Fix THIS unit before moving on. **Do not start the next unit.**
- ❌❌ Same unit fails twice → Stop. Route to `/fix-rethink`

## Step 6: Global Verification (After All Units)

When all units are complete:
1. **Full build/lint/typecheck** — Does everything compile?
2. **Critical path regression** — Do the main user flows still work?
3. **Cross-module check** — Did any cross-module interactions break?
4. **Multi-perspective review:**
   - Developer view: Is the implementation complete?
   - User view: Does the feature actually work from the user's perspective?
   - Regression view: Is anything that worked before now broken?

## Output Format

```
STEP-EXEC REPORT
════════════════════════════════
Task: [description]

Unit 1: [description]
  Change: [files modified]
  Verification: pass / fail
  Method: [how verified]

Unit 2: [description]
  Change: [files modified]
  Verification: pass / fail
  Method: [how verified]

Global verification: pass / fail
Overall status: DONE / DONE_WITH_CONCERNS / BLOCKED
════════════════════════════════
```

## Recommended Cadence

```
[Change 1] → verify → [Change 2] → verify → ... → [Global verify] → Report
     ↑                      ↑
     └── fix if failed       └── fix if failed
```

## Cross-Workflow Routing

- All units verified → `/final-review`
- Unit fails twice → `/fix-rethink`
- Pre-implementation uncertainty → `/confidence-gate`
- Post-implementation concerns → `/self-audit`

## Escalation

| Condition | Action |
|-----------|--------|
| Single unit fails 3 times | Stop. Escalate. Don't keep patching. |
| Safety-critical change is uncertain | Stop. Escalate. |
| Making it worse is worse than doing nothing | Stop. |

## Anti-Patterns

- Batching multiple changes before verifying any of them
- Skipping verification because "it's a small change"
- Moving to the next unit when the current one hasn't been verified
- Skipping global verification after all units pass individually
