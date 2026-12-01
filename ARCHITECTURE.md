# Claude Code (`2.1.333`) — Behavioral Architecture & Clean-Room Spec

> **Provenance:** Extracted from `@anthropic-ai/claude-code@2.1.333` (`@anthropic-ai/claude-code-linux-x64/claude` BunFS `.bun` section: 4,083 modules, 75.6 MB) and analyzed with `rea@6.7.0` (`rea-behavioral-evidence.json`).

---

## Why Models Behave Differently Inside Claude code

Claude Code's consistency across different models comes from **five tightly coupled harness layers** rather than relying on the base model alone:

1. **Model-Aware Prompt Density (`leanPrompt` vs. Verbose)** — `extracted/chunk-6n9e6neq.js`
2. **Cache-Boundary Prompt Assembly & Dynamic `<system-reminder>` Steering** — `extracted/chunk-7sm8z7yb.js`, `extracted/chunk-h9ke9568.js`, `extracted/chunk-kt20jpw6.js`
3. **Self-Correcting Tool Contracts & Anti-Waste Guards** — `extracted/chunk-zagcvd66.js`, `extracted/chunk-1qref4py.js`, `node_modules/@anthropic-ai/claude-code/sdk-tools.d.ts`
4. **Precomputed / Background Compaction & Microcompact** — `extracted/chunk-8wpww2qy.js`, `extracted/chunk-kt20jpw6.js`
5. **Typed Error-Recovery & Coordinator Isolation** — `extracted/chunk-8wpww2qy.js`, `extracted/chunk-h9ke9568.js`

---

## 1. Model-Aware Prompt Adaptation (`chunk-6n9e6neq.js`)

Claude Code does **not** send the exact same prompt to every model:
- **`leanPrompt` (`Fke` / `E$`)**: Newer/flagship models receive a concise ("lean") prompt, while older or smaller models (`claude-3-*`, `haiku-4-5`, `sonnet-4-*`, `opus-4-*`, or models without the `lean_prompt` capability flag) receive **explicit, verbose behavioral rules** (e.g., step-by-step usage rules inside `Read` in `chunk-zagcvd66.js`).
- **Capability Bundles (`aT`)**: Behavioral nudges are gated per model capability:
  - `turn_updates`, `bash_output_audience_note`, `silent_turn_reminder`, `timed_silent_turn_reminder`
  - `thinking_display_updates`, `finishing_work_guidance`, `memory_guidance`
  - `bashFirstSteerVariant` (`strict` vs. `relaxed`)

---

## 2. Prompt Assembly & Dynamic Steering (`chunk-7sm8z7yb.js`, `chunk-h9ke9568.js`, `chunk-kt20jpw6.js`)

### Static vs. Dynamic Cache Breakpoint
- `chunk-7sm8z7yb.js` uses `__SYSTEM_PROMPT_STATIC_BREAKPOINT__` (`JZn`) and a boundary marker (`fF`) in `oma()` to split the system prompt into:
  1. **Un-cached identity/attribution header** (`cacheScope: null`)
  2. **Global-cached static instructions** (`cacheScope: "global"` — everything before `fF`)
  3. **Org/session-dynamic context** (`cacheScope: "org"` — workspace, git status, `CLAUDE.md`, memory, date)
- Named context sections (`tKl` in `chunk-h9ke9568.js`):
  `preamble`, `claudeMd`, `userEmail`, `attachedProject`, `currentDate`, `gitStatus`, `perforceMode`, `cacheBreaker`, `workerToolsContext`, `Environment`, `auto memory`, `Memory`, `Scratchpad Directory`.

### Mid-Turn `<system-reminder>` & Attachment Steering
Instead of stuffing every rule into the initial system prompt, Claude Code injects **contextual `<system-reminder>` blocks** as user-role attachments right when relevant. `PD` in `chunk-kt20jpw6.js` lists the attachment types:
- **Task/Plan Discipline**: `todo_reminder`, `task_reminder`, `plan_mode`, `plan_mode_reentry`
- **Tool & Context Hygiene**: `tool_search_usage_reminder`, `deferred_tools_delta`, `context_efficiency`, `file`
- **Environment & Memory**: `relevant_memories`, `memory_update`, `diagnostics`, `queued_command`
- **Async/MCP Lifecycle**: `task_status`, `async_hook_response`, `hook_success`, `mcp_resource`, `mcp_instructions_delta`, `mcp_dropped_tools_delta`

---

## 3. Tool Contracts & Self-Correcting Error Loops (`chunk-zagcvd66.js`, `chunk-1qref4py.js`, `sdk-tools.d.ts`)

