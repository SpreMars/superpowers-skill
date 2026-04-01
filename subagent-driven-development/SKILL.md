---
name: "subagent-driven-development"
description: "Use for delegating independent tasks to subagents for parallel execution"
---

# Subagent-Driven Development

## Overview

Delegate independent tasks to specialized subagents for efficient parallel execution.

## When to Use

- Multiple independent tasks
- Tasks can run in parallel
- Clear task boundaries
- No shared mutable state

## The Iron Law

```
ONLY DELEGATE INDEPENDENT TASKS
```

## Process

### 1. Identify Independent Tasks
Tasks are independent if:
- No shared mutable state
- Clear input/output
- Can run in any order
- No dependencies between them

### 2. Define Task Boundaries
For each task:
- Clear objective
- Required inputs
- Expected outputs
- Success criteria

### 3. Dispatch Subagents
Use Task tool:

```json
{
  "subagent_type": "search",
  "description": "Find authentication code",
  "query": "Search for authentication implementation in the codebase"
}
```

### 4. Collect Results
- Wait for all subagents to complete
- Aggregate results
- Verify outputs

### 5. Integrate Results
- Combine subagent outputs
- Resolve any conflicts
- Verify integration

## Subagent Types

| Type | Use Case |
|------|----------|
| **search** | Find code, docs, patterns |
| **code-reviewer** | Review code quality |
| **custom** | Specialized tasks |

## Best Practices

1. **Clear instructions** - Unambiguous task description
2. **Single responsibility** - One task per subagent
3. **Timeout awareness** - Set reasonable expectations
4. **Result validation** - Verify subagent outputs

## Red Flags

- Tasks with dependencies
- Shared mutable state
- Unclear boundaries
- Need for coordination

## Checklist

- [ ] Tasks identified as independent
- [ ] Boundaries defined
- [ ] Subagents dispatched
- [ ] Results collected
- [ ] Integration verified

## Terminal State

**After subagent tasks complete, continue with main workflow.**
