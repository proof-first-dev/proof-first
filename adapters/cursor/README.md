# Cursor Adapter

Use proof-first with [Cursor](https://cursor.sh).

## Install

```bash
# Create rules directory
mkdir -p .cursor/rules/

# Copy the core rule
cp proof-first-rules.mdc .cursor/rules/
```

## What's Included

`proof-first-rules.mdc` — A single Cursor rule file containing:
- Behavioral baseline (4 core rules)
- Confidence gate protocol
- Evidence grading system
- Fix-rethink protocol
- Step execution discipline

## Notes

- Cursor rules use `.mdc` format with YAML frontmatter
- Place in `.cursor/rules/` directory
- Rules are automatically loaded for all chats in the project
