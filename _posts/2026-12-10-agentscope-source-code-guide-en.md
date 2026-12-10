---
layout: post
title: "AgentScope Source Code Reading Guide"
date: 2026-12-10 09:30:00 +0800
categories: AgentScope
tags: AgentScope source-code Python agent middleware events
lang: en
ref: agentscope-source-code-guide
summary: "AgentScope source code reading guide - following the lifecycle of one reply through Agent, Msg, ChatModel, Toolkit, Middleware, Permission, Workspace, App and Pipeline, with a code map, a reading order and the traps to avoid (based on main@1d2a657, v2.0.14dev)"
---

# AgentScope Source Code Reading Guide

> Verified against **`main` at commit `1d2a657` (`__version__ = "2.0.14dev"`)**. Every path, class and method named below can be grepped in that tree.
> Repository: <https://github.com/agentscope-ai/agentscope> (Python 3.11+, ~37k stars)

## 1. Before you start

### 1.1 What you need to know

AgentScope is plain Python; the language is not the obstacle. The real difficulty is **conceptual layering** — the same "message" exists in three shapes across three layers, and reading gets easy once you know which layer owns what.

| Topic | How far you need to go | Where it lives |
|-------|------------------------|----------------|
| asyncio | `async`/`await`, `AsyncGenerator`, `Queue`, cancellation | `agent/_agent.py`, `event/` |
| pydantic v2 | `BaseModel`, `Field` validation, `TypeAdapter` | `message/_base.py`, `agent/_config.py` |
| ReAct | the reason → act → observe loop, and what one iteration is | `agent/_utils.py` (`Reasoning`/`Acting`/`Exit`) |
| Streaming events | deltas versus terminal events, and how they compose | `event/_event.py` |
| Provider differences | why the same tool call looks different per API | `formatter/` |
| Sandboxes | containers and leases at a basic level | `workspace/` |

### 1.2 Three sentences to hold on to

1. **There is exactly one `Agent` class.** No `ReActAgent` subclass tree. Behaviour comes from composing `model`, `toolkit`, `middlewares` and four config objects.
2. **The loop is a pure state machine.** `_next_action()` reads state and returns one of three actions (`Reasoning` / `Acting` / `Exit`); every side effect happens in the caller, `_reply_impl()`. Understand this function before anything else.
3. **Events are a contract, not a log.** The ~30 event classes in `event/` are the only thing a frontend should depend on. `Msg` is the finished result; events are the in-flight deltas.

### 1.3 Run it first

```bash
git clone https://github.com/agentscope-ai/agentscope.git
cd agentscope && pip install -e .

export DASHSCOPE_API_KEY=sk-...
python examples/console/main.py
```

`examples/console/main.py` is the file to read before anything else, because it lays out how a complete agent is assembled: `Agent` + `DashScopeChatModel` + `LocalWorkspace` + `AgenticMemoryMiddleware` + `launch_console`. Forty lines, and every main character of this guide appears in them.

## 2. The code map

Build a sense of what is worth reading. Sizes are the rough line count of `src/agentscope/<dir>/*.py`:

| Directory | ~Lines | Responsibility | When to read |
|-----------|--------|----------------|--------------|
| `agent/` | 5.7k | the entire `Agent`: reply loop, tool dispatch, context compression | first — `_agent.py` is the main arena |
| `formatter/` | 6.6k | translation between `Msg` and each provider's wire format | third — read one provider at a time |
| `workspace/` | 4.6k | local/container/remote sandbox backends and leases | fifth |
| `app/` | 4.3k | service layer: routers, session manager, hubs, RAG | sixth |
| `tool/` | 2.9k | `Toolkit`, builtin tools (bash/read/write/edit/grep/glob…), tool groups | fourth |
| `middleware/` | 2.7k | nine hooks plus budget/rag/tracing/steering implementations | fifth |
| `tui/` + `console/` | 4k | two terminal frontends | only when building a UI |
| `model/` | 2.3k | `ChatModelBase` and eleven provider implementations | third |
| `permission/` | 1.2k | rule engine: `PermissionRule`, decision types | fourth |
| `message/` | 1.1k | `Msg`, `ContentBlock`, `Usage` | second — thinnest and most misunderstood |
| `rag/`, `embedding/`, `mcp/`, `skill/`, `sop/` | 0.5–1.5k each | domain capabilities, on demand | as needed |
| `pipeline/` | 0.2k | `PipelineProtocol`, `TeamPipeline`, `GoalPipeline` | sixth |
| `event/`, `state/`, `types/`, `credential/` | small | event definitions, session state, aliases, credentials | reference |

