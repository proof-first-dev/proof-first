---
description: Security audit — credential scanning, network security, data protection, and permission review
---

# Security Audit

**Trigger:** Pre-release review, periodic audit, or adding new external integrations

**Purpose:** Systematic security review covering credentials, network, data, and permissions.

## Audit Checklist

### 1. Credential Safety
- [ ] No hardcoded API keys, tokens, or passwords in source
- [ ] Secrets stored in secure storage (Keychain, env vars, vault)
- [ ] `.gitignore` covers all secret files
- [ ] No secrets in logs or error messages

### 2. Network Security
- [ ] All external calls use HTTPS
- [ ] SSL/TLS certificate validation enabled (no bypasses in production)
- [ ] API inputs validated and sanitized
- [ ] Rate limiting on external calls
- [ ] Timeout handling for all network requests

### 3. Data Protection
- [ ] Sensitive user data encrypted at rest
- [ ] PII not logged or exposed in debug output
- [ ] Proper data cleanup on user logout/account deletion
- [ ] No unnecessary data collection

### 4. Permission Review
- [ ] App only requests permissions it actually uses
- [ ] Permission usage explained in UI before requesting
- [ ] Graceful degradation when permissions denied

### 5. Dependency Security
- [ ] No known vulnerabilities in dependencies
- [ ] Dependencies pinned to specific versions
- [ ] Unused dependencies removed

## Evidence Grading

Each item: 🟢 verified | 🟡 needs manual check | 🔴 issue found

## Output Format

```
SECURITY AUDIT
════════════════════════════════
Scope: [what was audited]
Date: YYYY-MM-DD

Results: [N]🟢 [N]🟡 [N]🔴

Issues:
  🔴 [P0] [description] — [file:line]
  🔴 [P1] [description] — [file:line]
  🟡 [P2] [description] — needs manual verification

Recommendations:
  1. [action item]
════════════════════════════════
```

## Cross-Workflow Routing

- 🔴 P0 issues → `/step-exec` immediately
- 🔴 P1 issues → Prioritize in next sprint
- 🟡 items → Add to `/learn-log` for tracking
