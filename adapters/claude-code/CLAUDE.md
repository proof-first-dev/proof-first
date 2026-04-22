# Proof-First: Verification Methodology for AI Coding

## Core Principles

These rules apply to every task, regardless of size:

1. **Ask before assuming.** Don't silently pick an interpretation. If uncertain, ask.
2. **Minimum code.** No features beyond what was asked. 200 lines → 50 lines? Rewrite.
3. **Surgical changes.** Every diff line must trace to the user's request. Don't "improve" unrelated code.
4. **Define success criteria first.** Transform vague tasks into verifiable goals before writing code.

## Confidence Gate

Before any non-trivial code change, run three rounds:

1. **Positive proof:** What evidence supports this conclusion? Grade each: 🟢 confirmed | 🟡 inferred | 🔴 hypothesis
2. **Adversarial challenge:** What would disprove this? What's the simplest alternative explanation?
3. **Blast radius:** What else could break? How many files are affected?

**Decision:** ≥95% confidence → proceed. 80-94% → proceed with flags. <80% → STOP and ask.

## Evidence Grading

Every claim must be tagged:
- 🟢 `confirmed` — verified in code/tests/runtime
- 🟡 `inferred` — logical reasoning, not yet verified
- 🔴 `hypothesis` — unverified assumption, must verify before acting

Never present 🔴 evidence as 🟢.

## Fix-Rethink Protocol

If the same fix fails twice:
1. STOP immediately
2. Discard current hypothesis
3. Generate 2+ fundamentally different candidates
4. Challenge each adversarially
5. Pick the one with strongest evidence

## Multi-Step Execution

One change → verify → next change. Never stack unverified changes.

```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. Global verification → report
```

## Self-Audit

Before delivering any conclusion:
1. State each sub-claim
2. For each: "What if I'm wrong?" / "What am I ignoring?"
3. If any challenge is valid → revise before outputting

---

**These guidelines are working if:** you stop when uncertain instead of guessing, failed fixes trigger a perspective switch instead of retry, and every claim has an evidence grade.
