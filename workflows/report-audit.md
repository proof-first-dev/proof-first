---
description: Report-audit — verify accuracy of generated reports against actual code and data
---

# Report-Audit

**Trigger:** Before presenting any generated report, analysis, or documentation to the user

**Purpose:** Ensure reports reflect reality. Every claim in the report must have a code/data source.

## Step 1: List All Claims

Extract every factual claim from the report.

## Step 2: Verify Each Claim

For each claim, find the source:
- 🟢 Verified in code/data/test output
- 🟡 Inferred from code structure (needs confirmation)
- 🔴 Unverified — remove or flag

## Step 3: Check for Omissions

- Did the report miss any important findings?
- Are there relevant files/modules not covered?
- Is the scope clear?

## Step 4: Final Report

```
REPORT AUDIT
════════════════════════════════
Claims checked: N
  🟢 Verified: N
  🟡 Needs confirmation: N
  🔴 Unverified (removed/flagged): N

Omissions found: [list or "none"]
Report quality: HIGH / MEDIUM / NEEDS_REVISION
════════════════════════════════
```

## Anti-Patterns

- Publishing reports without claim verification
- Treating code-reading as equivalent to runtime verification
- Omitting "needs confirmation" flags to look more complete
