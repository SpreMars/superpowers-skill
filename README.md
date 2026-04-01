# Superpowers - Complete Development Workflow Skill

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Trae IDE](https://img.shields.io/badge/Trae%20IDE-Compatible-blue)](https://trae.ai)

A comprehensive skill set for professional software development, built on proven patterns and systematic workflows. This skill transforms AI assistants into experienced software engineers following TDD, systematic debugging, and code review best practices.

## 🎯 Core Philosophy

- **Test-Driven Development** - Write tests first, always
- **Systematic over ad-hoc** - Process over guessing
- **Complexity reduction** - Simplicity as primary goal
- **Evidence over claims** - Verify before declaring success

## 📦 What's Included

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

## 🚀 Quick Start

### Installation

#### Option 1: Clone to Trae Skills Directory
```bash
cd ~/.trae/skills/
git clone https://github.com/YOUR_USERNAME/superpowers-skill.git superpowers
```

#### Option 2: Clone to Project-Level Skills
```bash
cd your-project/.trae/skills/
git clone https://github.com/YOUR_USERNAME/superpowers-skill.git superpowers
```

### Usage

Once installed, the skill will be automatically available in Trae IDE. You can:

1. **Automatic Trigger**: The skill activates when you start development tasks
2. **Manual Invocation**: Mention "superpowers" or specific sub-skills in your request

### Example Commands

```
# Start a new feature with brainstorming
"Use brainstorming skill to design a user authentication system"

# Generate design document with diagrams
"Use obsidian-base to create design docs for the payment module"

# Create implementation plan
"Use writing-plans to break down the API refactoring task"

# Execute with TDD
"Use test-driven-development to implement the user service"

# Debug an issue
"Use systematic-debugging to investigate the race condition"

# Request code review
"Use requesting-code-review to review the recent changes"

# Verify completion
"Use verification-before-completion before marking this task done"
```

## 🔥 The Iron Laws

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

## 📁 File Structure

```
superpowers/
├── README.md                           # This file
├── SKILL.md                            # Skill definition
├── brainstorming/
│   └── SKILL.md
├── obsidian-base/
│   └── SKILL.md                        # Mermaid diagrams & design docs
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

## 🔄 Basic Workflow

```mermaid
flowchart LR
    A[Brainstorming] --> B[Obsidian-Base]
    B --> C[Writing Plans]
    C --> D[Executing Plans]
    D --> E[Code Review]
    E --> F[Verification]
    F --> G[Completion]
```

## 🛠️ Integration with Trae

This skill integrates with Trae's capabilities:

- **Task Tool**: For dispatching subagents
- **TodoWrite**: For tracking progress
- **RunCommand**: For running tests and builds
- **Read/Write**: For file operations

## 📚 Related Skills

- **fullstack-developer** - For code formatting, linting, UI design
- **product-manager** - For PRD writing, requirement analysis
- **obsidian-markdown** - For documentation with wikilinks

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Inspired by TDD best practices
- Built for Trae IDE ecosystem
- Designed for professional software development workflows

---

**Made with ❤️ for developers who care about code quality**
