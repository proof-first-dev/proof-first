---
description: Learn-log — cross-session knowledge accumulation. Same mistake never happens twice.
---

# Learn-Log

**Trigger:** After fixing a bug, discovering a project pattern, or receiving a user preference

**Purpose:** Build a persistent knowledge base so the same pitfall is never repeated.

## Record Types

| Type | When to record |
|------|---------------|
| `pitfall` | A trap you fell into — avoid next time |
| `pattern` | A recurring project convention worth remembering |
| `preference` | Something the user explicitly wants |
| `architecture` | A design decision and its rationale |
| `tool` | A framework/library usage trick |
| `operational` | Build, deploy, or environment quirk |

## Record Format

```json
{
  "type": "pitfall",
  "key": "short-kebab-case-key",
  "insight": "One sentence describing the finding",
  "confidence": 9,
  "source": "observed | user-stated | inferred",
  "files": ["path/to/relevant/file"],
  "date": "2026-04-22"
}
```

## Confidence Scale

- **9-10:** Verified fact or user-stated preference
- **7-8:** Observed with code evidence
- **4-6:** Inferred, not fully verified
- **1-3:** Guess, needs confirmation

## When to Record

- After `/final-review` — Record pitfalls discovered during the fix
- After `/deep-analysis` — Record patterns discovered during investigation
- After user states a preference — Record immediately
- Start of new session — Search for relevant prior learnings

## Quality Gate

Only record if:
- It would save 5+ minutes next time a similar issue arises
- It's not obvious common knowledge
- It's not a one-time environment issue

## Cross-Workflow Routing

- After fixes → trigger from `/final-review` or `/step-exec`
- After analysis → trigger from `/deep-analysis`
- New session → search from `/checkpoint resume`
