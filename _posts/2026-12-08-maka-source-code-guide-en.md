---
layout: post
title: "Apache Maka Source Code Reading Guide"
date: 2026-12-08 12:50:00 +0800
categories: Maka
tags: Apache Maka source-code TypeScript agent event-sourcing runtime
lang: en
ref: maka-source-code-guide
summary: "Apache Maka source code reading guide - a systematic route from prerequisites and the code map, through the event-sourcing spine in core/runtime/storage and the runtime-host execution authority, to CLI, Desktop, UI and Eval (based on main@de34dc1f2)"
---

# Apache Maka Source Code Reading Guide

> Verified against **`main` at commit `de34dc1f2` (2026-09-15)**. Every path, package and type name below can be grepped in that tree.
> Repository: <https://github.com/apache/maka> (Apache incubating project)

## 1. Before you start

### 1.1 Prerequisites

Maka is a TypeScript monorepo. The difficulty is not the language but the **boundaries**: which facts are authoritative, who may write them, and which views are merely projections. Prepare the following.

| Topic | How much you need | Where it lives |
|------|-------------------|-------------|
| Event sourcing | Append-only log plus pure projections; "state is a function of the log" | `packages/core/src/runtime-event.ts`, `docs/architecture/runtime-core-architecture-draft.md` |
| Agent loop | Model → tool call → tool result → model again; the notion of a step | `packages/runtime/src/ai-sdk-backend.ts`, `tool-runtime.ts` |
| Async streams | `AsyncIterable<SessionEvent>`, backpressure, `AbortSignal` | `packages/runtime/src/runtime-kernel.ts`, `stream-watchdog.ts` |
| SQLite | WAL, `busy_timeout`, foreign keys, how a unique constraint encodes order | `packages/storage/src/sqlite-runtime-schema.ts` |
| Processes and IPC | Electron main/renderer, stdio framed transport, WebSocket | `apps/desktop/src/main/`, `packages/runtime-host/src/transport/` |
| local-first | No server, single-writer lease, self-healing after a crash instead of replaying side effects | `packages/storage/src/root-authority.ts`, `state-root-composition.ts` |
| Frontend projection | UI events and runtime facts are two vocabularies, not one dataset | `packages/core/src/events.ts`, `packages/ui/src/live-turn-projection.ts` |

### 1.2 Three sentences to remember

1. **The log is the runtime.** Model messages, thinking, tool calls and results, permission decisions and termination facts are all `RuntimeEvent`s; the UI, the next prompt and crash recovery are projections of them.
2. **One State Root has exactly one Runtime Host writing it.** Desktop, TUI, CLI, Bot and Eval are clients or adapters, and none of them may start a second Runtime for the same state.
3. **Every entry point reuses the same kernel.** `packages/runtime` is the execution spine SessionManager → RuntimeKernel → AgentRun → ToolRuntime; `packages/runtime-host` wraps it in a protocol; the CLI and Desktop are just shells.

### 1.3 Running it

