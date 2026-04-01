---
name: "obsidian-base"
description: "Use when creating design documents, specs, or any documentation that benefits from Mermaid diagrams. Provides standardized Mermaid diagram templates for flowcharts, sequence diagrams, ER diagrams, and architecture diagrams."
---

# Obsidian Base - Design Document Generation

## Overview

Standardized templates for generating design documents with Mermaid diagrams. Use when creating specs, architecture docs, or any documentation requiring visual diagrams.

## The Iron Law

```
ALWAYS USE MERMAID DIAGRAMS FOR VISUAL REPRESENTATION IN DESIGN DOCUMENTS
```

## When to Use

- Creating design specifications
- Writing architecture documents
- Documenting data flows
- Creating ER diagrams
- Designing system interactions
- Planning workflows

---

## Mermaid Diagram Templates

### 1. Flowchart (流程图)

Use for: Process flows, decision trees, workflows

```mermaid
flowchart TD
    A[Start] --> B{Decision}
    B -->|Yes| C[Action 1]
    B -->|No| D[Action 2]
    C --> E[End]
    D --> E
```

**Template:**
```markdown
```mermaid
flowchart TD
    A[Start Node] --> B{Decision Node}
    B -->|Condition| C[Process Node]
    B -->|Alternative| D[Alternative Process]
    C --> E((End Node))
    D --> E
```
```

**Node Types:**
| Syntax | Shape | Use Case |
|--------|-------|----------|
| `A[Text]` | Rectangle | Process/Action |
| `B{Text}` | Diamond | Decision |
| `C((Text))` | Circle | Start/End |
| `D[[Text]]` | Subroutine | Sub-process |
| `E[(Text)]` | Cylinder | Database |

**Direction Options:**
- `TD` / `TB` - Top to Down/Bottom
- `LR` - Left to Right
- `RL` - Right to Left
- `BT` - Bottom to Top

---

### 2. Sequence Diagram (时序图)

Use for: API interactions, service communication, user flows

```mermaid
sequenceDiagram
    participant A as Client
    participant B as API Gateway
    participant C as Service
    participant D as Database
    
    A->>B: Request
    B->>C: Forward Request
    C->>D: Query
    D-->>C: Result
    C-->>B: Response
    B-->>A: Final Response
```

**Template:**
```markdown
```mermaid
sequenceDiagram
    participant A as Actor A
    participant B as System B
    participant C as Service C
    
    A->>B: Synchronous call
    B->>C: Forward to C
    C-->>B: Return response
    B-->>A: Final response
    
    Note over A,C: Description note
```
```

**Arrow Types:**
| Syntax | Type | Use Case |
|--------|------|----------|
| `->>` | Solid arrow | Sync request |
| `-->>` | Dashed arrow | Response |
| `--)` | Open arrow | Async |
| `->>+` | Activate | Start process |
| `-->>-` | Deactivate | End process |

---

### 3. ER Diagram (实体关系图)

Use for: Database design, data models

```mermaid
erDiagram
    USER ||--o{ ORDER : places
    USER ||--o{ REVIEW : writes
    ORDER ||--|{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : "ordered in"
    
    USER {
        bigint id PK
        varchar nickname
        varchar email
        timestamp created_at
    }
    
    ORDER {
        bigint id PK
        bigint user_id FK
        decimal total
        smallint status
    }
    
    PRODUCT {
        bigint id PK
        varchar name
        decimal price
    }
```

