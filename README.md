<p align="center">
  <h1 align="center">proof-first</h1>
  <p align="center">
    <strong>Confidence gates, evidence grading, and adversarial verification for AI coding agents.</strong>
  </p>
  <p align="center">
    Don't trust AI output. Prove it first.
  </p>
  <p align="center">
    <a href="#quick-start">Quick Start</a> •
    <a href="#the-problem">The Problem</a> •
    <a href="#core-workflows">Core Workflows</a> •
    <a href="#comparison">Comparison</a> •
    <a href="README_CN.md">中文文档</a>
  </p>
</p>

---

## The Problem

AI coding agents are confidently wrong.

They don't just make mistakes — they make mistakes **while sounding absolutely certain**. Karpathy nailed the surface symptoms: wrong assumptions, overengineering, drive-by refactoring. But those are the *easy* failures.

The **hard** failures are:

- 🔴 **Confident misdiagnosis** — "The root cause is X" (it wasn't)
- 🔴 **Unverified fixes** — "Fixed!" (it compiled, but the bug is still there)
- 🔴 **Invisible regressions** — Fixing A quietly breaks B, C, and D
- 🔴 **Assumption laundering** — Guesses presented as confirmed facts
- 🔴 **Fixation loops** — Same wrong approach attempted 5 times

These failures cost hours, not minutes. And no amount of "think before coding" rules will catch them.

## The Solution

**Proof-First Development** — a verification methodology for AI coding agents.

Instead of telling AI *how to code*, Proof-First tells AI *how to verify its own reasoning*.

Three core mechanisms that no other system provides:

### 🔒 Confidence Gate

Before any code change, the agent must pass a **three-round confidence check**:

```
Round 1 — Positive proof:   What evidence supports this conclusion?
Round 2 — Adversarial:      What evidence would DISPROVE it?
Round 3 — Blast radius:     What else could break?
```

If confidence < 95%, the agent **stops and asks** instead of guessing.

### 📊 Evidence Grading

Every claim is tagged with its evidence level:

| Grade | Meaning | Action |
|-------|---------|--------|
| 🟢 `confirmed` | Verified in code/tests/runtime | Safe to act on |
| 🟡 `inferred` | Logical reasoning, not yet verified | Proceed with caution |
| 🔴 `hypothesis` | Unverified assumption | Must verify before acting |

This prevents the #1 AI failure mode: **presenting guesses as facts**.

### 🔄 Fix-Rethink Protocol

When the same fix fails twice:

```
STOP → Discard current hypothesis → Generate 2+ new candidates
     → Force adversarial challenge on each → Pick the one with strongest evidence
```

No more fixation loops. No more "let me try the same thing again but slightly different."

## Quick Start

### Option A: One-line install (Claude Code)

```bash
curl -o CLAUDE.md https://raw.githubusercontent.com/user/proof-first/main/adapters/claude-code/CLAUDE.md
```

### Option B: Windsurf workflows

```bash
cp -r proof-first/workflows/ .windsurf/workflows/
```

### Option C: Cursor rules

```bash
cp -r proof-first/adapters/cursor/.cursor/ .cursor/
```

### Option D: Pick only what you need

Start with the 3 core files. Add more as needed:

```bash
# Minimum viable setup (recommended for first-time users)
cp workflows/confidence-gate.md   your-project/
cp workflows/coding-baseline.md   your-project/
cp workflows/fix-rethink.md       your-project/
```

## Core Workflows

### Tier 1 — Always On (behavioral floor)

| Workflow | What it does |
|----------|-------------|
| [**coding-baseline**](workflows/coding-baseline.md) | 4 non-negotiable rules: ask first, minimal code, surgical changes, define success criteria |

### Tier 2 — Verification Engine (the differentiator)

| Workflow | What it does |
|----------|-------------|
| [**confidence-gate**](workflows/confidence-gate.md) | Three-round confidence check before any code change. Blocks action below threshold |
| [**deep-analysis**](workflows/deep-analysis.md) | Multi-hypothesis root cause analysis with evidence grading |
| [**self-audit**](workflows/self-audit.md) | Forced self-contradiction before outputting any conclusion |
| [**fix-rethink**](workflows/fix-rethink.md) | After 2 failed fixes, forces a complete perspective switch |

### Tier 3 — Execution Discipline

| Workflow | What it does |
|----------|-------------|
| [**step-exec**](workflows/step-exec.md) | One change at a time. Verify before proceeding. Never stack unverified changes |
| [**batch-exec**](workflows/batch-exec.md) | Multi-task execution with per-task verification and global regression check |
| [**final-review**](workflows/final-review.md) | Pre-delivery checklist: functionality, regression, multi-perspective review |

### Tier 4 — Knowledge & Memory

| Workflow | What it does |
|----------|-------------|
| [**checkpoint**](workflows/checkpoint.md) | Save/restore work state across sessions. Never lose context |
| [**learn-log**](workflows/learn-log.md) | Cross-session knowledge accumulation. Same mistake never happens twice |
| [**retro**](workflows/retro.md) | Data-driven engineering retrospective with git metrics |

### Tier 5 — Specialized Audits

| Workflow | What it does |
|----------|-------------|
| [**architecture-guard**](workflows/architecture-guard.md) | Layer compliance, SOLID principles, Architecture Decision Records |
| [**security-audit**](workflows/security-audit.md) | Credential scanning, network security, data protection, permission review |
| [**feature-360**](workflows/feature-360.md) | Feature review from 3 angles: user needs, code logic, industry benchmarks |
| [**market-gap**](workflows/market-gap.md) | Competitive analysis and gap identification |
| [**report-audit**](workflows/report-audit.md) | Verify accuracy of generated reports against actual code |

### Platform Extensions

| Extension | What it does |
|-----------|-------------|
| [**apple-platform**](platforms/apple/) | iOS/macOS-specific: Swift patterns, Keychain audit, Widget compatibility, XCTest integration |

## How Workflows Connect

Workflows are not isolated — they route to each other:

```
User Request
    │
    ▼
coding-baseline ← always active
    │
    ▼
deep-analysis ──→ confidence-gate ──→ step-exec ──→ final-review
    │                   │                  │              │
    │              (< 95%?)           (failed?)     (issues?)
    │                   │                  │              │
    │                   ▼                  ▼              ▼
    │              STOP & ASK        fix-rethink    step-exec
    │                                     │
    │                                (still failing?)
    │                                     │
    │                                     ▼
    │                                  ESCALATE
    │
    └──→ learn-log (after completion)
    └──→ checkpoint (end of session)
```

## Comparison

| Capability | proof-first | Karpathy Skills | Everything Claude Code | Agent Skills |
|------------|:-----------:|:---------------:|:---------------------:|:------------:|
| Confidence gate (numeric threshold) | ✅ | ❌ | ❌ | ❌ |
| Evidence grading (🟢🟡🔴) | ✅ | ❌ | ❌ | ❌ |
| Fix-rethink (forced perspective switch) | ✅ | ❌ | ❌ | ❌ |
| Multi-round adversarial verification | ✅ | ❌ | ❌ | ❌ |
| Cross-workflow routing | ✅ | ❌ | ❌ | ❌ |
| Cross-session memory (checkpoint + learn-log) | ✅ | ❌ | partial | ❌ |
| Escalation rules (auto-stop after N failures) | ✅ | ❌ | ❌ | ❌ |
| Anti-rationalization tables | ❌ | ❌ | ❌ | ✅ |
| Multi-language coding rules | ❌ | ❌ | ✅ | ❌ |
| Plugin/marketplace system | ❌ | ❌ | ✅ | ❌ |
| Behavioral coding rules | ✅ | ✅ | ✅ | ✅ |
| Platform-specific audits (Apple) | ✅ | ❌ | partial | ❌ |

**In short:** Others tell AI *how to code*. Proof-First tells AI *how to verify its own reasoning*.

## Philosophy

> "The problem with AI coding is not that it can't code. It's that it can't tell you when it doesn't know."

Proof-First is built on three beliefs:

1. **Evidence over narrative.** A confident explanation is worthless without evidence. Every conclusion must be graded.
2. **Adversarial > affirmative.** Finding reasons *against* your conclusion is more valuable than finding reasons *for* it.
3. **Fail-stop > fail-silent.** When uncertain, stopping and asking is always better than guessing and continuing.

## Customization

### For small projects
Use only Tier 1 + Tier 2 (4 files). This gives you 80% of the value.

### For large projects
Use all tiers. Add platform extensions as needed.

### For teams
Fork this repo, add project-specific rules to `platforms/your-platform/`, and commit alongside your code.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

We especially welcome:
- **Platform extensions** — Android, React Native, Flutter, backend frameworks
- **Adapter ports** — new IDE/tool support
- **Real-world examples** — before/after cases showing verification in action
- **Translations** — help make this accessible globally

## License

MIT — use it however you want.

## Acknowledgments

- [Andrej Karpathy](https://x.com/karpathy) — for articulating the core LLM coding pitfalls
- [Addy Osmani](https://github.com/addyosmani/agent-skills) — for pioneering the skill-based agent approach
- The Windsurf, Cursor, and Claude Code communities — for pushing AI-assisted development forward