| Item | Requirement | Source |
|------|-------------|--------|
| Node.js | **22.19.0 or newer** (CI uses 24) | root `package.json` `engines` |
| Package manager | npm 11 (`packageManager: npm@11.19.0`) | root `package.json` |
| External tool | `ripgrep` (Runtime's `Grep` tool depends on it) | `README.md` |
| Rust | 1.98, only to build the three `native/` helpers | each `rust-toolchain.toml` |

```bash
git clone https://github.com/apache/maka.git
cd maka
npm ci

npm run dev            # Desktop dev mode (HMR): the fastest way to see a turn
npm run dev:full       # build every workspace, then start Electron
npm run cli:dev        # TUI (the default subcommand is tui)
npm run cli:dev -- run "Summarize this repository and identify its most important risk"
npm run cli:dev -- --help
```

```bash
npm run build          # core → storage → mcp → runtime → runtime-host → computer-use → eval → cli → ui → desktop
npm run typecheck
npm test               # build:test, then run every workspace in parallel
npm run test:dist      # run already-compiled tests
```

A single package runs `node --test "dist/**/*.test.js"`, so **tests read `dist`, not `src`**. After editing, run `npm --workspace @maka/runtime run build` before testing. For debugging, use DevTools for Desktop; the Host is a separate process, so the most effective tool is the `runtime.sqlite` event stream (Section 6), not a breakpoint.

### 1.4 Conventions

| Convention | Meaning |
|------|------|
| ESM + `.js` suffix | `moduleResolution: Bundler`; relative imports say `./foo.js` even when the source is `foo.ts` |
| Subpath exports | `@maka/core` has no `main`; you must `import ... from '@maka/core/runtime-event'`. `exports` is the only legal entry |
| Contracts in core, implementations elsewhere | `core` holds types and pure functions; anything with I/O lives in `runtime`, `storage`, `runtime-host` |
| authority / owner / capability | These words mean "who is allowed to do this", not just "who called whom" |
| fact vs projection | `RuntimeEvent` is a fact; `StoredMessage`, `SessionSummary` and UI turns are projections |
| `dist` is generated | Never hand-edit. `tsc -p tsconfig.json` with `composite: true` produces it incrementally |
| Tests | Same package, `src/__tests__/`; `runtime` has 239 entries, `runtime-host` 191 |

## 2. Code map

### 2.1 packages: responsibility and entry point

Sizes come from `find packages/<pkg>/src -name '*.ts' -o -name '*.tsx' | xargs cat | wc -l`; they give a sense of where the mass is.

| Package | Size | Responsibility | Entry |
|----|-----------|------|------|
| `packages/core` | 278 / 75k | Pure contracts: Session, RuntimeEvent, AgentRun, permission | `src/runtime-event.ts`, `src/session.ts`, `src/events.ts` |
| `packages/runtime` | 558 / 267k | Execution kernel: SessionManager, RuntimeKernel, AgentRun, Backend, ToolRuntime | `src/session-manager.ts`, `src/runtime-kernel.ts` |
| `packages/storage` | 270 / 132k | SQLite and state root: `runtime.sqlite`, event persistence, workspace version authority | `src/state-root-composition.ts`, `src/sqlite-runtime-store.ts` |
| `packages/runtime-host` | 499 / 247k | Hosted execution authority, public protocol (161 operations), Peer Mesh | `src/server/host-kernel.ts`, `src/protocol/operations.ts`, `src/client/index.ts` |
| `packages/mcp` | 36 / 13.7k | MCP client: stdio / HTTP / SSE, OAuth, tool discovery and forms | `src/index.ts` |
| `packages/computer-use` | 18 / 9k | Computer Use contracts to the native `maka-cu` executor | `src/index.ts`, `src/maka-cu-service.ts` |
| `packages/eval` | 42 / 11.8k | Benchmark semantics: Experiment / Cell / Attempt | `src/index.ts`, `src/runner.ts` |
| `packages/cli` | 185 / 106k | TUI, `maka run`, `eval`, `runtime-host`, ACP server | `src/cli.ts` → `src/cli-core.ts` |
| `packages/ui` | 198 / 48.8k | Shared React components and projections | `src/index.ts` |
| `apps/desktop` | 1080 / 272k | Electron shell: main process, preload bridge, renderer | `src/main/main.ts`, `src/preload/preload.ts` |

`runtime` plus `runtime-host` exceed 500k lines and are the center of gravity. `core` is small but defines every boundary, so read it first.

### 2.2 The three layers of apps/desktop

| Layer | Directory | Responsibility |
|----|------|------|
| Main | `apps/desktop/src/main/` (183 files) | Start or connect to a Runtime Host, register IPC, windows and menus, updates, diagnostics |
| Preload | `apps/desktop/src/preload/` | Narrow the Host client into a renderer-callable operation set (`runtime-host-renderer-operations.ts`) |
| Renderer | `apps/desktop/src/renderer/` (135 entries) | `app-shell.tsx` composes `@maka/ui`; it never touches SQLite or calls a model directly |

Read `src/main/main.ts`, then `runtime-host-boot.ts` to see how Desktop connect-or-spawns a Host, then `preload/runtime-host-renderer-operations.ts` to see 161 protocol operations turned into IPC.

### 2.3 native: why three Rust helpers exist

The body is TypeScript; `native/` holds three small Rust components, each covering something TypeScript is bad at.

| Directory | Shape | Why it exists |
|------|------|---------|
| `native/gitoxide-helper` | One-shot CLI reading strict JSON on stdin | Git object/tree work for the managed workspace. It needs `gix` for real object decoding, SHA-1/SHA-256, path normalization (`caseless`, `unicode-normalization`), and must be callable as a short-lived process with fixed argv and a minimal environment; see `docs/architecture/gitoxide-helper-invocation-owner-v1.zh-CN.md` |
| `native/runtime-host-peer` | `cdylib` loaded through a Node native bridge | Direct transport for Peer Mesh. libp2p (identify / kad / dcutr / noise / webrtc-direct) has no Node equivalent; Rust owns connections, hole punching and stream quotas |
| `native/runtime-host-windows-task-launcher` | Windows-only executable | Uses a Job Object (`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`) so a Host service process tree is reaped with the task instead of leaving orphans |

You can skip `native/` entirely while reading the TypeScript spine; return only for Peer Mesh or managed workspaces.

### 2.4 What one turn traverses

```text
Desktop renderer / CLI TUI
  └ preload or client/session-driver
     └ runtime-host  protocol: turn.start
        └ server/host-kernel.ts               admission, listeners, drain
           └ server/root-turn-coordinator.ts  RootTurnCoordinator: one root execution per Session
              └ server/session-admission-gate.ts  short critical section
                 └ runtime/session-manager.ts   SessionManager.sendMessage
                    └ runtime/runtime-kernel.ts RuntimeKernel.startTurn
                       └ runtime/agent-run.ts   AgentRun.begin/finalize
                          ├ runtime/ai-sdk-backend.ts  model/tool step loop
                          │  ├ runtime/model-adapter.ts  provider adaptation
                          │  └ runtime/tool-runtime.ts   tools, permissions, sandbox boundary
                          └ runtime/session-event-runtime-mapper.ts  SessionEvent → RuntimeEvent
                             └ storage/sqlite-runtime-store.ts  persist into runtime_events
                                └ projections: core/session.ts, runtime/runtime-event-read-model.ts, packages/ui
```

### 2.5 The Eval boundary

`packages/eval` does not implement another Runtime. It owns experiment semantics only:

```text
Experiment = benchmark + executor + subjects + tasks + repetitions
Cell       = task × repetition × subject
```

A Maka subject must cross the public Runtime Host client/protocol boundary; Harbor and Pier are executor adapters, not independent workflows. Understanding this stops you from looking for "another agent loop" inside `packages/eval`.

## 3. Recommended reading route

Each step lists entry files and an estimate (assuming 4–6 effective hours per day). The total is roughly 80–110 hours. Do not skip steps: the mental model from steps 1 and 2 compounds everywhere else.

### Step 0: Get the process running (2–4 h)

1. `apps/desktop/src/main/main.ts` — Electron startup, single-instance lock, diagnostic log capture
2. `apps/desktop/src/main/runtime-host-boot.ts` — how Desktop decides to connect or spawn a Host
3. `packages/runtime-host/src/client/connect-or-spawn.ts` — election and startup wait (`MAKA_RUNTIME_HOST_ELECTION_DEADLINE_MS`)
4. `packages/cli/src/cli-core.ts`, `runtime-host-run-command.ts` — subcommand parsing and `maka run`

Run `npm run cli:dev -- run "..."` first, then `npm run dev` and watch the same turn grow in DevTools.

### Step 1: core contracts (8–12 h)

| File | Focus |
|------|------|
| `packages/core/src/runtime-event.ts` | The seven dimensions of `RuntimeEvent`: identity, order, source, content, actions, refs, lifecycle; the `RuntimeEventContent` kinds; `partial` vs `status` |
| `packages/core/src/events.ts` | `SessionEvent`: renderer-facing vocabulary (`text_delta`, `tool_start`, `tool_result`, `sandbox_boundary_request`…). It is not the fact model |
| `packages/core/src/session.ts` | `SessionHeader`, `SessionStatus`, `TurnStatus`, `StoredMessage`, `ToolCallMessage`, `ToolResultMessage`, `TurnRecord` |
| `packages/core/src/agent-run.ts` | `AgentRunEvent` (append-only ledger with open `type`), `AgentRunStore` |
| `packages/core/src/runtime-event-store.ts` | `RuntimeEventStore`: invocation enumeration, terminal event, durability |
| `packages/core/src/permission.ts` | `PermissionMode = 'explore' \| 'ask' \| 'bypass'`, `PermissionRequest`, `PermissionResponse` |
| `packages/core/src/workspace-version-authority.ts` | `WorkspaceEpochRecordV1`, `WorkspaceHeadRecordV1`, reserved session id `maka_workspace_authority` |

Read every field comment on `RuntimeEvent`, then read `SessionEvent` and ask which fact each UI event corresponds to. This comparison is the single most important exercise in the guide.

### Step 2: the runtime loop (20–24 h) ⭐ core

**2.1 SessionManager (3–4 h)**

`packages/runtime/src/session-manager.ts` (5648 lines): `sendMessage()` is now a thin facade, `yield* this.runtimeKernel.startTurn(...)`. The rest is Session lifecycle, catalog, recovery and continuation claims.

**2.2 RuntimeKernel (4–5 h)**

`packages/runtime/src/runtime-kernel.ts` (3639 lines) is the active-execution control plane: it creates `AgentRun`, binds a Backend, maintains `turnId → runId`, routes stop/permission responses, maps Backend events into `RuntimeEvent`s and persists before exposing them, coalesces terminal events, drains the Backend stream and turns a missing terminal event into structured failure.

**2.3 The AgentRun envelope (3–4 h)**

`packages/runtime/src/agent-run.ts` (2064 lines) writes the user RuntimeEvent, the Turn projection and the Run composition at startup, then converges Session/Turn and commits the terminal state. It does not choose the model's next move; it guarantees which execution this is, which facts it produced and how it ended.

**2.4 AiSdkBackend and ModelAdapter (5–6 h)**

| File | Focus |
|------|------|
| `packages/runtime/src/ai-sdk-backend.ts` (645 lines) | Assemble system prompt, tool catalog, history; `streamText()`; consume text / thinking / step / finish / usage; enter ToolRuntime; loop until done or `maxSteps` |
| `packages/runtime/src/model-adapter.ts` (1506 lines) | Isolate provider differences: model construction, stream startup, chunk normalization, usage normalization, error classification |
| `packages/runtime/src/model-history.ts` | Build provider history (the replay plan) from RuntimeEvents |

**2.5 ToolRuntime (5–6 h)**

`packages/runtime/src/tool-runtime.ts` (3600 lines) is the dangerous side: tool availability, permission mode, timeout and abort propagation, repeated-failure gating, output truncation and archival, telemetry, artifacts. The sandbox boundary is the control flow most worth reading: a tool returns `sandbox_boundary_required` → the model calls `request_sandbox_boundary` → execution parks at a position with an identity → the decision returns through `RuntimeKernel.respondToSandboxBoundary()`. Permission requests and decisions are `actions.stateDelta`, not chat text. See `packages/runtime/src/sandbox/`.

**2.6 The event mapping bridge (2–3 h)**

`packages/runtime/src/session-event-runtime-mapper.ts` (695 lines) is a deterministic pure mapping: `tool_start`/`tool_result` → `function_call`/`function_response`, permissions → actions, error/abort/complete → terminal facts. It is a legacy bridge; read it to understand why two vocabularies exist.

**2.7 Context budget and compaction (3–4 h)**

`packages/runtime/src/context-budget.ts`, `history-compaction.ts`, `history-compact-*`. The rule: **compaction changes provider input projections, never history**. `selectSafeCompactionPrefix()` decides which prefix may be folded; the `context_compacted` system note records what happened.

### Step 3: storage and event sourcing (10–14 h) ⭐ core

| File | Focus |
|------|------|
| `packages/storage/src/state-root-composition.ts` | State Root assembly: writer lease, stores, recovery phases |
| `packages/storage/src/root-authority.ts` | Root marker, `rootId`, filesystem identity check, OS lock; an aliased directory cannot become a second writer |
| `packages/storage/src/sqlite-runtime-schema.ts` | `SQLITE_RUNTIME_SCHEMA_VERSION = 18`; `runtime_events`; `UNIQUE(invocation_id, event_seq)` |
| `packages/storage/src/sqlite-runtime-store.ts` | `SqliteRuntimeStore`: event append, partial snapshots, continuation claims, workspace epochs |
| `packages/storage/src/runtime-event-authority.ts` | Reserved-stream guard: workspace facts may only be written by the dedicated writer |
| `packages/storage/src/session-store.ts` | Message projections for UI and compatibility APIs |
| `packages/storage/src/agent-run-store.ts` | Operational Run ledger (`AgentRunEvent`) |
| `packages/storage/src/write-queue.ts` | `chainWrite()`: serialize writes for the same key |

The database is `runtime.sqlite` (`OPERATIONAL_STATE_DATABASE_NAME`), WAL mode, `synchronous = FULL`, `foreign_keys = ON`, `busy_timeout = 5000`. Main table:

```sql
CREATE TABLE runtime_events (
  event_id      TEXT PRIMARY KEY,
  session_id    TEXT NOT NULL,
  invocation_id TEXT NOT NULL,
  run_id        TEXT NOT NULL,
  turn_id       TEXT NOT NULL,
  event_seq     INTEGER NOT NULL CHECK (event_seq > 0),
  event_kind    TEXT NOT NULL,
  payload_json  TEXT NOT NULL,
  committed_at  INTEGER NOT NULL,
  UNIQUE (invocation_id, event_seq)
);
```

`event_seq` is unique per `(invocation_id, event_seq)`; that is what "ordered log" means at the storage layer. `event_kind` is a coarse label derived by `runtimeEventKind()` from `content.kind`, `status` and `actions`, used for indexing and triage.

Do not confuse the three durable states:

| Store | Contents | Question it answers |
|------|------|-------------|
| `RuntimeEventStore` | Canonical semantic facts | What actually happened, and how to rebuild other state |
| `SessionStore` | `StoredMessage` and Turn state | What the UI and compatibility APIs should show now |
| `AgentRunStore` | Operational Run events | Which model/tool stage this Run did what, and where it failed |

### Step 4: recovery and continuation (8–10 h)

| File | Focus |
|------|------|
| `packages/runtime/src/recovery-resolver.ts` | `resolveRuntimeRecovery()`: scan events, decide replay / reconcile / never-auto-retry per tool operation |
| `packages/runtime/src/runtime-resume.ts` | `RuntimeContinuationPlanner`, `buildSafeBoundaryContinuationPlan()`, `buildResumeReplayRuntimeEvents()` |
| `packages/runtime/src/runtime-ledger-repair.ts` | Ledger repair: rebuild missing projections from events |
| `docs/architecture/runtime-resume-architecture.md` | Formal definitions: crash convergence vs `safe_boundary_continuation` |

Key distinction: **crash recovery produces one explainable terminal state; it does not continue side effects from the breakpoint**. `safe_boundary_continuation` is a separate path that trusts only facts before a verified safe boundary; the production switch is `MAKA_RUNTIME_SAFE_BOUNDARY_RESUME=1`.

### Step 5: MCP (4–6 h)

`packages/mcp` is only 36 files and is a good small-but-complete sample.

| File | Focus |
|------|------|
| `packages/mcp/src/index.ts` | `McpClient` facade: connect, list tools, call, notifications, cancel |
| `packages/mcp/src/tool-discovery.ts`, `tool-binding.ts` | MCP tool → Maka tool catalog binding and naming |
| `packages/mcp/src/transport-security.ts` | Reject cleartext HTTP beyond loopback |
| `packages/mcp/src/oauth.ts` | OAuth and credential isolation |
| `packages/runtime/src/mcp-tools.ts` | How Runtime feeds MCP tools into ToolRuntime |
| `docs/architecture/mcp-runtime-architecture-draft.zh-CN.md` | Design intent and boundaries |

### Step 6: computer-use (4–6 h)

| File | Focus |
|------|------|
| `packages/computer-use/src/index.ts` | The only public entry: `selectComputerUseBackend()`, `createMakaCuBackend()` |
| `packages/computer-use/src/maka-cu-service.ts` | Executor supervision: JSON-RPC requests, cancellation, restart, generations |
| `packages/computer-use/src/maka-cu-protocol.ts` | `maka.cu/2` envelopes, snapshots, dispatch results, errors, key chords |
| `packages/computer-use/README.md` | Enabled only on macOS with an executable plus SHA-256; otherwise fail closed to `backendId: 'none'` |

### Step 7: runtime-host (12–16 h) ⭐ core

This is where multiple entry points share one execution authority, and it is the second-thickest package.

**7.1 Host Kernel and lifecycle**

`packages/runtime-host/src/server/host-kernel.ts` (`RuntimeHostKernel`): connection admission, operation dispatch, process retention, drain and close. Startup order (`docs/architecture/runtime-host-architecture.md` §3): acquire the writer lease → bind the Composition ID → establish listeners and enter `recovering` → construct the Composition and run recovery phases → publish `ready`.

**7.2 Two levels of serialization**

| Level | File | Guarantee |
|----|------|------|
| Short critical section | `server/session-admission-gate.ts` | Per-Session admission mutex; multiple Sessions acquire in stable order; async execution leaves the admission context |
| Root execution | `server/root-turn-coordinator.ts` (`RootTurnCoordinator implements HostedExecutionAuthority`) | At most one logical root execution per Session; different Sessions may run concurrently; child Sessions keep lineage constraints |
| Intent persistence | `server/root-admission-owner.ts` | Records Session/Turn/Run, user message, source messages, predecessor chain; reusing an ID with a different intent is not a valid retry |

**7.3 Public protocol**

`packages/runtime-host/src/protocol/operations.ts` aggregates 161 operations (`HOST_OPERATION_SPECS`), split by domain: `turn.ts` (`turn.start` / `turn.query` / `turn.stop` / `turn.regenerate` / `turn.resume.query`), `session-catalog.ts`, `session-transcript.ts`, `hosted-execution.ts`, `interaction.ts`, `peer-mesh.ts`, `plugin-platform.ts` and more. Each operation declares mode (query/command/control), availability, error codes and input/output decoders.

`protocol/operation-spec.ts`'s `defineOperation()` requires `decodeInput`, `decodeOutput` and an optional `assertOutputForInput`: the protocol validates at runtime rather than relying on TypeScript types alone.

**7.4 Client side**

`packages/runtime-host/src/client/index.ts`: `RuntimeHostConnection`, `reconnecting-connection.ts`, `session-subscription.ts`, `hosted-execution.ts`, `ssh-tunnel.ts`. Desktop and CLI both reuse it; only the transport differs (local IPC, WebSocket, SSH tunnel, Peer).

**7.5 Peer Mesh (experimental)**

| File | Focus |
|------|------|
| `packages/runtime-host/src/peer-mesh/owner.ts`, `node.ts`, `store.ts` | Signed membership, rosters, invitations, reachability |
| `packages/runtime-host/src/peer-reachability/` | Publishing and refreshing address evidence |
| `packages/runtime-host/src/transport/peer-native.ts` | TypeScript ↔ Rust bridge |
| `packages/runtime-host/src/transport/resumable-peer-stream.ts` | Byte-offset resume across path changes |
| `docs/architecture/peer-mesh-architecture.md` | Identity, membership, path admission, recovery boundaries |

Peer Mesh supplies membership and connections only. It does **not** merge the execution authority of different Hosts, and it is not a VPN or a distributed State Root.

### Step 8: how CLI and Desktop reuse the kernel (8–10 h)

**CLI**

| File | Focus |
|------|------|
| `packages/cli/src/cli-core.ts` | `parseMakaCliArgs()`: default `tui`; `run`/`-p`, `activate`, `session-export`, `session-import`, `eval`, `--acp`, `update`, `runtime-host` |
| `packages/cli/src/runtime-host-cli-context.ts` | Resolve the connection target: local root, profile, remote |
| `packages/cli/src/runtime-host-session-driver.ts` | Wrap the Host protocol as the CLI's SessionDriver |
| `packages/cli/src/pi-tui-runner.ts`, `pi-tui-turn.ts` | TUI rendering and turn lifecycle |
| `packages/cli/src/acp/stdio-server.ts` | ACP (editor integration) entry |

**Desktop**

| File | Focus |
|------|------|
| `apps/desktop/src/main/runtime-host-boot.ts` | Spawn or take over a Host, recovery phases and startup progress |
| `apps/desktop/src/main/runtime-host-client.ts` | `DesktopRuntimeHostClient`: connect, reconnect, subscribe |
| `apps/desktop/src/preload/runtime-host-renderer-operations.ts` | Protocol operations → IPC allowlist |
| `apps/desktop/src/renderer/app-shell.tsx` | Compose shared UI; the renderer never reads or writes the database |

Rule of thumb: if it is execution semantics, both sides should agree; a disagreement is a bug, not a design.

### Step 9: UI projections (6–8 h)

| File | Focus |
|------|------|
| `packages/ui/src/index.ts` | Public barrel; components and projection helpers are mixed, distinguish them |
| `packages/ui/src/live-turn-projection.ts`, `live-turn-buffer.ts` | Fold streaming events into a renderable turn |
| `packages/ui/src/transcript-projection.ts` | Persisted messages → timeline; `stepId` orders thinking/text/tools |
| `packages/ui/src/chat-view.tsx`, `chat-turn.tsx` | Conversation and single-turn rendering |
| `packages/ui/src/materialize.ts` | Projection materialization: incremental events → stable view model |

The UI is fed by `session.transcript.page`, `session.turns.query` and subscriptions; it never derives runtime state on its own.

### Step 10: Eval (5–7 h)

| File | Focus |
|------|------|
| `packages/eval/src/spec.ts` | Experiment spec: benchmark, executor, subjects, tasks, repetitions |
| `packages/eval/src/experiment.ts`, `attempt-store.ts` | Cells and immutable attempts; the earliest valid attempt is authoritative |
| `packages/eval/src/maka-subject.ts`, `harbor-maka-subject.ts` | A Maka subject must go through the Host client/protocol |
| `packages/eval/src/result.ts`, `fleet.ts` | Result kernel (score/usage/cost/status) and parallel budgets |

## 4. Key data structures

| Name | Location | In one line |
|------|------|--------|
| `RuntimeEvent` | `packages/core/src/runtime-event.ts` | The only canonical fact; `id/invocationId/runId/sessionId/turnId/ts` plus `role/author/content/actions/refs/partial/status` |
| `RuntimeEventContent` | same | `text` / `thinking` / `function_call` / `function_response` / `error` / `system_note` … |
| `RuntimeEventActions` | same | Permissions, questions, forms, usage, `endInvocation`, `toolDispatch`, `workspaceFact`, `continuationStart` |
| `RuntimeEventRefs` | same | `toolCallId`, `stepId`, `operationId`, `artifactId`, `providerRequestTraceId` |
| `SessionEvent` | `packages/core/src/events.ts` | Renderer-facing events; a different layer from RuntimeEvent |
| `SessionHeader` | `packages/core/src/session.ts:243` | Durable Session header: workspaceRoot, cwd, model, permissionMode, backend, status |
| `TurnStatus` | `packages/core/src/session.ts:100` | `running` / `completed` / `aborted` / `failed` |
| `StoredMessage` | `packages/core/src/session.ts:767` | Union for UI/compatibility projections (user/assistant/tool_call/tool_result/...) |
| `ToolCallMessage` / `ToolResultMessage` | `packages/core/src/session.ts:846` / `:877` | Projection-side tool pairing; `toolUseId` is the matching key |
| `TurnRecord` | `packages/core/src/session.ts:1176` | Turn state view; `statusSource` distinguishes recorded from inferred |
| `AgentRunEvent` | `packages/core/src/agent-run.ts:187` | Operational Run ledger record; `type` is an open string for cross-version readability |
| `RunCompositionSnapshot` | `packages/core/src/run-composition.ts` | Immutable input baseline for one Run (prompt/tool/option hashes) |
| `RuntimeEventStore` | `packages/core/src/runtime-event-store.ts:73` | Canonical event store interface; `durability: 'canonical'` fails the run closed |
| `PermissionRequest` / `PermissionMode` | `packages/core/src/permission.ts` | Three permission modes: `explore` / `ask` / `bypass` |
| `WorkspaceEpochRecordV1` / `WorkspaceHeadRecordV1` | `packages/core/src/workspace-version-authority.ts` | Managed-workspace epoch and accepted head |
| `AgentRun` (class) | `packages/runtime/src/agent-run.ts:242` | The durable envelope for one execution |
| `RuntimeKernel` | `packages/runtime/src/runtime-kernel.ts:382` | Active-execution control plane |
| `ToolRuntime` | `packages/runtime/src/tool-runtime.ts:477` | Tool execution, permissions, sandbox boundary, side-effect boundary |
| `RootTurnCoordinator` | `packages/runtime-host/src/server/root-turn-coordinator.ts:341` | Host-side root execution authority |
| `HOST_OPERATION_SPECS` | `packages/runtime-host/src/protocol/operations.ts:191` | Registry of 161 public operations |

## 5. Cross-cutting design

**5.1 Why event sourcing.** An agent execution is not a question and an answer; it is an open loop containing streams, tool side effects, user intervention and process failure. Maka collapses "did execution end" into one non-negotiable rule: **a Run ends exactly once, and its terminal RuntimeEvent is the only statement that it ended**. There is no second outcome record to keep in sync, so a crash cannot leave one saying "finished" while the other says "running". Missing terminal → `missing_terminal_event`; duplicate terminal → coalesced; wrong identity or `partial: true` terminal → rejected. Projections can therefore be rebuilt at any time, and the UI never needs to be the source of truth.

**5.2 The local-first trade-off.** All state lives in a local `runtime.sqlite` with no server. The price is solving multi-process writes, crash recovery and history compatibility yourself. Maka's answer: write authority for a State Root comes from an OS lock on a stable file plus a durable `rootId`; store facades must receive the owner/lease, and business code cannot bypass it by opening another connection. SQLite uses WAL + `synchronous = FULL` for explainability after a crash; partial snapshots are bounded and replaceable, so 10,000 streaming deltas do not become 10,000 permanent ledger rows.

**5.3 One kernel, several shells.** Reuse is not achieved through an abstract base class but through three closures: `packages/core` defines contracts; `packages/runtime` provides the SessionManager → RuntimeKernel → AgentRun spine; `packages/runtime-host` packages it as 161 remotely callable operations. Desktop reuses it through a preload allowlist, the CLI through a SessionDriver, Eval through a subject adapter. `SessionEvent` is legacy renderer vocabulary bridged one-way by `session-event-runtime-mapper.ts`; that bridge is itself visible evidence of migration cost.

**5.4 Errors and retries.** Errors are first normalized into non-terminal `error` content, then closed by a `failed` terminal fact; a `complete` cannot mask an observed error. Provider retries have their own vocabulary (`provider-retry-countdown.ts`, `ModelRetryDecision`), separate from terminal state. Tools are finer-grained: `ToolRecoveryMode` distinguishes `replay_safe` / `idempotent` / `reconcile` / `reattach` / `outcome_unknown` / `never_auto_retry`, and the resolver only does what it is allowed to do. `runtime/src/stream-watchdog.ts` owns idle timeouts; the watchdog is paused while a tool runs, because provider silence then is expected.

**5.5 Streaming and cancellation.** Streaming chunks carry `partial: true` and are superseded by a later non-partial event; model history must exclude partials. Cancellation is generation-bound: `stopSession()` marks active Runs stopped, then calls Backend `stop()`; a late `complete` cannot rewrite established aborted semantics. Permissions and questions are "pauses with an identity": the Session projects `waiting_for_user` while the Run keeps its execution identity, so a client that missed the live event can re-read the pending interaction.

**5.6 Concurrency and backpressure.** Three layers each own a segment: the Host's `SessionAdmissionGate` owns short critical sections; `RootTurnCoordinator` enforces one root execution per Session; Runtime's `AdmissionLimiter` bounds child-agent and Code Mode cell capacity (abort-aware FIFO). On storage, `chainWrite()` serializes writes for one key; streaming and transcript paths have paging and byte caps (`json-array-page-budget.ts`, `HOST_DIAGNOSTICS_RESULT_MAX_BYTES`) so a giant tool result cannot blow up IPC.

**5.7 Workspace version authority.** Managed-workspace Git tree changes go through a separate authority: workspace facts (`epoch_opened` / `baseline_accepted` / `version_accepted`) may only be written by the dedicated writer, and an ordinary writer is rejected by `assertNoReservedWorkspaceAuthorityAppend()`. Actual Git object work is delegated to `native/gitoxide-helper`, launched through an opaque capability with fixed argv, minimal environment, strict JSON and explicit exit codes: the classic "put the dangerous action in a small box".

## 6. Debugging and observation

**6.1 Logs and diagnostics.** The Desktop main process has `main-process-diagnostics.ts` and `DiagnosticLogBuffer`, and writes a recovery journal on crash; the Host exposes `host.diagnostics.query` (results capped at 72 KiB, at most 256 entries of 10 KiB each). When the CLI manages the service:

```bash
maka runtime-host service status
maka runtime-host service logs
```

When the Host is started as a child process, stderr can be piped out via `MAKA_RUNTIME_HOST_STDERR_PIPE`.

**6.2 Reading the event stream directly.** Open `runtime.sqlite` under the State Root read-only:

```bash
sqlite3 -readonly "$ROOT/runtime.sqlite" <<'SQL'
.headers on
.mode column
SELECT session_id, turn_id, run_id, COUNT(*) AS events, MIN(committed_at), MAX(committed_at)
FROM runtime_events
GROUP BY session_id, turn_id, run_id
ORDER BY MAX(committed_at) DESC
LIMIT 5;
SQL
```

The order of a complete turn (the smallest form of event-stream replay):

```bash
sqlite3 -readonly "$ROOT/runtime.sqlite" <<'SQL'
.mode line
SELECT event_seq, event_kind, json_extract(payload_json, '$.role')     AS role,
       json_extract(payload_json, '$.author')                          AS author,
       json_extract(payload_json, '$.content.kind')                    AS content_kind,
       substr(json_extract(payload_json, '$.content.text'), 1, 60)     AS text_head,
       json_extract(payload_json, '$.status')                          AS status,
       json_extract(payload_json, '$.partial')                         AS partial
FROM runtime_events
WHERE session_id = :session AND turn_id = :turn
ORDER BY event_seq;
SQL
```

The facts arrive roughly as `invocation_opened` → `text`/`thinking` → `function_call` → (watchdog paused while the tool runs) → `function_response` → next step → terminal event. Intermediate tool state lives in `tool_operations` and `tool_journal_events`; partial snapshots live in `runtime_partial_snapshots`.

**6.3 Session export.** `maka session-export` / `session-import` package a session into a portable bundle (`session-bundle-*`), which is the easiest way to replay a field issue locally.

**6.4 Tests as documentation.** The fastest single-module manual is the test in the same package:

```bash
npm --workspace @maka/runtime run build
node --test packages/runtime/dist/__tests__/session-event-runtime-mapper.test.js
node --test packages/runtime/dist/__tests__/runtime-ledger-repair.test.js
```

Four worth reading first: `session-event-runtime-mapper.test.ts` (vocabulary bridge), `session-manager-terminal-ledger.test.ts` (terminal uniqueness), `runtime-ledger-repair.test.ts` (ledger repair), and the admission / root-execution cases under `runtime-host/src/__tests__/`.

**6.5 Triage by failure semantics.** `missing_terminal_event` means the Backend swallowed its terminal event; `session_busy` points at a leaked reservation in `RootTurnCoordinator`; `host_draining` means the Host is closing, so the client should reconnect rather than retry the same request.

## 7. Core file index

| File | Priority | Contents |
|------|:---:|---------|
| `packages/core/src/runtime-event.ts` | ★★★ | Canonical fact model |
| `packages/core/src/session.ts` | ★★★ | Session/Turn/StoredMessage contracts |
| `packages/core/src/events.ts` | ★★★ | `SessionEvent` renderer vocabulary |
| `packages/runtime/src/session-manager.ts` | ★★★ | Product Session facade and recovery entry |
| `packages/runtime/src/runtime-kernel.ts` | ★★★ | Active-execution control plane |
| `packages/runtime/src/agent-run.ts` | ★★★ | Durable execution envelope |
| `packages/runtime/src/ai-sdk-backend.ts` | ★★★ | Model/tool step loop |
| `packages/runtime/src/model-adapter.ts` | ★★☆ | Provider adaptation |
| `packages/runtime/src/tool-runtime.ts` | ★★★ | Tool execution and sandbox boundary |
| `packages/runtime/src/session-event-runtime-mapper.ts` | ★★★ | Bridge between the two vocabularies |
| `packages/runtime/src/context-budget.ts` | ★★☆ | Context budget |
| `packages/runtime/src/history-compaction.ts` | ★★☆ | Safe compaction prefix |
| `packages/runtime/src/runtime-resume.ts` | ★★☆ | Continuation planning |
| `packages/runtime/src/recovery-resolver.ts` | ★★☆ | Tool recovery decisions |
| `packages/storage/src/sqlite-runtime-schema.ts` | ★★★ | Event tables and schema version |
| `packages/storage/src/sqlite-runtime-store.ts` | ★★★ | Event persistence |
| `packages/storage/src/root-authority.ts` | ★★★ | State Root write authority |
| `packages/storage/src/state-root-composition.ts` | ★★★ | Root assembly and recovery order |
| `packages/runtime-host/src/server/host-kernel.ts` | ★★★ | Host lifecycle and admission |
| `packages/runtime-host/src/server/root-turn-coordinator.ts` | ★★★ | Root execution authority |
| `packages/runtime-host/src/protocol/operations.ts` | ★★★ | Registry of 161 operations |
| `packages/runtime-host/src/client/connection.ts` | ★★★ | Client handshake and reconnect |
| `packages/cli/src/runtime-host-session-driver.ts` | ★★☆ | CLI reusing the Host |
| `apps/desktop/src/main/runtime-host-boot.ts` | ★★★ | Desktop starting/taking over a Host |

## 8. Version notes and final advice

**Baseline.** This article matches `main@de34dc1f2` (2026-09-15). Maka is moving fast (`package.json` version 0.2.0; the runtime-host documents baseline `09c73430c`). The following are most likely to change:

| Topic | Current fact | Signal of change |
|------|---------|---------|
| SQLite schema | `SQLITE_RUNTIME_SCHEMA_VERSION = 18` | A new migration block; check the version before reading |
| Host protocol | 161 operations | Additions/removals change `HOST_OPERATION_SPECS`; client compatibility rides on `protocol-compatible-changes/` |
| Backend convergence | `SessionEvent` is still the Backend output, mapped by the mapper | Backend emitting RuntimeEvents directly (`AiSdkBackend` decomposition) |
| Continuation | `safe_boundary_continuation` requires `MAKA_RUNTIME_SAFE_BOUNDARY_RESUME=1` | A change to the default |
| Peer | Experimental; `directPeer` needs the native module and a key | Enabled by default, or a protocol version bump |
| Computer Use | macOS only, executable + SHA-256 | A new platform or a new `maka.cu` protocol version |

**Four pieces of advice.**

1. **Trace one turn before reading directories.** Following `turn.start` to the terminal event is an order of magnitude faster than reading packages top to bottom.
2. **Treat events as the primary key.** Any question of the form "where did this state come from" is usually a `WHERE session_id = ? AND turn_id = ? ORDER BY event_seq`.
3. **Separate facts from projections.** Changing only a projection never changes history; if you need to change history, you are in the wrong layer.
4. **Respect the authority vocabulary.** On seeing owner / lease / capability, ask who allowed it and when it is released before asking whether the logic is right.

Maka is larger than Nginx, but its skeleton is narrower than it looks: **one event log, one execution kernel, one Host authority, several shells**. Hold that line, and the half-million lines of `runtime` become details along it.
