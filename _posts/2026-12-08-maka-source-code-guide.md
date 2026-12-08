---
layout: post
title: "Apache Maka 源码阅读指南"
date: 2026-12-08 12:50:00 +0800
categories: Maka
tags: Apache Maka 源码 TypeScript Agent 事件溯源 Runtime
lang: zh
ref: maka-source-code-guide
summary: "Apache Maka 源码阅读指南 - 从读前准备、代码地图、core/runtime/storage 事件溯源主线、runtime-host 执行权威到 CLI、Desktop、UI 与 Eval 的系统化阅读路线（基于 main@de34dc1f2）"
---

# Apache Maka 源码阅读指南

> 本文按 **main 分支 commit `de34dc1f2`（2026-09-15）** 核对，文中所有路径、包名与类型名都可以在该仓库树中直接 grep 到。
> 仓库：<https://github.com/apache/maka>（Apache 孵化项目）

## 一、读前准备

### 1.1 必备知识

Maka 是一个 TypeScript 单体仓库（monorepo），难点不在语言，而在**边界**：哪些事实是权威的、谁有权写、谁只是投影。读之前请把下面几项补齐。

| 主题 | 需要准备到什么程度 | 对应源码位置 |
|------|-------------------|-------------|
| 事件溯源 | append-only 日志 + 纯函数投影；理解"状态是日志的函数" | `packages/core/src/runtime-event.ts`、`docs/architecture/runtime-core-architecture-draft.md` |
| Agent 循环 | 模型 → 工具调用 → 工具结果 → 再进模型；step 的概念 | `packages/runtime/src/ai-sdk-backend.ts`、`tool-runtime.ts` |
| 异步流 | `AsyncIterable<SessionEvent>`、背压、取消信号 `AbortSignal` | `packages/runtime/src/runtime-kernel.ts`、`stream-watchdog.ts` |
| SQLite | WAL、`busy_timeout`、外键、唯一约束如何表达顺序 | `packages/storage/src/sqlite-runtime-schema.ts` |
| 进程与 IPC | Electron 主/渲染进程、stdio framed transport、WebSocket | `apps/desktop/src/main/`、`packages/runtime-host/src/transport/` |
| local-first | 无服务端、单写者租约、崩溃后自愈而不是重放副作用 | `packages/storage/src/root-authority.ts`、`state-root-composition.ts` |
| 前端投影 | UI 事件与运行时事实是两套词汇，不是同一份数据 | `packages/core/src/events.ts`、`packages/ui/src/live-turn-projection.ts` |

### 1.2 先记住三句话

1. **日志就是运行时。** 模型消息、思考、工具调用与结果、权限决策、终止事实都是 `RuntimeEvent`；UI、下一轮 prompt、崩溃恢复都是它的投影。
2. **一个 State Root 只有一个 Runtime Host 写。** Desktop、TUI、CLI、Bot、Eval 都是 client 或 adapter，不为同一份状态再起第二个 Runtime。
3. **所有入口复用同一个内核。** `packages/runtime` 是 SessionManager → RuntimeKernel → AgentRun → ToolRuntime 的执行脊柱，`packages/runtime-host` 把它包成协议，CLI 与 Desktop 只是外壳。

### 1.3 怎么跑起来

| 项目 | 要求 | 依据 |
|------|------|------|
| Node.js | **22.19.0 或更新**（CI 用 24） | 根 `package.json` 的 `engines` |
| 包管理器 | npm 11（`packageManager: npm@11.19.0`） | 根 `package.json` |
| 外部工具 | `ripgrep`（Runtime 的 `Grep` 工具依赖） | `README.md` |
| Rust | 1.98（仅构建 `native/` 下三个 helper 时需要） | 各 `rust-toolchain.toml` |

```bash
git clone https://github.com/apache/maka.git
cd maka
npm ci

npm run dev            # Desktop 开发模式（HMR），最快看到一条 turn
npm run dev:full       # 先构建全部 workspace，再起 Electron
npm run cli:dev        # TUI（默认子命令就是 tui）
npm run cli:dev -- run "Summarize this repository and identify its most important risk"
npm run cli:dev -- --help
```

```bash
npm run build          # core → storage → mcp → runtime → runtime-host → computer-use → eval → cli → ui → desktop
npm run typecheck
npm test               # build:test 后并行跑各包
npm run test:dist      # 直接跑已编译测试
```

单包测试是 `node --test "dist/**/*.test.js"`，**测的是 `dist` 不是 `src`**；改完先 `npm --workspace @maka/runtime run build`。Desktop 调试用 DevTools，Host 是独立进程，最有效的手段是看 `runtime.sqlite` 的事件流（第六章）。

### 1.4 约定速查

| 约定 | 说明 |
|------|------|
| ESM + `.js` 后缀 | `moduleResolution: Bundler`；相对 import 写 `./foo.js`，即使源文件是 `foo.ts` |
| 子路径导出 | `@maka/core` 没有 `main`，只能 `import { RuntimeEvent } from '@maka/core/runtime-event'`；`package.json` 的 `exports` 是唯一合法入口 |
| 契约在 core，实现在 runtime/storage | `core` 只有类型与纯函数；有 I/O 的在 `runtime`、`storage`、`runtime-host` |
| authority / owner / capability 命名 | 看到这三个词，说明它在讲"谁有权做这件事"，而不只是"谁调用了谁" |
| fact vs projection | `RuntimeEvent` 是 fact；`StoredMessage`、`SessionSummary`、UI turn 是 projection |
| `dist` 是构建产物 | 不要手改；`tsc -p tsconfig.json` 生成，`composite: true` 带增量 |
| 测试位置 | 同包 `src/__tests__/`；`runtime` 有 239 个条目、`runtime-host` 有 191 个条目 |

