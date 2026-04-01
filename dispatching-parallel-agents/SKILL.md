---
name: "dispatching-parallel-agents"
description: "Use for running multiple independent workflows concurrently"
---

# Dispatching Parallel Agents

## Overview

Run multiple independent workflows concurrently for maximum efficiency.

## When to Use

- Multiple independent investigations
- Parallel code searches
- Concurrent documentation reads
- Independent verification tasks

## The Iron Law

```
ONLY DISPATCH TRULY INDEPENDENT TASKS
```

## Process

### 1. Identify Parallelizable Tasks

Tasks can run in parallel if:
- No dependencies between them
- No shared mutable state
- Each has clear objective
- Results don't affect each other

### 2. Prepare Task Definitions

For each task:
```json
{
  "subagent_type": "search",
  "description": "Task description",
  "query": "Detailed task instructions"
}
```

### 3. Dispatch All at Once

Send all Task invocations in a single message:

```json
// Task 1
{
  "subagent_type": "search",
  "description": "Find auth code",
  "query": "Search for authentication..."
}

// Task 2
{
  "subagent_type": "search", 
  "description": "Find database code",
  "query": "Search for database..."
}

// Task 3
{
  "subagent_type": "search",
  "description": "Find API routes",
  "query": "Search for API routes..."
}
```

### 4. Collect All Results

Wait for all agents to complete, then:
- Aggregate findings
- Cross-reference results
- Synthesize insights

## Example: Codebase Investigation

```json
// Dispatch 3 parallel searches
Task 1: "Find all database models"
Task 2: "Find all API endpoints"
Task 3: "Find all authentication logic"

// After all complete:
// - Map models to endpoints
// - Identify auth patterns
// - Document architecture
```

## Best Practices

1. **Batch dispatch** - All tasks in one message
2. **Clear objectives** - Each task self-contained
3. **Timeout awareness** - Long tasks may timeout
4. **Result synthesis** - Plan how to combine results

## Red Flags

- Tasks that depend on each other
- Need to process results before next task
- Shared state modifications

## Checklist

- [ ] Tasks identified as parallelizable
- [ ] Task definitions prepared
- [ ] All dispatched in single message
- [ ] Results collected
- [ ] Results synthesized

## Terminal State

**After parallel tasks complete, continue with main workflow.**
