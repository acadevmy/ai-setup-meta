# The drafts and their templates

One file per item, in `.stories/<slug>/<id>.md`, where `<slug>` is a short
kebab-case name for the run (`trash-bin`). A draft is a YAML frontmatter and a
markdown body. **The body is exactly what ClickUp receives**; the frontmatter
is for this flow and never leaves the disk. `validate-story.sh` checks both.

Drafts never reach a commit. Before writing the first one, make sure the
project ignores the folder — this adds one line and removes nothing:

```bash
grep -q '^\.stories/' .gitignore 2>/dev/null || printf '\n# Story drafts (dev-setup)\n.stories/\n' >> .gitignore
```

## Index

- [The frontmatter](#the-frontmatter)
- [The story language](#the-story-language)
- [User Story](#user-story)
- [Feature](#feature)
- [Epic](#epic)
- [Task](#task)
- [Spike](#spike)
- [Story map](#story-map)
- [The optional sections](#the-optional-sections)
- [Titles](#titles)

## The frontmatter

```yaml
---
id: US-02
title: Restore an archived path
type: US
products: [shop]
relations:
  "FEATURE-01":
    title: "Trash bin"
    type: FEATURE
    relationType: PARENT
    reason: "the feature this story belongs to"
  "US-01":
    title: "Archive a path"
    type: US
    relationType: BLOCKED_BY
    reason: "there is nothing to restore before a path can be archived"
---
```

| Key | Required | Value |
|---|---|---|
| `id` | yes | provisional (`US-01`) or the ClickUp custom id (`model.md`) |
| `title` | yes | short and descriptive, no id in front; the parent's title prefix is added at publication |
| `type` | yes | `US`, `FEATURE`, `EPIC`, `TASK`, `SPIKE` or `MAP` |
| `products` | when `product.md` has a product index | the product tags, `[shop]`; an Epic or a Feature spanning products lists them all |
| `relations` | no | as above: the key is the referenced id, quoted, at two spaces; its four fields at four spaces. Never on a `MAP` |
| `page` | `MAP` only, written at publication | `"<doc_id>/<page_id>"` of the page created, so a resumed run updates it instead of creating a second one |

No other key. Omit an optional key rather than leave it empty, and never leave
a `{{…}}` placeholder. `frontmatter.schema.json` is the formal schema.

The relations live in the frontmatter only: no **Depends on**, **Dependencies**,
**Blocked by** or **Related** section in the body. Publication turns them into
ClickUp relations, and a copy in the body would drift from them.

## The story language

Section headings stay **in English and in bold** — they are the structure of
the workspace's ClickUp templates. Everything else is written in the story
language, `Story language` in `product.md`; without one, the language the
developer wrote the request in.

| | English | Italian |
|---|---|---|
| Connextra | `As a <persona>, I want <goal>, so that <value>.` | `Come <persona>, voglio <obiettivo>, così da <valore>.` |
| Gherkin | `**Given**` `**When**` `**Then**` `**And**` `**But**` | `**Dato**` `**Quando**` `**Allora**` `**E**` `**Ma**` |
| Open point | `To confirm: …` | `Da confermare: …` |
| Out of scope, with no item | `not planned` | `non pianificato` |

## User Story

```markdown
**User Story**
As a <persona>, I want <goal>, so that <value>.

**Outcome**
<what changes for the user once it ships, in one or two sentences>

**Acceptance Criteria**
**Scenarios**

**Scenario:** <what this scenario illustrates>
**Given** <a known starting state>
**And** <another precondition>
**When** <the one action or event>
**Then** <an observable, binary outcome>

**Scenario:** <…>
**Given** <…>
**When** <…>
**Then** <…>
```

Two to five scenarios, each opened by its `**Scenario:**` line, each with one
`When`. Then the optional sections that have content.

**Out of Scope** — optional section, include only if filled: the nearby
capabilities, cases or variants that are not part of this story. Its scope is
fixed by the "I want" clause.

## Feature

```markdown
**Introduction**
As a <persona>, I want <capability, one level above the stories, with no "and">, so that <value>.

**Outcome**
<the measurable benefit for the user or the business — what becomes the spec's success criterion>

**Constraints**
- <constraint>: [<its source in clear words>](<address that reaches the spot>)

**Out of Scope**
- <what a reader would assume is included>: <where it goes>
```

All four sections, always. **Constraints** holds only what applies to every
story of the feature and is not an observable behaviour — compliance,
security, a performance budget, retention — each with its source as a
readable link. The test: if you can write it as Given/When/Then, it is a
scenario of a story, not a constraint; if it holds for the whole project, it
belongs to the project's rules, not here. With none, the single line `None
beyond the project defaults`. **Out of Scope** points each excluded item at
where it goes — usually the Feature of the next lane in the same Epic, as
`FEATURE [id] title, lane "<outcome>"` — or `not planned`.

No acceptance criteria, no scenarios, no stories listed, no technical choices:
the stories declare the Feature as their parent, and the rest is the spec's
work. Then the optional sections that have content.

## Epic

```markdown
**Introduction**
As a <persona>, I want <macro goal>, so that <value>.

<what the module does and why it exists>

**Product requirement**
<the capabilities the epic delivers, as a list>

**Technical requirement**
<constraints, integrations, performance; "None beyond the project defaults" when there are none>

**Design requirement**
<UX, UI, accessibility, the Figma frames; "No design requirement: backend only" when there is none>
```

All four sections, always: when one does not apply, say why instead of leaving
it empty. Then, optionally, **Scope** and the other optional sections. An Epic
has no scenarios of its own — its stories do.

## Task

```markdown
**Task Outcome**
<the verifiable result, never generic>

**Actions**
- [ ] <a step to complete>
- [ ] <another step>

**Acceptance Criteria**
- *I know this is true when…*
- <what will be observable once it is done>

**Definition of Done**
- [ ] It builds
- [ ] The unit tests pass
- [ ] The technical documentation is updated
- [ ] The code review passed
```

**Actions** is the checklist of the steps the task takes, in order.
**Definition of Done** is the same four lines on every task, unchanged.
Optionally **Out of Scope**, **Additional Notes**, **Assumptions**, **Risks**,
**Resources**. A task is SMART (`invest.md`).

**Out of Scope** — optional section, include only if filled: the nearby
technical work this task does not touch — a refactoring, an optimisation, an
adjacent part.

## Spike

```markdown
**Task Outcome**
<the question to answer, phrased so it can be answered>

**Timebox**
<the maximum time, e.g. "1 day" — when it runs out the spike closes with what was found>

**Expected output**
<a documented answer, a recommendation, a revised estimate, a throwaway prototype — never production code>

**Exit criteria**
- The question has a documented answer
- The items it blocks can be estimated or revised
```

**Out of Scope** — optional section, include only if filled: the nearby
questions this spike does not answer and the alternatives it does not explore.

## Story map

Only with `--map`, one per run: `MAP-01.md`. The body is the Doc page.
Reference every item as `TYPE [id] title`, with its provisional id: publication
turns each reference into a link to the real task.

```markdown
**Introduction**
As a <persona>, I want <overall goal>, so that <value>.

**Outcome**
<the elevator pitch: the base product in two or three sentences>

**Backbone**
| Activity | 1. EPIC [EPIC-01] <title> | 2. EPIC [EPIC-02] <title> |
|---|---|---|
| User tasks | <step><br><step> | <step><br><step> |

**Walking Skeleton**
- SPIKE [SPIKE-01] <title>: <the technical risk it tests in the first activity>
- TASK [TASK-01] <title>: <the thinnest step through the second activity>

**Release lanes**
*Release 1 — <the outcome it unlocks>.* <what the user gets, and the slicing pattern that drew the line>. Objective: <…>. Metrics: <…>.
- EPIC [EPIC-01] <title> → FEATURE [FEATURE-01] <title>: US [US-01] <title>; US [US-02] <title>
- EPIC [EPIC-02] <title> → FEATURE [FEATURE-02] <title>: US [US-03] <title>

*Release 2 — <the outcome it unlocks>.* <…>. Objective: <…>.
- EPIC [EPIC-01] <title> → FEATURE [FEATURE-03] <title>: US [US-04] <title>

**DoR Check**
- Narrative — <one line: the backbone reads as a fluent story>
- Vertical — <every lane crosses every epic>
- Gravity — <each feature's stories are in priority order, no ties>
- Functional — <the map describes the experience, not the system>
- Walking skeleton vs MVP — <how they differ here>
- Feature — <every crossing of an epic and a lane that carries work has exactly one feature, and its Out of Scope points at the next lane's feature in the same epic>
- Outcome lanes — <each lane titled with its outcome, every story in it strictly necessary to it>
- Elevator pitch — <the base product explained in under sixty seconds>
```

Every Epic of the run is a column of the backbone; every Feature sits in the
lane of its crossing; every story sits in a lane, under its Feature, in
priority order, and never in an earlier lane than an item it is blocked by;
the walking skeleton lists tasks and spikes, never stories — exactly one entry
per backbone activity. The number of lanes is whatever the plan needs, and
each is titled with its outcome — never "MVP", "Enhancements", "Delight" or a
bare number (`story-mapping.md`). The lanes live here only: no tag or field
on the tasks repeats them.

**Out of Scope** — optional section, include only if filled, and only when the
product is split into several maps: the activities, personas or flows this map
does not cover, each pointing at the map or the item that does. A map that
covers the whole product omits it.

## The optional sections

Include a section only when it has content, in this order, after the type's
required ones:

| Section | On | Holds |
|---|---|---|
| **Scope** | Epic | `In:` and `Out:` lists — the boundaries that stop scope creep |
| **Out of Scope** | Story, Task, Spike, Map | one bullet per item, `- <what is not included>: <where it goes>` — where it goes is the item that covers it, `type [id] title`, or `not planned`. Only what a reader could reasonably assume is included, never everything the item does not do. The Epic draws the same line with **Scope**; on a Feature the section is required |
| **Story map** | Epic | never in a draft: publication adds it, with the link to the map page, when the run has `--map` |
| **Design** | all | the attachments, one per line: `- [<name>](<url>) — <what it shows>`. On a story, the Figma frames it covers; on a Feature or an Epic, the frames or documents of the whole flow; on a task, the diagrams, technical specs or logs it needs; on a spike, the material it starts from; on a map, the photo of the board or the Miro or Figma board of the workshop. A Figma link points at a frame (`node-id` in the URL), never at the bare file. **When the run has Figma links, every story has this section** with the frames it covers — or `No design: <why>` for a story with no screen. Only links the developer gave or the Figma file returned |
| **Open points** | all | one `To confirm: …` per unanswered question. **Its presence is what adds the `da dettagliare` tag** |
| **Additional Notes** | all | refinement details, business logic, constraints the developer stated; `[AI-suggested]` for your own. Every link as `[topic in clear words](address that reaches the spot: section anchor, page, Figma frame)` — never a bare URL, an abbreviation or a section number without its title (`writing-rules.md`, No mental maps) |
| **Assumptions** | all | what is assumed and needs validating |
| **Risks** | all | what could go wrong, and who could mitigate it |

The INVEST check is **not** a section: it is a check for whoever writes the
item, not for whoever builds it, and the reviewer runs it.

## Titles

At publication, `publish.md` builds the ClickUp name from `title`:

| Type | Name | Example |
|---|---|---|
| Epic, or a Feature with no Epic | the title — a noun phrase of three or four words | `Trash bin` |
| Feature under an Epic | `[<Epic title>] <title>` | `[Content management] Trash bin` |
| Story under its parent | `[<parent title>] <title>` | `[Trash bin] Restore an archived path` |
| Task under its parent | `[<parent title>] <verb> <deliverable>` | `[Archive a path] Add the archived state to paths` |
| Spike under its parent | `[<parent title>] Spike: <question>` | `[Restore an archived path] Spike: can restores keep the enrolments?` |
| Standalone story, task or spike | the title | `Sign up for product updates` |

The prefix is always the title of the direct parent — the Epic for a Feature,
the Feature (or the Epic, with no Feature) for a story, the story or the Epic
for a task or a spike.

A title must stand on its own in a notification or a search result: if you
find yourself referring to an item by its number, the title is not working.
