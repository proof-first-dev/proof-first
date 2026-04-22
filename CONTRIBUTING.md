# Contributing to proof-first

Thank you for your interest! Here's how to contribute effectively.

## Types of Contributions

### 🆕 Platform Extensions
Add support for specific platforms (Android, Flutter, React Native, etc.):
1. Create `platforms/your-platform/`
2. Add platform-specific audit workflows
3. Include a README explaining what's covered

### 🔌 Adapter Ports
Make proof-first work with new tools:
1. Create `adapters/your-tool/`
2. Convert core workflows to the tool's native format
3. Include installation instructions

### 📝 Real-World Examples
Show proof-first in action:
1. Add to `examples/`
2. Include before/after comparison
3. Show what the verification caught

### 🌍 Translations
1. Create `docs/{language-code}/README.md`
2. Translate core workflow descriptions

## Workflow File Format

All workflows follow this structure:

```markdown
---
description: Short description for tool discovery
---

# Workflow Name

**Trigger:** When to use this workflow
**Purpose:** What it achieves

## Steps
1. Step with clear exit criteria
2. Step with verification requirement
...

## Cross-Workflow Routing
- Condition → route to another workflow

## Anti-Patterns
- What NOT to do
```

## Pull Request Process

1. Fork the repo
2. Create a feature branch
3. Make your changes
4. Ensure your workflow files follow the format above
5. Submit a PR with a clear description

## Code of Conduct

Be respectful. Be constructive. Focus on evidence, not opinions — that's the proof-first way.