## 二、代码地图

### 2.1 packages：每个包的职责与入口

规模数据来自 `find packages/<pkg>/src -name '*.ts' -o -name '*.tsx' | xargs cat | wc -l`，用于建立"哪块最厚"的直觉。

| 包 | 规模（约） | 职责 | 入口 |
|----|-----------|------|------|
| `packages/core` | 278 / 75k | 纯契约：Session、RuntimeEvent、AgentRun、permission | `src/runtime-event.ts`、`src/session.ts`、`src/events.ts` |
| `packages/runtime` | 558 / 267k | 执行内核：SessionManager、RuntimeKernel、AgentRun、Backend、ToolRuntime | `src/session-manager.ts`、`src/runtime-kernel.ts` |
| `packages/storage` | 270 / 132k | SQLite 与状态根：`runtime.sqlite`、事件持久化、workspace 版本权威 | `src/state-root-composition.ts`、`src/sqlite-runtime-store.ts` |
| `packages/runtime-host` | 499 / 247k | hosted 执行权威、公开协议（161 个 operation）、Peer Mesh | `src/server/host-kernel.ts`、`src/protocol/operations.ts`、`src/client/index.ts` |
| `packages/mcp` | 36 / 13.7k | MCP client：stdio / HTTP / SSE、OAuth、工具发现与表单 | `src/index.ts` |
| `packages/computer-use` | 18 / 9k | Computer Use 契约到原生 `maka-cu` 执行器 | `src/index.ts`、`src/maka-cu-service.ts` |
| `packages/eval` | 42 / 11.8k | benchmark 实验语义：Experiment / Cell / Attempt | `src/index.ts`、`src/runner.ts` |
| `packages/cli` | 185 / 106k | TUI、`maka run`、`eval`、`runtime-host`、ACP server | `src/cli.ts` → `src/cli-core.ts` |
| `packages/ui` | 198 / 48.8k | 共享 React 组件与投影：聊天、工具卡片、输入框 | `src/index.ts` |
| `apps/desktop` | 1080 / 272k | Electron 外壳：主进程、preload 桥、renderer | `src/main/main.ts`、`src/preload/preload.ts` |

`packages/runtime` 与 `packages/runtime-host` 加起来超过 50 万行，是绝对重心。`packages/core` 很小，但它是所有边界的定义处，值得先读。

### 2.2 apps/desktop 的三层

| 层 | 目录 | 职责 |
|----|------|------|
| 主进程 | `apps/desktop/src/main/`（183 个文件） | 启动 Runtime Host 或连接已有 Host、注册 IPC、窗口与菜单、更新、诊断 |
| preload | `apps/desktop/src/preload/` | 把 Host client 能力收窄成 renderer 可调用的一组操作（`runtime-host-renderer-operations.ts`） |
| 渲染进程 | `apps/desktop/src/renderer/`（135 个条目） | `app-shell.tsx` 组装 `@maka/ui`；不直接碰 SQLite，也不直接调模型 |

读法：从 `src/main/main.ts` 找到 `runtime-host-boot.ts`，看 Desktop 如何 connect-or-spawn 一个 Host，再看 `preload/runtime-host-renderer-operations.ts` 如何把 161 个协议操作映射成 IPC。

### 2.3 native：三个 Rust helper 为什么存在

Maka 主体是 TypeScript，`native/` 只有三个短小的 Rust 组件，每个都在补 TypeScript 不擅长的一件事。

| 目录 | 形态 | 存在原因 |
|------|------|---------|
| `native/gitoxide-helper` | 一次性 CLI，stdin 收严格 JSON | managed workspace 的 Git 对象树操作。需要 `gix` 做真实 object/tree 解码、SHA-1/SHA-256 双格式、路径规范化（`caseless` + `unicode-normalization`），且必须能被 Runtime Host 以"短生命周期 + 固定 argv + 最小环境"方式调用；见 `docs/architecture/gitoxide-helper-invocation-owner-v1.zh-CN.md` |
| `native/runtime-host-peer` | `cdylib`，Node 通过 native bridge 加载 | Peer Mesh 的直连传输层。libp2p（identify / kad / dcutr / noise / webrtc-direct）在 Node 里没有等价实现，需要 Rust 侧管理连接、打洞、stream 配额 |
| `native/runtime-host-windows-task-launcher` | Windows 专用可执行 | 用 Job Object（`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`）保证 Host 服务进程树随任务结束而回收，避免 Windows 上留下孤儿进程 |

读 TypeScript 主线时**可以完全跳过 `native/`**；只有读 Peer Mesh 或 managed workspace 时再回来。

### 2.4 一次 turn 穿过哪些文件

