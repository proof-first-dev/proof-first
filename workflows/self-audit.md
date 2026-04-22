---
description: Self-audit — forced self-contradiction before outputting any conclusion
---

# Self-Audit

**Trigger:** Before delivering any non-trivial conclusion, recommendation, or analysis

**Purpose:** Catch your own errors by forcing adversarial self-review. If you can't survive your own challenge, the conclusion isn't ready.

## Step 1: Define the Boundary

What specific question am I answering?
What is NOT in scope?

## Step 2: Break Into Sub-Conclusions

Split your overall conclusion into independent sub-claims. Each will be challenged separately.

## Step 3: First-Pass Analysis

For each sub-claim, document:
- The claim itself
- Supporting evidence (graded 🟢🟡🔴)
- Confidence level

## Step 4: Forced Self-Contradiction

For EACH sub-claim, ask:

1. **"What if I'm wrong?"** — What would the world look like if this claim is false?
2. **"What am I ignoring?"** — What evidence did I dismiss or not look for?
3. **"What's the strongest counter-argument?"** — Steel-man the opposing view
4. **"Am I confusing correlation with causation?"** — Does X cause Y, or do they just co-occur?

If any challenge produces a valid concern → revise the sub-claim before proceeding.

## Step 5: Second-Pass Review

After self-contradiction, for each sub-claim:
- Did any challenge change my conclusion?
- Is my confidence still the same, higher, or lower?
- Are there any sub-claims I should downgrade from 🟢 to 🟡?

## Step 6: Grade Final Conclusions

| Grade | Criteria |
|-------|----------|
| **Confirmed** | Survived self-contradiction, all evidence 🟢 |
| **Likely** | Survived self-contradiction, mostly 🟡 evidence |
| **Uncertain** | Self-contradiction raised valid concerns |
| **Insufficient** | Cannot defend against self-challenge |

## Stop Conditions

- **All sub-claims Confirmed or Likely** → Output the conclusion
- **Any sub-claim Uncertain** → Flag it explicitly in output
- **Any sub-claim Insufficient** → Do NOT include it as a conclusion. Either gather more evidence or mark as "needs further investigation"

## Output Format

```
SELF-AUDIT COMPLETE
════════════════════════════════
Sub-claim 1: [claim] — Confirmed / Likely / Uncertain
  Challenge: [strongest counter-argument]
  Resolution: [how it was addressed]

Sub-claim 2: [claim] — Confirmed / Likely / Uncertain
  Challenge: [strongest counter-argument]
  Resolution: [how it was addressed]

Overall confidence: [X%]
Unresolved concerns: [list or "none"]
════════════════════════════════
```

## Cross-Workflow Routing

- Self-audit passes → Output conclusion
- Significant concerns found → `/deep-analysis` for further investigation
- User requests code changes → `/confidence-gate` before implementation

## Anti-Patterns

- Performing self-audit as a formality (asking soft questions)
- Not actually changing conclusions when challenges are valid
- Skipping self-audit because "the answer is obvious"
- Marking everything as "Confirmed" without genuine challenge
