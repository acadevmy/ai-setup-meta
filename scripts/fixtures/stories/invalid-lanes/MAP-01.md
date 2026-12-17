---
id: MAP-01
title: Trash bin story map
type: MAP
products: [academy]
---

**Introduction**
As a manager, I want deletions to be reversible, so that no content is lost by mistake.

**Outcome**
Archived paths leave the catalogue but stay recoverable.

**Backbone**
| Activity | 1. EPIC [EPIC-01] Trash bin |
|---|---|
| User tasks | archive a path<br>restore it |

**Walking Skeleton**
- TASK [TASK-01] Skeleton step 1: the archive plumbing
- TASK [TASK-02] Skeleton step 2: a second entry for the same activity

**Release lanes**
*Release 1 — Archiving without fear.* A manager archives instead of deleting; slicing by outcome. Objective: no deletion by mistake.
- EPIC [EPIC-01] Trash bin → FEATURE [FEATURE-01] Archiving without fear: US [US-02] Archive a path

*Release 2 — Undo a wrong click.* The archived path can come back; necessity vs richness. Objective: nothing archived is lost.
- EPIC [EPIC-01] Trash bin → FEATURE [FEATURE-02] Undo an archiving: US [US-01] Restore an archived path

**DoR Check**
- Narrative — archive, then restore
- Vertical — each lane crosses the single epic
- Gravity — one story per feature, no ties
- Functional — every step is a manager's action
- Walking skeleton vs MVP — the skeleton wires the plumbing, the MVP is the first lane
- Feature — one feature per crossing, the first points at the second
- Outcome lanes — each lane is titled with what it unlocks
- Elevator pitch — "archive instead of delete, then undo it" fits in one breath
