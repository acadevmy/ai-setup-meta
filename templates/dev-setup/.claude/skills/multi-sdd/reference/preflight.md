# Phase A — the pre-flight

Everything a person has to decide, decided before any run starts. One task at a
time, in the order they were given: all of task A's questions, then all of task
B's. Every question here follows
`${CLAUDE_PLUGIN_ROOT}/reference/turn-discipline.md` — after you ask, the turn
ends.

## Index

- [The intake](#the-intake)
- [Triage — is this even a fan-out task?](#triage--is-this-even-a-fan-out-task)
- [The only questions worth asking](#the-only-questions-worth-asking)
- [Where the answers go](#where-the-answers-go)
- [The overlap warning](#the-overlap-warning)
- [The fork point](#the-fork-point)
- [The instances](#the-instances)
- [The board](#the-board)

## The intake

**First, the commands — once for the whole set**, before any task is read.
Whichever tasks are in it, the project either can check the runs' work here or
it cannot:

```bash
bash "${CLAUDE_PLUGIN_ROOT}/scripts/quality-preflight.sh" --require-declared --allow-unavailable --json
```

Keep `UNAVAILABLE`, `UNAVAILABLE_REASON` and `OUTPUT` for the launch: a command
this environment cannot run does not stop the set — say so in one line, and
every run reports it as unverified.

Any non-zero exit → print `REASON` and `OUTPUT` and stop. No run starts and no
task is read or touched — the board stays as `multi-preflight.sh`'s exit 3
leaves it. `${CLAUDE_PLUGIN_ROOT}/reference/run-outcomes.md`, "When the run
does not start", says what fixes it.

**Ids on the command line.** Read each one through the `tracker` agent —
`INTENT: read`, `PARAMS: task_id: <id>`, per
`${CLAUDE_PLUGIN_ROOT}/reference/tracker-contract.md`. Keep `key`, `name`,
`description` **verbatim**, `url` and `task_id`.

A task that comes back in `BACKLOG` was never planned: put it through the
contract's backlog gate — ask, end the turn. Confirmed, it stays in the set
and moves to `IN PROGRESS` at launch like the others. Declined, it drops out
of the set with the board untouched — rerun `multi-preflight.sh` with the ids
that remain, and zero remaining is a refusal like any other.

**Epics and open points.** Read each description's format with
`parse-story.sh` ("The story format" in the contract). An `epic` or a
`feature` among the ids is not a task: it drops out of the set, and the
message names `--from-epic <id>`. A story with open points — or the `da dettagliare` tag —
goes through the contract's open-points gate here, before anything starts:
**answer them now** and the answers travel to its run, appended to the
description it receives under a final `**Answers to open points**` section;
**go ahead** and the run records each one in `openPoints`; **leave it** drops
it from the set, board untouched. Never let a run discover an open point the
developer could have answered in this phase.

**`--from-epic <id>`.** Read the epic (`INTENT: read`): its `subtasks` are the
candidates. The id may also be a feature, whose subtasks are its stories; an
epic whose subtasks are features gives the stories of its features instead —
read each feature in the epic's order and take its subtasks. Keep the stories not yet `DONE` whose `blocked_by` names no other
story still open in the epic — a blocked story cannot run beside the one it
waits on — and say which ones wait, and on what. Take at most the cap, in the
epic's order, then run the gate again with their ids, one quoted `--task`
each, and read each one in full as above.

**`--from-sprint <n>`.** Resolve the list id as the contract describes, then
`INTENT: filter`, `PARAMS: list_id: <LIST_ID>, status: READY`
(plus `tag: <product tag>` when `product.md`'s index maps the current folder
to a product). Sort by `priority` ascending — `1` is urgent — and take the first `n`. Then run
the gate again with the ids you got, one quoted `--task` each:

```bash
bash "${CLAUDE_PLUGIN_ROOT}/scripts/multi-preflight.sh" --json --task "DE-1" --task "DE-2"
```

Nothing in `READY` means zero ids, which that call refuses: say so and stop. No
run, no board write. This is why the intake goes back through the gate rather
than trusting the count — the board decides how many there really were.

## Triage — is this even a fan-out task?

For each task, estimate the files it will touch — you need that estimate anyway,
both for the overlap check and to judge the bar — and say which side of `quick`
it falls on:

- **at most three files, no new component, dependency or public interface** →
  it is a `quick` task. A whole autonomous run for a one-line fix costs a spec,
  three verifiers and a worktree to save four turns.
- **anything larger** → it belongs in the fan-out.

Propose, then let the developer decide with `AskUserQuestion`, header `Route`:
**Fan it out** or **Drop it — I will `quick` it**. Never reroute silently in
either direction: the command they typed is the decision, and this is only the
chance to revise it before five runs start.

## The only questions worth asking

Ask about the decisions **no agent can invent**: which of two behaviours the
product wants, what a limit or a default should be, whether existing records are
migrated, who is allowed to do the thing. These are business calls, and inventing
one produces a merge request built on a guess nobody made.

Do not ask about anything the codebase, the rules or the spec can settle — which
pattern, how to structure it, what to name it, which library is already there.
The spec agent decides those and the three reviewers improve them; asking here
just spends the developer's attention twice.

One question at a time, and end the turn on it. A task with nothing genuinely
open is the normal case: say so in one line and move to the next task.

## Where the answers go

An answer nobody carries is a question nobody should have asked. Append what the
developer said to the `description` you pass that task's run, marked for what it
is:

```
<the description, verbatim>

## Answered at pre-flight
- <the question> → <their answer, their words>
```

The spec agent reads that block as part of the task, so the decision lands in the
spec instead of in `toConfirm`, and the `scope` reviewer checks the spec against
it. Never edit the task on the board to record this.

## The overlap warning

Once every task has passed triage, one call compares them — the estimates from
the triage, and the worktrees already in flight, in the same comparison:

```bash
bash "${CLAUDE_PLUGIN_ROOT}/scripts/worktree-info.sh" --json \
  --impact "DE-1=src/auth/token.service.ts,src/app.module.ts" \
  --impact "DE-2=src/billing/plan.service.ts,src/app.module.ts"
```

`OVERLAP_COUNT` greater than zero means `OVERLAPS` names files more than one
declarer claims, with the tasks or branches that claim them:

```
src/app.module.ts	DE-1,DE-2
```

Show every line and ask with `AskUserQuestion`, header `Overlap`: **Start them
all** — the rebase is expected rather than discovered — or **Drop one** and name
which. In a single interactive flow this is only a warning; here it earns a stop,
because dropping a task now costs nothing, and two autonomous branches that
rewrote the same file cost a reviewer twice.

## The fork point

The last thing phase A decides, and the one every run inherits. Resolve the
default first:

```bash
bash "${CLAUDE_PLUGIN_ROOT}/scripts/check-prerequisites.sh" --json
```

`TASK_ID` empty means the session sits on a long-lived branch and `BRANCH` is
the resolved base; `TASK_ID` present means it sits on a task branch already and
`BASE_BRANCH` is. Then confirm it as
`${CLAUDE_PLUGIN_ROOT}/reference/fork-point.md` defines the question — the
resolved ref is the default and the first option, the turn ends on the tool
call. Ask it for "the runs". The answer is what `fan-out.md` passes as
`baseBranch` to every one of them, verbatim.

**One question for the whole set**, asked once, not once per task: the fork
point belongs to the project and not to the task, the overlap warning above
only means something while the tasks share one base, and `n` runs answered `n`
times is the braiding this command exists to avoid. A task that genuinely needs
a different base is a stacked task — run it on its own with `sdd` or
`auto-sdd`.

## The instances

Only when `.claude/parallel.json` in the main checkout has a `new` command: the
project can run on several worktrees at once, each with its own ports, `.env`,
containers and dependencies. Then `parallel` prepares each run's worktree, and
the run develops in it instead of in one the harness makes bare — so its agents
can start the project without colliding, and the developer can try every
result the moment it lands.

**Ask it in the fork-point call**, as a second question, so it costs no stop of
its own:

```json
{ "question": "Prepare each run's worktree with parallel?",
  "header": "Worktrees",
  "options": [
    { "label": "Yes, with parallel (Recommended)",
      "description": "Each run gets its own ports, .env and dependencies, and can be started as it lands" },
    { "label": "No, the run's own worktree",
      "description": "Bare worktrees made by the harness: faster to start, nothing to run them with" }
  ],
  "multiSelect": false }
```

On a yes:

1. **The branch of each task**, from the main checkout, without `--create`:

   ```bash
   bash "${CLAUDE_PLUGIN_ROOT}/scripts/sdd-start.sh" --json --task <key> \
     --type <branchType> --title "<the task title, in English>" --base <fork point>
   ```

   `BRANCH` is the name; nothing is created.
2. **Who runs `new`.** Each task's command is the `new` command of
   `parallel.json`, then the branch in single quotes, then `--from <fork
   point>`. It writes `.env`, which the sandbox denies, so ask the script
   whether the project lets you run it:

   ```bash
   bash "${CLAUDE_PLUGIN_ROOT}/scripts/parallel-guard.sh" --json
   ```

   - **`GUARDED` true, and the session not in auto mode** → run it yourself,
     one Bash call per task, from the main checkout, inside the sandbox: the
     command is excluded from it, and the `ask` rule puts each run in front of
     the developer. A declined one is that task's line to run, below.
   - **Otherwise** → one line for the developer, every task chained with `&&`,
     in their terminal or after `!`. Say why in one sentence: `REASON`, or auto
     mode, where the approval would not reach a person. **The turn ends on that
     line.**

   Either way it installs as many times as there are tasks, before any run
   starts.
3. **Once the worktrees exist**, map each branch to its worktree:

   ```bash
   git worktree list --porcelain
   ```

   The `worktree` line above `branch refs/heads/<BRANCH>` is that task's
   `worktreePath`. A task whose branch has no worktree launches without one,
   on the harness's, and the ledger says so.

On a no, or with no `parallel.json`, nothing here happens and every run makes
its own worktree, as before.

## The board

Phase A writes nothing to it. A task the developer drops has to come out of the
pre-flight exactly as it went in, so the `READY → IN PROGRESS` move happens at
launch, per task, in `fan-out.md`.
