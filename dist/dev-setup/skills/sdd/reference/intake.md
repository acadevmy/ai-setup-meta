# Intake — task, branch, status, brief

Steps 1 to 4 of the flow: from "start this task" to a working branch with the
task in progress, the developer looking at the brief, and the flow's phases on
screen as a task list. The judgement calls
here are two questions — the task and the fork point — and a script does the
rest. The tracker calls follow
`${CLAUDE_PLUGIN_ROOT}/reference/tracker-contract.md`, the fork point
`${CLAUDE_PLUGIN_ROOT}/reference/fork-point.md`; the turn rule for every
question here is in `${CLAUDE_PLUGIN_ROOT}/reference/turn-discipline.md`.

## Index

- [1. Task selection](#1-task-selection)
- [2. The working branch](#2-the-working-branch)
- [3. Task status, and the clock](#3-task-status-and-the-clock)
- [4. The brief, and what is already on disk](#4-the-brief-and-what-is-already-on-disk)
- [The phase list](#the-phase-list)

## 1. Task selection

**With a task id in `$ARGUMENTS`** (e.g. `DE-123`): read it through the
`tracker` agent (`INTENT: read`, `PARAMS: task_id: <id>`). On `STATUS: error`,
tell the developer and stop.

A task that comes back in `BACKLOG` was never planned: before the branch
exists, put it through the backlog gate in
`${CLAUDE_PLUGIN_ROOT}/reference/tracker-contract.md` — ask whether to
implement it anyway, and **end the turn on the tool call**. Declined → stop,
leaving the task exactly where it was. Confirmed → carry on: step 3's status
move is the one the developer just authorised, and the rest of the flow is
unchanged.

**Without one**: resolve the task list id as the tracker contract describes,
then list what is available:

- `INTENT: filter`, `PARAMS: list_id: <LIST_ID>, status: READY`,
  plus `tag: <product tag>` in a monorepo whose `product.md` index maps the
  folder you are in to a product — the developer's backlog, not every
  product's;
- on `STATUS: error`, tell the developer and stop;
- take the first 5 results sorted by priority (1 = urgent … 4 = low);
- present them with `AskUserQuestion`:

  ```json
  AskUserQuestion({
    "questions": [{
      "question": "Which task do you want to pick up?",
      "header": "Task",
      "options": [
        { "label": "[DE-123] Task title", "description": "Priority: Urgent" },
        { "label": "[DE-124] Task title", "description": "Priority: High" }
      ],
      "multiSelect": false
    }]
  })
  ```

- **end the turn on the tool call**;
- read the chosen task in full (`INTENT: read`).

From the result, keep `key`, `name`, `description` (in full, as the agent
returned it), `priority`, `task_id`, `url` and `tags`. Everything downstream
refers to these.

**Read the description's format** with `parse-story.sh`, as "The story format"
in the tracker contract says, and keep `FORMAT`, `SCENARIOS` and
`OPEN_POINTS`:

- `epic` or `feature` → stop here, before the branch: list its features or
  stories and point to one of them, or to `/dev-setup:multi-sdd --from-epic
  <key>`;
- `story` with open points, or the `da dettagliare` tag → the open-points gate
  of the same contract, ending the turn on it. Answers given there are carried
  into the discovery as constraints; **Leave it** stops with the task
  untouched;
- `story` otherwise, or `other` → carry on. Step 5 receives `FORMAT` and
  `SCENARIOS` with the task context.

## 2. The working branch

The script names the branch and resolves the default fork point, the developer
confirms the fork point, and the script creates the branch. First, report only
— no `--create`:

```bash
bash "${CLAUDE_PLUGIN_ROOT}/scripts/sdd-start.sh" \
  --task <key> --type <feat|fix|chore> [--context <area>] \
  --title "<name, in English>" --json
```

The type comes from the task: a feature → `feat`, a bug → `fix`, maintenance →
`chore`. The context is the one area the task touches (`auth`, `billing`) —
leave it out when there is no single one. The title goes in **English** even
when the task is written in another language: translate it. The script
slugifies it, keeps the id verbatim (`feat(auth)/DE-123_add-user-auth` — the
spec lookup and the merge request title read it back out of the branch name),
and resolves `BASE_BRANCH` — the branch HEAD forked from most recently, never a
hard-coded `main`.

`BRANCH_EXISTS: true` means the task already had a branch: re-run the call with
`--create` (it checks the branch out, plus `--stop <value>` when `$ARGUMENTS`
carries one), skip the question below — the fork point was decided when the
branch was born — and say the task is being resumed; step 4 will show how far
it got. What `STOP_POINT` decides on a resume is in `stop-point.md`, "Saving
the answer".

Otherwise confirm the fork point, as
`${CLAUDE_PLUGIN_ROOT}/reference/fork-point.md` defines it: the resolved
`BASE_BRANCH` is the default and the first option, never the decision. Ask it
for `<BRANCH>`, and in the **same** `AskUserQuestion` call the two stop-point
questions from `stop-point.md` — one call, then the turn ends on it. A
`--stop <value>` in `$ARGUMENTS` already answers those two: ask the fork point
alone.

Then create the branch from the answer:

```bash
bash "${CLAUDE_PLUGIN_ROOT}/scripts/sdd-start.sh" \
  --task <key> --type <type> [--context <area>] --title "<name, in English>" \
  --base <the chosen ref> --stop <the chosen stop point> --create --json
```

Never run `git checkout`/`git pull` by hand in place of these calls: a wrong
fork point makes every diff downstream cover two branches' work. Report
`BRANCH` and `BASE_BRANCH` from the output.

With `--worktree`, the order matters: resolve and confirm the fork point **in
the main checkout** — the report-only call and the question above — then
enter the worktree named after the task, and only there run the `--create`
call with `--base <the chosen ref>` and `--stop <the chosen stop point>`. A fresh worktree forks from the remote default, so
its local HEAD is not a fork point worth resolving.
`${CLAUDE_PLUGIN_ROOT}/reference/worktree.md` covers the rest — the dependency
install, the port, the overlap warning.

## 3. Task status, and the clock

`INTENT: update`, `PARAMS: task_id: <task_id>, status: IN PROGRESS`.

For a task found in `BACKLOG` at step 1, this is the move the developer
authorised through the backlog gate — never make it without that answer.

Then start the clock that marks the task as in play here — unmeasured, so it
never posts a duration (an interactive task's elapsed time is not its work
time):

```bash
bash "${CLAUDE_PLUGIN_ROOT}/scripts/task-clock.sh" --task <key> --start --json
```

`STARTED_AT` goes in the brief below. A `REASON: already-running` means this
task was here before and its first stamp stands — say the task is being
resumed. The work clock
section of the tracker contract holds the rest.

## 4. The brief, and what is already on disk

```bash
bash "${CLAUDE_PLUGIN_ROOT}/scripts/check-prerequisites.sh" --json
bash "${CLAUDE_PLUGIN_ROOT}/scripts/detect-stack.sh" --json
```

`COMMANDS_SOURCE: none` from the second means the project declares no quality
command and detection found none: nothing will lint, type-check or test this
work. Say so now, in one line — not in the closing summary, where it would be
news too late — and point at `/dev-setup:setup`, whose step 3b declares them.
It is not a stop: a person is here to judge the work.

`SPEC` and `SPEC_STATUS` say whether this task has been here before, and that
decides where the flow actually starts:

| `SPEC_STATUS` | Start at |
|---|---|
| empty (no spec) | step 5, discovery |
| `draft` | step 7, `sdd-plan` — the spec exists and was never approved |
| `approved` | step 8, `sdd-dev` |
| `implemented` | step 9, closure — say so first, the work may already be done |

`approved` with a non-empty `CHANGED_FILES` is a run that stopped between
development and closure — at a stop point, or not. Files under `.specs/`
do not count: the spec alone is what the **Spec** stop point leaves. Say so, show the changed files, and ask whether the
implementation is complete — complete → step 9; not yet → step 8, which picks
the plan up where it left off. Never silently redo development over a diff
that already exists.

Never re-run discovery over a spec that exists. Say which step you are starting
from and why, then show the brief.

When the task meets `quick`'s bar — at most three files, and no new component,
dependency or public interface — the brief says so with the exact command:
`Route: looks like quick — /dev-setup:quick <key>`. Then the flow goes on
in `sdd`, as launched: it never moves itself to a lighter flow, and the choice
stays with the developer, who can stop here and type the command. Under the bar
or not, nothing is asked. Leave the line out when the task does not meet it.

```
Task:     DE-123 — Task title
Priority: High
Branch:   feat(auth)/DE-123_add-user-auth  (base: origin/next)
Status:   IN PROGRESS  (clock started 2026-09-18 14:03)
Spec:     .specs/DE-123-add-user-auth.md (approved) — or "none yet"
Stop at:  Merge request  (saved — /dev-setup:sdd DE-123 --stop <value> changes it)
Route:    looks like quick — /dev-setup:quick DE-123   ← only under quick's bar

Description:
<the task description, as the agent returned it>
```

## The phase list

Once the brief is shown, publish the flow's phases as the session's task list,
so the developer sees where the run is without reading the chat: `TaskCreate`
for each phase and `TaskUpdate` to move it, or `TodoWrite` with the whole list
where that is the task-list tool the session has.

The phases are the steps of the flow, with the closure split where the stop
points split it:

| Phase | Steps |
|---|---|
| Intake | 1–4 |
| Discovery | 5 |
| Spec | 6 |
| Approval | 7 |
| Development | 8 |
| Gates | closure 1–5 |
| the commit step, named after the stop point | closure 6, and 7–9 when the stop point reaches them |

The list ends where the saved stop point ends the run — a list promising a
merge request this run will not open is the opposite of visible:

| Stop point | The list ends on |
|---|---|
| `spec` | Approval — nothing past it |
| `development` | Development |
| `review` | Gates — nothing past it |
| `commit` | Commit |
| `push` | Commit and push |
| `merge-request` | Commit and merge request |

- **Intake is created completed**: the brief is where it ends.
- **On a resume, the phases already passed are created completed** — every
  phase before the step the table in step 4 starts at.
- **Mark each phase in progress when it starts and completed when it ends**,
  one in progress at a time. A phase that ends the run — the stop point — is
  completed before the final report.
- **Between tool calls, write at most one line of commentary.** The list says
  where the run is; the chat does not have to.
