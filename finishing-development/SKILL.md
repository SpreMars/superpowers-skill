---
name: "finishing-development"
description: "Use when development tasks are complete to decide merge/PR workflow"
---

# Finishing Development

## Overview

Decide what to do with completed work: commit, create PR, or continue development.

## The Iron Law

```
ONLY AFTER VERIFICATION-BEFORE-COMPLETION
```

## Process

### 1. Review Completed Work
- What was changed?
- Why was it changed?
- What tests verify it?

### 2. Check Git Status
```bash
git status
git diff
```

### 3. Decision Tree

```
Is this a minor fix?
├── Yes → Direct commit
│   └── git commit -m "fix: description"
│
└── No → Create PR
    ├── Create feature branch (if not already)
    ├── Commit changes
    ├── Push to remote
    └── Create pull request
```

### 4. Commit Message Format

Follow conventional commits:

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `style`: Formatting
- `refactor`: Code restructuring
- `test`: Adding tests
- `chore`: Maintenance

### 5. PR Description Template

```markdown
## What
Brief description of changes.

## Why
Reason for changes.

## How
Key implementation details.

## Testing
- [ ] Unit tests added/updated
- [ ] Integration tests pass
- [ ] Manual testing performed

## Screenshots (if applicable)
```

## Checklist

- [ ] All changes reviewed
- [ ] Commit message prepared
- [ ] Branch strategy followed
- [ ] PR created (if needed)

## Terminal State

**Development cycle complete. Ready for next task.**
