# The model: what a run produces

Five kinds of backlog item, an optional story map, three relations, a
hierarchy that holds at any scale: the map is the table, the epics are the
districts of the territory, the features are the stretch of a district that
enters a release, the stories are the slices. Use the model to explain to the
developer what you are producing and why.

## Index

- [The five item types](#the-five-item-types)
- [The hierarchy](#the-hierarchy)
- [The relations](#the-relations)
- [Ids](#ids)

## The five item types

| Type | What it is | What it is not |
|---|---|---|
| **User Story** (`US`) | A vertical slice: one behaviour a user can use on its own, with a Connextra sentence, INVEST and Gherkin scenarios. Born from a user task of the map or from splitting a Feature or an Epic. It is nearly all of what you write. | A layer, a piece of engine, a technical recipe. |
| **Feature** (`FEATURE`) | The stretch of an Epic inside a release lane: a bounded set of stories around one Outcome, with a start and an end. Written as Connextra one level above the stories, with an Outcome, its Constraints and its Out of Scope. Sized on what one person can review in one session, not on what the team can build. It carries intent and boundaries — never acceptance criteria or technical choices: that is the work of the spec. | An open-ended Epic, or a story with a bigger name. If its title needs an "and", it is two features. |
| **Epic** (`EPIC`) | "A user story too big to fit on one card" (Patton). Written as a story, it fixes the product, technical and design requirements and, when useful, the In/Out scope. An open product area that keeps growing. It is not estimated or released: it is split into features, or into stories when it has no feature. | A theme or an arbitrary folder. |
| **Task** (`TASK`) | The recipe: technical work with a deliverable of its own, usually what a story needs to be built. No Connextra, no INVEST. | Something a user would notice. |
| **Spike** (`SPIKE`) | Timeboxed research that closes a question and unblocks an estimate. It produces knowledge, not production code. | A technical story in disguise. |

A task and a spike are two different items with two different purposes — the
task builds, the spike learns — and neither is a sibling of the story it
serves: it sits under it.

And one that is not a backlog item: the **story map** (`MAP`), only with
`--map`. It is the table the epics are laid on — the backbone of user
activities (one Epic each), the walking skeleton, the release lanes with a
Feature at every crossing of an Epic and a lane — and it is published as a
**ClickUp Doc page**, never as a task: it is planning, not work. It has no
acceptance criteria, is not estimated, is not released, and it is not a
container of tasks.

Without `--map`, the map is still how you think about a request with several
activities (`story-mapping.md`) — it is just not written down.

Not produced here: **bugs** — a defect is not a feature request; it goes
through `quick`.

## The hierarchy

Each item has at most one parent, declared from the child's side:

- `EPIC` has no parent.
- `FEATURE` has the `EPIC` it is a stretch of as parent; with no Epic, no
  parent.
- `US` has its `FEATURE` as parent; the `EPIC` only when there is no Feature
  (an open Epic, with no start and no end); no parent for a standalone story.
- `TASK` has the `US` it serves as parent; a walking-skeleton task has the
  `EPIC` of the activity it crosses; a task that serves no story has no
  parent.
- `SPIKE` has as parent the item whose question it answers — a `US`, a
  `FEATURE` or an `EPIC`; a walking-skeleton spike has the `EPIC` of the
  activity it crosses; with nothing above it, no parent.
- The item a spike or a task unblocks declares it with `BLOCKED_BY` — also
  when it is the spike's or the task's own parent.
- A `MAP` has no relations: it lists the items in its body, and each Epic
  links back to it at publication (`publish.md`).

On ClickUp the parent is the subtask's parent, so the board nests as deep as
the chain: Epic → Feature → Story → Task. The workspace needs nested subtasks
for it (`publish.md`).

**Which container.** One story that passes INVEST → a standalone story, no
container. A bounded capability — an Outcome, a start and an end — that takes
two or more stories → a Feature as their parent. An open area, with no end in
sight (a product area that will grow for months) → an Epic; its stories hang
from its features, or from the Epic itself while none is drawn. Two or more
distinct user activities (search, choose, pay) → one Epic per activity,
ordered with `story-mapping.md`; with the map, a Feature at every crossing of
an Epic and a lane that carries work.

**The size of a Feature is review capacity.** The right Feature is one whose
spec a person can review carefully in one session, in the order of an hour.
If splitting it yields a single story, the Feature was a story: merge it with
the others of the same lane. If it chases more than one Outcome, or its review
does not fit in a session, split it along the lanes — by Outcome, never by
technical layer. The number of stories is a consequence, not a target.

## The relations

Declared in the draft's frontmatter, **only from the side that is blocked or
that is the child** — never as an inverse property on the other item, so the
two sides cannot drift apart. Never repeated in the body: no **Depends on** or
**Related** section (`templates.md`).

| `relationType` | Meaning | On ClickUp |
|---|---|---|
| `PARENT` | The referenced item is this one's parent. At most one. | the subtask's parent |
| `BLOCKED_BY` | This item cannot start or close before the referenced one. Real dependencies only, the ones that follow causality (a detail on the list that opens it) — an artificial one, against causality, breaks the I of INVEST. | a dependency, "waiting on" |
| `RELATED` | A link with no blocking and no hierarchy. Symmetric: declare it on one side only. | a task link |

Order the entries of `relations` by `relationType` (`PARENT`, `BLOCKED_BY`,
`RELATED`), then by type (`EPIC`, `FEATURE`, `US`, `SPIKE`, `TASK`), then by
id. Reference an item only if it exists on ClickUp or is drafted in the same
run.

## Ids

A draft's id is provisional and progressive per type — `EPIC-01`,
`FEATURE-01`, `US-01`, `US-02`, `TASK-01`, `SPIKE-01`, `MAP-01` — unless the
item already exists on ClickUp, in which case its custom id (`DE-123`) is
used. Publishing replaces each provisional id with the real one
(`publish.md`).

**Never make the reader keep a table in their head.** Wherever a person reads
the text — the summary, a scenario, a `reason`, the approval tree — cite an
item as `type [id] title` the first time in a block, and by its title or its
function after that; for an item already on ClickUp, `[id]` is its link.
"US-03 and US-04 follow US-01" forces the reader to resolve ids; "the
deletion follows the archiving" does not. The id is for the machine. The same
rule covers documents and topics — `writing-rules.md`, No mental maps.
