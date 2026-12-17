# ai-setup-meta

AI governance repository. It holds the multi-domain templates, the shared assets (agents, skills, profiles)
and the **plugin + marketplace** system that distributes them to developer projects.

## Documentation

| Page | For |
|---|---|
| [docs/onboarding.md](docs/onboarding.md) | One page: install, configure a project, do a first task |
| [docs/developer-guide.md](docs/developer-guide.md) | Using the plugin day to day — the commands, the sandbox and the ask rules, the commit gate, worktrees, extending it, troubleshooting |
| [docs/migration-v2-to-v3.md](docs/migration-v2-to-v3.md) | Coming from plugin v2: every breaking change and the UPDATE procedure |
| [docs/training.md](docs/training.md) | Running a team session on the v3 model — three live demos |
| [docs/workflow.md](docs/workflow.md) | Maintaining this repo: branching, CI, releases |
| [docs/flows.md](docs/flows.md) | Every flow, hook and checkpoint of the plugin, drawn in Mermaid |
| [AGENTS.md](AGENTS.md) | The ground truth for an agent working in this repo |

## Setup for developers

### Claude Code

To add the AI-native workflow to any project, new or existing:

```bash
# 1. Add the Acadevmy marketplace (one-off)
/plugin marketplace add acadevmy/ai-setup-meta

# 2. Install the dev-setup plugin
/plugin install dev-setup@acadevmy

# 3. Run the setup in your project
/dev-setup:setup
```

The agent reads the project and adapts what it installs:
- **Existing project**: it grafts on the AI workflow only (path-scoped rules, AGENTS.md, skills, MCP) without touching your tooling
- **New project (greenfield)**: full setup with quality tools, stack profile and MCP

**Prerequisites**: `git`, the `claude` CLI — Claude Code 2.1.281 or later on every machine and runner that works on the project: it reads `AGENTS.md` as the project instructions, and the setup writes no `CLAUDE.md`. Optional: the `gh` CLI (for the ClickUp MCP and greenfield work).

### Session context cost

The plugin declares **no** MCP servers of its own: the ones that depend on the stack (Figma)
or on the team's configuration (the task tracker: ClickUp or Linear) are registered by `/dev-setup:setup` at project
scope, and only when they are needed (Step 6 of the setup skill). For library documentation
the default is the `ctx7` CLI rather than the Context7 server: the CLI does the same job
without paying for the tool definitions in every session.

**Safety net — `ENABLE_TOOL_SEARCH`.** Claude Code keeps MCP tool definitions out of the
context and loads them on demand (*tool search*, on by default). With that in place a
58-tool server costs ~1,000 tokens at session zero instead of ~31,000. The variable matters
when the default does not apply — `ANTHROPIC_BASE_URL` pointing at a non-first-party proxy,
`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS`, Foundry deployments on Azure, pre-4.5 Agent
Platform models:

| Value | Effect |
|---|---|
| unset | tool search on, with the fallbacks above |
| `true` | always on (the beta header passes through proxies too) |
| `auto` | turns on when the deferrable definitions reach 10% of the window |
| `auto:N` | like `auto` with an N% threshold (e.g. `auto:5`) |
| `false` | off: every definition enters the context on every turn |

Set it as an environment variable or in the `env` block of `settings.json`. Measured with
`scripts/measure-session-zero.sh` (pure backend fixture, sonnet, `--strict-mcp-config`):

| MCP servers registered | tools | tool search on | tool search off |
|---|---|---|---|
| none | 0 | 35,479 | 51,282 |
| clickup | 58 | 36,525 | 82,030 |
| clickup + figma + context7 | 101 | 37,512 | 120,956 |

The absolute values include the measuring machine's own global configuration (user
CLAUDE.md, installed skills and plugins): what is comparable is the difference between two
runs in the same environment, not the totals across different machines.

**Model overrides in skills**: no distributed skill sets `model:`. The `model:` frontmatter
moves the main loop's model, and the prompt cache is model-scoped, so every switch along
the chain pays for a cold prefix — and the override stays active in the turns *after* the
skill runs. The skills only differentiate `effort`; you pick the model for the session.

