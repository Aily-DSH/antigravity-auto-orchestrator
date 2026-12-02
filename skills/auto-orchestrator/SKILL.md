---
name: auto-orchestrator
description: >-
  Auto-orchestration playbook for choosing between direct execution, invoke_subagent,
  run_workflow (Python fan-out/pipeline), and Antigravity Swarm, and explicitly
  authorizing & executing Swarm multi-agent collaboration without requiring the user
  to manually type /swarm. Read this skill whenever auto-routing selects Swarm (L3)
  or when evaluating complex multi-agent decomposition.
---

# Auto Orchestrator Playbook (L0–L3 & Swarm Authorization)

> [!IMPORTANT]
> **Explicit Swarm Authorization**: When the current task passes the L3 Swarm criteria below, **you are explicitly instructed and authorized by this skill to call the `swarm` tool** (`title`, `add`, `status`, `model`, `kill`) even when the user did NOT type `/swarm`.

---

## 1. Pre-Flight Decision Gate (DSH Super Agent Pattern)

Before spawning any L2/L3 multi-agent orchestration, verify **three facts**:
1. **Concrete Scope**: Target files, modules, or deliverables are identifiable.
2. **Settled Direction**: No unresolved product/design choice remains (if one does, ask 1 concrete question instead of launching workers).
3. **Orthogonal Ownership**: Workstreams can be cleanly partitioned without stepping on each other's files.

### Mandatory Downgrade & MCP Hybrid Split Rules
- **MCP & Stateful-Host Hybrid Split (ALL MCP Servers)**: Swarm workers do **not** inherit MCP servers, Rules, or `SessionStart` snapshots. Never send work that directly depends on **any MCP tool** (`unityMCP` for Editor/scene/prefab/Console/PlayMode, `chrome-devtools` for live browser/network/perf debugging, `agy-dsh-subagent`, or any other installed MCP server) or single-instance stateful hosts (one Unity Editor instance, one live DevTools session, non-mergeable `.unity`/`.prefab` assets) to Swarm workers:
  - Keep MCP-dependent slices on **L0 (Direct)**, **L1 (`invoke_subagent(TypeName="self")` or custom `EnableMCPTools: true`)**, or **L2 (`run_workflow` with `agent(type_name="self")`)**.
  - For mixed tasks, split out **only** the MCP-independent orthogonal slices (pure code, config, data tables, docs, offline tests) into Swarm (`workspace: "share"`), then land/merge them back and run final MCP refresh, wiring, and verification in the coordinator (or a `self` subagent).
  - Only tools with a direct local CLI equivalent (such as `agy-fast --cli`) may be substituted in Swarm `brief`s; MCPs without a CLI equivalent stay in L0/L1/L2.
- **Live browser UI tasks** -> Delegate to `browser` subagent via `invoke_subagent` (L1, `Model: "flash"`).
- **Homogeneous `>=3`-item fan-out needing structured JSON aggregation without cross-agent board chat** -> Read built-in `run-workflow` skill and use **`run_workflow`** (L2). Note: `run_workflow` cannot prompt the user interactively mid-run.
- **Single focused delegation or 1–2 file edit** -> Stay at **L0 (Direct)** or **L1 (`invoke_subagent`)**.
- **Currently in read-only Plan Mode** -> Record the Swarm plan and hand off/exit Plan Mode before spawning write workers.

---

## 2. Swarm Execution Playbook (L3)

When L3 is confirmed, follow this exact 5-step lifecycle:

### Step 1: Name the Swarm
Call `swarm(action="title", title="<concise 3-7 word goal>")`.

### Step 2: Shard & Spawn Workers
Call `swarm(action="add", ...)` with lowercase roster names (`a-z`, `0-9`, `-`, `_`, `<=24` chars; never `all`, `coordinator`, or `coordinator-*`):
- **Concurrent writers / builders**: `workspace: "share"` (shares repo store with isolated working copy) or `"branch"` (isolated clone).
- **Readers / reviewers / verifiers**: `workspace: "inherit"`.
- **Homogeneous slices**: Pass `tasks: [...]` with a shared `brief` to spawn `<name>-1`..`<name>-k`.
- **Context Inheritance (`fork`)**: Whenever a worker's slice depends on prior decisions, root-cause findings, or file locations already established in this conversation, pass **`fork: "coordinator"`** (or `fork: "<member>"`) so it inherits the full conversation history instead of re-reading from scratch. Omit `fork` only for completely self-contained, unrelated slices.
- **Model**: Leave `model` unset (inherits your model) unless the user requested another or quota requires switching via `swarm(action="model", ...)`.

### Step 3: Mandatory Worker Brief Contract
Swarm workers start fresh unless `fork: "coordinator"` (or `fork: "<member>"`) is passed, and they never inherit MCP/Rules/`SessionStart`. Every `brief` MUST state:
1. **Owned Scope & Boundaries**: Exact directories/files/interfaces this worker owns (do not expand scope into unrequested refactors).
2. **Context-Isolation Helpers** (for codebase/QA workers):
   - Use parallel ranged `read_file` (`StartLine`/`EndLine`, `<=200` lines/call) instead of whole-file reads.
   - Delegate bulk (`>=3` images) or high-token (`>120k`) screenshot QA to a read-only check returning text-only findings.
   - When fast batch search/outline/checks/edits help, invoke the `agy-fast` CLI directly:
     `node "~/.gemini/config/plugins/agy-fast/dist/mcp-server.mjs" --cli <search|outline|check|edit> ...`
3. **Zero Polling & Done Criteria**: Forbid `sleep`/polling loops; specify exact verification commands to run and require a concise report with observed file paths, symbol names, and command results.

### Step 4: Coordinate, Reuse & Verify
- **Follow-ups**: Route follow-ups on an existing slice back to that worker with `@<name>` on the board rather than spawning duplicate workers.
- **Independent Verification**: For multi-module code changes, include a dedicated `verifier` (`workspace: "inherit"`) to run tests/checks against the landed result.
- **Reactive Wakeup**: End your turn cleanly when waiting on workers; the system wakes you when they post back.

### Step 5: Land & Clean Up
- **CRITICAL**: Always merge/land `share` or `branch` worker changes into your coordinator working copy **before** calling `swarm(action="kill", name="...")` — `kill` permanently deletes the worker's workspace!
- Never push to a remote repository unless the user explicitly asks.

---

## 3. Quick Reference: L1 (`invoke_subagent`) & L2 (`run_workflow`)

- **L1 (`invoke_subagent`)**: Use `self` (or a custom subagent with `EnableMCPTools: true`) whenever full MCP tools (`unityMCP`, `chrome-devtools`, etc.) are needed; use `research` for read-only surveys/image QA, and `browser` (`Model: "flash"`) for web UI. Include established conclusions and exact file/line pointers in `Prompt` so the subagent does not re-scan from zero, and reuse the returned `conversationId` via `send_message` for follow-ups.
- **L2 (`run_workflow`)**: Always read `~/.gemini/antigravity/builtin/skills/run-workflow/SKILL.md` first. Use `phase()`, `parallel()`, `pipeline()`, `agent(..., type_name="self", schema=...)` (when MCP tools are needed), and `await trajectory(...)` (to extract prior conversation facts/outputs without re-running work).