**If you only read three places**: `agent/`, `message/`, `event/`. They carry 80% of the architecture.

## 3. Spine one: the lifecycle of one reply

This is the most important section. Follow it in `src/agentscope/agent/_agent.py`.

### 3.1 Construction: everything starts with the parameters

```python
Agent(
    name: str,
    system_prompt: str,
    model: ChatModelBase,
    toolkit: Toolkit | None = None,
    middlewares: list[MiddlewareBase] | None = None,
    state: AgentState | None = None,
    offloader: Offloader | None = None,
    model_config: ModelConfig | None = None,
    context_config: ContextConfig | None = None,
    react_config: ReActConfig | None = None,
    injection_config: InjectionConfig | None = None,
)
```

The first five are **dependencies** (model, tools, middleware, state, offloader); the last four are **behaviour parameters**. If you want to change how the agent behaves without writing code, you touch the configs. If you want to add capability, you touch `toolkit` and `middlewares`.

All four live in `agent/_config.py`:

- `ReActConfig`: `max_iters`, `structured_output_grace_iters`, `stop_on_reject`, `interruption_message`
- `ContextConfig`: `trigger_ratio` (0.8 by default — compress at 80% occupancy), `reserve_ratio` (0.1), `compression_prompt`, `summary_schema`, `tool_result_limit`, `max_image_num`
- `InjectionConfig`: `inject_runtime_state`, `timezone`/`time_format`/`time_interval`, `tool_retries_limit`, `template`
- `ModelConfig`: `max_retries` and friends

### 3.2 Entry points: reply and reply_stream

Four methods make up the surface: `reply()`, `reply_stream()`, `observe()`, `compress_context()`, plus `interrupt_reply()` for cancellation.

- `reply()` runs to completion and returns one `Msg`
- `reply_stream()` is the **real implementation**: an `AsyncGenerator` that drives the loop and yields events; `reply()` just drains it
- `observe()` pushes messages into context without triggering reasoning
- `compress_context()` forces a compression pass

Read `reply_stream()` and follow it downward — starting from `reply()` will strand you in event-consumption code.

### 3.3 The heart: the `_next_action` state machine

The loop lives in `_reply_impl()`, and each iteration asks `_next_action()` what to do. The docstring says it plainly:

> Decide the next action from the current state. **Read-only**: all side effects are performed by the caller `_reply_impl`.

Three return values (defined in `agent/_utils.py`):

| Return value | Meaning | What the caller does |
|--------------|---------|----------------------|
| `Reasoning` | time to call the model | assemble prompt, call model, turn the response into events |
| `Acting(tool_calls=...)` | there are executable tool calls | batch, check permission, execute, feed results back |
| `Exit(...)` | the reply ends, or must pause | emit `ReplyEndEvent` / wait for confirmation / wait for external execution |

The decision order matters: first look for unfinished tool calls (`state.get_awaiting_tool_calls`); if there are any, execute them; only then consider another model turn; otherwise exit. That order is why tool results are always consumed before the next reasoning step.

### 3.4 Reasoning: from `Msg` to a provider API call

Along `_reasoning_impl()` → `_prepare_model_input()` → `_call_model()`, the layering shows up clearly: **`Msg` is AgentScope's own message model; provider formats are produced by `formatter/`.**

- `message/_base.py`: `Msg` (`id`, `name`, `content: list[ContentBlock]`, `role`, `metadata`, `usage`, `finished_reason`, `structured_output`, `error`)
- `model/_base.py`: `ChatModelBase` — unified `__call__`, retries, usage accounting
- `formatter/_formatter_base.py` plus eleven provider formatters: OpenAI, Anthropic, DashScope, Gemini, Ollama, Moonshot, DeepSeek, MiniMax, Volcengine, xAI, Zhipu

**The trap**: thinking a formatter only formats strings. Tool schemas, multimodal content blocks, thinking blocks and structured output are all translated here. Adding a provider means one class in `model/` and one in `formatter/`.

On the way back, `_convert_chat_response_to_event()` and `_convert_tool_chunk_to_event()` split the response into events (`TextBlockStartEvent` → several `TextBlockDeltaEvent` → `TextBlockEndEvent`).

