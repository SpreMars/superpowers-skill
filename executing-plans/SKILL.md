---
name: "executing-plans"
description: "Use after plan approval to execute implementation with checkpoints"
---

# Executing Plans

## Overview

Execute approved plans systematically with verification at each step.

## The Iron Law

```
ONLY INVOKE AFTER PLAN APPROVAL
```

## Process

### 1. Load Plan
- Read plan document
- Identify current step
- Check prerequisites

### 2. Execute Step
- Follow TDD for code changes
- One task at a time
- Verify after each task

### 3. Checkpoint Verification
After each step:
- [ ] Tests pass
- [ ] No regressions
- [ ] Code formatted
- [ ] Linting clean

### 4. Update Progress
- Mark completed tasks
- Note any blockers
- Update plan if needed

### 5. Proceed or Stop
- All good → Next step
- Blocker → Report to user
- Complete → Invoke verification-before-completion

## Execution Rules

1. **One task at a time** - No batching
2. **Verify immediately** - Don't accumulate changes
3. **Fail fast** - Stop at first problem
4. **Document blockers** - Clear description of issues

## Progress Tracking

Use TodoWrite tool to track:

```json
{
  "todos": [
    {"id": "1", "content": "Step 1: Setup", "status": "completed"},
    {"id": "2", "content": "Step 2: Core logic", "status": "in_progress"},
    {"id": "3", "content": "Step 3: Integration", "status": "pending"}
  ]
}
```

## Checklist

- [ ] Plan loaded
- [ ] Current step identified
- [ ] Prerequisites met
- [ ] Tasks executed
- [ ] Checkpoints verified
- [ ] Progress updated

## Terminal State

**After all steps complete, invoke verification-before-completion.**