### Anti-Waste Guards (`Read` in `chunk-zagcvd66.js`)
- Tracks file state across turns (`readFileState`).
- If the model tries to re-read an unchanged file, the harness intercepts/warns:
  - `"File unchanged since last read. The content from the earlier Read tool_result in this conversation is still current — refer to that instead of re-reading."`
  - `"Do NOT re-read a file you just edited to verify — Edit/Write would have errored if the change failed, and the harness tracks file state for you."`

### Self-Correcting Errors (`Write` / `Edit` in `chunk-1qref4py.js`)
Every guardrail error tells the model **(a) what failed**, **(b) why**, and **(c) the exact next tool call to fix it**:
- `"File has not been read yet. Read it first before writing to it."`
- `"Nothing was written. Nothing shows that you have read all of this file in one call, so a Write could lose text that you have not seen. First Read it in one call with no offset or limit. ... If that cannot return all of it, or a Write is still refused, use Edit."`

### Core Tool Surface (`sdk-tools.d.ts`)
`ToolInputSchemas` defines dedicated, structured tools so the model avoids brittle shell hacks:
- **Files & Search**: `FileRead`, `FileEdit`, `FileWrite`, `NotebookEdit`, `Glob`, `Grep`
- **Execution & Worktrees**: `Bash`, `EnterWorktree`, `ExitWorktree`
- **Planning & Tasks**: `EnterPlanMode`, `ExitPlanMode`, `TodoWrite`, `TaskCreate`, `TaskGet`, `TaskUpdate`, `TaskList`, `TaskStop`
- **Orchestration & Scheduling**: `Agent`, `Workflow`, `CronCreate`, `CronDelete`, `CronList`, `ScheduleWakeup`, `Monitor`
- **MCP & Web**: `Mcp`, `ListMcpResources`, `ReadMcpResource`, `RefreshMcpTools`, `WebFetch`, `WebSearch`

---

## 4. Core Behavioral Directives (`chunk-80fdvzwc.js`)

From `# Doing tasks`, `# Executing actions with care`, and `# Using your tools`:
- **Action-over-explanation**: If asked to rename/change something, find it and edit it rather than replying with text.
- **Exploratory vs. Implementation split**: For open questions (`"how should we approach this?"`), answer in 2–3 sentences with a recommendation and main tradeoff; do not implement until the user agrees.
- **Reversibility & Blast Radius**: Freely take local, reversible actions (editing files, running tests), but confirm before destructive/shared actions (force-push, `git reset --hard`, `rm -rf`, posting to PRs/issues, `--no-verify`).
- **Epistemic Honesty**: Explicitly distinguish what was verified (ran a command, read a file) from what was assumed.
- **Parallelism**: Batch independent tool calls in a single turn; serialize dependent ones. Reserve shell (`Bash`) for shell-only operations.

---

## 5. Compaction & Error Recovery (`chunk-8wpww2qy.js`)

### Precomputed / Background Compaction
- Tracks context usage against `autoCompactThreshold` with early warning tiers (`kC`: `within_5_pct`, `within_2_pct`, `within_1_pct`, `over_point`).
- Runs **precomputed compaction** (`armTrigger: "beside_turn"` or `"after_turn"`) when approaching the threshold so compaction is ready before the next turn stalls.
- Supports lightweight **microcompact** (`microcompact_boundary`) in addition to full `compact_boundary`.

### Typed Error Recovery State Machine
- `malformed_tool_use_exhausted` → `retry` (`unreadable_tool_call`)
- `max_output_tokens` → `retry` (`output_limit`)
- `overloaded` / `server_error` / `isTransient` → `retry` (`api_unavailable`)
- `rate_limit` → `pause` (`usage_limit` / `rate_limited` / `daily_cap`)
- `invalid_request` → `pause` (`request_rejected`)

---

## 6. Coordinator & Subagent Isolation (`chunk-h9ke9568.js`)

- **Context Isolation**: Workers cannot see the coordinator's conversation; every delegation prompt must be self-contained.
- **Forced Synthesis**: Coordinators are explicitly forbidden from writing `"based on your findings"`—they must read worker reports, understand them, and write concrete specs.
- **Asynchronous Notifications**: Worker completions arrive as user-role `<task-notification>` XML inside `<system-reminder>` with `<task-id>`, `<status>`, `<summary>`, `<result>`, and `<usage>`.
- **Verification Skepticism**: Coordinators are instructed to check actual diffs and test results rather than trusting a worker's summary at face value.