**Template:**
```markdown
```mermaid
erDiagram
    ENTITY_A ||--o{ ENTITY_B : "relationship"
    
    ENTITY_A {
        type field_name PK
        type field_name FK
        type field_name
    }
    
    ENTITY_B {
        type field_name PK
        type field_name FK
    }
```
```

**Relationship Types:**
| Syntax | Meaning |
|--------|---------|
| `\|\|--\|\|` | One to One |
| `\|\|--o{` | One to Many |
| `\|\|--o{` | One to Many (optional) |
| `}o--o{` | Many to Many |

---

### 4. Architecture Diagram (架构图)

Use for: System architecture, component diagrams

```mermaid
flowchart TB
    subgraph Client[Client Layer]
        Web[Web App]
        Mobile[Mobile App]
        Mini[Mini Program]
    end
    
    subgraph Gateway[API Gateway]
        Auth[Auth Service]
        Route[Router]
        Rate[Rate Limiter]
    end
    
    subgraph Services[Service Layer]
        User[User Service]
        Order[Order Service]
        Payment[Payment Service]
    end
    
    subgraph Data[Data Layer]
        DB[(PostgreSQL)]
        Cache[(Redis)]
        MQ[Message Queue]
    end
    
    Client --> Gateway
    Gateway --> Services
    Services --> Data
```

**Template:**
```markdown
```mermaid
flowchart TB
    subgraph Layer1[Layer Name]
        Component1[Component A]
        Component2[Component B]
    end
    
    subgraph Layer2[Another Layer]
        Component3[Component C]
    end
    
    Layer1 --> Layer2
    Component1 --> Component3
```
```

---

### 5. State Diagram (状态图)

Use for: Entity state transitions, workflow states

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Pending: Submit
    Pending --> Approved: Approve
    Pending --> Rejected: Reject
    Approved --> Completed: Complete
    Rejected --> Draft: Revise
    Completed --> [*]
```

**Template:**
```markdown
```mermaid
stateDiagram-v2
    [*] --> State1
    State1 --> State2: Event1
    State2 --> State3: Event2
    State3 --> [*]
```
```

---

### 6. Mind Map (思维导图)

Use for: Feature planning, brainstorming results

```mermaid
mindmap
  root((Main Topic))
    Branch1
      Sub-branch1
      Sub-branch2
    Branch2
      Sub-branch3
      Sub-branch4
        Detail1
        Detail2
```

---

### 7. Gantt Chart (甘特图)

Use for: Project planning, milestone tracking

```mermaid
gantt
    title Project Timeline
    dateFormat  YYYY-MM-DD
    
    section Phase 1
    Task A           :a1, 2024-01-01, 7d
    Task B           :after a1, 5d
    
    section Phase 2
    Task C           :2024-01-15, 10d
    Task D           :2024-01-20, 7d
```

---

## Design Document Template

```markdown
---
title: Design Document Title
date: YYYY-MM-DD
tags:
  - design
  - feature
version: 1.0
---

# Design Document Title

> [!info] Document Info
> Brief description of what this document covers.

## Overview

High-level description of the feature/system.

## Architecture

```mermaid
flowchart TB
    subgraph Components
        A[Component A]
        B[Component B]
    end
    A --> B
```

## Data Model

```mermaid
erDiagram
    ENTITY_A ||--o{ ENTITY_B : relationship
```

## API Design

```mermaid
sequenceDiagram
    Client->>API: Request
    API-->>Client: Response
```

## Implementation Plan

| Phase | Tasks | Duration |
|-------|-------|----------|
| 1 | Setup | 1 week |
| 2 | Core | 2 weeks |

## Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| Risk 1 | Solution 1 |

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | YYYY-MM-DD | Initial |
```

---

## Callout Types for Design Docs

```markdown
> [!info] Information
> General information about the design.

> [!tip] Best Practice
> Recommended approach or pattern.

> [!warning] Warning
> Important consideration or limitation.

> [!danger] Critical
> Must-not-ignore issue or constraint.

> [!note] Note
> Additional context or clarification.

> [!example] Example
> Code or usage example.

> [!abstract] Summary
> Brief summary of the section.
```

---

## Integration with Superpowers Workflow

### When to Invoke

1. **After brainstorming** - Generate design document with diagrams
2. **During writing-plans** - Add architecture diagrams to plan
3. **When documenting** - Any time visual representation helps

### Workflow Integration

```mermaid
flowchart LR
    A[brainstorming] --> B[obsidian-base]
    B --> C[writing-plans]
    C --> D[executing-plans]
```

---

## Checklist

When creating design documents:

- [ ] Frontmatter with title, date, tags
- [ ] Overview section
- [ ] Architecture diagram (flowchart)
- [ ] Data model (ER diagram) if applicable
- [ ] Sequence diagram for API flows
- [ ] Callouts for important notes
- [ ] Version history table
- [ ] Wikilinks to related documents

---

## Related Skills

- **brainstorming** - Use before creating design docs
- **writing-plans** - Use design docs as input
- **obsidian-markdown** - Full Obsidian syntax reference
