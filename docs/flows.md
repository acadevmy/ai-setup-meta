# Flows

Every flow and action of the `dev-setup` plugin, drawn. This page answers one
question: **what happens, in what order, and where does a person decide?** The
why behind each design is in [developer-guide.md](./developer-guide.md) and in
`AGENTS.md`; the exact behaviour is in the skills under
`templates/dev-setup/.claude/skills/`, which win over this page if the two ever
disagree.

**How to read the diagrams.**

| Shape or colour | Means |
|---|---|
| 🟨 yellow box | **a stop** — the flow asks the developer and ends its turn |
| 🟥 red box | **a checkpoint enforced by a rule**, not by the model: an `ask` permission rule or the commit gate |
| 🟦 blue box | a deterministic script (`*.sh`) — no model judgement |
| 🟩 green box | an isolated agent or a background workflow |
| ⬜ rounded box | the start or the end of a flow |

## Index

1. [Which command, when](#1-which-command-when)
2. [The task on the board](#2-the-task-on-the-board)
3. [setup — configuring a project](#3-setup--configuring-a-project)
4. [story — writing the input](#4-story--writing-the-input)
5. [kickoff — from an idea to a branch](#5-kickoff--from-an-idea-to-a-branch)
6. [grill-me — turning a plan into decisions](#6-grill-me--turning-a-plan-into-decisions)
7. [sdd — the interactive flow](#7-sdd--the-interactive-flow)
8. [quick — the fast path](#8-quick--the-fast-path)
9. [verify and review — the two checks](#9-verify-and-review--the-two-checks)
10. [distill — explaining a branch](#10-distill--explaining-a-branch)
11. [auto-sdd — one task, unattended](#11-auto-sdd--one-task-unattended)
12. [multi-sdd — up to five tasks at once](#12-multi-sdd--up-to-five-tasks-at-once)
13. [auto-dev — headless, on a job runner](#13-auto-dev--headless-on-a-job-runner)
14. [devcontainer — the runner's container](#14-devcontainer--the-runners-container)
15. [parallel — several instances side by side](#15-parallel--several-instances-side-by-side)
16. [The hooks — what fires on its own](#16-the-hooks--what-fires-on-its-own)
17. [The mod — the band and /dev-setup](#17-the-mod--the-band-and-dev-setup)
18. [Where a person is always in front](#18-where-a-person-is-always-in-front)
19. [Maintaining the plugin](#19-maintaining-the-plugin)

---

## 1. Which command, when

```mermaid
flowchart TD
    A(["New work"]) --> B{"Is there a task<br/>on the board?"}
    B -- "No, only an idea" --> C{"Is the idea<br/>still loose?"}
    C -- Yes --> GM["/dev-setup:grill-me<br/>stress-test the idea"]
    GM --> KO
    C -- No --> KO["/dev-setup:kickoff<br/>idea to branch and spec"]
    B -- "No, it has to be written first" --> ST["/dev-setup:story<br/>story or epic on ClickUp"]
    ST --> B
    B -- Yes --> D{"At most 3 files and<br/>no new component,<br/>dependency or interface?"}
    D -- Yes --> Q["/dev-setup:quick"]
    D -- No --> E{"Who drives it?"}
    E -- "Me, interactively" --> S["/dev-setup:sdd"]
    E -- "Nobody, one task" --> AS["/dev-setup:auto-sdd"]
    E -- "Nobody, 2 to 5 tasks" --> MS["/dev-setup:multi-sdd"]
    E -- "A job runner,<br/>no session at all" --> AD["/dev-setup:auto-dev-select<br/>then /dev-setup:auto-dev"]

    classDef cmd fill:#eef6ff,stroke:#3b82f6,color:#111
    class GM,KO,ST,Q,S,AS,MS,AD cmd
```

Around those, the commands that are not entry points:

| Command | When |
|---|---|
| `/dev-setup:setup` | once per project, and again to UPDATE it to a new plugin version |
| `/dev-setup:review` | a code review of the current branch, on its own |
| `/dev-setup:distill` | a write-up of the branch for whoever reviews it |
| `/dev-setup:parallel` | running several worktrees of the project at the same time |
| `/dev-setup:devcontainer` | only for projects whose unattended runs move to GCP |
| `/dev-setup` | the status pane: clocks, session status, context, usage, runs (the mod) |

---

## 2. The task on the board

Every flow speaks six canonical statuses. The board's own names (`sprint`,
`code review`, Linear's `Todo`) are mapped in `.claude/tracker.json`, and only
the `tracker` agent ever sees them.

```mermaid
stateDiagram-v2
    state "BACKLOG" as Backlog
    state "READY" as Ready
    state "IN PROGRESS" as InProgress
    state "IN REVIEW" as InReview
    state "DONE" as Done
    state "BLOCKED" as Blocked

    [*] --> Backlog: story publishes here
    Backlog --> InProgress: backlog gate, developer says Implement it
    Ready --> InProgress: a flow starts, clock starts
    InProgress --> InReview: merge request open, clock stops
    InReview --> Done: merged
    InProgress --> Blocked: an unattended run gave up, clock stops
    Ready --> Blocked: quality-preflight refused
    Blocked --> Ready: a human resolved it
```

Three gates sit in front of any branch or board write:

```mermaid
flowchart LR
    R["tracker agent<br/>INTENT: read"] --> P["parse-story.sh<br/>FORMAT"]
    P --> G1{"status BACKLOG?"}
    G1 -- yes --> Q1["🟨 Backlog gate<br/>Implement it / Leave it"]
    Q1 -- "Leave it" --> X(["Stop, task untouched"])
    G1 -- no --> G2
    Q1 -- "Implement it" --> G2{"FORMAT epic?"}
    G2 -- yes --> X2(["Stop: pick one of its stories,<br/>or multi-sdd --from-epic"])
    G2 -- no --> G3{"open points, or<br/>tag da dettagliare?"}
    G3 -- yes --> Q3["🟨 Open-points gate<br/>Answer now / Go ahead / Leave it"]
    Q3 -- "Leave it" --> X
    Q3 -- "Answer now" --> OK(["Flow goes on,<br/>answers become constraints"])
    Q3 -- "Go ahead" --> OK2(["Flow goes on,<br/>open points top the merge request"])
    G3 -- no --> OK3(["Flow goes on"])

    classDef stop fill:#fff4c2,stroke:#d4a017,color:#111
    classDef script fill:#dbeafe,stroke:#2563eb,color:#111
    class Q1,Q3 stop
    class P script
```

**The work clock.** `task-clock.sh --start` at the move to `IN PROGRESS`,
`--stop` at the move to `IN REVIEW` or `BLOCKED`. The `COMMENT` it returns is
posted verbatim with that move — a flow never writes a duration of its own.

---

## 3. setup — configuring a project

`/dev-setup:setup` grafts the workflow onto a repository. It installs no skill
and no agent: the plugin provides those.

```mermaid
flowchart TD
    S(["/dev-setup:setup"]) --> V["instruction-files.sh<br/>client version check"]
    V -- "VERSION_OK=false" --> STOP1(["Stop before any write"])
    V --> M{"Mode?"}
    M -- "settings.json + dev-setup-core.md" --> U["🟨 UPDATE<br/>Update the files from the plugin?"]
    U -- No --> STOP2(["Stop"])
    U -- Yes --> D2
    M -- "no manifest, no source" --> G["GREENFIELD"]
    M -- "anything else" --> EX["EXISTING"]
    EX --> D2["🟨 Step 2 — detect-stack.sh<br/>confirm the detection"]
    G --> D2b["🟨 Step 2b — pick a stack"]
    D2 --> C
    D2b --> C["Step 2c — VCS host of origin<br/>GitHub or GitLab"]
    C --> I["Step 3 — install the resources<br/>settings + sandbox (migrate-settings.sh on UPDATE),<br/>allowlists, worktree files, MR template,<br/>merge-request.json and labels, notifications"]
    I --> QC{"GREENFIELD?"}
    QC -- No --> Q3b["🟨 Step 3b — declare the quality commands<br/>quality-candidates.sh, then run each once"]
    Q3b --> R4
    QC -- Yes --> R4["Step 4 — render the path-scoped rules<br/>.claude/rules/dev-setup-*.md"]
    R4 --> A5["Step 5, 5b — AGENTS.md<br/>remove the @AGENTS.md shims"]
    A5 --> M6["Steps 6, 7 — tracker MCP, ctx7 CLI,<br/>Figma MCP when frontend, .env.example"]
    M6 --> B7["🟨 Step 7b — branch protection<br/>on the reference branch"]
    B7 --> W7["Step 7c — worktree.baseRef"]
    W7 --> AD7["🟨 Step 7d — .claude/auto-dev.json"]
    AD7 --> P7["🟨 Step 7e — product.md<br/>from a ClickUp Doc or a Drive file"]
    P7 --> GF{"GREENFIELD?"}
    GF -- Yes --> S8["Step 8 — scaffold the project"] --> Q3bG["🟨 Step 3b — quality commands"] --> SUM
    GF -- No --> SUM(["Step 9 — summary,<br/>one line per step"])

    classDef stop fill:#fff4c2,stroke:#d4a017,color:#111
    classDef script fill:#dbeafe,stroke:#2563eb,color:#111
    class U,D2,D2b,Q3b,B7,AD7,P7,Q3bG stop
    class V script
```

Two rules hold everywhere: **`.env` is never written or read** (every step
works on `.env.example`), and **every write is preceded by conflict detection**
— the team's own files are kept unless they say otherwise. Only the
`dev-setup-*.md` rules are regenerated in UPDATE without asking.

---

## 4. story — writing the input

`/dev-setup:story "<what the feature should do>" [figma-url…] [--map]` (beta).
Nothing reaches ClickUp before the approval.

```mermaid
flowchart TD
    S(["/dev-setup:story"]) --> P1["1 — product context<br/>product.md first, before anything"]
    P1 --> P2["2 — the material<br/>description, Figma frames, similar stories"]
    P2 --> P3["3 — the shape<br/>one story, or an epic with its stories"]
    P3 --> P4["🟨 4 — questions<br/>only what the context does not answer"]
    P4 --> P5["5 — drafts in .stories/slug/<br/>INVEST, Connextra, Gherkin"]
    P5 --> V1["validate-story.sh"]
    V1 -- errors --> P5
    V1 -- valid --> RV["story-reviewer agent<br/>proposals, never edits"]
    RV --> INT["integrate or decline<br/>each proposal, once"] --> V2["validate-story.sh again"]
    V2 --> AP["🟨 7 — approval<br/>the tree, the judgement calls"]
    AP -- "Change something" --> P5
    AP -- "Keep the drafts" --> KEEP(["Stop, drafts stay for a later run"])
    AP -- Publish --> PUB["8 — publish on ClickUp<br/>map page (--map), epics, spikes and tasks,<br/>stories, blocked_by relations, tags"]
    PUB --> OUT(["Items in BACKLOG,<br/>da dettagliare where points are open,<br/>drafts deleted"])

    classDef stop fill:#fff4c2,stroke:#d4a017,color:#111
    classDef script fill:#dbeafe,stroke:#2563eb,color:#111
    classDef agent fill:#dcfce7,stroke:#16a34a,color:#111
    class P4,AP stop
    class V1,V2 script
    class RV agent
```

A story written this way is read by every later flow with `parse-story.sh`:
each Gherkin scenario becomes one requirement (REQ) of the spec.

---

## 5. kickoff — from an idea to a branch

`/dev-setup:kickoff [idea]` — the idea is already in the conversation and there
is no task id. On a yes it creates the task too.

```mermaid
flowchart TD
    S(["/dev-setup:kickoff"]) --> D["1 — draft the Discovery Summary<br/>from the conversation, the code, REGISTRY.md"]
    D --> Q1["🟨 what the draft leaves open<br/>at most 4 questions a call, 2 calls"]
    Q1 --> R["sdd-start.sh<br/>report only: BRANCH, BASE_BRANCH"]
    R --> Q2["🟨 one call: classification<br/>type, single or release branch, development or hotfix<br/>+ fork point + task on the board?"]
    Q2 --> RT{"Route"}
    RT -- "under quick's bar" --> NQ(["Next: /dev-setup:quick"])
    RT -- release --> REL["release/slug branch from the base<br/>each piece is a later kickoff run"]
    RT -- "single branch" --> CR["sdd-start.sh --create"]
    REL --> SP
    CR --> SP["4 — sdd-spec<br/>.specs/slug.md, draft, Branch: line"]
    SP --> BD["on a yes: task created,<br/>IN PROGRESS, pointed at the spec"]
    BD --> HO(["Hand-off: sdd-plan,<br/>then sdd-dev and the checks"])

    classDef stop fill:#fff4c2,stroke:#d4a017,color:#111
    classDef script fill:#dbeafe,stroke:#2563eb,color:#111
    class Q1,Q2 stop
    class R,CR script
```

A release reaches the development branch only through its own promotion merge
request, merged by a person after acceptance — never by the agent.

---

## 6. grill-me — turning a plan into decisions

`/dev-setup:grill-me [idea | spec path]` — also run by `sdd-plan` before every
spec approval.

```mermaid
flowchart TD
    S(["/dev-setup:grill-me"]) --> CP["check-prerequisites.sh"]
    CP --> M{"What is there?"}
    M -- "spec in draft,<br/>or a spec path" --> SM["spec mode"]
    M -- "spec approved" --> AP{"explicit request?"}
    AP -- no --> X(["Stop"])
    AP -- yes --> SM2["spec mode<br/>a change sends it back to draft"]
    M -- "no spec" --> IM["idea mode<br/>no file written"]
    SM --> RD
    SM2 --> RD
    IM --> RD["🟨 rounds over the design tree<br/>facts come from an Explore agent, not from you"]
    RD --> FR{"frontier empty?"}
    FR -- no --> RD
    FR -- yes --> E{"Who called it?"}
    E -- "sdd-plan" --> BACK(["back to sdd-plan's approval"])
    E -- "spec mode, alone" --> HP(["decisions in the Decision log<br/>Next: sdd-plan"])
    E -- "idea mode" --> HK(["list of decisions<br/>Next: /dev-setup:kickoff"])

    classDef stop fill:#fff4c2,stroke:#d4a017,color:#111
    classDef script fill:#dbeafe,stroke:#2563eb,color:#111
    class RD stop
    class CP script
```

---

## 7. sdd — the interactive flow

`/dev-setup:sdd [TASK_ID] [--worktree] [--stop <point>]` — from a task to an
open merge request, with **three stops**: the launch, the discovery, the spec
approval.

### 7.1 The whole flow

```mermaid
flowchart TD
    S(["/dev-setup:sdd"]) --> T{"task id given?"}
    T -- no --> PICK["🟨 pick one of the first 5<br/>READY tasks by priority"]
    T -- yes --> RD["tracker agent: read"]
    PICK --> RD
    RD --> GATES["the board's gates<br/>backlog, epic, open points"]
    GATES --> BR["sdd-start.sh<br/>report: BRANCH, BASE_BRANCH, STOP_POINT"]
    BR --> EXI{"branch exists?"}
    EXI -- yes --> RES["resume: saved stop point,<br/>no question"]
    EXI -- no --> L["🟨 STOP 1 — launch<br/>fork point + stop point, one call"]
    L --> CR["sdd-start.sh --create --base --stop"]
    RES --> IP
    CR --> IP["tracker: IN PROGRESS<br/>task-clock.sh --start"]
    IP --> BRIEF["brief: check-prerequisites.sh + detect-stack.sh<br/>phase list published as tasks"]
    BRIEF --> W{"SPEC_STATUS"}
    W -- none --> DISC["🟨 STOP 2 — sdd-discovery<br/>one call of up to 4 questions, at most one follow-up"]
    DISC --> SPEC["sdd-spec<br/>.specs/ID-slug.md, draft"]
    SPEC --> PLAN
    W -- draft --> PLAN["🟨 STOP 3 — sdd-plan<br/>grill-me rounds, then Approve / Change / Regenerate"]
    PLAN -- Regenerate --> SPEC
    PLAN -- Approve --> SP1{"stop point = spec?"}
    SP1 -- yes --> END1(["Stopped: spec approved"])
    SP1 -- no --> DEV
    W -- approved --> DEV["sdd-dev<br/>step by step, tests and lint after each"]
    DEV --> SP2{"stop point =<br/>development?"}
    SP2 -- yes --> END2(["Stopped: code uncommitted"])
    SP2 -- no --> CL["Closure — see 7.2"]
    W -- implemented --> CL

    classDef stop fill:#fff4c2,stroke:#d4a017,color:#111
    classDef script fill:#dbeafe,stroke:#2563eb,color:#111
    class PICK,L,DISC,PLAN stop
    class BR,CR,IP,BRIEF script
```

`approved` with changed files on disk is a run that stopped between development
and closure: the flow shows the files and asks whether the implementation is
complete, and never redoes development silently. In the brief, a task under
`quick`'s bar gets a `Route:` line — the developer decides, the flow never
switches by itself.

### 7.2 The closure — gates, one commit, the merge request

```mermaid
flowchart TD
    A(["sdd-dev's summary, same turn"]) --> S1["1 — git add -A"]
    S1 --> S2["2 — simplify<br/>the only place it runs"]
    S2 --> S3["3 — git add -A<br/>review-package.sh: PACKAGE, SIZE"]
    S3 -- "EMPTY=true" --> BACKDEV(["Back to development"])
    S3 --> S4["4 — verify and review in parallel<br/>see section 9"]
    S4 --> R{"results"}
    R -- "verify fail" --> BACKDEV
    R -- "review fail" --> FIX["fix the CONFIRMED violations"] --> S3
    R -- "verify pass-with-warnings" --> CONF["🟨 confirm the warnings"] --> S5
    R -- pass --> S5["5 — summary"]
    S5 --> SP{"stop point = review?"} -- yes --> E5(["Stopped: everything staged"])
    SP -- no --> S6["6 — spec to implemented<br/>ONE commit: code + spec + REGISTRY"]
    S6 --> GATE["🟥 commit gate<br/>lint, typecheck, tests"]
    GATE -- denied --> FIX2["read the real output, fix"] --> S6
    GATE -- passed --> SPC{"stop point = commit?"} -- yes --> E6(["Stopped: 1 local commit"])
    SPC -- no --> S7["7 — git push -u origin branch"]
    S7 --> SPP{"stop point = push?"} -- yes --> E7(["Stopped: branch on the remote"])
    SPP -- no --> S8["8 — vcs-ops + mr-meta.sh<br/>title, labels, filled template"]
    S8 --> ASK["🟥 ask rule<br/>gh pr create / glab mr create"]
    ASK -- declined --> E8(["Branch pushed<br/>Next: /dev-setup:sdd ID"])
    ASK -- approved --> S9["9 — task-clock.sh --stop<br/>tracker: IN REVIEW + COMMENT"]
    S9 --> DONE(["Merge request open<br/>Next: follow its CI"])

    classDef stop fill:#fff4c2,stroke:#d4a017,color:#111
    classDef rule fill:#fee2e2,stroke:#dc2626,color:#111
    classDef script fill:#dbeafe,stroke:#2563eb,color:#111
    class CONF stop
    class GATE,ASK rule
    class S3,S9 script
```

### 7.3 The six stop points

Chosen at launch, saved beside the task clock, reused without asking on every
resume. Each one does everything the one before it does.

```mermaid
flowchart LR
    SPEC["spec<br/>approved spec,<br/>uncommitted"] --> DEVP["development<br/>code in the tree,<br/>nothing staged"]
    DEVP --> REV["review<br/>gates passed,<br/>all staged"]
    REV --> COM["commit<br/>one local commit"]
    COM --> PUSH["push<br/>branch on the remote"]
    PUSH --> MR["merge-request (default)<br/>MR open, task IN REVIEW"]
```

Every stop point before **merge-request** leaves the task `IN PROGRESS` with
its clock running. Re-running `/dev-setup:sdd <id>` is the resume: the flow
reads what is on disk and starts from there.

### 7.4 The sub-skills on their own

`sdd-discovery`, `sdd-spec`, `sdd-plan`, `sdd-dev` and `verify` are not typed by
a person: `sdd` invokes them. When one runs on its own, it ends with one
question naming the next step of the chain (`hand-off.md`):

```mermaid
flowchart LR
    KO[kickoff] --> PL
    GM[grill-me] --> PL
    DI[sdd-discovery] --> SS[sdd-spec] --> PL[sdd-plan] --> SD[sdd-dev]
    SD -- "with a task id" --> RS(["Next: /dev-setup:sdd ID<br/>resumes at closure"])
    SD -- "no task" --> VE[verify] --> RE[review] --> DS[distill] --> VC["vcs-ops<br/>commit and merge request"]
```

---

## 8. quick — the fast path

`/dev-setup:quick [TASK_ID | description] [--worktree]` — at most three files,
no new component, dependency or public interface. No discovery, no spec.

```mermaid
flowchart TD
    S(["/dev-setup:quick"]) --> T{"task id?"}
    T -- yes --> RD["tracker: read<br/>backlog and open-points gates<br/>IN PROGRESS + task-clock.sh --start"]
    T -- "no, a description" --> BR
    RD --> BR["sdd-start.sh --create<br/>fix or chore branch from the resolved base"]
    BR --> CH["the change<br/>tests and lint on what was touched"]
    CH --> BAR{"still under the bar?"}
    BAR -- no --> RQ["🟨 Route<br/>Stay in quick / Switch to sdd"]
    RQ -- "Switch to sdd" --> SDD(["/dev-setup:sdd on the same branch"])
    RQ -- "Stay in quick" --> CM
    BAR -- yes --> CM["one Conventional Commit"]
    CM --> GATE["🟥 commit gate"]
    GATE -- denied --> CH
    GATE --> PU["git push, then vcs-ops"]
    PU --> ASK["🟥 ask rule on the merge request"]
    ASK --> BD{"task id?"}
    BD -- yes --> CL["task-clock.sh --stop<br/>IN REVIEW + COMMENT"] --> DONE
    BD -- no --> DONE(["Merge request open<br/>Next: follow its CI"])

    classDef stop fill:#fff4c2,stroke:#d4a017,color:#111
    classDef rule fill:#fee2e2,stroke:#dc2626,color:#111
    classDef script fill:#dbeafe,stroke:#2563eb,color:#111
    class RQ stop
    class GATE,ASK rule
    class BR,CL script
```

---

## 9. verify and review — the two checks

`verify` asks **did we build what the spec says?**; `review` asks **is the code
right by the project's rules?** The diff is unbounded, so the main thread never
reads it: it is packaged once and read only by agents with no `Bash`.

```mermaid
sequenceDiagram
    autonumber
    participant F as Flow (closure or /dev-setup:review)
    participant P as review-package.sh
    participant V as spec-verifier agent
    participant C as code-reviewer agent
    participant FV as finding-validator agent
    participant R as REGISTRY.md

    F->>P: git add -A, then --base MERGE_BASE
    P-->>F: PACKAGE, SIZE (large above 300 lines or 10 files), EMPTY
    par in one message
        F->>V: SPEC + PACKAGE + checks.md
        V-->>F: VERIFY-RESULT (pass, pass-with-warnings, fail, error)
    and
        F->>C: PACKAGE + rules + REGISTRY (opus, fable when SIZE is large)
        C-->>F: VIOLATIONS (file:line + proof) and at most 5 warnings
    end
    opt there are violations
        F->>FV: PACKAGE + rules + VIOLATIONS
        FV-->>F: CONFIRMED and DISCARDED
    end
    F->>R: components the change earns, in the working tree, uncommitted
```

The review's status is decided on `CONFIRMED`, not on the reviewer's own
verdict. An agent that returns no result block is an error, never a pass.

---

## 10. distill — explaining a branch

`/dev-setup:distill [branch] [--description]` — a document for someone who did
not follow the work. It writes only an untracked file, so the chain reaches it
after `review` without a prompt.

```mermaid
flowchart TD
    S(["/dev-setup:distill"]) --> G["check-prerequisites.sh<br/>diff stat, log, then only the files that matter"]
    G --> DEC["decisions, each with its source<br/>spec Decision log, conversation, commits, MR"]
    DEC --> W["write git-common-dir/dev-setup/distill/branch.md<br/>in the MR LANGUAGE, rewritten whole every run"]
    W --> SH["show the path and the In short block"]
    SH --> Q["🟨 one question"]
    Q -- "no MR open: open it" --> MR["vcs-ops<br/>distill section in the body"]
    Q -- "MR open: update it" --> UP["🟥 ask rule on gh api / glab api<br/>section between markers"]
    Q -- no --> X(["Only the local document"])

    classDef stop fill:#fff4c2,stroke:#d4a017,color:#111
    classDef rule fill:#fee2e2,stroke:#dc2626,color:#111
    class Q stop
    class UP rule
```

No score, no merge verdict: the reviewer decides.

---

## 11. auto-sdd — one task, unattended

`/dev-setup:auto-sdd [TASK_ID]`. The **launcher** (the skill) does everything
outward-facing, where the `ask` rules put a person in front; the **workflow**
`auto-sdd-run` (a JavaScript script the harness runs in the background) writes
the spec, the code and the checks, and never pushes, opens or writes to the
board.

### 11.1 Launcher and workflow

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Developer
    participant L as auto-sdd launcher
    participant S as scripts
    participant T as tracker agent
    participant W as auto-sdd-run workflow
    participant H as git host

    Dev->>L: /dev-setup:auto-sdd ID
    L->>T: read (or next-task, highest-priority READY)
    L->>S: quality-preflight.sh --require-declared --allow-unavailable
    alt refused (exit 3)
        L->>T: READY to BLOCKED with REASON (a BACKLOG task is left as found)
    end
    L->>Dev: backlog / open-points gates, when they apply
    L->>S: detect-stack.sh + check-prerequisites.sh
    L->>Dev: fork point question (stop)
    L->>T: IN PROGRESS
    L->>S: task-clock.sh --start
    L->>W: Workflow dev-setup:auto-sdd-run (developer approves the script)
    Note over W: runs in the background, see 11.2
    W-->>L: ready-for-mr or failed
    alt ready-for-mr
        L->>H: git push -u origin branch
        L->>Dev: ask rule on gh pr create / glab mr create
        L->>H: merge request with to-confirm, open points, test output, not verified
        L->>S: task-clock.sh --stop
        L->>T: IN REVIEW + COMMENT
    else failed
        L->>S: save-failed-run.sh (cloud session only: commit and push past the hooks)
        L->>S: task-clock.sh --stop
        L->>T: BLOCKED + the report (why, what is missing, how to resume)
    end
```

### 11.2 Inside the workflow

```mermaid
flowchart TD
    IN(["args from the launcher"]) --> IV{"valid intake?"}
    IV -- no --> F0(["failed at intake"])
    IV -- yes --> SP["Spec agent<br/>spec from the task and the codebase"]
    SP -- nothing --> F1(["failed at spec"])
    SP --> CH["Challenge: three reviewers in parallel<br/>simpler · scope · testable<br/>each retried once"]
    CH --> PR{"proposals?"}
    PR -- yes --> RV["one revision by the spec author<br/>apply, or decline on the project's grounds"]
    PR -- no --> DV
    RV --> DV["Dev agent, test-first<br/>isolated worktree, or the one parallel prepared"]
    DV -- "no branch or worktree" --> F2(["failed at dev"])
    DV --> VR{"any command<br/>runnable here?"}
    VR -- no --> OK1(["ready-for-mr,<br/>everything listed unverified"])
    VR -- yes --> CK["Verify agent<br/>the project's own lint, typecheck, test"]
    CK -- red --> F3(["failed at verify, real output"])
    CK -- green --> MK["spec marked implemented, committed"] --> OK2(["ready-for-mr"])

    classDef agent fill:#dcfce7,stroke:#16a34a,color:#111
    class SP,CH,RV,DV,CK agent
```

The Challenge **improves** the spec and can never stop the run. What it leaves
open travels to the merge request: `toConfirm` (readings chosen),
`deviations` (departures from the task), `openPoints` (declined proposals with
the author's answer), `unchecked` (a reviewer that died twice).

---

## 12. multi-sdd — up to five tasks at once

`/dev-setup:multi-sdd <TASK_ID>… | --from-sprint <n> | --from-epic <id>` — it
composes the same `auto-sdd-run` workflow and adds no phase of its own. Every
human question happens **before** the fan-out.

```mermaid
flowchart TD
    S(["/dev-setup:multi-sdd"]) --> CAP["multi-preflight.sh<br/>cap 5, no duplicates, plain ids"]
    CAP -- "exit 3" --> X(["Refused: nothing touched"])
    CAP --> QP["quality-preflight.sh, once for the set"]
    QP -- refused --> X
    subgraph A["Phase A — sequential, one task at a time"]
        R["tracker: read each task<br/>backlog gate, epic out, open-points gate"] --> TR["🟨 triage<br/>Fan it out / Drop it, I will quick it"]
        TR --> BQ["🟨 only the business decisions<br/>no agent can invent"]
        BQ --> OV["worktree-info.sh --impact<br/>🟨 overlap warning when files collide"]
        OV --> FP["🟨 fork point, once for the set<br/>+ prepare worktrees with parallel?"]
    end
    QP --> R
    FP --> B
    subgraph B["Phase B — fan-out, in the background"]
        L["one Workflow call per task, in one message<br/>each task IN PROGRESS + clock as it launches"]
    end
    B --> C
    subgraph C["Phase C — outcomes as events"]
        O["each outcome handled as it lands<br/>like auto-sdd: MR behind the ask rule, or BLOCKED"]
    end
    C --> LG(["the ledger: task, run, branch, outcome<br/>never wait for the whole set"])

    classDef stop fill:#fff4c2,stroke:#d4a017,color:#111
    classDef script fill:#dbeafe,stroke:#2563eb,color:#111
    class TR,BQ,FP stop
    class CAP,QP script
```

Answers given in phase A are appended to the task's description under
`## Answered at pre-flight`, so they land in the spec — the board is never
edited. Five merge requests are five confirmations: they are never batched
behind one question.

---

## 13. auto-dev — headless, on a job runner

No developer types these. A job runner clones the project's repositories on a
disposable machine and starts `claude -p` twice: once on the host to choose the
repository, once inside its devcontainer to do the work. The board goes through
the API scripts, never the `tracker` agent — a fresh machine has no OAuth login.

```mermaid
sequenceDiagram
    autonumber
    participant RN as Job runner
    participant SEL as auto-dev-select (claude -p, host)
    participant DC as devcontainer
    participant AD as auto-dev (claude -p, inside)
    participant W as auto-dev-run workflow
    participant B as board API script

    RN->>SEL: /dev-setup:auto-dev-select --args args.json
    SEL->>SEL: auto-dev-select.sh (repo: line or single clone, no model)
    alt undecided
        SEL->>SEL: read the task + candidates.md, then --choose or --block
    end
    SEL-->>RN: selection.json (or the task BLOCKED)
    RN->>DC: devcontainer up in the chosen clone
    RN->>AD: /dev-setup:auto-dev --args args.json
    AD->>AD: auto-dev-args.sh (exit 3 writes result.json and stops)
    AD->>B: auto-dev-clickup.sh or auto-dev-tracker.sh --start (IN PROGRESS + clock)
    AD->>W: Workflow dev-setup:auto-dev-run
    Note over W: Spec + context pack, one reviewer over three lenses (skipped when small), Dev on the task branch with ONE commit, Verify through auto-dev-checks.sh --wait
    W-->>AD: outcome.json
    AD->>AD: auto-dev-report.sh: result.json + pr-body.md, git decides the outcome
    AD-->>RN: the JSON
    RN->>RN: push, open the merge request from result.json and pr-body.md
    RN->>B: --finish --result result.json (IN REVIEW or BLOCKED, time logged)
    RN->>AD: auto-dev-report.sh --finalize (exact token counts)
```

Differences from `auto-sdd-run`, all chosen to spend less: the spec hands a
context pack to the agents after it; one reviewer covers the three lenses, and
`challenge: auto` skips it at three REQ and three steps or fewer; Dev works in
the checkout (the machine is thrown away) and makes one commit — through
`auto-dev-commit.sh` when a command cannot start here; Verify is the cheapest
model and only waits on `auto-dev-checks.sh`.

---

## 14. devcontainer — the runner's container

`/dev-setup:devcontainer [--check]` — optional, only for projects whose
unattended runs move to GCP. Not a step of setup.

```mermaid
flowchart TD
    S(["/dev-setup:devcontainer"]) --> F["detect-stack.sh + devcontainer-facts.sh"]
    F -- "commands not declared" --> X1(["Stop: run setup step 3b first"])
    F -- "Testcontainers found" --> X2(["GCP cannot run it: excluded, nothing written"])
    F --> E{"existing configuration?"}
    E -- "yes, --check" --> CK
    E -- yes --> Q1["🟨 Verify it / Propose a rewrite / Leave it"]
    Q1 -- "Verify it" --> CK
    Q1 -- "Leave it" --> X3(["Stop"])
    Q1 -- "Propose a rewrite" --> PR
    E -- "no, --check" --> X3
    E -- no --> PR["propose .devcontainer/<br/>every version with the file it came from"]
    PR --> Q2["🟨 Write it / Not now"]
    Q2 -- "Not now" --> X3
    Q2 -- "Write it" --> WR["write under .devcontainer/ only"]
    WR --> CK["devcontainer-check.sh<br/>unsandboxed, in the background"]
    CK -- "ready" --> OK(["Summary<br/>Next: commit it with /dev-setup:quick"])
    CK -- "not-ready, our files" --> WR
    CK -- "not-ready, team files" --> OK
    CK -- "unverified: no Docker or CLI" --> OK

    classDef stop fill:#fff4c2,stroke:#d4a017,color:#111
    classDef script fill:#dbeafe,stroke:#2563eb,color:#111
    class Q1,Q2 stop
    class F,CK script
```

A rewrite of files this run wrote is retried at most twice; the team's files
are reported, never fixed.

---

## 15. parallel — several instances side by side

`/dev-setup:parallel [analyze | new | adopt | up | list | rm | tunnels | expose] [branch]`
— each worktree with its own ports, `.env`, compose project and tunnels. The
skill holds no runtime: each project owns its script.

```mermaid
flowchart TD
    S(["/dev-setup:parallel"]) --> J{".claude/parallel.json?"}
    J -- yes --> RUN
    J -- "no, but project scripts exist" --> REC["🟨 record them in parallel.json"] --> RUN
    J -- no --> AN["readiness report<br/>what blocks parallel instances"]
    AN --> Y["🟨 apply the approved fixes?"]
    Y -- yes --> TPL["scripts/parallel.mjs from the template<br/>only its CONFIG block filled"]
    TPL --> TRY["developer tries it on a throwaway branch<br/>new, list, dev, stop, rm"]
    TRY --> GU["offer the guards that let agents run new and adopt"]
    GU --> RUN{"which command?"}
    RUN -- "new, adopt (write .env)" --> G["parallel-guard.sh"]
    G -- GUARDED --> ME["the agent runs it,<br/>🟥 each run behind an ask rule"]
    G -- "not guarded" --> DEVR["the developer runs it,<br/>from the main checkout"]
    RUN -- "tunnels, expose, usually up" --> DEVR
    RUN -- "list, dev" --> ME2["the agent runs it<br/>dev in the background, checked with list"]

    classDef stop fill:#fff4c2,stroke:#d4a017,color:#111
    classDef rule fill:#fee2e2,stroke:#dc2626,color:#111
    classDef script fill:#dbeafe,stroke:#2563eb,color:#111
    class REC,Y stop
    class ME rule
    class G script
```

`rm` never forces. In production, the skill says so before anything starts.

---

## 16. The hooks — what fires on its own

The hooks reach a project through the plugin (`hooks/hooks.json`), not through
its `settings.json`. A hook that **refuses** uses the `PreToolUse` decision; a
hook that **reports** uses `additionalContext`. Every one fails open.

```mermaid
flowchart LR
    subgraph EV["Harness event"]
        E1["PreToolUse Bash<br/>if git commit"]
        E2["PostToolUse Edit or Write"]
        E3["PostToolUse Bash<br/>if gh pr create / glab mr create"]
        E4["SessionStart compact"]
        E5["SessionStart startup, resume<br/>+ UserPromptSubmit"]
        E6["Notification<br/>permission_prompt"]
    end
    E1 --> H1["gate-commit.sh<br/>🟥 the commit gate"]
    E2 --> H2["post-edit.sh<br/>formats and lints the code file written"]
    E3 --> H3["post-merge-request.sh<br/>reminds: stop the clock, IN REVIEW"]
    E4 --> H4["on-compact.sh<br/>re-injects project, stack, capped REGISTRY"]
    E5 --> H5["session-title.sh<br/>session named TASK_ID slug"]
    E6 --> H6["notify.sh<br/>desktop notification naming the task"]
```

### 16.1 The commit gate

```mermaid
flowchart TD
    C(["a git commit call"]) --> HM{"detect-stack.sh<br/>HOOK_MANAGER?"}
    HM -- "husky, lefthook, core.hooksPath" --> AB{"bypass attempt?<br/>HUSKY=0, LEFTHOOK=0,<br/>-c core.hooksPath, GIT_CONFIG_*"}
    AB -- yes --> DENY1(["deny"])
    AB -- no --> ALLOW1(["allow: the project's own hooks run"])
    HM -- none --> NS{"anything to commit,<br/>staged or in the tree?"}
    NS -- no --> ALLOW2(["allow, nothing to check"])
    NS -- yes --> RUN["LINT_CMD, TYPECHECK_CMD, TEST_CMD<br/>budget 1140 s"]
    RUN -- red --> DENY2(["deny, with the tail of the real output"])
    RUN -- green --> ALLOW3(["allow, clear the unchecked note"])
    RUN -- "out of time" --> ALLOW4(["allow and say so:<br/>note under gate-unchecked/branch,<br/>the MR opens with tests not completed"])
```

`--no-verify` and `-n` never reach the gate: they are `deny` rules. The full
suite is not the per-commit gate's job alone — CI stays the final gate.

### 16.2 The merge-request reminder

```mermaid
sequenceDiagram
    participant M as Model
    participant H as post-merge-request.sh
    participant K as task-clock.sh

    M->>M: gh pr create / glab mr create
    H->>H: a merge request URL in the output?
    H->>K: --status (reads, never stops)
    alt a task clock is still open here
        H-->>M: additionalContext: stop the clock, move the task to IN REVIEW with COMMENT
    else nothing open
        H-->>M: silence
    end
```

It exists because a merge request opened outside a flow — through `vcs-ops`
alone, after a `/clear` — used to leave the task `IN PROGRESS` with nothing
saying so.

---

## 17. The mod — the band and /dev-setup

A TypeScript hooks module (`templates/dev-setup/.claude/mod/`) that **shows**
the state of the work without a model turn. It holds no rule: it never sends a
prompt, approves a call or writes a file.

```mermaid
flowchart LR
    subgraph OBS["What it observes"]
        O1["session start, turn end,<br/>every minute"]
        O2["task-clock.sh calls"]
        O3["a created merge request"]
        O4["skill prompts and turn steps"]
        O5["Workflow launches and<br/>their task notifications"]
    end
    subgraph BAND["The band above the prompt"]
        B1["● ID in progress 42m"]
        B2["button that fills the closure prompt,<br/>never sends it"]
        B3["sdd usage per phase"]
        B4["warning past 70% of context"]
    end
    subgraph CMD["/dev-setup"]
        C0["no argument: the command catalogue"]
        C1["clock"]
        C2["status: what this session changed"]
        C3["context"]
        C4["usage"]
        C5["runs: multi-sdd"]
    end
    O1 --> B1
    O2 --> B1
    O3 --> B2
    O4 --> B3
    O1 --> B4
    O5 --> C5
```

In an interactive session `/dev-setup` opens a pane and costs no context;
anywhere else it answers in plain text. Where mods are not loaded, the bash
hooks still are.

---

## 18. Where a person is always in front

Three layers, and none of them is the model's good will.

```mermaid
flowchart TD
    CALL(["a tool call"]) --> DENY{"deny rule?<br/>force push, push to main/master/next/develop,<br/>--no-verify, publish, bypassPermissions,<br/>edits to .env, lockfiles, .git"}
    DENY -- yes --> NO(["refused, always"])
    DENY -- no --> ASK{"ask rule?<br/>gh pr create, glab mr create,<br/>gh api / glab api writes"}
    ASK -- yes --> HUM["🟥 the developer sees<br/>the real command"]
    ASK -- no --> SB["sandbox<br/>filesystem and network at the OS level"]
    HUM --> SB
    SB --> GATE{"a git commit?"}
    GATE -- yes --> CG["🟥 commit gate"]
    GATE -- no --> RUNS(["runs"])
    CG --> RUNS

    classDef rule fill:#fee2e2,stroke:#dc2626,color:#111
    class HUM,CG rule
```

That is why no flow asks "shall I open the merge request?" in chat: the `ask`
rule puts the developer in front of the real command instead of a summary of
it. One exception goes past the hooks, and it is a script with its own limits:
`save-failed-run.sh` saves a failed unattended run in a cloud session, refuses
everywhere else and never forces a push.

---

## 19. Maintaining the plugin

How a change to the plugin reaches a project. The maintainer's details are in
[workflow.md](./workflow.md).

```mermaid
flowchart LR
    SRC["templates/dev-setup<br/>+ shared/"] --> BLD["/project:build-plugin<br/>build-plugin.sh"]
    BLD --> DIST["dist/dev-setup"]
    DIST --> PRN["PR into next"]
    PRN --> CI["CI: plugin-validate, shellcheck,<br/>static-checks, bash-tests,<br/>mod-tests, verify"]
    CI --> NX["next"]
    NX -- "release cut" --> MN["main"]
    MN --> RP["release-please<br/>release PR, tag, GitHub Release"]
    RP --> UPD["projects update the plugin<br/>hooks and skills arrive at once"]
    UPD --> SET["/dev-setup:setup in UPDATE mode<br/>rules, settings, AGENTS.md"]
```

The meta-repo also maintains itself: `/project:auto-maintain`, run daily by a
cloud Routine, takes the highest-priority SPRINT task of the maintenance list.

```mermaid
flowchart TD
    A(["Routine or /project:auto-maintain"]) --> P["pick the top SPRINT task"]
    P --> IP["SPRINT to IN PROGRESS"]
    IP --> BR["branch chore/ID-slug from next"]
    BR --> CL["classify: skill, mcp, profile,<br/>agent, constitution, manifest, docs"]
    CL --> AP["apply what the task asks"]
    AP --> VA["/project:validate"]
    VA -- red --> BL(["BLOCKED + comment<br/>branch kept for debugging"])
    VA -- green --> PR["commit, push, gh pr create into next"]
    PR --> CR(["IN PROGRESS to CODE REVIEW<br/>with the PR link"])
```