```text
Desktop renderer / CLI TUI
  └ preload 或 client/session-driver
     └ runtime-host  protocol: turn.start
        └ server/host-kernel.ts           准入、listener、drain
           └ server/root-turn-coordinator.ts   RootTurnCoordinator：单 Session 单根执行
              └ server/session-admission-gate.ts 短临界区
                 └ runtime/session-manager.ts   SessionManager.sendMessage
                    └ runtime/runtime-kernel.ts RuntimeKernel.startTurn
                       └ runtime/agent-run.ts   AgentRun.begin/finalize
                          ├ runtime/ai-sdk-backend.ts  模型/工具 step 循环
                          │  ├ runtime/model-adapter.ts  provider 适配
                          │  └ runtime/tool-runtime.ts   工具、权限、沙箱边界
                          └ runtime/session-event-runtime-mapper.ts  SessionEvent → RuntimeEvent
                             └ storage/sqlite-runtime-store.ts  runtime_events 落库
                                └ 投影：core/session.ts、runtime/runtime-event-read-model.ts、packages/ui
```

### 2.5 Eval 的边界

`packages/eval` 不实现另一个 Runtime。它只拥有实验语义：

```text
Experiment = benchmark + executor + subjects + tasks + repetitions
Cell       = task × repetition × subject
```

一个 Maka subject 必须走公开的 Runtime Host client/protocol 边界；Harbor 与 Pier 是 executor adapter，不是独立 workflow。理解这一点，才不会在 `packages/eval` 里找"另一套 agent 循环"。

## 三、推荐阅读路线

每步给出入口文件与耗时（按每天有效阅读 4–6 小时计）。总量大约 80–110 小时。**不要跳步**：第 1、2 步建立的心智模型会复利到后面所有模块。

### 第 0 步：把进程跑起来（2–4 小时）

1. `apps/desktop/src/main/main.ts` — Electron 启动、单实例锁、诊断日志安装
2. `apps/desktop/src/main/runtime-host-boot.ts` — Desktop 如何决定 connect 还是 spawn 一个 Host
3. `packages/runtime-host/src/client/connect-or-spawn.ts` — 选举与启动等待（`MAKA_RUNTIME_HOST_ELECTION_DEADLINE_MS`）
4. `packages/cli/src/cli-core.ts`、`runtime-host-run-command.ts` — 子命令解析与 `maka run`

先跑 `npm run cli:dev -- run "..."`，看一次完整输出；再跑 `npm run dev`，在 DevTools 里看同一条 turn 在 UI 上怎么长出来。

### 第 1 步：core 契约（8–12 小时）

| 文件 | 重点 |
|------|------|
| `packages/core/src/runtime-event.ts` | `RuntimeEvent` 七维：身份、顺序、来源、内容、actions、refs、生命周期；`RuntimeEventContent` 的 kind 列表；`partial` 与 `status` 的区别 |
| `packages/core/src/events.ts` | `SessionEvent`：renderer 面向的事件词汇（`text_delta`、`tool_start`、`tool_result`、`sandbox_boundary_request`…）；它不是事实模型 |
| `packages/core/src/session.ts` | `SessionHeader`、`SessionStatus`、`TurnStatus`、`StoredMessage`、`ToolCallMessage`、`ToolResultMessage`、`TurnRecord` |
| `packages/core/src/agent-run.ts` | `AgentRunEvent`（开放 type 的 append-only 账本）、`AgentRunStore` 接口 |
| `packages/core/src/runtime-event-store.ts` | `RuntimeEventStore` 接口：invocation 枚举、terminal event、durability |
| `packages/core/src/permission.ts` | `PermissionMode = 'explore' \| 'ask' \| 'bypass'`、`PermissionRequest`、`PermissionResponse` |
| `packages/core/src/workspace-version-authority.ts` | `WorkspaceEpochRecordV1`、`WorkspaceHeadRecordV1`、保留 session id `maka_workspace_authority` |

读法：先把 `RuntimeEvent` 的字段注释逐条读一遍，再看 `SessionEvent`，问自己"这个 UI 事件对应哪条事实"。这是整篇文档最重要的一次对照。

### 第 2 步：runtime 主循环（20–24 小时）⭐ 核心

**2.1 SessionManager（3–4 小时）**

`packages/runtime/src/session-manager.ts`（5648 行）：`sendMessage()` 已是薄门面，`yield* this.runtimeKernel.startTurn(...)`；其余是 Session 生命周期、catalog、恢复、continuation claim。

**2.2 RuntimeKernel（4–5 小时）**

`packages/runtime/src/runtime-kernel.ts`（3639 行）是活动执行控制面：创建 `AgentRun`、绑定 Backend、维护 `turnId → runId`、路由 stop/permission、把 Backend 事件映射成 `RuntimeEvent` 并先落库再外发、合并终止事件、排空后端流、缺终止事件则结构化失败。

**2.3 AgentRun 的持久信封（3–4 小时）**

`packages/runtime/src/agent-run.ts`（2064 行）启动时写用户 RuntimeEvent、Turn 投影与 Run composition，结束时收敛 Session/Turn 并提交终态；它不决定模型下一步，只保证"哪次执行、哪些事实、怎么结束"。

**2.4 AiSdkBackend 与 ModelAdapter（5–6 小时）**

| 文件 | 重点 |
|------|------|
| `packages/runtime/src/ai-sdk-backend.ts`（645 行） | 组装 system prompt、工具目录、历史；`streamText()`；消费 text / thinking / step / finish / usage；进入 ToolRuntime；循环直到结束或达到 `maxSteps` |
| `packages/runtime/src/model-adapter.ts`（1506 行） | provider 差异隔离：模型构造、流启动、chunk 归一化、usage 归一化、错误分类 |
| `packages/runtime/src/model-history.ts` | 从 RuntimeEvent 生成 provider 历史（replay 计划） |

