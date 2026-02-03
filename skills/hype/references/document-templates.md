# Document Templates

## .hype/IDEA.md

User-owned freeform scratchpad. Only create or modify when the user explicitly asks.

```markdown
# IDEA

> Freeform scratchpad. Jot down anything — features, experiments, random thoughts.

## Ideas

-
```

## .hype/TODO.md

Phase-structured task plan. Created by Claude with user approval.

```markdown
# TODO

> Managed by [hype](https://github.com/rxxuzi/hype).

## Legend

| Mark | Status      |
|------|-------------|
| [ ]  | Pending     |
| [~]  | In Progress |
| [x]  | Done        |
| [!]  | Blocked     |

## Phase 1 — <phase name>

- [ ] P0: Task — Acceptance: criteria — Test: approach

## Phase 2 — <phase name>

- [ ] P1: Task — Acceptance: criteria — Test: approach

## Notes

_Open questions, constraints, decisions._
```

## .hype/PROGRESS.md

Append-only execution log. **Never modify or delete existing entries.**

```markdown
# PROGRESS

> Managed by [hype](https://github.com/rxxuzi/hype). Append-only.

## Log

<!-- Newest entries at the top -->
```

### Started Entry

Append when beginning a task (Step 1 — Document):

```markdown
### YYYY-MM-DD HH:MM — [STARTED] <task summary>

**Task**: Full description from TODO.md
**Priority**: P0/P1/P2/P3
**Plan**:
- What will be implemented
- Expected behavior / API surface
- Verification cases to write
```

### Completed Entry

Update when task is done (Step 4 — Update):

```markdown
### YYYY-MM-DD HH:MM — <task summary>

**Task**: Full description from TODO.md
**Priority**: P0/P1/P2/P3
**Status**: ✅ Complete
**Files changed**:
- `path/to/file.ext`: what changed
**Tests**: X passed / Y total (0 failed)
**Notes**: Design decisions, gotchas
```

### Completion Summary

Append when all tasks are done:

```markdown
---

## ✅ All Tasks Complete — YYYY-MM-DD HH:MM

**Total tasks**: N completed
**Test suite**: X tests passing
**Summary**: What was accomplished
```

## .hype/KNOWLEDGE.md

Accumulated project knowledge. Updated when tasks reveal reusable insights. Read first on session restart.

```markdown
# KNOWLEDGE

> Managed by [hype](https://github.com/rxxuzi/hype). Project knowledge base.

## Architecture

_High-level structure and design decisions._

## Conventions

_Coding style, naming, patterns used in this project._

## Dependencies

_Key libraries, frameworks, and why they were chosen._

## Gotchas

_Non-obvious pitfalls, workarounds, things to watch out for._
```

Sections can be added or removed as needed. The goal is to capture anything a future session would need to understand the project quickly.

## Conventions

- Timestamps: `YYYY-MM-DD HH:MM` local time
- File paths: relative to project root
- Keep entries concise but reconstructable