### Other tools (Cursor, Codex, Copilot…)

The plugin has a single build target: **Claude Code**. The builders for the other runtimes
have been removed, because the plugin's skills follow the open
[Agent Skills](https://agentskills.io) standard: a conforming `SKILL.md` is readable by the
other tools **without conversion**.

If you work in another editor, point your tool at the `SKILL.md` files under
`dist/dev-setup/skills/` (or copy them into the project's skills directory). Nothing that
worked is lost compared to the dedicated plugin we used to ship: its hooks were the Claude
Code schema with one variable renamed — inert outside Claude Code — and its `commands/`
were literal copies of the skill bodies.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      ai-setup-meta                          │
│  (this repo — source of truth AND marketplace)              │
│                                                             │
│  templates/     — source of the per-domain templates        │
│  shared/        — shared agents and skills                  │
│  dist/          — built plugins (generated by build script) │
│  marketplace.json — plugin index for Claude Code            │
│                                                             │
│  Every change goes through a PR, and it targets next.       │
└────────────────────────┬────────────────────────────────────┘
                         │
                         │  /plugin marketplace add
                         │  /plugin install dev-setup@acadevmy
                         ▼
┌─────────────────────────────────────────────────────────────┐
│              Developer project repo                          │
│                                                             │
│  /dev-setup:setup                                           │
│  → Detects the mode (UPDATE/GREENFIELD/EXISTING)            │
│  → Auto-detects the stack                                   │
│  → Generates .claude/rules/, AGENTS.md, REGISTRY.md         │
│  → Registers only the MCPs the stack uses (Step 6)          │
│  → Skills available through the plugin                      │
└─────────────────────────────────────────────────────────────┘
```

## Meta-repo layout

```
ai-setup-meta/
├── .claude-plugin/
│   └── marketplace.json         # Plugin index for Claude Code
├── shared/                      # Common assets distributed to the templates
│   ├── agents/
│   │   ├── tracker.md
│   │   └── clickup.md
│   └── skills/
│       ├── tracker/
│       └── vcs-ops/
├── templates/                   # Source of the per-domain templates
│   └── dev-setup/
│       ├── manifest.json               # Dependencies on shared/ and the domain files
│       ├── setup/                      # Setup skill: SKILL.md + reference/
│       ├── AGENTS.template.md          # Template for the generated AGENTS.md
│       ├── rules/                    # Path-scoped rule templates
│       ├── REGISTRY.md
│       ├── CHANGELOG.md
│       ├── .claude/
│       │   ├── settings.json           # Permissions + sandbox + hooks (source)
│       │   ├── settings.user.json      # User-scope snippet: credential masking
│       │   ├── hooks/                  # gate-commit, post-edit, on-compact
│       │   ├── mod/                    # The mod: the band and /dev-setup, no rule (register.ts, lib/, tests/)
│       │   ├── scripts/                # The deterministic steps (bash + jq, --json)
│       │   ├── agents/                 # code-reviewer, spec-verifier, finding-validator
│       │   ├── reference/              # Contracts shared by several skills
│       │   ├── skills/                 # 10 workflow skills (SKILL.md + reference/)
│       │   └── workflows/              # auto-sdd-run.js — the autonomous run, as code
│       └── profiles/
│           ├── web-frontend.md
│           ├── backend-node.md
│           ├── mobile.md
│           ├── nextjs.md
│           └── terraform.md
├── dist/                        # Built plugins (generated, committed)
│   └── dev-setup/               # Claude Code plugin
│       ├── .claude-plugin/      # Plugin manifest
│       ├── skills/              # 13 skills (10 from the template + 2 shared + setup)
│       ├── agents/              # 5 agents (3 from the template + the shared tracker and clickup)
│       ├── scripts/             # ${CLAUDE_PLUGIN_ROOT}/scripts/*.sh
│       ├── workflows/           # dev-setup:auto-sdd-run
│       └── hooks/               # hooks.json + hooks/scripts/ + the mod (register.ts, lib/, tests/)
├── scripts/
│   ├── build-plugin.sh          # Orchestrator: reads the manifest, calls the builder
│   ├── builders/
│   │   ├── common.sh            # Shared helpers (ok, warn, fail, step)
│   │   └── build-claude.sh      # Claude Code builder (the only target)
│   ├── validate-plugin.sh       # 16 static checks on skill, workflow and doc quality
│   ├── validate-baseline.txt    # Known failures, reported but non-blocking in CI
│   └── validate-setup-urls.sh   # Link check for the URLs the setup skill cites
│   ├── test-plugin-scripts.sh   # The plugin scripts and hooks, against scripts/fixtures/
│   └── measure-session-zero.sh  # Session-zero token measurement
└── docs/
    ├── onboarding.md            # One page, from install to first task
    ├── developer-guide.md       # The plugin's user guide
    ├── migration-v2-to-v3.md    # Breaking changes and the UPDATE procedure
    ├── training.md              # Team session material
    ├── workflow.md              # Maintaining this repo
    ├── flows.md                 # Every flow drawn in Mermaid
    └── legacy/                  # Archived material, outside the product
```

## Branching and releases

Two long-lived branches:

- **`next` is the base branch.** Every feature and fix PR targets it. When a
  chain of PRs depends on the one before it, the next branch starts from the
  previous PR's branch (stacked) and is retargeted onto `next` after the parent
  merges.
- **`main` is the release branch.** release-please watches it and nothing else:
  `next` reaches `main` when a release is wanted.

Full detail, including the CI jobs that gate both, in
[docs/workflow.md](docs/workflow.md).

## Build and release

```bash
# Build the plugin (generates dist/dev-setup/)
bash scripts/build-plugin.sh dev-setup

# Validate the plugin
claude plugin validate dist/dev-setup/
bash scripts/validate-plugin.sh --strict
```

### Testing the plugin locally

The build of a branch — `next` before it reaches `main`, or a feature branch —
can be tried in a real project beside the plugin installed from the
marketplace, with nothing released. Every step runs on the built plugin:
`dist/dev-setup/` is what ships, and the `verify` job fails a PR whose `dist/`
is not in sync with the sources.

**1. Build and run the suites.** They are the CI jobs, run by hand:

```bash
bash scripts/build-plugin.sh dev-setup
bash scripts/validate-plugin.sh --strict    # the static checks on skills, workflows and docs
bash scripts/test-plugin-scripts.sh         # the plugin scripts and hooks, against scripts/fixtures/
claude plugin validate dist/dev-setup/      # the manifests, plus the "register.ts calls:" line of the mod
claude plugin test dist/dev-setup           # the mod's *.test.ts against the engine — no session, sign-in or network
```

The `calls:` line must hold no call that acts (`$.prompt.submit`, `$.tool.call`,
`$.turn.abort`, `$.config.set`, `$.env.set`, `$.fs.write`). Mods load from
Claude Code 2.1.287; on 2.1.285 prefix the two `claude plugin` calls with
`CLAUDE_CODE_ENABLE_FUNCTION_HOOKS=1`. CI pins its own CLI version in `ci.yml`,
so a suite green here and red there is a version difference before anything else.

**2. Load the build under another name.** `dev-setup` is installed from the
marketplace at managed scope on every team machine, and a `--plugin-dir` of the
same name is ignored in silence: the installed version loads, and nothing says
so. So the build is copied and renamed after the branch it comes from —
`dev-setup-next` for `next`:

```bash
cp -R dist/dev-setup "${TMPDIR:-/tmp}/dev-setup-next"
jq '.name = "dev-setup-next"' "${TMPDIR:-/tmp}/dev-setup-next/.claude-plugin/plugin.json" > "${TMPDIR:-/tmp}/plugin.json" \
  && mv "${TMPDIR:-/tmp}/plugin.json" "${TMPDIR:-/tmp}/dev-setup-next/.claude-plugin/plugin.json"

# Smoke test, no model turn: the mod prints the catalogue of the commands
claude -p --plugin-dir "${TMPDIR:-/tmp}/dev-setup-next" "/dev-setup"

# The real thing, from a project of yours or a throwaway one
cd path/to/a-project
claude --plugin-dir "${TMPDIR:-/tmp}/dev-setup-next" --debug
```

The copy loads whole, beside the installed plugin, and everything it ships
answers under its own name:

- **the commands** are `/dev-setup-next:<command>` — `setup`, `quick`, `sdd`,
  `review` and the rest. `${CLAUDE_PLUGIN_ROOT}` resolves to the copy, so the
  scripts, references and rule templates a skill reaches are the copy's. On a
  throwaway project, `setup` shows the files the branch generates; on a project
  already set up, its UPDATE mode shows the migration;
- **the hooks** in the copy's `hooks.json` are active — the commit gate,
  post-edit, post-merge-request, on-compact — and so are the installed
  plugin's: every hook fires twice, once per plugin;
- **the mod** draws the band above the prompt and answers `/dev-setup status`
  and the other views. A mod command carries no prefix, so when both plugins
  ship one, the last loaded wins. `--debug` writes every skipped hook and every
  refused tree to the log with its reason, and names a module that did not load.

**3. What the copy cannot take over.** Two names are hard-coded in the skills:

- the workflow. `auto-sdd` and `multi-sdd` call `Workflow({"name":
  "dev-setup:auto-sdd-run"})`, which resolves to the installed plugin's script. To
  run the copy's, change that name to `dev-setup-next:auto-sdd` in the copy's
  two launchers (the `auto-sdd` skill and the fan-out reference of `multi-sdd`)
  — the harness registers every workflow as `<plugin>:<meta.name>`;
- the agents. The skills launch `code-reviewer`, `spec-verifier` and `tracker`
  by bare name, and both plugins ship them: the transcript shows which prefix
  answered.

A branch is release-ready when the suites are green **and** the session shows
the behaviour — the suites exercise the scripts and the hooks, never a
developer's turn.

**Releases are automatic**: [release-please](https://github.com/googleapis/release-please)
computes the bump from the conventional commits merged into `main`, opens a release PR and —
when that PR is merged — creates the tag and the GitHub Release. There is no release script
to run by hand. To force a version: `Release-As: X.Y.Z` in a commit footer.

## Operating rules

- **No direct pushes to `main` or `next`** — not even from the agent. Always a PR, and it targets `next`.
- **The template's `rules/`** is the source of truth for that domain's governance.
- **The docs are checked in CI** — a command, script or path a page names has to exist, and a public command has to be documented. Renaming something means touching the page that names it, in the same PR.
- **API keys never enter the repo** — only `.env.local` (gitignored) or GitHub secrets.
- `dist/` is generated by `build-plugin.sh` but committed (the marketplace points at it).

## Skills the dev-setup plugin distributes

### The commands

```
/dev-setup:setup      ← one-off, project bootstrap
       │
/dev-setup:story      ← (beta) writes the story (or the epic) on ClickUp, from product.md
       │
       ├── /dev-setup:quick   ← fix or chore: branch, change, commit, PR
       │
       ├── /dev-setup:kickoff ← an idea with no task: discovery, branch, spec, then the chain
       │
       ▼
/dev-setup:sdd        ← the whole flow, with one approval checkpoint
       │                (or /dev-setup:auto-sdd for the same flow unsupervised,
       │                 /dev-setup:multi-sdd for up to five of those at once)
       ▼
/dev-setup:review     ← code review against the project rules
       │
       ▼
/dev-setup:distill    ← the branch distilled for whoever reviews it
```

| Command | Description |
|---|---|
| `/dev-setup:setup` | AI-native bootstrap: detects the stack, installs the governance. Also the UPDATE path for a project the plugin already configured |
| `/dev-setup:story` (beta) | Writes a user story — or an epic with its stories — from a short description and Figma links, against INVEST and the project's `product.md`; drafts in `.stories/`, creates on ClickUp after the developer's approval |
| `/dev-setup:quick` | Fast path for a fix or chore: branch, change, commit behind the gate, PR. Zero discovery, zero spec |
| `/dev-setup:kickoff` | Idea-first entry, with no task yet — it offers to create one on the task tracker: a light discovery from what the conversation already knows, a classification (type, single or release branch, development or hotfix), the fork point and the branch, then `quick` under its bar or `sdd-spec` → `sdd-plan` → `sdd-dev` and the rest of the chain |
| `/dev-setup:grill-me` | A relentless interview in rounds, adapted from Matt Pocock's `grill-me` (MIT): every question whose prerequisites are settled, each with a recommended answer. On the branch's draft spec every settled decision goes into the spec and its `## Decision log`; on a loose idea it writes nothing. `sdd-plan` runs the same interview before every approval, so in `sdd` and after `kickoff` it happens without typing it |
| `/dev-setup:sdd` | Interactive spec-driven flow: task → discovery → spec → **one** approval → dev → simplify → verify ∥ review on one diff package → one commit → PR |
| `/dev-setup:auto-sdd` | The same ground, unsupervised: a workflow script (`workflows/auto-sdd-run.js`) writes the spec, has three reviewers improve it against the project architecture, develops in an isolated worktree and runs the project real quality commands. It returns `ready-for-mr` or `failed` — the PR is opened by the launcher, behind a confirmation |
| `/dev-setup:multi-sdd` | The same workflow, on 1–5 tasks from one session: a sequential pre-flight, then one background run per task in its own worktree, with the outcomes arriving in that chat as events |
| `/dev-setup:review` | Code review against the project rules; updates `REGISTRY.md` |
| `/dev-setup:distill` | Distills the branch for a reader who did not follow the work — what changed, the high-risk points with permalinks, the decisions and their source, what to try by hand. A local document, never committed; on request, a section appended to the merge request description and kept up to date |
| `/dev-setup:parallel` | Parallel worktrees, each with its own ports, `.env`, compose project and tunnels (outbound port-forwards, an inbound cloudflared URL). The first run reports what keeps the project from running twice and, on a yes, generates a project-local script from a template; the developer runs what the sandbox stops (`new`, tunnels) |

**Which of the two dev flows.** At most three files, and no new component,
dependency or public interface → `quick`. Everything else → `sdd`, whose spec is
what a reviewer reads the diff against. The agent may say a task looks
misrouted; the route is the developer's, and the command they type is the
choice.

**Every flow with a task id clocks itself.** The move to `IN PROGRESS` stamps
`task-clock.sh --start`, the move that closes the task reads the stamp back and
posts one line on it — `Time in progress: 2h 15m (14:03 → 16:18)`. The stamp
lives in the repository's git directory, shared with every worktree and never
committed; a clock nobody started posts nothing at all, because the only
alternative is a number the model made up.

### The skills behind them

These are not commands: the orchestrator invokes them by name, and each one is a
step of the flow above. They carry `user-invocable: false` so `/help` stays
readable.

| Skill | Step it is |
|---|---|
| `sdd-discovery` | The structured interview that gathers the requirements |
| `sdd-spec` | Writes the technical spec into `.specs/` |
| `sdd-plan` | Presents the spec and iterates until it is approved |
| `sdd-dev` | Development against the approved plan; the layer decides the cycle |
| `verify` | Checks the diff against the spec: requirements, tests, impact, decisions |
| `tracker` | The board's conventions: the canonical statuses, the configured tracker, operations |
| `vcs-ops` | Branches, commits, PRs/MRs, releases. Reads `git remote` and loads the GitHub (`gh`) or GitLab (`glab`) reference on demand |

Each `SKILL.md` is a routing document under 500 words; the detail sits in
`reference/*.md` next to it and is read on demand. The contracts more than one
skill needs — how to call the tracker agent, how to behave at an interactive
step — live once in `dist/dev-setup/reference/`.

The Red-Green-Refactor and Given/When/Then cycles are not skills of their own:
they are `sdd-dev/reference/methodologies.md`, read by whoever writes the code —
the `sdd-dev` skill in the interactive flow, the dev agent in the workflow. Which
of the two applies is not a question either: the layer decides it and the
`tests.md` rule states it, which is why the flow no longer asks.

### Parallel work: the worktree conventions

One task per worktree. `${CLAUDE_PLUGIN_ROOT}/reference/worktree.md` is the
convention, and four pieces make it work:

| Piece | What it solves |
|---|---|
| `.worktreeinclude` (installed by the setup) | a worktree is a clean checkout, so `.env` is absent and the app fails for a reason that looks like a code bug |
| `worktree.baseRef` (Step 7c) | it takes only `fresh` or `head` — never a branch name — so on a project targeting `next` the setup writes `head` and `sdd-start.sh --base` passes the fork point explicitly |
| `worktree-info.sh` → `PORT_OFFSET` | every worktree runs the same `dev` script; the offset is the worktree's index in `git worktree list` |
| `worktree-info.sh` → `OVERLAPS` | the files two declarers both claim — the `## Impact` section of an active worktree's spec, or an `--impact` estimate a fan-out has not started yet. A warning, never a gate |

Dependencies are installed as a step of the flow, not by a hook: a
`WorktreeCreate` hook replaces worktree creation wholesale and would disable
`.worktreeinclude`, which is the one thing that has to keep working.

**How many at once, and by which command.** `n` *interactive* tasks are `n`
invocations of `sdd` or `quick`, one terminal each: a flow that stops to ask
needs a chat of its own, and that is a choice rather than a missing feature. `n`
*autonomous* tasks are one `/dev-setup:multi-sdd`, which fans out one `auto-sdd`
run per task from a single session — the chat becomes a control tower, with the
human parts before the fan-out (triage, the business decisions no agent can
invent, the overlap warning, the fork point) or after it (the outcomes, each
behind its own `ask` rule), never braided through the middle.

The cap is **five**, and it is enforced by `multi-preflight.sh` rather than
stated in prose: the sixth task exits 3 with the reason. Five is where review
becomes the bottleneck — the cost of a fan-out is `n` times a single run (five
tasks is five spec agents, fifteen reviewers, five developers and
five merge requests for one person to read), and compute is not what runs out
first.

### The workflow

`dist/dev-setup/workflows/auto-sdd-run.js` is the one piece of the plugin the model
does not read: the harness executes it, so its control flow stays out of the
context window and its bounds are bounds. The plugin loads every `*.js` in that
directory and registers it as `dev-setup:<meta.name>`, which is the name the
`auto-sdd` skill calls.

| Phase | What runs |
|---|---|
| Spec | one agent, read-only, drafts the spec from the task and the codebase |
| Challenge | three reviewers in parallel — simpler design / scope / testability — each looking once and proposing a change grounded in the project architecture; the spec author integrates them in a single revision, and nothing here stops the run |
| Dev | one agent with `isolation: 'worktree'`: the developer checkout never moves |
| Verify | `LINT_CMD`, `TYPECHECK_CMD` and `TEST_CMD` from `detect-stack.sh`, so the same workflow verifies Next, NestJS, Flutter or Terraform |

It pushes nothing, opens nothing and never writes to the board: the launcher
does that in the session, where the `ask` rules put a person in front of it.
Two skills are launchers of that one workflow — `auto-sdd` for a task,
`multi-sdd` for up to five — and both act on the outcome through the single
`reference/run-outcomes.md` contract.

The Challenge improves the spec; it cannot stop the run. Each reviewer proposes
a change and names what it rests on — an ADR, a rule, a file, a library's
behaviour, a sentence of the task — and the spec author integrates it, or
declines it on the project's grounds and says why, in one revision. When the
task contradicts the project, one precedence decides: the project's
architectural choices, then what the task promises its users, then how the task
says to build it. The proposals it declined, each with its answer, the
departures from the task text and the readings the spec chose where the task
admitted two all go to the top of the merge request: nothing waits for a
person, and nothing is decided silently. The reviewers do not look a second
time — a run that cannot stop has nowhere to take a contested decline but the
merge request, so the person reviewing it reads both sides instead.

### Agents

| Agent | Role |
|---|---|
| **code-reviewer** | Code review against `.claude/rules/`, proposes the REGISTRY entries |
| **spec-verifier** | The branch's diff against its approved spec: requirements, tests, Impact list |
| **finding-validator** | Re-checks every blocking review finding against the cited line before it counts |
| **tracker** | Task tracker CRUD on the configured provider — ClickUp or Linear (MCP passthrough) |
| **clickup** | The tracker agent pinned to ClickUp, under its earlier name (kept for existing callers) |
