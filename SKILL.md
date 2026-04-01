---
name: "superpowers"
description: "Complete software development workflow skill. Invoke when starting any development task, creating features, fixing bugs, or implementing plans. Includes brainstorming, TDD, systematic debugging, and code review workflows."
---

# Superpowers - Complete Development Workflow

A comprehensive skill set for professional software development, built on proven patterns and systematic workflows.

## Core Philosophy

- **Test-Driven Development** - Write tests first, always
- **Systematic over ad-hoc** - Process over guessing
- **Complexity reduction** - Simplicity as primary goal
- **Evidence over claims** - Verify before declaring success

## The Basic Workflow

```mermaid
flowchart LR
    A[Brainstorming] --> B[Obsidian-Base]
    B --> C[Writing Plans]
    C --> D[Executing Plans]
    D --> E[Code Review]
    E --> F[Verification]
    F --> G[Completion]
```

## Included Sub-Skills

### Design & Planning
| Skill | Purpose | Trigger |
|-------|---------|---------|
| **brainstorming** | Refine ideas into designs | Before any creative work |
| **obsidian-base** | Generate design docs with Mermaid diagrams | After brainstorming, during planning |
| **writing-plans** | Create implementation plans | After design approval |
| **executing-plans** | Execute plans with checkpoints | When plan is ready |

### Development
| Skill | Purpose | Trigger |
|-------|---------|---------|
| **test-driven-development** | RED-GREEN-REFACTOR cycle | Before writing implementation |
| **subagent-driven-development** | Delegate tasks to subagents | For independent tasks |
| **dispatching-parallel-agents** | Run concurrent workflows | For parallel execution |

### Quality Assurance
| Skill | Purpose | Trigger |
|-------|---------|---------|
| **systematic-debugging** | Root cause investigation | When encountering bugs |
| **requesting-code-review** | Dispatch code reviewer | After completing tasks |
| **verification-before-completion** | Verify before claiming done | Before any completion claim |

### Workflow Management
| Skill | Purpose | Trigger |
|-------|---------|---------|
| **finishing-development** | Merge/PR decision workflow | When tasks complete |

## Quick Start Commands

```
# Start a new feature
Use brainstorming skill

# Generate design document with diagrams
Use obsidian-base skill

# Create implementation plan
Use writing-plans skill

# Execute with TDD
Use test-driven-development skill

# Debug an issue
Use systematic-debugging skill

# Request code review
Use requesting-code-review skill

# Verify completion
Use verification-before-completion skill
```

## The Iron Laws

### 1. No Code Without Tests
```
NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST
```

### 2. No Fixes Without Root Cause
```
NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST
```

### 3. No Completion Without Verification
```
NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE
```

## Integration with Trae

This skill integrates with Trae's capabilities:

- **Task Tool**: For dispatching subagents
- **TodoWrite**: For tracking progress
- **RunCommand**: For running tests and builds
- **Read/Write**: For file operations

## File Structure

```
superpowers/
├── SKILL.md                           # This file
├── brainstorming/
│   └── SKILL.md
├── obsidian-base/
│   └── SKILL.md                       # Mermaid diagrams & design docs
├── test-driven-development/
│   └── SKILL.md
├── subagent-driven-development/
│   └── SKILL.md
├── systematic-debugging/
│   └── SKILL.md
├── writing-plans/
│   └── SKILL.md
├── executing-plans/
│   └── SKILL.md
├── requesting-code-review/
│   └── SKILL.md
├── verification-before-completion/
│   └── SKILL.md
├── finishing-development/
│   └── SKILL.md
└── dispatching-parallel-agents/
    └── SKILL.md
```

## Related Skills

- **fullstack-developer** - For code formatting, linting, UI design
- **product-manager** - For PRD writing, requirement analysis
- **obsidian-markdown** - For documentation with wikilinks
