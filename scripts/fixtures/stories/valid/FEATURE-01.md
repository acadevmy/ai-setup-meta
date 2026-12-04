---
id: FEATURE-01
title: No content lost by mistake
type: FEATURE
products: [academy]
relations:
  "EPIC-01":
    title: "Trash bin"
    type: EPIC
    relationType: PARENT
    reason: "the epic this feature is a stretch of"
---

**Introduction**
As a manager, I want to undo the archiving of a path, so that a wrong click never costs the content.

**Outcome**
No support request about a path lost by mistake: every archived path can be brought back by whoever archived it.

**Constraints**
- An archived path keeps its history until a permanent deletion: [the data retention section of the product context](https://example.com/product#data-retention)

**Out of Scope**
- Deleting an archived path for good: not planned
- Archiving units: not planned
