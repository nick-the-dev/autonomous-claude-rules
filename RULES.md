# RULES.md — Autonomous Multi-Agent Goal Execution (Claude Code)

How to take a vague goal to a validated production system using Claude Code's
orchestration tools: research → decisions → phased build → acceptance → optimization,
with verification gates throughout.

**Toolbox summary:** `Workflow` (deterministic multi-agent orchestration),
`Agent` + `SendMessage` (named long-running agents, nudging, shutdown),
`AskUserQuestion` (decision gates), `CronCreate`/`CronDelete` + `/loop` skill +
`ScheduleWakeup` (watchdogs & resumes), `TaskStop`/`TaskOutput` (background task
control), `Bash` (ground-truth checks), `SendUserFile` (deliverables), persistent
memory files, `ToolSearch` (load deferred tools in ONE batched call).

## 1. Research before plan, decisions before code
- Use the **`Workflow` tool** for research fan-out: one `agent()` per orthogonal
  question (tech options, competitors, feasibility, legal/ToS, costs), run via
  `parallel()`. Give each agent `WebSearch`/`WebFetch` and — critically — a
  **`schema`** option so `agent()` returns validated JSON, not prose.
- **Inspect every agent result** (the workflow's `journal.jsonl` has each agent's
  verbatim return): an agent can return placeholder garbage while reporting success.
  Re-run junk with a single `Agent` call rather than resuming the whole workflow.
- Research legal/ToS constraints FIRST; a single policy clause can kill a feature.
- Synthesize options yourself (main session = the expensive model; synthesis is what
  it's for), then present 2–4 bundles via **`AskUserQuestion`** (with a
  "(Recommended)" first option). Lock the answers into PLAN.md **and the persistent
  memory directory** so decisions survive session resets. Update both the minute a
  constraint changes.

## 2. Workflow shape: Contracts → Modules → Integrator
- One **`Workflow`** per phase, structured as `phase()` blocks:
  - **Contracts agent** (sequential, `model: 'opus'`): fenv
    in CONTRACTS.md before parallel work.
  - **Module agents** via `parallel()`, each with `modellty
    and a prompt that pins strict directory ownership; no installs/lockfile edits in
    parallel. Interpolate the contracts agent's report i
  - **Integrator** (`model: 'opus'`, `effort: 'high'`): receives all module reports
    interpolated into its prompt, installs, migrates, bues
    cross-boundary breakage, commits the milestone.
- `pipeline()` over `parallel()` when items don't need ay
  for genuine all-results-together steps (dedupe, early-exit, integration).
- Check `parallel()` results for `null` (failed agents)
  which modules failed instead of letting it discover silently.

## 3. Model tiering (spend where judgment lives)
- Main session (top model): orchestration, synthesis, de
  agent prompts, reading reports. Delegate everything else.
- `model: 'opus'`: research, architecture, hard code, in
- `model: 'sonnet'`: scaffolding, UI wiring, docs, mechanical fixes.
- `effort:` — raise to 'high' only for integrators/verif
- Same rule inside the product being built: cheapest LLM that passes checks, token
  usage logged behind an env flag.

## 4. Verification is the deliverable
- Every workflow's last agent is a verifier/integrator whose prompt contains
  **hard, quantified acceptance criteria** and the instr
  until green. Have it run: unit tests AND a fully-mocked offline end-to-end AND a
  live run on real data.
- **Unit tests lie.** Bugs pass green suites and surface only at runtime (stale
  compiled artifacts, boot crashes on env vars, containe
  can't run, hidden client-library timeouts). Rule: **boot it, run it, probe it** —
  build AND start containers, curl health endpoints, run
  dependency mid-run; verify retry/dead-letter/recovery actually fire).
- Require deterministic, offline, import-free mock modes
  dependency so smoke tests, CI, and drills are cheap.
- Keep a canonical small test asset for fast cycles; ful
  milestone acceptance. Record its path in **memory** so every session uses it.
- Verifier writes ACCEPTANCE.md: criteria table, verbati,
  honest known-limitations list.

## 5. Autonomy mechanics
- **Watchdog:** the **`/loop` skill** (or `CronCreate` d
  tick uses **`Bash`** against ground truth — DB rows, workflow `journal.jsonl`,
  agent transcript mtimes, process liveness — never the
  `<task-notification>` events arrive push-style and beat the cron; the cron is the
  fallback. Delete the job (**`CronDelete`**) when the g
- **Stale-log trap:** confirm WHICH log/process is current before declaring a stall.
- **Long-running monitoring inside agents:** workflow ag
  mid-monitoring and orphan the work. Prevent it with the literal prompt rule
  "do NOT end your turn until terminal state; wait via r
  polls; start long-lived processes with nohup + disown, logging to files". When one
  bails anyway, spawn a named **`Agent`** ("finisher") w
  query it later via **`SendMessage`** (its name keeps working), and shut it down
  with a `shutdown_request` when done.
- **Chain phases automatically:** milestone green → `git push` → launch next
  `Workflow` from the plan. The verifier's ranked remain
  workflow's task list.
- **Resume, don't redo:** `Workflow({scriptPath, resumeFed
  agents from cache and re-runs only failed/edited ones. On usage limits: push
  what's committed, schedule a one-shot **`CronCreate`**
  resume. Use **`TaskStop`** to kill a workflow before relaunching a revised one.
- Deliver artifacts (renders, reports, evidence) with **
  (`status: 'proactive'` when the human is away).
- `git push` at every green milestone. Verify `.gitignorhe
  first push; keys go in `.env`; suggest provider-side spend caps.

## 6. Reliability engineering for agent-driven systems
(The system the agents build must survive the agents' ow
- Idempotent stages + retry/backoff policy + dead-letter records + alerting.
- Locks carry an owner identity and are stealable when td
  process must never strand work (agents get killed constantly; design for it).
- Worker identity guards (env fingerprint + code version
  worker can't poison a shared queue — agent-spawned strays make this likely.
- Health endpoints expose a code-version fingerprint; in
  dev or entrypoints serve stale code.
- Know every hidden timeout default in the stack; your c
  the only authority.

## 7. Reporting discipline
- Lead with the outcome; before/after tables; quote evid
- **Never let an agent's claim stand unverified** — implementation agents overclaim;
  verifiers must independently reproduce, and their find
- Carry honest caveats into every summary (plumbing-pass ≠ quality-pass).
- Maintain the **memory directory** (decisions / feedbac
  assets, indexed in MEMORY.md) and update it the moment anything changes — it's
  what makes the next session competent from message one

## 8. Knowing when to stop
- Written acceptance criteria pass at full scale; remaining items are blocked on
  human input (credentials, proprietary components, prod
  loop (`CronDelete` / `ScheduleWakeup {stop:true}`), shut down idle agents, state
  plainly what's blocked on whom. Autonomy ends where th