**2.5 ToolRuntime（5–6 小时）**

`packages/runtime/src/tool-runtime.ts`（3600 行）是高危侧：工具可用性、权限模式、超时与取消传播、重复失败门控、输出截断与归档、telemetry、artifact。沙箱边界是最值得读的控制流：工具返回 `sandbox_boundary_required` → 模型调用 `request_sandbox_boundary` → 执行停在有身份的位置 → 决策经 `RuntimeKernel.respondToSandboxBoundary()` 回到 Backend；权限请求与决策是 `actions.stateDelta`，不是聊天文本。配套见 `packages/runtime/src/sandbox/`。

**2.6 事件映射桥（2–3 小时）**

`packages/runtime/src/session-event-runtime-mapper.ts`（695 行）是确定性的纯映射：`tool_start`/`tool_result` → `function_call`/`function_response`，permission → actions，error/abort/complete → 终止事实。它是历史遗留桥，读它是为了理解"为什么有两套词汇"。

**2.7 上下文预算与压缩（3–4 小时）**

`packages/runtime/src/context-budget.ts`、`history-compaction.ts`、`history-compact-*`。核心原则：**压缩只改 provider input 投影，不改历史**。`selectSafeCompactionPrefix()` 决定哪些前缀可以被安全折叠；system note `context_compacted` 记录发生过什么。

### 第 3 步：storage 与事件溯源（10–14 小时）⭐ 核心

| 文件 | 重点 |
|------|------|
| `packages/storage/src/state-root-composition.ts` | State Root 的组装：writer lease、store、恢复阶段 |
| `packages/storage/src/root-authority.ts` | root marker、`rootId`、文件身份校验、OS 锁；别名目录不能变成第二个写者 |
| `packages/storage/src/sqlite-runtime-schema.ts` | `SQLITE_RUNTIME_SCHEMA_VERSION = 18`；`runtime_events` 表结构；`UNIQUE(invocation_id, event_seq)` |
| `packages/storage/src/sqlite-runtime-store.ts` | `SqliteRuntimeStore`：事件追加、partial snapshot、continuation claim、workspace epoch |
| `packages/storage/src/runtime-event-authority.ts` | 保留流守卫：workspace fact 只能由专用 writer 写 |
| `packages/storage/src/session-store.ts` | 面向 UI/兼容 API 的消息投影 |
| `packages/storage/src/agent-run-store.ts` | Run 运维账本（`AgentRunEvent`） |
| `packages/storage/src/write-queue.ts` | `chainWrite()`：同一 key 的写操作串行化 |

数据库名是 `runtime.sqlite`（`OPERATIONAL_STATE_DATABASE_NAME`），WAL 模式、`synchronous = FULL`、`foreign_keys = ON`、`busy_timeout = 5000`。主表：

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

`event_seq` 在 `(invocation_id, event_seq)` 上唯一——这就是"有序日志"在存储层的定义。`event_kind` 是一个粗标签，由 `runtimeEventKind()` 从 `content.kind`、`status`、`actions` 推导，供索引与排查使用。

三份持久状态的定位不要混淆：

| 存储 | 内容 | 回答什么问题 |
|------|------|-------------|
| `RuntimeEventStore` | 规范语义事实 | 到底发生了什么，如何重建其他状态 |
| `SessionStore` | `StoredMessage` 与 Turn 状态 | UI 与兼容 API 现在该显示什么 |
| `AgentRunStore` | Run 运维事件 | 这次执行在哪个模型/工具阶段做了什么、在哪失败 |

### 第 4 步：恢复与续跑（8–10 小时）

| 文件 | 重点 |
|------|------|
| `packages/runtime/src/recovery-resolver.ts` | `resolveRuntimeRecovery()`：扫描事件流，决定工具操作是 replay、reconcile 还是不可自动重试 |
| `packages/runtime/src/runtime-resume.ts` | `RuntimeContinuationPlanner`、`buildSafeBoundaryContinuationPlan()`、`buildResumeReplayRuntimeEvents()` |
| `packages/runtime/src/runtime-ledger-repair.ts` | 账本修复：缺失投影从事件重建 |
| `docs/architecture/runtime-resume-architecture.md` | crash convergence / `safe_boundary_continuation` 的正式定义 |

关键区分：**崩溃恢复是"给出一个可解释的终态"，不是"从断点继续执行副作用"**。`safe_boundary_continuation` 是另一条路径，它只信任已验证安全边界之前的事实；生产开关是 `MAKA_RUNTIME_SAFE_BOUNDARY_RESUME=1`。

### 第 5 步：MCP（4–6 小时）

`packages/mcp` 只有 36 个文件，是很好的"小而完整"样本。

| 文件 | 重点 |
|------|------|
| `packages/mcp/src/index.ts` | `McpClient` 门面：连接、列工具、调用、通知、取消 |
| `packages/mcp/src/tool-discovery.ts`、`tool-binding.ts` | MCP tool → Maka 工具目录的绑定与命名 |
| `packages/mcp/src/transport-security.ts` | 非 loopback 明文 HTTP 的拒绝策略 |
| `packages/mcp/src/oauth.ts` | OAuth 与凭证隔离 |
| `packages/runtime/src/mcp-tools.ts` | Runtime 侧如何把 MCP 工具接进 ToolRuntime |
| `docs/architecture/mcp-runtime-architecture-draft.zh-CN.md` | 设计意图与边界 |

