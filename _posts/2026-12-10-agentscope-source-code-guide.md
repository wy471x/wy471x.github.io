---
layout: post
title: "AgentScope 源码阅读指南"
date: 2026-12-10 09:30:00 +0800
categories: AgentScope
tags: AgentScope 源码 Python Agent 中间件 事件流
lang: zh
ref: agentscope-source-code-guide
summary: "AgentScope 源码阅读指南 - 从一次 reply 的生命周期出发，梳理 Agent、Msg、ChatModel、Toolkit、Middleware、Permission、Workspace、App 与 Pipeline 七层的代码地图、阅读顺序与常见误区（基于 main@1d2a657，v2.0.14dev）"
---

# AgentScope 源码阅读指南

> 本文按 **main 分支 commit `1d2a657`（`__version__ = "2.0.14dev"`）** 核对，文中路径、类名、方法名都可以在该仓库树里直接 grep 到。
> 仓库：<https://github.com/agentscope-ai/agentscope>（Python 3.11+，约 3.7 万 star）

## 一、读前准备

### 1.1 需要准备到什么程度

AgentScope 是纯 Python 项目，语言本身不构成障碍。真正的门槛是**概念分层**：同一个"消息"在不同层里有三种形态，搞清楚它们各自的职责，读起来才顺。

| 主题 | 需要准备到什么程度 | 对应源码位置 |
|------|-------------------|-------------|
| asyncio | 熟悉 `async`/`await`、`AsyncGenerator`、`Queue`、取消 | `agent/_agent.py`、`event/` |
| pydantic v2 | 会读 `BaseModel`、`Field` 校验、`TypeAdapter` | `message/_base.py`、`agent/_config.py` |
| ReAct | 理解"推理 → 行动 → 观察"循环，知道什么叫一轮迭代 | `agent/_utils.py`（`Reasoning`/`Acting`/`Exit`） |
| 流式事件 | 增量与终结事件的区别、怎么拼成完整消息 | `event/_event.py` |
| 多模型差异 | 为什么同样一次工具调用，各家 API 长得不一样 | `formatter/` |
| 沙箱 | 容器/租约的基本概念 | `workspace/` |

### 1.2 先记住三句话

1. **只有一个 `Agent` 类。** 没有 `ReActAgent`、`ReActAgentV2` 之类的子类树。行为差异靠 `model`、`toolkit`、`middlewares` 和四个 config 组合出来。
2. **循环是纯函数式的状态机。** `_next_action()` 只读状态、返回三种动作之一（`Reasoning` / `Acting` / `Exit`），所有副作用都发生在调用方 `_reply_impl()` 里。想看懂主循环，先看这个函数。
3. **事件不是日志，是契约。** `event/` 里的 30 个事件类是前端（console/TUI/Web/App）唯一该依赖的东西；`Msg` 是对外的完整结果，事件是过程中的增量。

### 1.3 先跑起来

```bash
git clone https://github.com/agentscope-ai/agentscope.git
cd agentscope && pip install -e .

export DASHSCOPE_API_KEY=sk-...
python examples/console/main.py
```

`examples/console/main.py` 是读源码前最该看的文件，因为它把一个完整 agent 的组装过程摊开了：`Agent` + `DashScopeChatModel` + `LocalWorkspace` + `AgenticMemoryMiddleware` + `launch_console`。四十行代码里出现了本文后面所有主线的主角。

## 二、代码地图

先建立"哪里值得读"的判断力。下面按目录给出体量（`src/agentscope/<dir>/*.py` 的总行数量级）和它们在阅读中的优先级：

