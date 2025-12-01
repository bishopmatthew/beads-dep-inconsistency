# Beads Dependency Direction Inconsistencies Demo

This repository demonstrates the confusing and inconsistent behavior of dependency directions in beads, particularly for `parent-child` relationships.

## Setup: Created an Epic with Children

```bash
$ bd create --title="Implement user authentication" --type=epic --priority=1
✓ Created issue: bdi-fbx
  Title: Implement user authentication
  Priority: P1
  Status: open

$ bd create --title="Set up OAuth credentials" --type=task --priority=2
✓ Created issue: bdi-8g0

$ bd create --title="Implement login flow" --type=task --priority=2
✓ Created issue: bdi-dse

$ bd create --title="Add session management" --type=task --priority=2
✓ Created issue: bdi-4bn
```

## Adding Parent-Child Dependencies

### What the Documentation Says

From `examples/claude-code-skill/references/DEPENDENCIES.md`:

> ```bash
> bd dep add parent-epic-id child-task-id --type parent-child
> ```
> **Direction matters**: `from_id` is parent, `to_id` is child.

### What Actually Happens

Following the documented approach:

```bash
$ bd dep add bdi-fbx bdi-8g0 --type parent-child
Error: operation failed: failed to add dependency: invalid parent-child dependency:
parent (bdi-fbx) cannot depend on child (bdi-8g0).
Use: bd dep add bdi-8g0 bdi-fbx --type parent-child
```

**The documented command is rejected!** The error tells us to swap the arguments.

Following the error's suggestion instead:

```bash
$ bd dep add bdi-8g0 bdi-fbx --type parent-child
✓ Added dependency: bdi-8g0 depends on bdi-fbx (parent-child)

$ bd dep add bdi-dse bdi-fbx --type parent-child
✓ Added dependency: bdi-dse depends on bdi-fbx (parent-child)

$ bd dep add bdi-4bn bdi-fbx --type parent-child
✓ Added dependency: bdi-4bn depends on bdi-fbx (parent-child)
```

**Note:** The output says "task depends on epic" - but semantically, does a child task really "depend on" its parent epic? In workflow terms, the epic depends on children completing, not vice versa.

---

## Viewing the Epic: `bd show`

```bash
$ bd show bdi-fbx
bdi-fbx: Implement user authentication
Status: open
Priority: P1
Type: epic
Created: 2025-12-01 10:31
Updated: 2025-12-01 10:31

Blocks (3):
  ← bdi-4bn: Add session management [P2]
  ← bdi-8g0: Set up OAuth credentials [P2]
  ← bdi-dse: Implement login flow [P2]
```

**Confusion #1:** The children appear under **"Blocks"**, not "Children".

The epic "blocks" its children? That's semantically backwards - you work on children first, then the epic is complete.

---

## Viewing a Child Task: `bd show`

```bash
$ bd show bdi-8g0
bdi-8g0: Set up OAuth credentials
Status: open
Priority: P2
Type: task
Created: 2025-12-01 10:31
Updated: 2025-12-01 10:31

Depends on (1):
  → bdi-fbx: Implement user authentication [P1]
```

**Confusion #2:** The task "depends on" the epic.

But what does that mean? The task doesn't wait for the epic - you complete tasks first, then the epic is done.

---

## Epic Status: Gets It Right

```bash
$ bd epic status
○ bdi-fbx Implement user authentication
   Progress: 0/3 children closed (0%)
```

This correctly identifies the relationship using "children" terminology.

---

## Dependency Tree: Epic Shows Nothing

```bash
$ bd dep tree bdi-fbx

🌲 Dependency tree for bdi-fbx:

bdi-fbx: Implement user authentication [P1] (open) [READY]
```

**Confusion #3:** The epic's dependency tree shows **no children**!

The children are in the "dependents" direction, not "dependencies". To see children:

```bash
$ bd dep tree bdi-fbx --direction=up

🌲 Dependent tree for bdi-fbx:

bdi-fbx: Implement user authentication [P1] (open) [READY]
    ├── bdi-4bn: Add session management [P2] (open)
    ├── bdi-8g0: Set up OAuth credentials [P2] (open)
    └── bdi-dse: Implement login flow [P2] (open)
```

But `--direction=up` is described as showing "what this issue blocks" - using "blocks" terminology again.

---

## Dependency Tree: Child Shows Epic as Dependency

```bash
$ bd dep tree bdi-8g0

🌲 Dependency tree for bdi-8g0:

bdi-8g0: Set up OAuth credentials [P2] (open) [READY]
    └── bdi-fbx: Implement user authentication [P1] (open)
```

The child's tree shows the epic as something it "depends on" - consistent with the data model but semantically confusing.

---

## Summary of Inconsistencies

| Aspect | Documentation Says | Actual Behavior |
|--------|-------------------|-----------------|
| `bd dep add` for parent-child | `bd dep add PARENT CHILD` | **Rejected!** Must use `bd dep add CHILD PARENT` |
| Command output | - | "CHILD depends on PARENT" |
| `bd show` on epic | - | Children listed under **"Blocks"** |
| `bd show` on child | - | Parent listed under "Depends on" |
| `bd dep tree EPIC` | - | Shows nothing (children are dependents) |
| `bd epic status` | - | Correctly shows "children" terminology |

## The Core Problem

The system uses a single "depends on" relationship for all dependency types, but this creates semantic confusion for `parent-child`:

1. **For `blocks`:** "A depends on B" makes sense - A is blocked until B completes
2. **For `parent-child`:** "Child depends on parent" is semantically backwards - the parent/epic depends on children completing, not vice versa

This leads to:
- Unintuitive command argument order
- Misleading display labels ("Blocks" instead of "Children")
- Confusing tree traversal directions
- **Documentation that contradicts actual behavior (and is rejected by validation!)**