### 第 6 步：computer-use（4–6 小时）

| 文件 | 重点 |
|------|------|
| `packages/computer-use/src/index.ts` | 唯一公共入口：`selectComputerUseBackend()`、`createMakaCuBackend()` |
| `packages/computer-use/src/maka-cu-service.ts` | 执行器进程监督：JSON-RPC 请求、取消、重启、generation |
| `packages/computer-use/src/maka-cu-protocol.ts` | `maka.cu/2` 信封、截图、dispatch 结果、错误、按键组合 |
| `packages/computer-use/README.md` | 只在 macOS 且提供可执行文件与 SHA-256 时启用，否则 fail closed 到 `backendId: 'none'` |

### 第 7 步：runtime-host（12–16 小时）⭐ 核心

这是"多入口共享一份执行权"的落点，也是全仓库第二厚的包。

**7.1 Host Kernel 与生命周期**

`packages/runtime-host/src/server/host-kernel.ts` 的 `RuntimeHostKernel`：连接准入、操作分发、进程保留、drain 与关闭。启动顺序在 `docs/architecture/runtime-host-architecture.md` 第 3 节：取写租约 → 绑定 Composition ID → 建立 listener 并进入 `recovering` → 构造 Composition 并跑恢复阶段 → 发布 `ready`。

**7.2 两级串行化**

| 层 | 文件 | 保证 |
|----|------|------|
| 短临界区 | `server/session-admission-gate.ts` | 每 Session 的 admission 互斥；多 Session 按稳定顺序获取；异步执行离开 admission context |
| 根执行 | `server/root-turn-coordinator.ts`（`RootTurnCoordinator implements HostedExecutionAuthority`） | 同一 Session 同时最多一个逻辑根执行；不同 Session 可并发；child Session 保留 lineage 约束 |
| 意图持久化 | `server/root-admission-owner.ts` | 记录 Session/Turn/Run、用户消息、source messages、predecessor chain；ID 复用但意图不同不是合法重试 |

**7.3 公开协议**

`packages/runtime-host/src/protocol/operations.ts` 汇总 161 个 operation（`HOST_OPERATION_SPECS`），按域拆文件：`turn.ts`（`turn.start` / `turn.query` / `turn.stop` / `turn.regenerate` / `turn.resume.query`）、`session-catalog.ts`、`session-transcript.ts`、`hosted-execution.ts`、`interaction.ts`、`peer-mesh.ts`、`plugin-platform.ts`…… 每个 operation 声明 mode（query/command/control）、availability、错误码与输入输出解码。

`protocol/operation-spec.ts` 的 `defineOperation()` 要求每个 operation 同时给出 `decodeInput`、`decodeOutput`、可选 `assertOutputForInput`，这是协议层"运行时校验而非仅 TS 类型"的体现。

**7.4 Client 侧**

`packages/runtime-host/src/client/index.ts`：`RuntimeHostConnection`、`reconnecting-connection.ts`、`session-subscription.ts`、`hosted-execution.ts`、`ssh-tunnel.ts`。Desktop 与 CLI 都复用它，区别只在 transport（本地 IPC、WebSocket、SSH tunnel、Peer）。

**7.5 Peer Mesh（实验性）**

| 文件 | 重点 |
|------|------|
| `packages/runtime-host/src/peer-mesh/owner.ts`、`node.ts`、`store.ts` | 签名成员关系、roster、invitation、可达性 |
| `packages/runtime-host/src/peer-reachability/` | 地址证据的发布与刷新 |
| `packages/runtime-host/src/transport/peer-native.ts` | TS ↔ Rust 桥 |
| `packages/runtime-host/src/transport/resumable-peer-stream.ts` | 路径切换后按字节偏移续传 |
| `docs/architecture/peer-mesh-architecture.md` | 身份、成员、路径准入、恢复边界 |

Peer Mesh 只提供成员关系与连接，**不合并**各 Host 的执行权威，也不是 VPN 或分布式 State Root。

### 第 8 步：CLI 与 Desktop 如何复用同一内核（8–10 小时）

**CLI**

| 文件 | 重点 |
|------|------|
| `packages/cli/src/cli-core.ts` | `parseMakaCliArgs()`：默认 `tui`，`run`/`-p`、`activate`、`session-export`、`session-import`、`eval`、`--acp`、`update`、`runtime-host` |
| `packages/cli/src/runtime-host-cli-context.ts` | 连接目标解析：本地 root、profile、远端 |
| `packages/cli/src/runtime-host-session-driver.ts` | 把 Host 协议包装成 CLI 的 SessionDriver |
| `packages/cli/src/pi-tui-runner.ts`、`pi-tui-turn.ts` | TUI 渲染与 turn 生命周期 |
| `packages/cli/src/acp/stdio-server.ts` | ACP（编辑器集成）入口 |

**Desktop**

| 文件 | 重点 |
|------|------|
| `apps/desktop/src/main/runtime-host-boot.ts` | 启动/接管 Host，恢复阶段与启动进度 |
| `apps/desktop/src/main/runtime-host-client.ts` | `DesktopRuntimeHostClient`：连接、重连、订阅 |
| `apps/desktop/src/preload/runtime-host-renderer-operations.ts` | 协议操作 → IPC 白名单 |
| `apps/desktop/src/renderer/app-shell.tsx` | 组装共享 UI；renderer 不直接读写数据库 |