| 目录 | 约行数 | 职责 | 什么时候读 |
|------|-------|------|-----------|
| `agent/` | 5.7k | `Agent` 全部逻辑：reply 循环、工具调度、上下文压缩 | 第一优先，`_agent.py` 是主战场 |
| `formatter/` | 6.6k | 各家模型 API 的消息/工具 schema 转译 | 第三优先，按需读单个 provider |
| `workspace/` | 4.6k | 本地/容器/远端沙箱后端与租约 | 第五优先 |
| `app/` | 4.3k | 服务化：router、session manager、hub、RAG | 第六优先 |
| `tool/` | 2.9k | `Toolkit`、内置工具（bash/read/write/edit/grep/glob…）、工具组 | 第四优先 |
| `middleware/` | 2.7k | 9 个钩子组成的扩展层 + budget/rag/tracing/steering 等实现 | 第五优先 |
| `tui/` + `console/` | 4k | 两个终端前端 | 需要做前端时再读 |
| `model/` | 2.3k | `ChatModelBase` 与 11 个 provider 实现 | 第三优先 |
| `permission/` | 1.2k | 规则引擎：`PermissionRule`、决策类型 | 第四优先 |
| `message/` | 1.1k | `Msg`、`ContentBlock`、`Usage` | 第二优先，最薄但最多人踩坑 |
| `rag/`、`embedding/`、`mcp/`、`skill/`、`sop/` | 各 0.5–1.5k | 领域能力，按需 | 按需求 |
| `pipeline/` | 0.2k | `PipelineProtocol`、`TeamPipeline`、`GoalPipeline` | 第六优先 |
| `event/`、`state/`、`types/`、`credential/` | 小 | 事件定义、会话状态、类型别名、凭证 | 随时查 |

**一句话取舍**：`agent/` + `message/` + `event/` 三处决定了 80% 的架构理解。

## 三、主线一：一次 reply 的完整生命周期

这是整份指南最重要的部分。建议对着 `src/agentscope/agent/_agent.py` 走一遍。

### 3.1 构造：一切都从参数开始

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

前五行是**依赖注入**（模型、工具、中间件、状态、卸载器），后四行是**行为参数**。想改 agent 行为但不想写代码的人，改的是后四个 config；想加能力的人，动的是 `toolkit` 和 `middlewares`。

四个 config 分别在 `agent/_config.py`：

- `ReActConfig`：`max_iters`（最大迭代数）、`structured_output_grace_iters`、`stop_on_reject`、`interruption_message`
- `ContextConfig`：`trigger_ratio`（默认 0.8，占用到这个比例就压缩）、`reserve_ratio`（默认 0.1）、`compression_prompt`、`summary_schema`、`tool_result_limit`、`max_image_num`
- `InjectionConfig`：`inject_runtime_state`、`timezone`/`time_format`/`time_interval`、`tool_retries_limit`、`template`
- `ModelConfig`：`max_retries` 等模型侧容错

### 3.2 入口：reply 与 reply_stream

`Agent` 对外的四个方法是 `reply()`、`reply_stream()`、`observe()`、`compress_context()`，外加中断用的 `interrupt_reply()`。

- `reply()` 走完整流程，返回一条 `Msg`
- `reply_stream()` 是**主实现**，返回 `AsyncGenerator`，一边产生事件一边驱动循环；`reply()` 只是把事件消费掉最后取结果
- `observe()` 往上下文里塞消息（比如用户的补充说明），不触发推理
- `compress_context()` 可以手动触发上下文压缩

阅读建议：**直接读 `reply_stream()` 往下追**，别从 `reply()` 进，否则会在事件消费代码里绕圈。

### 3.3 心脏：_next_action 状态机

主循环在 `_reply_impl()` 里，每一轮都问一次 `_next_action()`。这个函数是纯粹的"读状态 → 出决策"，作者在 docstring 里写得很直白：

> Decide the next action from the current state. **Read-only**: all side effects are performed by the caller `_reply_impl`.

它返回三种值（定义在 `agent/_utils.py`）：

| 返回值 | 含义 | 调用方做什么 |
|--------|------|-------------|
| `Reasoning` | 该问模型了 | 组 prompt、调模型、把响应变成事件 |
| `Acting(tool_calls=...)` | 有可执行的工具调用 | 分批、鉴权、执行、回填结果 |
| `Exit(...)` | 本轮结束，或需要暂停等待 | 发 `ReplyEndEvent` / 等待确认 / 等待外部执行 |

