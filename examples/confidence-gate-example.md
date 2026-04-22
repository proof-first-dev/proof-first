# Example: Confidence Gate in Action

## Scenario

User reports: "The export function sometimes produces empty files."

### ❌ Without Confidence Gate

```
AI: "The issue is that the file handle isn't being flushed before closing.
     I'll add a flush() call before close()."

*Makes the change. Bug still occurs 30% of the time.*

AI: "Let me also add a small delay before flush..."

*Makes the change. Bug still occurs 10% of the time.*

AI: "Maybe we need to increase the buffer size..."

*Three attempts, none addressing the real cause.*
```

### ✅ With Confidence Gate

```
CONFIDENCE GATE
════════════════════════════════
Task:       Fix empty export files
Confidence: 72%
Evidence:   1🟢 2🟡 1🔴
Decision:   BLOCKED — need more evidence
════════════════════════════════

Positive proof:
1. Export uses FileManager.write() — 🟢 confirmed in code
2. "Sometimes" suggests timing/concurrency — 🟡 inferred
3. File handle management looks correct — 🟡 inferred

Adversarial challenges:
1. OPEN: Is the data actually empty before write, or does write fail silently?
2. OPEN: Does "sometimes" correlate with file size, network state, or concurrent access?

Blast radius:
- Files: ExportService.swift, FileManager+Extensions.swift
- Risk: medium (export touches file system)

DECISION: Cannot proceed. Need to add logging to determine
whether data is empty pre-write or write itself fails.
```

*After adding logging, discovers the real cause: an async data fetch
sometimes returns before data is ready. The fix is a proper await,
not a flush/delay hack.*

## What Changed

| Aspect | Without Gate | With Gate |
|--------|-------------|-----------|
| Attempts to fix | 3 (all wrong) | 1 (correct) |
| Time wasted | ~45 min | 0 min |
| Root cause found | No | Yes |
| Key mechanism | 🔒 Blocked at 72% confidence, forced investigation |