### 3.5 Acting: tool calls do not just run one by one

The execution path is:

1. `_batch_tool_calls()` decides the batches (concurrent versus sequential, driven by tool declarations)
2. `_check_permission()` consults the rule engine in `permission/`: allow, deny, or ask the user
3. Asking the user emits `RequireUserConfirmEvent`, and the agent **suspends** — that is the `Exit` branch in `_next_action`
4. `_execute_tool_call()` → `Toolkit.call_tool()` actually runs it
5. Results are written back into context and emitted as `ToolResultStartEvent` / `ToolResultTextDeltaEvent` / `ToolResultEndEvent`

Concurrency is handled by two separate paths, `_execute_concurrent_tool_calls()` and `_execute_sequential_tool_calls()`; tool groups in `tool/_tool_group.py` decide which side a tool falls on.

### 3.6 Context: when to compress, and what

Two numbers decide it: `ContextConfig.trigger_ratio` (0.8) and `reserve_ratio` (0.1). The methods look long, but the logic is clean:

- `_split_context_for_compression()` — carve out a compressible prefix
- `_split_tool_result_for_compression()` — oversized tool results get their own path (`tool_result_limit`)
- `_compress_context_impl()` — use `summary_schema` (`task_overview`, `current_state`, `important_discoveries`, `next_steps`, `context_to_preserve`) to produce a **structured** summary rather than free text
- `_limit_context_images()` — trim images to `max_image_num`
- `Offloader` (optional) — push compressed content and raw tool results out of context, leaving pointers

This is one of v2's most worthwhile changes and the most reusable idea in the repo: **the compression artefact has a schema**.

## 4. Spine two: two vocabularies, kept apart

The most common beginner confusion: "why do `Msg` and `Event` describe the same thing?"

| | `Msg` | `Event` |
|---|-------|---------|
| Location | `message/_base.py` | `event/_event.py` |
| Granularity | one finished result | in-flight deltas |
| Consumers | business code, persistence, tests | frontends, progress display |
| Tool calls | `tool_call` / `tool_result` content blocks | `ToolCallStart/Delta/End`, `ToolResult*` |
| Termination | `finished_reason` (e.g. `LENGTH`) | `ReplyEndEvent` |

Roughly thirty event classes, best read in three groups:

- **Reply lifecycle**: `ReplyStartEvent`, `ReplyEndEvent`
- **Model output**: `ModelCallStartEvent`, `TextBlock*`, `ThinkingBlock*`, `DataBlock*`, `HintBlockEvent`
- **Tools and human-in-the-loop**: `ToolCall*`, `ToolResult*`, `RequireUserConfirmEvent`, `RequireExternalExecutionEvent`, `UserConfirmResultEvent`, `ExternalExecutionResultEvent`, `UserInterruptEvent`, `ExceedMaxItersEvent`

**To build a frontend, depend on `event/` only — you never need to understand `agent/`.**

## 5. Extension points: how far you can get without forking

Most people read source in order to change behaviour. Check these first; you probably do not need a fork.

### 5.1 Middleware: nine hooks

`MiddlewareBase` in `middleware/_base.py` exposes: `on_reply`, `on_reasoning`, `on_acting`, `on_check_permission`, `on_model_call`, `on_compress_context`, `on_system_prompt`, `list_tools`, `get_middleware_key`.

Note the last two: middleware can change **the world the agent sees** (available tools, system prompt), not just observe it. The shipped implementations prove the point — `_budget.py` enforces budgets, `_model_router.py` swaps models, `_rag.py` injects retrieval, `_steering.py` handles mid-run steering, `_longterm_memory/` adds persistent memory, `_tracing/` wires tracing, `_tts_middleware.py` speaks.

### 5.2 Toolkit: tools, MCP and skills behind one door

`Toolkit` in `tool/_toolkit.py` offers `add_tool()`, `remove_tool()`, `get_tool()`, `get_tool_schemas()`, `call_tool()`, `check_tool_available()`, plus skill entry points such as `get_skill_instructions()`.

It is also the facade for the **MCP client** and the **skill loader**. `tool/_builtin/` holds the builtin set — bash, read, write, edit, grep, glob, ask_user, powershell — while `_meta.py` and `_tool_group.py` handle meta tools and grouping.

### 5.3 Workspace: eight sandbox backends

