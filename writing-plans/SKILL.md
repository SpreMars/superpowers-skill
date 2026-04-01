---
name: "writing-plans"
description: "Use after brainstorming design approval to create implementation plans"
---

# Writing Plans

## Overview

Turn approved designs into step-by-step implementation plans.

## The Iron Law

```
ONLY INVOKE AFTER BRAINSTORMING DESIGN APPROVAL
```

## Process

### 1. Review Approved Design
- Read the design document
- Understand all components
- Identify dependencies

### 2. Break Into Steps
- Each step = one testable unit
- Clear acceptance criteria
- Estimated complexity

### 3. Order Steps Logically
- Dependencies first
- Independent tasks can be parallel
- Risky parts early

### 4. Write Plan Document
- Save to `docs/plans/YYYY-MM-DD-<topic>-plan.md`
- Include checkpoints
- Define verification steps

### 5. Present Plan
- Show to user
- Get approval
- Then invoke executing-plans

## Plan Template

```markdown
# Implementation Plan: [Feature Name]

## Overview
Brief description of what we're building.

## Prerequisites
- [ ] Design doc approved
- [ ] Dependencies available

## Implementation Steps

### Step 1: [Name]
**Complexity:** Low/Medium/High
**Dependencies:** None/Step X

**Tasks:**
- [ ] Task 1
- [ ] Task 2

**Verification:**
- [ ] Test passes
- [ ] No regressions

### Step 2: [Name]
...

## Checkpoints
- After Step X: Verify Y
- After Step Z: Integration test

## Risks
- Risk 1: Mitigation
- Risk 2: Mitigation
```

## Checklist

- [ ] Design doc reviewed
- [ ] Steps broken down
- [ ] Dependencies identified
- [ ] Plan written
- [ ] User approved
- [ ] Ready to execute

## Terminal State

**The ONLY skill to invoke after writing-plans is executing-plans.**
