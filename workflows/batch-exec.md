---
description: Batch-exec — multi-task execution with per-task verification and global regression check
---

# Batch-Exec

**Trigger:** User provides a list of multiple independent tasks or changes

**Purpose:** Execute multiple tasks safely with per-task verification and a final global check.

## Step 1: Normalize Task List

- Deduplicate
- Prioritize (by risk or dependency)
- Mark dependencies between tasks
- Flag high-risk items

## Step 2: Execute Sequentially

One task at a time. Each follows `/step-exec` rules. Current task must pass verification before starting the next.

## Step 3: Per-Task Verification

After each task:
1. Functionality correct?
2. Side effects?
3. Adjacent features still work?
4. Reverse self-check: "If this is wrong, where would it fail?"

## Step 4: Failure Handling

- Task fails twice → Route to `/fix-rethink`
- Task blocked → Mark as BLOCKED, continue with independent tasks
- >30% of tasks blocked → Pause everything, reassess approach

## Step 5: Global Verification

After all tasks:
1. Full build/lint/typecheck
2. Critical path regression
3. Cross-task interaction check (do combined changes cause issues?)

## Output Format

```
BATCH REPORT
════════════════════════════════
Total: N tasks
Passed: X | Failed: Y | Blocked: Z

Per-task:
  #1 [task] — pass/fail
  #2 [task] — pass/fail

Global verification: pass/fail
Deliverable: yes/no
════════════════════════════════
```

## Cross-Workflow Routing

- Task fails twice → `/fix-rethink`
- All complete → `/final-review`
- Pre-task uncertainty → `/confidence-gate`
