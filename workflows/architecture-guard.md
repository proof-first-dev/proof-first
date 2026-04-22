---
description: Architecture guard — layer compliance, dependency direction, SOLID principles, and ADR tracking
---

# Architecture Guard

**Trigger:** New feature implementation, code review, or periodic architecture health check

**Purpose:** Ensure code follows established architectural patterns. Catch violations before they compound.

## Checks

### 1. Layer Compliance
- Views only talk to ViewModels (never directly to Services or Data)
- ViewModels coordinate Services (never import UI frameworks)
- Services contain business logic (never import View layer)
- Data layer handles persistence (never contains business rules)

### 2. Dependency Direction
```
Views → ViewModels → Services → Data/Models
  ↓          ↓           ↓
  ✅         ✅          ✅       (allowed direction)
  
Data → Services → ViewModels → Views
  ↓          ↓           ↓
  ❌         ❌          ❌       (violation!)
```

### 3. SOLID Principles
- **S:** Does each class/module have a single responsibility?
- **O:** Can behavior be extended without modifying existing code?
- **L:** Can subtypes substitute their parent types?
- **I:** Are interfaces minimal and client-specific?
- **D:** Do high-level modules depend on abstractions, not implementations?

### 4. Architecture Decision Records (ADRs)
When a significant design choice is made, create an ADR:

```markdown
# ADR-NNN: [Title]
- Status: Proposed / Accepted / Deprecated
- Date: YYYY-MM-DD
- Context: [Why this decision was needed]
- Decision: [What was decided]
- Alternatives: [What was considered and rejected]
- Consequences: [What this means going forward]
```

## Output Format

```
ARCHITECTURE REPORT
════════════════════════════════
Layer violations: N
Dependency violations: N
SOLID concerns: N
ADRs created: N

Details:
  [file:line] — [violation type] — [description]
════════════════════════════════
```

## Cross-Workflow Routing

- Violations found → `/confidence-gate` → `/step-exec` to fix
- Design-level issue → `/deep-analysis`
- Record learnings → `/learn-log`
