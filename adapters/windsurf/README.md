# Windsurf Adapter

Use proof-first workflows natively in [Windsurf](https://codeium.com/windsurf).

## Install

```bash
# Copy all workflows
cp -r ../../workflows/ .windsurf/workflows/

# Or pick just the essentials
cp ../../workflows/coding-baseline.md .windsurf/workflows/
cp ../../workflows/confidence-gate.md .windsurf/workflows/
cp ../../workflows/fix-rethink.md .windsurf/workflows/
```

## Usage

Invoke via slash commands in Windsurf chat:

```
/coding-baseline    — Review the 4 behavioral rules
/confidence-gate    — Run pre-implementation confidence check
/deep-analysis      — Multi-hypothesis root cause analysis
/self-audit         — Force self-contradiction check
/fix-rethink        — Reset approach after 2 failed fixes
/step-exec          — One-change-at-a-time execution
/batch-exec         — Multi-task safe execution
/final-review       — Pre-delivery verification
/checkpoint         — Save session state
/learn-log          — Record discoveries
/retro              — Engineering retrospective
```

## Notes

- Windsurf workflows use YAML frontmatter with a `description` field
- Files go in `.windsurf/workflows/` in your project root
- Workflows can also be placed in `.windsurf/rules/` for always-on behavior
