---
id: TASK-01
title: Add the archived state to paths
type: TASK
products: [academy]
relations:
  "US-01":
    title: "Archive a path"
    type: US
    relationType: PARENT
    reason: "the story this task builds for"
---

**Task Outcome**
A path carries an archived state, and every query that lists paths for the catalogue or a selection leaves archived ones out.

**Actions**
- [ ] Add the archived state and its date to the path model
- [ ] Filter archived paths out of the catalogue and selection queries

**Acceptance Criteria**
- *I know this is true when…*
- an archived path is absent from the catalogue query and present in the trash bin query

**Definition of Done**
- [ ] It builds
- [ ] The unit tests pass
- [ ] The technical documentation is updated
- [ ] The code review passed
