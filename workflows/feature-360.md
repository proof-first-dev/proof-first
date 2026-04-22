---
description: Feature-360 — comprehensive feature review from three angles: user needs, code logic, industry benchmarks
---

# Feature-360

**Trigger:** Evaluating an existing feature for quality, or reviewing a new feature before ship

**Purpose:** Review a single feature from three independent perspectives. Find gaps that single-perspective reviews miss.

## Perspective 1: User Needs

- What problem does this feature solve for the user?
- Does the implementation actually address the user's need?
- What's the typical user journey through this feature?
- What happens when the user does something unexpected?
- Is the feature discoverable? Can a new user find and use it?

## Perspective 2: Code Logic

- Is the implementation correct and complete?
- Are edge cases handled?
- Is error handling appropriate?
- Is the code testable?
- Does it follow the project's architectural patterns?
- Are there performance concerns?

## Perspective 3: Industry Benchmarks

- How do competitors implement this feature?
- What's the industry standard for UX in this area?
- Are we significantly better, on par, or behind?
- What would top-tier implementation look like?

## Output

```
FEATURE-360: [Feature Name]
════════════════════════════════
User perspective:
  Strengths: [list]
  Gaps: [list]
  Score: [1-5]

Code perspective:
  Strengths: [list]
  Gaps: [list]
  Score: [1-5]

Industry perspective:
  Our level vs. industry: [ahead/on par/behind]
  Key gaps: [list]

Top 3 improvement actions:
  1. [action] — impact: [high/med/low]
  2. [action] — impact: [high/med/low]
  3. [action] — impact: [high/med/low]
════════════════════════════════
```

## Cross-Workflow Routing

- Code gaps → `/architecture-guard` or `/step-exec`
- Security concerns → `/security-audit`
- Record insights → `/learn-log`