判断"该看 CLI 还是 Desktop"的经验法则：**只要是执行语义，两边应当一致；如果不一致，那是 bug 而不是设计**。

### 第 9 步：UI 投影（6–8 小时）

| 文件 | 重点 |
|------|------|
| `packages/ui/src/index.ts` | 公共出口；组件与投影函数混在一起，注意区分 |
| `packages/ui/src/live-turn-projection.ts`、`live-turn-buffer.ts` | 把流式事件折叠成可渲染 turn |
| `packages/ui/src/transcript-projection.ts` | 持久消息 → 时间线；`stepId` 决定 thinking/text/tools 的顺序 |
| `packages/ui/src/chat-view.tsx`、`chat-turn.tsx` | 会话与单 turn 渲染 |
| `packages/ui/src/materialize.ts` | 投影物化：增量事件 → 稳定视图模型 |

UI 的输入来自 `session.transcript.page` / `session.turns.query` / 订阅流，而不是自己推导运行时状态。

### 第 10 步：Eval（5–7 小时）

| 文件 | 重点 |
|------|------|
| `packages/eval/src/spec.ts` | Experiment spec：benchmark、executor、subjects、tasks、repetitions |
| `packages/eval/src/experiment.ts`、`attempt-store.ts` | Cell 与不可变 attempt；最早有效 attempt 为权威 |
| `packages/eval/src/maka-subject.ts`、`harbor-maka-subject.ts` | Maka subject 必须走 Host client/protocol |
| `packages/eval/src/result.ts`、`fleet.ts` | 结果内核（score/usage/cost/status）与并行预算 |

## 四、关键数据结构速查

| 名字 | 位置 | 一句话 |
|------|------|--------|
| `RuntimeEvent` | `packages/core/src/runtime-event.ts` | 唯一规范事实；`id/invocationId/runId/sessionId/turnId/ts` + `role/author/content/actions/refs/partial/status` |
| `RuntimeEventContent` | 同上 | `text` / `thinking` / `function_call` / `function_response` / `error` / `system_note` … |
| `RuntimeEventActions` | 同上 | 权限、提问、表单、usage、`endInvocation`、`toolDispatch`、`workspaceFact`、`continuationStart` |
| `RuntimeEventRefs` | 同上 | `toolCallId`、`stepId`、`operationId`、`artifactId`、`providerRequestTraceId` |
| `SessionEvent` | `packages/core/src/events.ts` | renderer 面向事件；与 RuntimeEvent 不是同一层 |
| `SessionHeader` | `packages/core/src/session.ts:243` | Session 的持久头：workspaceRoot、cwd、model、permissionMode、backend、状态 |
| `TurnStatus` | `packages/core/src/session.ts:100` | `running` / `completed` / `aborted` / `failed` |
| `StoredMessage` | `packages/core/src/session.ts:767` | UI/兼容投影的联合类型（user/assistant/tool_call/tool_result/...） |
| `ToolCallMessage` / `ToolResultMessage` | `packages/core/src/session.ts:846` / `:877` | 投影侧的工具配对；`toolUseId` 为匹配键 |
| `TurnRecord` | `packages/core/src/session.ts:1176` | Turn 的状态视图；`statusSource` 区分记录值与推断值 |
| `AgentRunEvent` | `packages/core/src/agent-run.ts:187` | Run 运维账本记录；`type` 是开放字符串，保证跨版本可读 |
| `RunCompositionSnapshot` | `packages/core/src/run-composition.ts` | 一次 Run 的不可变输入基线（prompt/tool/options 的 hash） |
| `RequestCompositionSnapshot` | 同上 | 单个模型 step 的请求面快照；只在字段变化时追加 |
| `RuntimeEventStore` | `packages/core/src/runtime-event-store.ts:73` | 规范事件存储接口；`durability: 'canonical'` 写失败要 fail closed |
| `PermissionRequest` / `PermissionMode` | `packages/core/src/permission.ts` | `explore` / `ask` / `bypass` 三档权限 |
| `WorkspaceEpochRecordV1` / `WorkspaceHeadRecordV1` | `packages/core/src/workspace-version-authority.ts` | managed workspace 的 epoch 与 accepted head |
| `AgentRun`（类） | `packages/runtime/src/agent-run.ts:242` | 一次执行的持久信封 |
| `RuntimeKernel` | `packages/runtime/src/runtime-kernel.ts:382` | 活动执行控制面 |
| `ToolRuntime` | `packages/runtime/src/tool-runtime.ts:477` | 工具执行、权限、沙箱边界、副作用边界 |
| `RootTurnCoordinator` | `packages/runtime-host/src/server/root-turn-coordinator.ts:341` | Host 侧根执行权威 |
| `HOST_OPERATION_SPECS` | `packages/runtime-host/src/protocol/operations.ts:191` | 161 个公开 operation 的注册表 |

## 五、贯穿始终的设计

**5.1 为什么事件溯源。** 一次 agent 执行不是"一问一答"，而是包含流式输出、工具副作用、用户介入、进程失败的开放循环。Maka 把"执行是否结束"收敛成一条不可协商的规则：**Run 只结束一次，且它的终止 RuntimeEvent 是唯一声明**。没有第二份"结果记录"需要与它保持同步，所以崩溃不可能造成"一边说完成、一边说还在跑"。缺终止事件 → `missing_terminal_event`；重复终止 → 合并；身份不符或 `partial: true` 的终止 → 拒绝。投影因此可以随时重建，UI 也不必成为真相来源。