三种返回背后的判定顺序也值得记住：先看有没有**未完成的工具调用**（`state.get_awaiting_tool_calls`），有就优先执行；执行完了再看模型上一条是否还需要继续；都不满足就退出。这个顺序解释了为什么工具结果总是在下一轮推理之前被消化掉。

### 3.4 推理：从 Msg 到模型 API

`_reasoning_impl()` → `_prepare_model_input()` → `_call_model()` 这条线里，真正的分层发生在这一步：**`Msg` 是 AgentScope 自己的消息模型，各家 API 的格式由 `formatter/` 负责转译**。

所以你会看到这样的分工：

- `message/_base.py`：`Msg`（`id`、`name`、`content: list[ContentBlock]`、`role`、`metadata`、`usage`、`finished_reason`、`structured_output`、`error`）
- `model/_base.py`：`ChatModelBase`，统一 `__call__`，负责调用、重试、usage 统计
- `formatter/_formatter_base.py` 与 11 个 provider formatter：把 `Msg` 转成 OpenAI / Anthropic / DashScope / Gemini / Ollama / vLLM 等要的 shape

**读源码时最容易错的地方**：以为 formatter 只是"格式化字符串"。实际上工具 schema、多模态 content block、思考块（thinking）、结构化输出，全都在这一层被翻译。要新增一家模型，改的是 `model/` 一个类 + `formatter/` 一个类。

模型响应回来后，`_convert_chat_response_to_event()` 和 `_convert_tool_chunk_to_event()` 把它拆成事件流（`TextBlockStartEvent` → 若干 `TextBlockDeltaEvent` → `TextBlockEndEvent`），前端拿到的就是这一串。

### 3.5 行动：工具调用不是一个一个跑的

模型给出工具调用后，真正的执行路径是：

1. `_batch_tool_calls()` 分批（哪些能并发、哪些必须串行，取决于工具声明）
2. `_check_permission()` 走 `permission/` 的规则引擎，得出允许/拒绝/需要用户确认
3. 需要确认时发 `RequireUserConfirmEvent`，agent 会**挂起等待**（`_next_action` 里那个 `Exit` 分支就是干这个的）
4. `_execute_tool_call()` → `Toolkit.call_tool()` 真正执行
5. 结果回填到上下文，产生 `ToolResultStartEvent` / `ToolResultTextDeltaEvent` / `ToolResultEndEvent`

**并发**由 `_execute_concurrent_tool_calls()` 与 `_execute_sequential_tool_calls()` 两条路径分别处理，`tool/_tool_group.py` 里的工具组决定了它们的归类。

### 3.6 上下文：什么时候压缩、压什么

两个 config 决定这件事：`ContextConfig.trigger_ratio`（默认 0.8）与 `reserve_ratio`（默认 0.1）。相关方法一长串，但逻辑是清晰的：

- `_split_context_for_compression()`：切出可压缩的前缀
- `_split_tool_result_for_compression()`：超长工具结果单独处理（`tool_result_limit`）
- `_compress_context_impl()`：用 `summary_schema`（`task_overview` / `current_state` / `important_discoveries` / `next_steps` / `context_to_preserve`）让模型产出结构化摘要，而不是随便总结
- `_limit_context_images()`：图片数量按 `max_image_num` 裁剪
- `Offloader`（可选）：把压缩后的内容和原始工具结果写到外部，上下文里只留指针

这一块是 v2 相比 v1 最实用的改动之一，也是最值得借鉴的设计：**压缩产物是有 schema 的，不是一段自由文本**。

## 四、主线二：两套词汇，别混着看

初学者最常见的困惑是："为什么 `Msg` 和 `Event` 说的是同一件事？"

