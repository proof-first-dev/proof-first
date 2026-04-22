---
description: Final review — pre-delivery multi-perspective verification checklist
---

# Final Review

**Trigger:** All changes are complete, ready to deliver to user

**Purpose:** Prove that the work is actually done — not just that it compiles.

## Step 1: Change List Audit

- List every modification made
- Confirm each change is saved and committed
- Check for forgotten/missed items

## Step 2: Functionality Verification

For every modified feature:
- Main path works
- Edge cases handled
- Error paths have fallbacks

Verification priority: automated tests > runtime check > code review (mark 🟡)

## Step 3: Regression Check

For potentially affected features:
- Adjacent modules still work
- Shared state not polluted
- Build/lint/typecheck pass

## Step 4: Multi-Perspective Review

- **Implementer:** Is the code change complete and correct?
- **User:** Can the user actually see/use the result?
- **Tester:** Is test coverage sufficient? Any missed paths?
- **Regression:** What's most likely to break from this change?

## Step 5: Self-Challenge

- What's the most likely thing I missed?
- If there's one place this will fail, where is it?
- Did I treat any inference as confirmation?
- Am I rushing because this took a long time?

## Step 6: Debug Report (for bug fixes)

```
DEBUG REPORT
════════════════════════════════
Symptom:         [what the user observed]
Root cause:      [one sentence]
Fix:             [what was changed, file:line]
Evidence:        [test output, screenshots, runtime data]
Regression test: [test location or manual repro steps]
Blast radius:    [N files, scope description]
Status:          DONE / DONE_WITH_CONCERNS / BLOCKED
Concerns:        [if any]
════════════════════════════════
```

## Cross-Workflow Routing

- Found new issue → `/step-exec`
- Failed twice → `/fix-rethink`
- Need deeper investigation → `/deep-analysis`

## Anti-Patterns

- Saying "done" without per-item verification
- Skipping regression check
- Only doing code review without runtime verification
- Rushing the final review because the task took too long
