---
description: Fix-rethink — forced perspective switch after 2 failed fix attempts
---

# Fix-Rethink

**Trigger:** The same problem has been "fixed" twice and is still not resolved

**Purpose:** Break fixation loops. Force a complete reset of the analysis approach. Prevent wasting time on a wrong hypothesis.

## Why This Exists

AI agents (and humans) have a cognitive bias: once they identify a "likely cause," they keep trying variations of the same fix. After 2 failures, the probability that the original hypothesis is correct drops dramatically. Continuing down the same path is almost always wrong.

## Step 1: Full Stop

**Stop all implementation immediately.** Do not attempt a third fix on the current hypothesis.

Acknowledge explicitly:
```
FIX-RETHINK TRIGGERED
════════════════════════════════
Attempt 1: [what was tried] → [why it failed]
Attempt 2: [what was tried] → [why it failed]
Original hypothesis: [what we thought the cause was]
Status: HYPOTHESIS LIKELY WRONG — switching approach
════════════════════════════════
```

## Step 2: Review What Was Assumed

List every assumption made during the previous analysis:
1. What was assumed about the root cause?
2. What was assumed about the code path?
3. What was assumed about the data/state?
4. Which assumptions were verified vs. just believed?

## Step 3: Generate Fresh Hypotheses

Propose at least **2 new candidate root causes** that are fundamentally different from the original:

For each candidate:
- Why it could be the cause (supporting evidence)
- Why it might NOT be the cause (counter-evidence)
- What test or check would confirm/eliminate it

**Rule:** At least one candidate must come from a completely different part of the system than the original hypothesis.

## Step 4: Adversarial Self-Challenge

For each new hypothesis, ask:
- "If I believe this, what am I ignoring?"
- "What's the simplest explanation I haven't considered?"
- "Am I biased by my previous analysis?"

## Step 5: Classify the Problem

Determine if this is:
- **Wrong location** — Root cause is in a different module/layer
- **Wrong level** — Root cause is in config/data/environment, not code
- **Wrong timing** — Race condition, async issue, initialization order
- **Wrong assumption** — We misunderstood the requirement or expected behavior
- **Compound issue** — Multiple bugs interacting

## Step 6: Output New Report

```
FIX-RETHINK REPORT
════════════════════════════════
Discarded hypothesis: [original cause]
Reason discarded: [why 2 attempts failed]

New hypothesis A: [description]
  Supporting evidence: [list]
  Counter-evidence: [list]
  Verification plan: [how to test]

New hypothesis B: [description]
  Supporting evidence: [list]
  Counter-evidence: [list]
  Verification plan: [how to test]

Problem classification: [type from Step 5]
Recommended next step: [specific action]
════════════════════════════════
```

## Cross-Workflow Routing

- New hypotheses ready → `/confidence-gate` (verify before implementing)
- Need deeper investigation → `/deep-analysis`
- New hypothesis passes confidence gate → `/step-exec`
- Third rethink triggered → **ESCALATE to user.** Do not continue autonomously.

## Anti-Patterns

- Trying a "slightly different" version of the same fix (that's attempt 3, not a rethink)
- Skipping the hypothesis generation step and jumping to code
- Generating new hypotheses that are just restatements of the original
- Not acknowledging the previous failures in the report
- Continuing past 3 rethinks without user input