| | `Msg` | `Event` |
|---|---|---|
| 位置 | `message/_base.py` | `event/_event.py` |
| 粒度 | 一次性完整结果 | 过程中的增量 |
| 使用者 | 业务代码、持久化、测试 | 前端渲染、进度展示 |
| 工具调用 | `tool_call` / `tool_result` content block | `ToolCallStart/Delta/End`、`ToolResult*` |
| 结束标记 | `finished_reason`（含 `LENGTH` 等） | `ReplyEndEvent` |

事件类一共约 30 个，可以按三段理解：

- **回复生命周期**：`ReplyStartEvent` / `ReplyEndEvent`
- **模型输出**：`ModelCallStartEvent`、`TextBlock*`、`ThinkingBlock*`、`DataBlock*`、`HintBlockEvent`
- **工具与人工介入**：`ToolCall*`、`ToolResult*`、`RequireUserConfirmEvent`、`RequireExternalExecutionEvent`、`UserConfirmResultEvent`、`ExternalExecutionResultEvent`、`UserInterruptEvent`、`ExceedMaxItersEvent`

**想给 AgentScope 做前端，只需要依赖 `event/`，不需要懂 `agent/`。**

## 五、扩展点：不改源码能走多远

多数人读源码是为了改行为。先确认这些扩展点够不够用，很可能不必 fork。

### 5.1 中间件：九个钩子

`middleware/_base.py` 的 `MiddlewareBase` 提供了这些钩子：

`on_reply`、`on_reasoning`、`on_acting`、`on_check_permission`、`on_model_call`、`on_compress_context`、`on_system_prompt`、`list_tools`、`get_middleware_key`

注意 `list_tools` 和 `on_system_prompt` 这两个：它们意味着中间件能**改变 agent 看见的世界**（可用工具集、系统提示词），而不只是做日志和埋点。仓库里现有实现就是例子：`_budget.py` 控预算、`_model_router.py` 按需换模型、`_rag.py` 注入检索结果、`_steering.py` 处理运行中的插话、`_longterm_memory/` 做长期记忆、`_tracing/` 接追踪、`_tts_middleware.py` 做语音。

### 5.2 Toolkit：工具、MCP、技能的统一入口

`tool/_toolkit.py` 的 `Toolkit` 提供了 `add_tool()` / `remove_tool()` / `get_tool()` / `get_tool_schemas()` / `call_tool()` / `check_tool_available()`，另外还有 `get_skill_instructions()` 一类的技能入口。

它同时是 **MCP 客户端**和**技能加载器**的门面：`tool/_builtin/` 里是从 bash、read、write、edit、grep、glob 到 ask_user 的一组内置工具，`_meta.py` 和 `_tool_group.py` 负责元工具与分组。

### 5.3 Workspace：八种沙箱后端

`workspace/__init__.py` 导出了 `LocalWorkspace`、`DockerWorkspace`、`E2BWorkspace`、`DaytonaWorkspace`、`K8sWorkspace`、`OpenSandboxWorkspace`、`AppleContainerWorkspace`、`BubblewrapWorkspace`，统一在 `WorkspaceBase` 下，配套 `SandboxLeaseLost` 处理租约丢失。

**这一点决定了能不能在安全边界里跑工具**：内置的 bash/文件工具默认操作 workspace，而不是宿主机任意路径。

### 5.4 Permission：规则引擎

`permission/_rule.py` 的 `PermissionRule` 只有四个字段：`tool_name`、`rule_content`、`behavior`、`source`。规则匹配之后产出决策（允许 / 拒绝 / 询问用户），对应 `_decision.py`。要收紧或放宽工具权限，改的是规则表，不是 agent 主循环。

## 六、主线三：从单 Agent 到服务

### 6.1 多 Agent：Pipeline

`pipeline/` 只有四个导出，说明设计上刻意保持薄：

- `PipelineProtocol`：协议
- `TeamPipeline` + `TeamMember`：多成员协作
- `GoalPipeline`：按目标推进