**5.2 local-first 的取舍。** 所有状态在本地 `runtime.sqlite`，没有服务端；代价是必须自己解决多进程写、崩溃恢复与历史兼容。Maka 的答案是：State Root 的写权来自稳定文件上的 OS 锁 + 持久 `rootId`，store facade 必须拿到 owner/lease，业务代码不能另开连接绕过。SQLite 用 WAL + `synchronous = FULL` 换取崩溃后的可解释性；partial snapshot 有界替换，避免 10000 个流式 delta 变成 10000 行永久账本。

**5.3 一套内核，多个外壳。** 复用不是靠抽象基类，而是靠三层收口：`packages/core` 定义契约；`packages/runtime` 提供 SessionManager → RuntimeKernel → AgentRun 的执行脊柱；`packages/runtime-host` 把脊柱包成 161 个可远程调用的 operation。Desktop 通过 preload 白名单复用，CLI 通过 SessionDriver 复用，Eval 通过 subject adapter 复用。`SessionEvent` 是遗留的 renderer 词汇，靠 `session-event-runtime-mapper.ts` 单向桥接到规范事实——这条桥本身就是"迁移期成本"的可见证据。

**5.4 错误与重试。** 错误先归一化为非终止 `error` content，再由一条 `failed` 终止事实关闭 Run；`complete` 不能覆盖已观察到的错误。Provider 重试有独立词汇（`provider-retry-countdown.ts`、`ModelRetryDecision`），并与终态分离。工具侧更细：`ToolRecoveryMode` 区分 `replay_safe` / `idempotent` / `reconcile` / `reattach` / `outcome_unknown` / `never_auto_retry`，恢复器只做它被允许做的事。`runtime/src/stream-watchdog.ts` 负责空闲超时；工具执行期间会暂停模型流的 watchdog，因为"provider 沉默"是预期行为。

**5.5 流式与取消。** 流式 chunk 标 `partial: true`，由后续非 partial 事件取代；模型历史必须排除 partial。取消是 generation-bound 的：`stopSession()` 先标记活动 Run 为 stopped，再调 Backend `stop()`，后端即使迟到 `complete` 也不能改写已建立的 aborted 语义。权限与提问是"有身份的暂停"：Session 投影 `waiting_for_user`，Run 保留执行身份，客户端漏掉实时事件也能重新读取待处理交互。

**5.6 并发与背压。** 三层各管一段：Host 的 `SessionAdmissionGate` 管短临界区；`RootTurnCoordinator` 管"每 Session 一个根执行"；Runtime 的 `AdmissionLimiter` 管 child-agent 与 Code Mode cell 的容量（abort-aware FIFO）。存储侧 `chainWrite()` 对同一 key 串行化；流式输出与会话转写都有分页与字节上限（`json-array-page-budget.ts`、`HOST_DIAGNOSTICS_RESULT_MAX_BYTES`），避免一个超大工具结果把 IPC 打爆。

**5.7 workspace 版本权威。** managed workspace 的 Git 树变更走独立权威：workspace facts（`epoch_opened` / `baseline_accepted` / `version_accepted`）只能由专用 writer 写入，普通 writer 会被 `assertNoReservedWorkspaceAuthorityAppend()` 拒绝。真正的 Git 对象操作交给 `native/gitoxide-helper`，Host 只通过不透明 capability 启动它，固定 argv、最小环境、严格 JSON、明确 exit code。这是"把危险动作关进小盒子"的典型写法。

## 六、调试与观察

**6.1 日志与诊断。** Desktop 主进程有 `main-process-diagnostics.ts` 与 `DiagnosticLogBuffer`，崩溃后写 recovery journal；Host 有 `host.diagnostics.query`（结果上限 72 KiB，日志最多 256 条、每条 10 KiB）。CLI 管服务时直接看：

```bash
maka runtime-host service status
maka runtime-host service logs
```

Host 作为子进程启动时，stderr 可经 `MAKA_RUNTIME_HOST_STDERR_PIPE` 接出。

**6.2 直接看事件流。** 找到 State Root 下的 `runtime.sqlite`，用只读连接即可：

```bash
sqlite3 -readonly "$ROOT/runtime.sqlite" <<'SQL'
.headers on
.mode column
-- 最近一条会话的 turn
SELECT session_id, turn_id, run_id, COUNT(*) AS events, MIN(committed_at), MAX(committed_at)
FROM runtime_events
GROUP BY session_id, turn_id, run_id
ORDER BY MAX(committed_at) DESC
LIMIT 5;
SQL
```

看一条完整 turn 的顺序（这就是"事件流回放"的最小形态）：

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

你会看到的事实顺序大致是：`invocation_opened` → `text`/`thinking` → `function_call` → 工具期间的空闲 watchdog 暂停 → `function_response` → 下一 step → 终止事件。工具中间态在 `tool_operations` 与 `tool_journal_events`，partial 快照在 `runtime_partial_snapshots`。

**6.3 会话导出。** `maka session-export` / `session-import` 把一次会话打包成可移植 bundle（`session-bundle-*`），适合把线上问题带回本地复现。

**6.4 测试当文档。** 最快的单模块说明书是同包测试：

