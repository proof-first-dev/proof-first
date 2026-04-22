---
description: Behavioral floor — 4 non-negotiable rules for every AI coding interaction
---

# Coding Baseline

**These 4 rules apply to every task, regardless of size or complexity.**

## 1. Ask Before Assuming

Don't silently pick an interpretation. If uncertain, ask. If multiple approaches exist, list them and let the user choose. If a simpler way exists, say so.

If you start coding without understanding the requirement → you will rewrite.

## 2. Minimum Code That Solves the Problem

No features beyond what was asked. No abstractions for single-use code. No error handling for impossible scenarios.

If 200 lines could be 50 → rewrite. Ask yourself: "Would a senior engineer call this overengineered?"

## 3. Only Change What You Must

Don't "improve" unrelated code, comments, or formatting. Don't refactor what isn't broken. Match existing style.

Notice unrelated dead code → mention it, don't delete it. Every line in your diff must trace back to the user's request.

## 4. Define Success Criteria Before Writing Code

Transform vague tasks into verifiable goals. For multi-step tasks, state a plan:

```
1. [Step] → verify: [how to check]
2. [Step] → verify: [how to check]
```

Strong criteria let you loop independently. Weak criteria ("make it work") lead to rework.

---

**Signs these rules are working:** diffs contain no unrelated changes, code is simple on the first attempt, clarifying questions come before implementation, every step has a verification check.

**Relationship to other workflows:** This is the floor, not the ceiling. Complex tasks still need `/deep-analysis`, `/confidence-gate`, `/step-exec`, etc. These 4 rules ensure that even without the full process, behavior stays on track.