它们都是**对 `Agent` 的组合**，不是另一套执行内核。这也印证了 1.2 里那句话：只有一个 Agent。

### 6.2 部署：app

`app/_app.py` 是服务端骨架，配套 `_router/`、`_manager/`、`_service/`、`hub/`（`HubBase`、`MCPHubBase`、`SkillHubBase`）、`access/`（`ResourceAccessPolicyBase`）、还有 RAG 侧的 `LocalBlobStore` 与 `KnowledgeBaseManagerBase`。

想把它跑成一个服务、接 Web UI 或 A2A，从这里进；`examples/web_ui`、`examples/agent_service`、`examples/a2a` 是配套示例。

## 七、推荐阅读顺序

按六个半天安排，每一段都有明确的产出：

**第 1 段（半天）跑通 + 读示例**
`examples/console/main.py` → 弄清 `Agent`、`ChatModelBase`、`Toolkit`、`Workspace`、`Middleware` 各自在组装时扮演什么角色。

**第 2 段（一天）主循环**
`agent/_agent.py` 的 `reply_stream()` → `_reply_impl()` → `_next_action()`。产出：能用一张图画出"一轮"里发生了什么，以及 `Reasoning`/`Acting`/`Exit` 的分支条件。

**第 3 段（半天）消息与模型**
`message/_base.py` 的 `Msg` 与 `ContentBlock` → `model/_base.py` 的 `ChatModelBase` → 挑一个你熟悉的 provider 看它的 formatter。产出：能自己新增一个模型适配。

**第 4 段（半天）工具与权限**
`tool/_toolkit.py` → `tool/_builtin/` 任选两个 → `permission/_rule.py`。产出：能写一个自定义工具并控制它的权限。

**第 5 段（半天）中间件与沙箱**
`middleware/_base.py` 的九个钩子 → 读 `_budget.py` 或 `_rag.py` 一个实现 → `workspace/_base.py` 与 `_local_workspace.py`。产出：能写一个改变工具可见性的中间件。

**第 6 段（半天）服务与多 Agent**
`pipeline/_base.py` → `app/_app.py`。产出：能判断自己的需求该用 pipeline 还是自己编排。

## 八、四个常见误区

1. **找一个叫 ReActAgent 的类。** v2 没有。ReAct 体现在 `ReActConfig` 和 `_next_action` 的三态转移里。
2. **以为 formatter 只是格式转换。** 它是"AgentScope 消息模型 ↔ 各家 API"的唯一出口，工具 schema、多模态、思考块都在这层。
3. **把事件当日志。** 事件是对前端的承诺；改事件就是改公开接口。而你想要的"完整结果"在 `Msg` 里。
4. **以为中间件只能做横切。** `list_tools`、`on_system_prompt` 能改变 agent 的行为边界，这是 v2 最容易被低估的扩展能力。

## 九、grep 速查

```bash
# 主循环与三种动作
grep -n "_next_action\|class Reasoning\|class Acting\|class Exit" -r src/agentscope

# 所有钩子
grep -n "async def on_" src/agentscope/middleware/_base.py

# 所有事件
grep -n "^class .*Event" src/agentscope/event/_event.py

# 模型适配
ls src/agentscope/model/ && ls src/agentscope/formatter/

# 配置项默认值
grep -n "Field(default" src/agentscope/agent/_config.py

# 内置工具
ls src/agentscope/tool/_builtin/
```

## 十、结语

AgentScope v2 的架构取向很清楚：**一个统一的 Agent，加上一组可替换的边界**（模型、工具、沙箱、中间件、前端）。它不靠继承树做扩展，而是靠组合与钩子。

读它的正确姿势不是从目录一个个看过去，而是按住一条主线——**一次 `reply()` 怎么从入口走到结束**——把沿途经过的每个模块顺手吃透。走完这一遍，剩下的目录都是支线。

---

*基于 `main@1d2a657`（v2.0.14dev）撰写。该项目迭代较快，若方法名或配置项有变化，以仓库当前代码为准。*
