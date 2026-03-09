# Errors

Command failures, exceptions, API/tool outages, and unexpected behavior.

**Areas**: frontend | backend | infra | tests | docs | config
**Statuses**: pending | in_progress | resolved | wont_fix | promoted

## Entry Template

```markdown
## [ERR-YYYYMMDD-XXX] skill_or_command_name

**Logged**: ISO-8601 timestamp
**Priority**: high
**Status**: pending
**Area**: frontend | backend | infra | tests | docs | config

### Summary
Brief description of what failed

### Error
```
Actual error message or output
```

### Context
- Command/operation attempted
- Input or parameters used
- Environment details if relevant

### Suggested Fix
If identifiable, what might resolve this

### Metadata
- Reproducible: yes | no | unknown
- Related Files: path/to/file.ext
- See Also: ERR-20250110-001 (if recurring)

---
```

---
## [ERR-20260302-001] openclaw-hooks-enable

**Logged**: 2026-03-02T03:01:00Z
**Priority**: medium
**Status**: resolved
**Area**: config

### Summary
Hook install failed because ~/.openclaw/hooks did not exist

### Error


### Context
- Command: cp -r skills/self-improving-agent/hooks/openclaw ~/.openclaw/hooks/self-improvement
- Environment: OpenClaw workspace on Windows host with bash shell

### Suggested Fix
Create hooks directory first: mkdir -p ~/.openclaw/hooks

### Metadata
- Reproducible: yes
- Related Files: skills/self-improving-agent/hooks/openclaw
- See Also: none

### Resolution
- **Resolved**: 2026-03-02T03:01:00Z
- **Notes**: Created ~/.openclaw/hooks then re-ran copy and enable

---
