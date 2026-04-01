---
name: "brainstorming"
description: "Use before any creative work - creating features, building components, adding functionality, or modifying behavior. Explores user intent, requirements and design before implementation."
---

# Brainstorming Ideas Into Designs

Help turn ideas into fully formed designs and specs through natural collaborative dialogue.

## The Iron Law

```
DO NOT INVOKE ANY IMPLEMENTATION SKILL, WRITE ANY CODE, SCAFFOLD ANY PROJECT, 
OR TAKE ANY IMPLEMENTATION ACTION UNTIL YOU HAVE PRESENTED A DESIGN AND 
THE USER HAS APPROVED IT.
```

## Process Flow

### 1. Explore Project Context
- Check files, docs, recent commits
- Understand current state
- Identify existing patterns

### 2. Ask Clarifying Questions
- One at a time
- Multiple choice preferred
- Focus on: purpose, constraints, success criteria

### 3. Propose 2-3 Approaches
- Lead with your recommendation
- Present trade-offs
- Explain reasoning

### 4. Present Design Sections
- Scale to complexity
- Ask after each section
- Cover: architecture, components, data flow, error handling, testing

### 5. Write Design Doc
- Save to `docs/specs/YYYY-MM-DD-<topic>-design.md`
- Commit the design document

### 6. User Review Gate
- Ask user to review the spec
- Wait for approval
- Only then invoke writing-plans skill

## Key Principles

- **One question at a time** - Don't overwhelm
- **Multiple choice preferred** - Easier to answer
- **YAGNI ruthlessly** - Remove unnecessary features
- **Explore alternatives** - Always propose 2-3 approaches
- **Incremental validation** - Get approval before moving on

## Anti-Pattern: "This Is Too Simple To Need A Design"

Every project goes through this process. A todo list, a single-function utility, a config change — all of them. "Simple" projects are where unexamined assumptions cause the most wasted work.

## Checklist

- [ ] Explore project context
- [ ] Ask clarifying questions (one at a time)
- [ ] Propose 2-3 approaches with trade-offs
- [ ] Present design in sections
- [ ] Get user approval after each section
- [ ] Write design doc
- [ ] Ask user to review spec
- [ ] Invoke writing-plans skill

## Terminal State

**The ONLY skill to invoke after brainstorming is writing-plans.**

Do NOT invoke:
- frontend-design
- mcp-builder
- Any implementation skill
