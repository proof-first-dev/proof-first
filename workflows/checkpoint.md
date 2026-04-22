---
description: Checkpoint — save and restore work state across sessions. Never lose context.
---

# Checkpoint

**Trigger:** Session ending, switching tasks, or reaching a milestone

**Purpose:** Prevent context loss across sessions. Any session's work should survive the session ending.

## Save

Collect and write to a checkpoint file:

1. **Goal** — What was being worked on
2. **Progress** — What's been completed
3. **Key decisions** — What choices were made and why
4. **Pitfalls found** — Dead ends, failed approaches, gotchas
5. **Remaining work** — Prioritized to-do list
6. **Warnings** — Blockers, open questions, things that could go wrong

File location: `.checkpoints/{YYYYMMDD-HHmmss}-{title-slug}.md`

## Resume

1. Find the latest checkpoint
2. Display summary to user
3. Suggest next step based on remaining work

## Rules

- Checkpoints contain decisions and file paths, NOT code content
- No sensitive data (API keys, passwords)
- "Pitfalls found" is the most valuable section — never skip it

## Cross-Workflow Routing

- Resume → Continue with `/deep-analysis`, `/step-exec`, or `/batch-exec` as appropriate
- Before saving → `/self-audit` if the current conclusion needs verification
