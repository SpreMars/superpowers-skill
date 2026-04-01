---
name: "requesting-code-review"
description: "Use after completing any significant code change to request review"
---

# Requesting Code Review

## Overview

Dispatch a code reviewer to examine completed work for bugs, security issues, and improvements.

## The Iron Law

```
ALWAYS REQUEST CODE REVIEW AFTER COMPLETING SIGNIFICANT WORK
```

## When to Request

- After completing a feature
- After fixing a bug
- After refactoring code
- Before merging/committing

## Process

### 1. Prepare for Review
- All tests passing
- Code formatted
- Linting clean
- No TODO comments left

### 2. Dispatch Reviewer
Use Task tool with code-reviewer agent:

```json
{
  "subagent_type": "code-reviewer",
  "description": "Review [feature] implementation",
  "query": "Review the code changes for [feature]. Check for: 1) Bugs and errors 2) Security vulnerabilities 3) Performance issues 4) Code style and best practices 5) Test coverage"
}
```

### 3. Address Feedback
- Fix critical issues immediately
- Discuss suggestions with user
- Document decisions

### 4. Re-review if Needed
- Significant changes? Request another review
- Minor fixes? Self-verify and proceed

## Review Checklist

Reviewer should check:

- [ ] **Correctness**: Does it do what it's supposed to?
- [ ] **Security**: Any vulnerabilities?
- [ ] **Performance**: Any bottlenecks?
- [ ] **Maintainability**: Readable and well-structured?
- [ ] **Testing**: Adequate test coverage?
- [ ] **Documentation**: Important concepts documented?

## Red Flags

- Skipping review for "small" changes
- "I'll review it later"
- Merging without addressing feedback

## Terminal State

**After review feedback addressed, invoke verification-before-completion.**
