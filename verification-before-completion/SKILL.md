---
name: "verification-before-completion"
description: "Use BEFORE claiming any task is complete. Verify with fresh evidence."
---

# Verification Before Completion

## Overview

Never claim completion without fresh verification evidence. "I already tested" is not evidence.

## The Iron Law

```
NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE
```

## What Counts as Verification

| Type | Valid Evidence |
|------|----------------|
| **Feature works** | Fresh test run showing pass |
| **Bug fixed** | Fresh test run, previously failing now passing |
| **No regressions** | Full test suite run, all pass |
| **Code quality** | Fresh lint output showing no errors |
| **Build works** | Fresh build output showing success |

## What Does NOT Count

- "I already tested earlier"
- "It should work"
- "The code looks right"
- "I ran the tests before"
- "Similar code worked elsewhere"

## Verification Process

### 1. Run Full Test Suite
```bash
npm test
# or
pytest
# or appropriate test command
```

**Verify:**
- All tests pass
- No errors or warnings
- Output is clean

### 2. Run Linting
```bash
npm run lint
# or
ruff check .
# or appropriate lint command
```

**Verify:**
- No errors
- Warnings addressed or documented

### 3. Run Build (if applicable)
```bash
npm run build
# or appropriate build command
```

**Verify:**
- Build succeeds
- No errors or warnings

### 4. Manual Verification (if needed)
- Start the application
- Perform the user action
- Confirm expected behavior

### 5. Document Evidence
Record what you verified:
```
Verification performed:
- [x] Test suite: All 42 tests pass
- [x] Linting: No errors
- [x] Build: Successful
- [x] Manual: Feature X works as expected
```

## Checklist

Before claiming complete:

- [ ] Fresh test run - all pass
- [ ] Fresh lint run - no errors
- [ ] Fresh build run - success
- [ ] Manual verification (if needed)
- [ ] Evidence documented

## Red Flags

- "I tested earlier"
- Skipping test run
- Ignoring warnings
- Not documenting evidence

## Terminal State

**After verification complete, invoke finishing-development.**
