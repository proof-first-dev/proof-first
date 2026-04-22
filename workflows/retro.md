---
description: Retro — data-driven engineering retrospective with metrics
---

# Retro

**Trigger:** Weekly, end of sprint, or after a major feature ships

**Purpose:** Measure what happened, identify patterns, and plan improvements. No data = no retro.

## Step 1: Collect Data

```bash
# Commit stats
git log --since="7 days ago" --format="%H|%aN|%ai|%s" --shortstat

# File change hotspots
git log --since="7 days ago" --format="" --name-only | sort | uniq -c | sort -rn | head -20

# Code delta
git log --since="7 days ago" --shortstat | awk '/files? changed/{ins+=$4;del+=$6} END{print ins,"++",del,"--",ins-del,"net"}'
```

## Step 2: Metrics Table

| Metric | Value | Trend |
|--------|-------|-------|
| Commits | N | ↑/↓/→ |
| Net lines | N | ↑/↓/→ |
| Bug fixes | N | ↑/↓/→ |
| New pitfalls | N | ↑/↓/→ |

## Step 3: Pattern Analysis

From learn-log records in this period:
- How many pitfalls? Any repeats?
- Average fix attempts before resolution
- First-try root cause accuracy rate

## Step 4: Bottleneck Identification

- Repeated investigations on similar issues?
- Time lost to context rebuilding?
- Build/test wait times?

## Step 5: Improvement Plan

Each improvement item must be specific and actionable.

## Anti-Patterns

- Retro without data
- Only reporting good news
- Vague improvement suggestions
