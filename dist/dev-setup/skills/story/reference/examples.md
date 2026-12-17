# Worked examples

Five runs taken from real cases, in the draft format of `templates.md`. The
story language is English in all five; the ids are provisional and valid
inside one example only. Read the one closest to your run before the first
draft.

## Index

- [Example 1 — a structured brief becomes a feature](#example-1--a-structured-brief-becomes-a-feature)
- [Example 2 — an architectural request: ask first](#example-2--an-architectural-request-ask-first)
- [Example 3 — seven scenarios, kept whole](#example-3--seven-scenarios-kept-whole)
- [Example 4 — a time rule kept in scenarios, seeing apart from doing](#example-4--a-time-rule-kept-in-scenarios-seeing-apart-from-doing)
- [Example 5 — a coercive rule with its own persona](#example-5--a-coercive-rule-with-its-own-persona)

## Example 1 — a structured brief becomes a feature

**What it teaches:** choosing a Feature as the container of a bounded
request, splitting a whole lifecycle with Operations and Variations in Data,
isolating the view from the actions, keeping the business rules of each role
in scenarios rather than in stories per role, and writing an asynchronous
action as one cycle per outcome.

**The request.** A brief on the ClickUp task the developer passed, for a
learning platform: paths and units that are deleted should go to a trash bin,
from which they can be restored or deleted for good. Editors may archive and
restore their own units; managers their own paths and units, including what
their editors archived; administrators anything. Only managers and
administrators may archive an item with active enrolments, after a warning.
On restore, a unit gets its path relation back. Unit chapters have no trash
bin. Among the risks: the tracking of what users do on paths and units must be
kept. `product.md` names the three roles and has a permission matrix.

**The shape.** One user activity (cleaning up content) but a whole lifecycle —
archive, browse, restore, delete for good — on two entities with different
permissions: seven stories. The container is a **Feature**, not an Epic: the
trash bin is a bounded capability, with an outcome, a start and an end, not a
product area that will keep growing. Archiving a path and archiving a unit
are separate stories (Variations in Data: different roles may do each), and
so are their two active-enrolment warnings: the rule is the same, but on a
unit an editor sees the warning and cannot go on, a case a path never has.
Browsing the trash bin is its own story (read vs write); restoring and
deleting for good start from it.

```markdown
---
id: FEATURE-01
title: Trash bin
type: FEATURE
products: [academy]
---

**Introduction**
As a content manager, I want deleted content to go to a trash bin, so that a deletion can be undone until someone decides it is final.

**Outcome**
A mistaken deletion costs nothing: every path or unit deleted stays recoverable until a role allowed to do so deletes it for good.

**Constraints**
- The record of what users did on a path or a unit survives its archiving and its restore: [the brief's risks, "user tracking must be kept"](https://example.com/trash-bin-brief#risks)

**Out of Scope**
- Unit chapters, which have no trash bin: not planned
```

No acceptance criteria and no scenarios in the Feature: its stories carry
them. Reversibility, the profile-menu entry and the path relation on restore
are behaviours, so they live in the stories' scenarios, not here.

```markdown
---
id: US-01
title: Archive a path
type: US
products: [academy]
relations:
  "FEATURE-01":
    title: "Trash bin"
    type: FEATURE
    relationType: PARENT
    reason: "the feature this story belongs to"
---

**User Story**
As a manager, I want to move a path to the trash bin, so that it leaves the catalogue without losing its history or risking an accidental deletion.

**Outcome**
An archived path disappears from the catalogue and from every form that lets you pick a path, and can still be recovered.

**Acceptance Criteria**
**Scenarios**

**Scenario:** archiving a path
**Given** a manager editing a path they are responsible for
**When** they archive it
**Then** they see the loading indicator and cannot edit the path meanwhile
**And** once processing ends the indicator disappears
**And** they are told the path was archived
**And** the path no longer appears in the catalogue, in its units or in any path selection

**Scenario:** a role that may not archive
**Given** an editor viewing a path
**When** they look for a way to delete it
**Then** archiving is not available to them

**Scenario:** archiving fails
**Given** a manager editing a path they are responsible for
**And** the system cannot archive it
**When** they archive it
**Then** they see the loading indicator and cannot edit the path meanwhile
**And** once the attempt ends the indicator disappears
**And** they are told it failed
**And** they can edit the path again, and archiving is available again

**Out of Scope**
- Archiving a path with active enrolments, which needs a warning first: US [US-03] Archive a path with active enrolments
```

The unit's warning, where the roles part ways inside one story — the editor's
case is a scenario, not a story of its own:

```markdown
---
id: US-04
title: Archive a unit with active enrolments
type: US
products: [academy]
relations:
  "FEATURE-01":
    title: "Trash bin"
    type: FEATURE
    relationType: PARENT
    reason: "the feature this story belongs to"
  "US-02":
    title: "Archive a unit"
    type: US
    relationType: BLOCKED_BY
    reason: "the warning steps into the archiving of a unit, which must exist first"
---

**User Story**
As a manager, I want to be warned before I archive a unit with active enrolments, so that I never take a unit away from its learners by mistake.

**Outcome**
A unit with active enrolments reaches the trash bin only after a manager or an administrator confirms a warning; an editor sees the same warning and cannot go on.

**Acceptance Criteria**
**Scenarios**

**Scenario:** the warning
**Given** a manager editing a unit with active enrolments
**When** they archive it
**Then** they are warned that the unit has active enrolments
**And** they can confirm or cancel the archiving

**Scenario:** confirming the archiving
**Given** a manager who sees the active-enrolments warning for a unit
**When** they confirm the archiving
**Then** the unit is archived as any other unit

**Scenario:** cancelling the archiving
**Given** a manager who sees the active-enrolments warning for a unit
**When** they cancel the archiving
**Then** the unit stays where it was
**And** they are back to editing it

**Scenario:** an editor cannot go on
**Given** an editor editing a unit with active enrolments
**When** they archive it
**Then** they are warned that the unit has active enrolments
**And** going on with the archiving is not available to them

**Additional Notes**
- Administrators get the warning exactly as managers do
```

The other five, listed in release order with the pattern that produced each:

- `US [US-02] Archive a unit` — Variations in Data: editors may archive units, not paths; a scenario for the role that may not archive at all.
- `US [US-03] Archive a path with active enrolments` — Business Rule Variations: the warning, its confirmation and its cancellation, for managers and administrators only — an editor cannot archive a path in the first place; blocked by "Archive a path".
- `US [US-05] Browse the trash bin` — Operations, the read side: reaching it from the profile menu, the list filtered by role, each outcome (the list, the empty bin, the loading error with its retry action) through the loading cycle, plus one retry scenario. Only the list: nothing about a single archived item beyond its row. Blocked by "Archive a path" and "Archive a unit": there is nothing to list before something can be archived.
- `US [US-06] Restore an archived item` — Operations: restoring brings a unit's path relation back, and the item comes back in the state it had before archiving; blocked by "Browse the trash bin", the real dependency of an action on the list it starts from.
- `US [US-07] Delete an archived item for good` — Operations: an irreversibility warning first, and a scenario for the role that may not delete; blocked by "Browse the trash bin".

**The approval.**

```
FEATURE [FEATURE-01] Trash bin — tags: academy
├─ US [US-01] Archive a path — 3 scenarios — split: Variations in Data
├─ US [US-02] Archive a unit — 3 scenarios — split: Variations in Data
├─ US [US-03] Archive a path with active enrolments — 3 scenarios, blocked by "Archive a path" — split: Business Rule Variations
├─ US [US-04] Archive a unit with active enrolments — 4 scenarios, blocked by "Archive a unit" — split: Business Rule Variations
├─ US [US-05] Browse the trash bin — 5 scenarios, blocked by "Archive a path" and "Archive a unit" — split: Operations (CRUD)
├─ US [US-06] Restore an archived item — 3 scenarios, blocked by "Browse the trash bin" — split: Operations (CRUD)
└─ US [US-07] Delete an archived item for good — 4 scenarios, blocked by "Browse the trash bin" — split: Operations (CRUD)
```

Judgement calls, one sentence each:

- The two active-enrolment warnings are two stories because the unit's has a case the path's cannot have: the editor who is warned and stopped.
- Browsing, restoring and deleting for good handle paths and units together because the brief asks for one trash bin page; splitting that page by entity (Variations in Data, as for archiving) would give six smaller, better-detailed stories — a path bin, a unit bin, and a restore and a permanent deletion for each — and it is offered as the alternative.
- Restoring assumes the item can come back in the state it had before archiving; if that state is not kept, the restore story splits instead into a restore that asks for the state (draft or published), a restore that always returns a draft, or one story per state.

## Example 2 — an architectural request: ask first

**What it teaches:** a purely architectural request is a horizontal slice.
The run stops, asks for the value and the persona, and only then writes a
vertical slice — with the technical constraints kept as notes, never as a
technical story.

**The request.**

```text
The newsletter library must follow the provider/adapter pattern, with no
vendor logic in its core: a NewsletterProvider interface every adapter
implements, a NewsletterService that injects the provider. Write a concrete
adapter (Mailchimp). API key and list id come from the environment.
```

**Step 4 — the questions, one per turn.** Nothing in the request says who
gets what from it, and `product.md` has two personas. First question, header
`Value`: "What does a user get from this library?" with the options "Sign up
to the newsletter from the site", "Receive transactional emails", and room for
another answer. The developer: "there's a homepage section to sign up". Second
question, header `Persona`: "Who signs up?" — "Visitor (signed in or not)",
"Signed-in customer only". The developer: "anyone".

**The draft.**

```markdown
---
id: US-01
title: Sign up to the newsletter from the homepage
type: US
products: [site]
---

**User Story**
As a visitor, I want to sign up to the newsletter from the homepage, so that I hear about new offers without having to look for them.

**Outcome**
Any visitor, signed in or not, can leave their email in the homepage section and is added to the newsletter audience.

**Acceptance Criteria**
**Scenarios**

**Scenario:** signing up
**Given** a visitor on the homepage
**When** they sign up with a valid email
**Then** they see the loading indicator and cannot submit twice
**And** once processing ends the indicator disappears
**And** they are told the sign-up succeeded

**Scenario:** an invalid email
**Given** a visitor on the homepage
**When** they sign up with an email that is not valid
**Then** they are told the email is not valid
**And** nothing is sent

**Scenario:** sign-up fails
**Given** a visitor on the homepage
**And** the system cannot register the sign-up
**When** they sign up with a valid email
**Then** they see the loading indicator and cannot submit twice
**And** once the attempt ends the indicator disappears
**And** they are told it failed
**And** the sign-up is available again, with their email still there

**Additional Notes**
- The integration follows a provider/adapter design: no vendor logic in the core, one adapter per provider, Mailchimp first
- The provider's credentials come from the environment
```

The architecture survives — as constraints on how the story is built, which
is where `sdd` will read them.

## Example 3 — seven scenarios, kept whole

**What it teaches:** the atomicity exception. Seven scenarios, and no split,
because every cut tried produces a piece that does not run. The technical
specifications the developer gave stay, as observable behaviour in the
scenarios and as constraints in the notes.

**The request.** Refine the "Notify me" story on product pages that are sold
out or coming soon: integrate with Mailchimp (audience "Newsletter"); do not
create a new record for an existing email, add a product tag instead; send
the product id, title, image URL, short description, destination, status and
URL as merge tags; the price as a plain number; a mandatory privacy checkbox;
on success, a thank-you message replaces the form.

**The judgement.** Workflow Steps (the form, then the sync) and Business Rule
Variations (deduplication apart) were both tried: a form that does not send,
or a send that does not record the interest, is a piece of engine. The story
stays whole, and the approval says so in one sentence.

```markdown
---
id: US-01
title: Notify me when an unavailable product comes back
type: US
products: [shop]
---

**User Story**
As an interested visitor, I want to sign up for updates on a product that is not available, so that I am contacted with a tailored offer when it can be booked.

**Outcome**
A visitor on a sold-out or coming-soon product page becomes a profiled lead in the marketing audience.

**Acceptance Criteria**
**Scenarios**

**Scenario:** the sign-up box appears only when the product is unavailable
**Given** a visitor on a product page
**When** the product is sold out or coming soon
**Then** they see the box to sign up for updates, with name, email and privacy consent

**Scenario:** privacy consent is required
**Given** a visitor who filled in the box
**When** they submit it without accepting the privacy policy
**Then** the submission is refused and they are told why

**Scenario:** the product reaches the marketing audience
**Given** a submission in progress
**When** the interest is recorded
**Then** the marketing audience holds the email with the product's tag and its id, title, image, short description, destination, status and page link

**Scenario:** the price is a plain number
**Given** a recorded interest
**When** the marketing team reads its price
**Then** the price is a number with no currency symbol

**Scenario:** an email already in the audience
**Given** an email already in the marketing audience
**When** it signs up for another product
**Then** the existing contact gains the new product's tag and keeps the previous ones

**Scenario:** success
**Given** a visitor with valid data
**When** they submit the box
**Then** they see the loading indicator and cannot edit the fields
**And** once processing ends the indicator disappears
**And** the box is replaced by a thank-you message

**Scenario:** the submission fails
**Given** a visitor with valid data
**And** the system cannot record the interest
**When** they submit the box
**Then** they see the loading indicator and cannot edit the fields
**And** once the attempt ends the indicator disappears
**And** they are told it failed
**And** the fields are editable again and the submission is available again

**Additional Notes**
- Provider: Mailchimp, audience "Newsletter"; the product data travels as merge tags
- Check the merge-tag mapping on the Mailchimp side before development
```

## Example 4 — a time rule kept in scenarios, seeing apart from doing

**What it teaches:** one dense sentence with two actors and a time variable.
The effective date stays in the scenarios of the story it belongs to — a
single rule, not a variant — and, for the second actor, what they can still
see is split from what they can no longer do.

**The request.**

```text
As an area manager, I want to change which doctors are assigned to my reps.
The rep will still be able to look up the earlier scientific training visits
to the doctors they no longer have in their visibility, but will no longer be
able to record visits on them from the date I set as the start of the new
visibility.
```

**The shape.** One bounded capability — moving doctors between reps — with
two personas: a Feature with four stories. On the area manager's side, read
vs write: seeing the current assignments, then reassigning. On the rep's
side, the two consequences the request names: what they can still see, and
what they can no longer do. `product.md` has no product index, so the drafts
have no `products`.

```markdown
---
id: US-02
title: Reassign a doctor from a start date
type: US
relations:
  "FEATURE-01":
    title: "Doctor reassignment"
    type: FEATURE
    relationType: PARENT
    reason: "the feature this story belongs to"
  "US-01":
    title: "See the doctor assignments of my reps"
    type: US
    relationType: BLOCKED_BY
    reason: "the reassignment starts from the list of current assignments"
---

**User Story**
As an area manager, I want to move a doctor from one of my reps to another from a start date, so that I can plan territory changes ahead without interrupting the current work.

**Outcome**
An area manager can schedule a doctor's move between their reps: the current rep keeps the doctor until the start date, the new rep has them from that date on.

**Acceptance Criteria**
**Scenarios**

**Scenario:** reassigning a doctor
**Given** an area manager who chose a new rep and a start date from today on for a doctor
**When** they confirm the reassignment
**Then** they see the loading indicator and cannot confirm twice
**And** once processing ends the indicator disappears
**And** they are told the reassignment was saved
**And** the assignments show the doctor with the new rep from the start date

**Scenario:** a start date in the past
**Given** an area manager reassigning a doctor
**When** they confirm with a start date before today
**Then** the reassignment is refused
**And** they are told the start date cannot be in the past

**Scenario:** before a future start date
**Given** a doctor reassigned to a new rep from a future start date
**When** the area manager looks at the assignments before that date
**Then** the doctor is still with the current rep
**And** the coming move shows with its start date

**Scenario:** the reassignment fails
**Given** an area manager who chose a new rep and a start date from today on for a doctor
**And** the system cannot save the reassignment
**When** they confirm the reassignment
**Then** they see the loading indicator and cannot confirm twice
**And** once the attempt ends the indicator disappears
**And** they are told it failed
**And** the reassignment is available again, with the new rep and the start date still there

**Open points**
- To confirm: should a rep be told when one of their doctors is reassigned, or when they receive one?
```

```markdown
---
id: US-04
title: Record visits only on assigned doctors
type: US
relations:
  "FEATURE-01":
    title: "Doctor reassignment"
    type: FEATURE
    relationType: PARENT
    reason: "the feature this story belongs to"
  "US-02":
    title: "Reassign a doctor from a start date"
    type: US
    relationType: BLOCKED_BY
    reason: "the block starts from the start date the reassignment sets"
---

**User Story**
As a rep, I want to record new visits only on the doctors assigned to me on the visit date, so that every visit I record belongs to my territory.

**Outcome**
From a reassignment's start date, the previous rep can no longer record visits on that doctor; before it, they work as usual.

**Acceptance Criteria**
**Scenarios**

**Scenario:** the start date has come
**Given** a rep whose doctor is reassigned to another rep from a date already reached
**When** they plan a new visit
**Then** that doctor is not among the doctors they can choose

**Scenario:** the start date is still ahead
**Given** a rep whose doctor is reassigned to another rep from a future date
**When** they plan a new visit on a date before the start date
**Then** they can choose the doctor
**And** they can save the visit

**Scenario:** a visit on or after the start date
**Given** a rep whose doctor is reassigned to another rep from a future date
**And** they chose that doctor for a new visit
**When** they set the visit on the start date or later
**Then** the visit is refused
**And** they are told the doctor belongs to another rep from that date

**Open points**
- To confirm: with a future start date the current rep keeps working on the doctor until the day of the change — is that the intended behaviour?
- To confirm: once the start date has come, can the rep still record a visit they made before it, or is it lost?
```

The other two, in release order:

- `US [US-01] See the doctor assignments of my reps` — Operations, the read side: the area manager's reps with the doctors assigned to each, through the loading cycle (the list, no assignments, the loading error with its retry action), plus one retry scenario. It ships alone as a view of the territory.
- `US [US-03] See past visits to doctors no longer assigned` — Business Rule Variations on the rep's side, read only: the rep's visit history keeps the visits to doctors reassigned elsewhere, and a search by the doctor's name finds them. Only the history list: opening a past visit is the existing visit detail, which this request does not change, so it goes in the story's **Out of Scope** as `not planned`. Assumption: the rep sees only the visits they made, not those of the new rep.

**The approval.**

```
FEATURE [FEATURE-01] Doctor reassignment
├─ US [US-01] See the doctor assignments of my reps — 4 scenarios — split: Operations (CRUD)
├─ US [US-02] Reassign a doctor from a start date — 4 scenarios, blocked by "See the doctor assignments of my reps" — split: Operations (CRUD) — da dettagliare
│    To confirm: should a rep be told when one of their doctors is reassigned, or when they receive one?
├─ US [US-03] See past visits to doctors no longer assigned — 2 scenarios — split: Business Rule Variations
└─ US [US-04] Record visits only on assigned doctors — 3 scenarios, blocked by "Reassign a doctor from a start date" — split: Business Rule Variations — da dettagliare
     To confirm: with a future start date the current rep keeps working on the doctor until the day of the change — is that the intended behaviour?
     To confirm: once the start date has come, can the rep still record a visit they made before it, or is it lost?
```

Judgement calls, one sentence each:

- The start date stays in the scenarios of the reassignment: it is a single rule, not a variant — a reassignment without it has no meaning — so Business Rule Variations would cut out a story that cannot ship alone.
- What the previous rep can still see and what they can no longer do are two stories: the same persona with opposite intents, continuity against restriction, each with its own test.
- The block hides the doctor rather than showing them disabled: nothing visible promises an action that is not there.

## Example 5 — a coercive rule with its own persona

**What it teaches:** separating what a user wants to do (sync) from what the
business imposes on them (stop working on stale data), with a different
persona for the second story; a vague "3 days" made measurable as 72 hours;
and the no-connection case as a scenario of its own.

**The request.**

```text
As a seller, I must be able to start the sync of the data the app uses
offline, so that I work with up-to-date data. The system must stop me from
doing my usual work when the data on my device is older than 3 days.
```

**The shape.** Workflow Steps: the sync first, then the rule that
presupposes it — the sync is the only way out of the block. Two stories under
a Feature. The rule is not the seller's wish but the business's: `product.md`
names a compliance officer who owns the commercial rules sellers work under,
and that is the persona of the second story.

```markdown
---
id: US-01
title: Sync offline data
type: US
relations:
  "FEATURE-01":
    title: "Offline data sync"
    type: FEATURE
    relationType: PARENT
    reason: "the feature this story belongs to"
---

**User Story**
As a seller, I want to start the sync of my offline data, so that I work in the field with up-to-date information.

**Outcome**
A seller can refresh the data on their device whenever they choose, and always sees when it was last updated.

**Acceptance Criteria**
**Scenarios**

**Scenario:** the sync completes
**Given** a seller with a connection
**When** they start the sync
**Then** they see the loading indicator and cannot start the sync again meanwhile
**And** once processing ends the indicator disappears
**And** they are told the sync completed
**And** the last update shows the new date and time

**Scenario:** the sync fails
**Given** a seller with a connection
**And** the system cannot complete the sync
**When** they start the sync
**Then** they see the loading indicator and cannot start the sync again meanwhile
**And** once the attempt ends the indicator disappears
**And** they are told it failed
**And** the sync is available again

**Scenario:** no connection
**Given** a seller with no connection
**When** they start the sync
**Then** the sync does not start
**And** they are told to connect before syncing

**Risks**
- Many sellers syncing large volumes at the same time could slow the sync down; an incremental sync would mitigate it — for the development team to assess
```

```markdown
---
id: US-02
title: Block work on offline data older than 72 hours
type: US
relations:
  "FEATURE-01":
    title: "Offline data sync"
    type: FEATURE
    relationType: PARENT
    reason: "the feature this story belongs to"
  "US-01":
    title: "Sync offline data"
    type: US
    relationType: BLOCKED_BY
    reason: "the only way out of the block is the sync"
---

**User Story**
As a compliance officer, I want sellers to stop working on offline data older than 72 hours, so that no order or contract rests on price lists, customer records or stock that are no longer valid.

**Outcome**
A seller whose last completed sync is more than 72 hours old cannot do their usual work until they sync.

**Acceptance Criteria**
**Scenarios**

**Scenario:** the data is older than 72 hours
**Given** a seller whose last completed sync was more than 72 hours ago
**When** they open the app
**Then** their usual work is blocked, and the block cannot be dismissed
**And** they are told the data is out of date and a sync is required to go on
**And** the sync is the only action available

**Scenario:** syncing lifts the block
**Given** a seller blocked by out-of-date data
**When** the sync completes
**Then** the block is lifted
**And** they are back to their usual work

**Scenario:** the data is 72 hours old or less
**Given** a seller whose last completed sync was 72 hours ago or less
**When** they open the app
**Then** they reach their usual work with no block

**Scenario:** blocked with no connection
**Given** a seller blocked by out-of-date data
**And** they have no connection
**When** they start the sync
**Then** they are told to connect before syncing
**And** the block stays

**Additional Notes**
- Opening the app includes coming back to it after it was in the background

**Assumptions**
- The 72 hours are measured on the device's clock, assumed to be aligned with the network
- The block stops new orders and new customers but keeps the drafts already saved on the device

**Open points**
- To confirm: a seller blocked with no connection cannot work until they reach a network — is that acceptable, or is a grace period needed?
```

**The approval.**

```
FEATURE [FEATURE-01] Offline data sync
├─ US [US-01] Sync offline data — 3 scenarios — split: Business Rule Variations
└─ US [US-02] Block work on offline data older than 72 hours — 4 scenarios, blocked by "Sync offline data" — split: Business Rule Variations — da dettagliare
     To confirm: a seller blocked with no connection cannot work until they reach a network — is that acceptable, or is a grace period needed?
```

Judgement calls, one sentence each:

- The block is a story of its own, with the compliance officer as persona: the seller wants to sync, the business wants stale work stopped, and one story would mix the two intents and pass five scenarios.
- "3 days" became 72 hours from the last completed sync, so every outcome passes or fails.