`workspace/__init__.py` exports `LocalWorkspace`, `DockerWorkspace`, `E2BWorkspace`, `DaytonaWorkspace`, `K8sWorkspace`, `OpenSandboxWorkspace`, `AppleContainerWorkspace`, `BubblewrapWorkspace`, all under `WorkspaceBase`, with `SandboxLeaseLost` for lost leases.

**This is what makes tool execution safe**: builtin bash and file tools operate inside the workspace, not on arbitrary host paths.

### 5.4 Permission: a rule engine

`PermissionRule` in `permission/_rule.py` has four fields: `tool_name`, `rule_content`, `behavior`, `source`. Matches produce decisions (allow / deny / ask), defined in `_decision.py`. Tightening or loosening tool access is a rule-table change, not a loop change.

## 6. Spine three: from a single agent to a service

### 6.1 Multi-agent: pipelines

`pipeline/` exports only four names, deliberately thin:

- `PipelineProtocol`
- `TeamPipeline` + `TeamMember`
- `GoalPipeline`

All of them **compose `Agent`**; none is a second execution kernel. That is the same point as 1.2: there is one Agent.

### 6.2 Deployment: `app`

`app/_app.py` is the service skeleton, with `_router/`, `_manager/`, `_service/`, `hub/` (`HubBase`, `MCPHubBase`, `SkillHubBase`), `access/` (`ResourceAccessPolicyBase`), and RAG-side `LocalBlobStore` / `KnowledgeBaseManagerBase`.

Start here to serve agents over HTTP, attach a web UI, or speak A2A; `examples/web_ui`, `examples/agent_service` and `examples/a2a` are the matching samples.

## 7. A reading order that works

Six half-days, each with a concrete output.

**Half-day 1 — run it, read the sample.** `examples/console/main.py`; produce a list of which object plays which role at assembly time.

**Day 2 — the loop.** `reply_stream()` → `_reply_impl()` → `_next_action()`; produce a diagram of one iteration and the branch conditions for `Reasoning` / `Acting` / `Exit`.

**Half-day 3 — messages and models.** `Msg` and `ContentBlock` → `ChatModelBase` → one provider formatter you know well; produce your own model adapter.

**Half-day 4 — tools and permissions.** `tool/_toolkit.py` → two builtin tools → `permission/_rule.py`; produce a custom tool with its access rules.

**Half-day 5 — middleware and sandboxes.** The nine hooks → one implementation such as `_budget.py` or `_rag.py` → `workspace/_base.py`; produce a middleware that changes which tools are visible.

**Half-day 6 — services and multi-agent.** `pipeline/_base.py` → `app/_app.py`; produce a decision on whether your use case needs a pipeline or your own orchestration.

## 8. Four traps

1. **Looking for a `ReActAgent` class.** There isn't one. ReAct lives in `ReActConfig` and the three-state transition in `_next_action`.
2. **Assuming formatters just format.** They are the sole exit between AgentScope's message model and provider APIs — tool schemas, multimodal blocks and thinking included.
3. **Treating events as logs.** Events are the public contract with frontends; changing them is an API change. The finished result lives in `Msg`.
4. **Assuming middleware is only cross-cutting.** `list_tools` and `on_system_prompt` change the agent's behavioural boundary — the most underrated extension point in v2.

## 9. Grep cheatsheet

```bash
# the loop and its three actions
grep -n "_next_action\|class Reasoning\|class Acting\|class Exit" -r src/agentscope

# every hook
grep -n "async def on_" src/agentscope/middleware/_base.py

# every event
grep -n "^class .*Event" src/agentscope/event/_event.py

# provider adapters
ls src/agentscope/model/ && ls src/agentscope/formatter/

# config defaults
grep -n "Field(default" src/agentscope/agent/_config.py

# builtin tools
ls src/agentscope/tool/_builtin/
```

## 10. Closing

AgentScope v2 commits to one idea: **a single agent surrounded by replaceable boundaries** — model, tools, sandbox, middleware, frontend. Extension happens by composition and hooks, not inheritance.

The right way to read it is not directory by directory, but along a single spine: **how one `reply()` travels from entry to completion**. Everything you touch on that path teaches you a layer; the remaining directories are branches off it.

---

*Written against `main@1d2a657` (v2.0.14dev). The project moves fast — if a name or default has drifted, trust the current tree over this article.*