```bash
npm --workspace @maka/runtime run build
node --test packages/runtime/dist/__tests__/session-event-runtime-mapper.test.js
node --test packages/runtime/dist/__tests__/runtime-ledger-repair.test.js
```

值得先读的四个：`session-event-runtime-mapper.test.ts`（词汇桥）、`session-manager-terminal-ledger.test.ts`（终态唯一性）、`runtime-ledger-repair.test.ts`（账本修复）、`runtime-host/src/__tests__/` 下的 admission / root execution 用例。

**6.5 按失败语义排查。** 看到 `missing_terminal_event`，查 Backend 是否吞了终止事件；看到 `session_busy`，查 `RootTurnCoordinator` 的 reservation 是否泄漏；看到 `host_draining`，说明 Host 正在关闭，客户端应重连而不是重试同一请求。

## 七、核心文件索引

| 文件 | 优先级 | 核心内容 |
|------|:---:|---------|
| `packages/core/src/runtime-event.ts` | ★★★ | 规范事实模型 |
| `packages/core/src/session.ts` | ★★★ | Session/Turn/StoredMessage 契约 |
| `packages/core/src/events.ts` | ★★★ | `SessionEvent` 渲染词汇 |
| `packages/runtime/src/session-manager.ts` | ★★★ | 产品级 Session 门面与恢复入口 |
| `packages/runtime/src/runtime-kernel.ts` | ★★★ | 活动执行控制面 |
| `packages/runtime/src/agent-run.ts` | ★★★ | 持久执行信封 |
| `packages/runtime/src/ai-sdk-backend.ts` | ★★★ | 模型/工具 step 循环 |
| `packages/runtime/src/model-adapter.ts` | ★★☆ | provider 适配 |
| `packages/runtime/src/tool-runtime.ts` | ★★★ | 工具执行与沙箱边界 |
| `packages/runtime/src/session-event-runtime-mapper.ts` | ★★★ | 两套词汇的桥 |
| `packages/runtime/src/context-budget.ts` | ★★☆ | 上下文预算 |
| `packages/runtime/src/history-compaction.ts` | ★★☆ | 压缩安全前缀 |
| `packages/runtime/src/runtime-resume.ts` | ★★☆ | continuation 规划 |
| `packages/runtime/src/recovery-resolver.ts` | ★★☆ | 工具恢复判定 |
| `packages/storage/src/sqlite-runtime-schema.ts` | ★★★ | 事件表与 schema 版本 |
| `packages/storage/src/sqlite-runtime-store.ts` | ★★★ | 事件持久化 |
| `packages/storage/src/root-authority.ts` | ★★★ | State Root 写权 |
| `packages/storage/src/state-root-composition.ts` | ★★★ | 根组装与恢复顺序 |
| `packages/runtime-host/src/server/host-kernel.ts` | ★★★ | Host 生命周期与准入 |
| `packages/runtime-host/src/server/root-turn-coordinator.ts` | ★★★ | 根执行权威 |
| `packages/runtime-host/src/protocol/operations.ts` | ★★★ | 161 个 operation 注册表 |
| `packages/runtime-host/src/client/connection.ts` | ★★★ | 客户端握手与重连 |
| `packages/cli/src/runtime-host-session-driver.ts` | ★★☆ | CLI 复用 Host |
| `apps/desktop/src/main/runtime-host-boot.ts` | ★★★ | Desktop 启动/接管 Host |

## 八、版本注意与最后的建议

**基准版本。** 本文对应 `main@de34dc1f2`（2026-09-15）。Maka 仍在快速演进（`package.json` 版本 0.2.0，runtime-host 文档基线 `09c73430c`），以下几处最容易变：

| 主题 | 当前事实 | 变动信号 |
|------|---------|---------|
| SQLite schema | `SQLITE_RUNTIME_SCHEMA_VERSION = 18` | 新增迁移块；读代码前先看版本号 |
| Host 协议 | 161 个 operation | operation 增删会改 `HOST_OPERATION_SPECS`；客户端兼容靠 `protocol-compatible-changes/` |
| 后端融合 | `SessionEvent` 仍是 Backend 出口，靠 mapper 转规范事件 | Backend 直接产出 RuntimeEvent 的 issue（`AiSdkBackend` 分解） |
| 续跑 | `safe_boundary_continuation` 需 `MAKA_RUNTIME_SAFE_BOUNDARY_RESUME=1` | 开关默认值变化 |
| Peer | 实验性，`directPeer` 需 native 模块与 key | 默认开启或协议版本变化 |
| Computer Use | 仅 macOS、需可执行文件 + SHA-256 | 新平台或新的 `maka.cu` 协议版本 |

**给读者的四条建议。**

1. **先追一条 turn，再看目录。** 从 `turn.start` 追到终止事件，比按包读文件快一个量级。
2. **把事件当数据库主键看。** 任何"这个状态从哪来"的问题，答案通常是一段 `WHERE session_id = ? AND turn_id = ? ORDER BY event_seq`。
3. **区分 fact 与 projection。** 只改投影不会改变历史；想改历史说明你改错了层。
4. **尊重 authority 命名。** 看到 owner / lease / capability，先问"谁允许的、什么时候释放"，再问"逻辑对不对"。

Maka 的代码量比 Nginx 大，但骨架比想象中窄：**一条事件日志、一个执行内核、一个 Host 权威、若干外壳**。把这条主线立住，`runtime` 的五十万行就只是这条主线上的细节。
