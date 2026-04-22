# Example: Fix-Rethink in Action

## Scenario

User reports: "Search results are sometimes duplicated."

### ❌ Without Fix-Rethink

```
Attempt 1: "Must be the database query. Added DISTINCT."
           → Duplicates still appear.

Attempt 2: "Maybe it's the result mapping. Added dedup in the mapper."
           → Duplicates still appear.

Attempt 3: "Let me try adding a Set to filter duplicates in the view layer."
           → Duplicates gone! But now results are in wrong order.

Attempt 4: "I'll add sorting after dedup."
           → Works, but performance is worse and the real bug is still there.
```

*Four band-aids stacked on top of each other. Root cause never found.*

### ✅ With Fix-Rethink

```
Attempt 1: "Added DISTINCT to query." → Duplicates still appear.
Attempt 2: "Added dedup in mapper." → Duplicates still appear.

FIX-RETHINK TRIGGERED
════════════════════════════════
Attempt 1: DISTINCT on query → failed (duplicates persist)
Attempt 2: Dedup in mapper → failed (duplicates persist)
Original hypothesis: Data duplication in query/mapping layer
Status: HYPOTHESIS LIKELY WRONG — switching approach
════════════════════════════════

Assumptions reviewed:
1. ❌ Assumed duplicates come from the database → NOT VERIFIED
2. ❌ Assumed single query path → NOT VERIFIED
3. 🟡 Assumed "sometimes" is random → could be trigger-specific

New hypotheses:
  A: Search is triggered TWICE (UI event fires twice)
     → Supporting: "sometimes" could mean "on fast typing"
     → Verify: add logging to search trigger

  B: Pagination appends instead of replaces on certain transitions
     → Supporting: would explain "sometimes" on page navigation
     → Verify: check pagination state reset logic

Problem classification: WRONG LOCATION (not data layer, likely UI layer)

Verification: Added trigger logging → confirmed hypothesis A.
Search fires twice on debounce edge case. One-line fix in debounce logic.
```

## What Changed

| Aspect | Without Rethink | With Rethink |
|--------|----------------|--------------|
| Attempts | 4 (all wrong direction) | 3 (2 wrong + 1 correct after rethink) |
| Code quality | 4 stacked band-aids | 1 clean fix |
| Root cause | Never found | Found |
| Key mechanism | 🔄 Forced to abandon hypothesis after 2 failures |
