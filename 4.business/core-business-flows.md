# 核心业务流程——端到端数据追踪

---

## 流程 1：Agent 对话——"用户发送消息，Agent 响应"

### 概述

主要的交互循环。用户发送文本消息（可选文件附件），接收流式 AI 响应，该响应可能涉及工具调用、子 Agent 委派和中间件处理。

### 序列图

```
User                  Frontend/IM           Gateway API          LangGraph Runtime     Sandbox/LLM
 │                       │                     │                      │                    │
 │  Type message         │                     │                      │                    │
 │──────────────────────▶│                     │                      │                    │
 │                       │  POST runs/stream   │                      │                    │
 │                       │────────────────────▶│                      │                    │
 │                       │                     │  create_run()        │                    │
 │                       │                     │─────────────────────▶│                    │
 │                       │                     │                      │  make_lead_agent() │
 │                       │                     │                      │───────────────────▶│
 │                       │                     │                      │   System prompt    │
 │                       │                     │                      │◀───────────────────│
 │                       │                     │                      │                    │
 │                       │                     │                      │  LLM call ────────▶│
 │                       │                     │                      │◀──── response ────│
 │                       │                     │                      │                    │
 │                       │                     │                      │  tool call         │
 │                       │                     │                      │───────────────────▶│ sandbox
 │                       │                     │                      │◀── tool result ───│
 │                       │                     │                      │                    │
 │                       │                     │                      │  final LLM call ──▶│
 │                       │                     │                      │◀──── text ────────│
 │                       │                     │                      │                    │
 │                       │  SSE stream         │                      │                    │
 │                       │◀────────────────────│                      │                    │
 │  Show response        │                     │                      │                    │
 │◀──────────────────────│                     │                      │                    │
```

### 阶段 1：消息提交

**入口**：用户在 Web UI 或 IM 平台输入消息

**Web UI 路径**（`frontend/src/core/threads/hooks.ts:326-388`）：
```
sendMessage(text, files, mode="thinking")
  → Input validation
  → Build messages array:
      [{ type: "human", content: text, additional_kwargs: { files: [...] } }]
  → Build config: { recursion_limit: 1000 }
  → Build context: {
      thinking_enabled: mode !== "flash",
      is_plan_mode: mode === "pro" || mode === "ultra",
      subagent_enabled: mode === "ultra",
      reasoning_effort: (ultra=high, pro=medium, thinking=low),
      thread_id: currentThreadId,
      agent_name: (from URL path)
    }
  → If files: uploadFiles(threadId, files) → resolve to virtual paths
  → thread.submit(null, { messages, config, context })
```

| 数据元素 | 来源 | 格式 | 转换 |
|-------------|--------|--------|----------------|
| `messages` | 用户输入 | `[{role:"human", content:string, additional_kwargs:{files:[{path,filename}]}}]` | 文本 + 文件元数据编码为 LangChain 格式 |
| `config` | Hook 状态 | `{recursion_limit: 1000}` | 传递给 LangGraph `RunnableConfig.configurable` |
| `context` | UI 模式选择器 | `{thinking_enabled, is_plan_mode, subagent_enabled, reasoning_effort, thread_id, agent_name}` | 将 UI 模式映射为 Agent 运行时标志 |

**IM 路径**（`backend/app/channels/manager.py:560-900`）：
```
Channel.receive() → InboundMessage → MessageBus → ChannelManager.dispatch()
  → Parse command prefix (/) or treat as chat
  → Resolve/create thread_id via ChannelStore
  → langgraph_sdk.runs.stream(thread_id, input)
```

### 阶段 2：运行创建与路由

**文件**：`backend/app/gateway/services.py:256-353`

```
create_run(thread_id, run_create) → asyncio.Task
  ├── Resolve agent factory: resolve_agent_factory() at line 101
  │   └── Default: make_lead_agent
  │   └── Custom agent: same graph, agent_name in config
  ├── Build RunnableConfig: build_run_config() at line 115
  │   └── config.configurable.thread_id = thread_id
  │   └── config.configurable.agent_name = run_create.context.agent_name
  │   └── config.context = {thinking_enabled, is_plan_mode, subagent_enabled, reasoning_effort}
  ├── Upsert thread in Store: _upsert_thread_in_store() at line 191
  │   └── Store.put(("threads",), thread_id, {metadata, updated_at, status, thread_id})
  └── Launch run_agent() coroutine
```

**此阶段的数据流**：

| 步骤 | 输入数据 | 处理 | 输出数据 | 存储 |
|------|-----------|------------|-------------|---------|
| 运行创建 | `RunCreateRequest`（assistant_id、input、config、context） | `start_run()` 计算 thread_id，构建 config | `RunRecord`（run_id、thread_id、status、task） | `RunManager` 内存映射 |
| 线程更新 | thread_id、metadata | `_upsert_thread_in_store()` 构建 Store 命名空间 | Store 条目 `("threads", thread_id)` | LangGraph Store |
| 配置构建 | context 字典、thread_id | `build_run_config()` 将 context 解包到 `configurable` 中 | 包含完整上下文的 `RunnableConfig` | 传递给 Agent 调用 |

### 阶段 3：Agent 初始化

**文件**：`backend/packages/harness/deerflow/agents/lead_agent/agent.py:307-396`

```
make_lead_agent(config)
  ├── _get_runtime_config(config) → RuntimeConfig
  │   └── context.thinking_enabled, is_plan_mode, subagent_enabled, reasoning_effort, agent_name
  ├── _resolve_model_name(config) → model_name
  │   └── Priority: context.model > agent_config.model > global_default > fallback with warning
  ├── Validate thinking mode compatibility
  │   └── If model doesn't support thinking and thinking is enabled → warn + disable
  ├── create_chat_model(model_name) → LLM instance
  │   └── Resolves from config.models[] by name
  │   └── Applies reasoning_effort, thinking toggles, extra_body
  ├── _build_middlewares(model_name, config) → middleware list
  │   └── 18 middlewares in order (lines 241-303)
  ├── get_available_tools(config) → tool list
  │   └── tools/tools.py:35-168: config tools + builtins + MCP + conditional
  ├── apply_prompt_template(config) → system prompt
  │   └── prompt.py:706-756: soul + memory + skills + deferred tools + subagents + clarification
  └── create_agent(model, tools, system_prompt, middlewares, checkpointer, ThreadState)
```

**数据转换**：

| 数据元素 | 输入 | 处理 | 输出 |
|-------------|-------|------------|--------|
| 系统提示词 | Agent SOUL.md、记忆事实、技能指令、工具模式 | `apply_prompt_template()` 按条件包含组装各部分 | ~4000-8000 Token 的系统消息 |
| 工具模式 | config.tools[]、MCP 工具、内置工具 | `get_available_tools()` 按名称去重，按子 Agent 模式过滤 | `bind_tools()` 模式列表 |
| 中间件链 | Agent 配置 | `_build_middlewares()` 解析类引用，注入功能开关 | 有序中间件列表 |
| ThreadState | 检查点数据 | LangGraph 加载先前状态，包括 sandbox_id、thread_data、artifacts | 包含消息历史的 `ThreadState` 字典 |

### 阶段 4：LLM 处理循环

**文件**：LangGraph `create_agent()` 内部 → `agent.py:369-385`

```
agent.ainvoke({"messages": new_messages}, config)
  ├── Middleware: before_model hooks
  │   ├── Summarization: check token count, potentially compress history
  │   │   └── summarization_middleware.py:176-222 — skill rescue preserves recent skills
  │   ├── DanglingToolCall: patch missing ToolMessages
  │   │   └── dangling_tool_call_middleware.py:75-129
  │   └── Clarification: intercept ask_clarification calls → goto END
  │       └── clarification_middleware.py:117-178
  ├── Model call: model.invoke(messages)
  │   └── LLM provider → API call → response
  │   └── LLMErrorMiddleware: retry on failure, circuit breaker
  │       └── llm_error_handling_middleware.py:66-307
  │           ├── Retry: up to 3 attempts with exponential backoff
  │           └── Classify: transient → retry, quota → wait, auth → fail
  ├── Model returns: { text response } OR { tool_calls: [...] }
  ├── Middleware: after_model hooks
  │   ├── SubagentLimit: enforce max concurrent subagents (default 3)
  │   │   └── subagent_limit_middleware.py:40-67
  │   ├── LoopDetection: detect repeated tool call patterns
  │   │   └── loop_detection_middleware.py:203-367
  │   │       ├── Hash-based: same tool multiset ≥3 times → warning
  │   │       └── Frequency: same tool ≥30 calls → warning, ≥50 → force-stop
  │   ├── TokenUsage: log usage metrics
  │   │   └── token_usage_middleware.py:24-37
  │   └── Todo: check todo completion, prevent premature exit
  │       └── todo_middleware.py:67-169
  └── If tool_calls → execute tools → return results → loop back to model call
```

**工具调用执行**（如果 Agent 决定使用工具）：

```
sandbox/tools.py — each tool follows the pattern:
  ├── validate_local_tool_path(virtual_path) — security check (line 584)
  │   └── No writes to /mnt/skills or /mnt/acp-workspace
  │   └── No path traversal outside /mnt/user-data
  ├── ensure_sandbox_initialized(runtime) — lazy sandbox acquisition (line 1050)
  │   └── SandboxProvider.acquire(thread_id) → sandbox_id
  │   └── Sets runtime.state["sandbox"] = {sandbox_id: ...}
  ├── ensure_thread_directories_exist(runtime, thread_data_state) (line 1109)
  │   └── Creates workspace/, uploads/, outputs/ if missing
  ├── Execute in sandbox (e.g., sandbox.read_file(path))
  │   └── LocalSandbox: resolve virtual→host path, read/write, mask host paths in output
  └── Apply output truncation
      ├── bash: middle truncation (head + tail)
      ├── read_file: head truncation
      └── ls: head truncation
```

### 阶段 5：流式响应投递

**文件**：`backend/app/gateway/services.py:355-386`

```
sse_consumer(stream_bridge, run_id) → AsyncGenerator[str, None]
  ├── Subscribe to StreamBridge for run_id
  ├── For each event:
  │   ├── Format as SSE frame: format_sse(event, data) at line 43
  │   ├── Handle heartbeat → ":\n\n"
  │   ├── Handle end sentinel → append "[DONE]" → break
  │   └── Handle disconnect → on_disconnect semantics
  └── Yield SSE frames to HTTP response

Web UI receives via @langchain/langgraph-sdk/react useStream():
  ├── "messages-tuple" events: AI text deltas → append to message state
  ├── "values" events: full state snapshots
  │   ├── title → update sidebar thread name
  │   ├── messages → update message list
  │   └── artifacts → update artifact list
  ├── "custom" events: task_running, llm_retry metadata
  └── "end" event: {usage: {input_tokens, output_tokens, total_tokens}}

IM receives via ChannelManager stream consumer:
  └── manager.py:470-555 _handle_streaming_chat()
      ├── Accumulate text from messages-tuple and values events
      ├── Throttle publishes at 0.35s intervals
      └── On finish: send final message with full text
```

### 阶段 6：运行后处理

**触发**：Agent 图执行完成 → after_agent 中间件钩子

```
1. TitleMiddleware (title_middleware.py:109-143)
   └── If thread has no title:
       ├── Async: Small LLM call to generate title (config.title.max_words=6, max_chars=60)
       └── Fallback: First 50 chars of user message

2. MemoryMiddleware (memory_middleware.py:46-98)
   └── Queue filtered conversation for async memory update
       ├── Debounce: wait config.memory.debounce_seconds (30s)
       └── LLM extracts facts with confidence >= config.memory.fact_confidence_threshold (0.7)

3. _sync_thread_title_after_run() (services.py:207)
   └── After run completes: read checkpoint channel values for title
   └── Sync to LangGraph Store entry

4. StreamBridge emits "end" event with cumulative token usage
   └── {usage: {input_tokens, output_tokens, total_tokens}}
```

### 数据流总结

```
User Input (text + files)
  │
  ├── Frontend: sendMessage() → uploadFiles() → thread.submit()
  │   Path: frontend/src/core/threads/hooks.ts:326
  │
  ├── Gateway: POST /api/threads/{tid}/runs/stream
  │   Path: backend/app/gateway/routers/thread_runs.py:101
  │   Path: backend/app/gateway/services.py:256 (create_run)
  │
  ├── Agent: make_lead_agent() → system prompt + tools + model
  │   Path: backend/packages/harness/deerflow/agents/lead_agent/agent.py:307
  │
  ├── LLM: model.invoke() with middlewares
  │   Path: agent.py:369 + middlewares/*.py
  │
  ├── Tools: bash_tool() / read_file_tool() / write_file_tool() ...
  │   Path: backend/packages/harness/deerflow/sandbox/tools.py
  │
  ├── Streaming: SSE via StreamBridge → sse_consumer()
  │   Path: backend/app/gateway/services.py:355
  │
  ├── Post-processing: TitleMiddleware + MemoryMiddleware
  │   Path: agents/middlewares/title_middleware.py + memory_middleware.py
  │
  └── Storage: Checkpoint via LangGraph → SQLite/Postgres/InMemory
      Path: backend/packages/harness/deerflow/checkpointer/provider.py:103
```

---

## 流程 2：子 Agent 委派——"Agent 委派复杂任务"

### 概述

当主导 Agent 遇到对单次 LLM 调用过于复杂的任务时，它会分解任务并委派给子 Agent（通用或 bash）。每个子 Agent 在独立线程中运行，拥有自己的沙箱状态、工具集和超时设置。

### 序列图

```
Lead Agent           task_tool         SubagentExecutor      GeneralPurposeAgent     Sandbox
    │                    │                    │                      │                  │
    │  return tool_call  │                    │                      │                  │
    │───────────────────▶│                    │                      │                  │
    │                    │ execute_async()    │                      │                  │
    │                    │───────────────────▶│                      │                  │
    │                    │                    │ _create_agent()      │                  │
    │                    │                    │─────────────────────▶│                  │
    │                    │                    │   execute(task)      │                  │
    │                    │                    │─────────────────────▶│                  │
    │                    │                    │                      │  tool calls      │
    │                    │                    │                      │─────────────────▶│
    │                    │                    │                      │◀── result ──────│
    │                    │                    │◀── result ───────────│                  │
    │                    │◀── result ─────────│                      │                  │
    │◀── ToolMessage ────│                    │                      │                  │
```

### 阶段 1：主导 Agent 决定委派

**文件**：`backend/packages/harness/deerflow/agents/lead_agent/prompt.py:197-280`

系统提示词中的子 Agent 部分指导主导 Agent 遵循"分解→委派→综合"模式：

```
System prompt section: "## Subagent Orchestration"
  ├── Identify tasks that can be parallelized
  ├── For each subtask, determine: general-purpose or bash subagent?
  ├── Use task tool with subagent_type, task description, subagent_path
  └── After all subagents complete: synthesize results into final response
```

**子 Agent 配置**（`config.example.yaml:590-638`）：
```
subagents:
  timeout_seconds: 900 (default, 15 min)
  agents:
    general-purpose:
      timeout_seconds: 1800 (30 min)
      max_turns: 160
    bash:
      timeout_seconds: 300 (5 min)
      max_turns: 80
  custom_agents:
    analysis: (custom definition with tools, skills, model)
```

### 阶段 2：task_tool 调用

**文件**：`backend/packages/harness/deerflow/tools/builtins/task_tool.py`

```
task(subagent_type, description, subagent_path=None)
  → SubagentConfig resolution:
    ├── subagents/registry.py:get_subagent_config(subagent_type) at line 42
    │   ├── Priority: built-ins (general-purpose, bash)
    │   ├── Custom agents from config.subagents.custom_agents[]
    │   └── Per-agent overrides (timeout, max_turns, model, skills)
    ├── Filter tools: tools_allowlist ∩ subagent_config.tools (None = all)
    │   └── bash subagent: bash, ls, read_file, write_file, str_replace only
    └── Disallowed tools: task, ask_clarification, present_files (prevent nesting)
  → SubagentExecutor.execute_async(task_description)
```

### 阶段 3：子 Agent 执行

**文件**：`backend/packages/harness/deerflow/subagents/executor.py:530-597`

```
SubagentExecutor.execute_async(task)
  ├── Scheduler pool (max 3 workers): allocate thread
  │   └── SubagentLimitMiddleware (agent.py:303) enforces max 3 concurrent
  ├── Execution pool (max 3 workers): run subagent
  │   ├── _create_agent() → subagent graph with subset middleware chain
  │   │   └── executor.py:169 — build_subagent_runtime_middlewares()
  │   │       └── Chain: ThreadData → Sandbox → DanglingToolCall → LLMError → SandboxAudit → ToolError
  │   │       └── (No Uploads, Summarization, Todo, Title, Memory — lighter)
  │   ├── State transitions: PENDING → RUNNING → COMPLETED/FAILED/CANCELLED/TIMED_OUT
  │   ├── Timeout: subagent_config.timeout_seconds → cancel_event.set()
  │   └── Cooperative cancellation via cancel_event
  ├── Return: SubagentResult(task_id, result_text, status, error)
  └── Cleanup: release sandbox
```

### 阶段 4：结果传播

```
Task completes → TaskStreamEvent (custom event type "subagent_result")
  ├── Emitted to StreamBridge for frontend visibility
  └── ToolMessage returned to lead agent:
      {
        role: "tool",
        content: "Subagent {task_id} completed with status: {status}\n\n{result_text}",
        tool_call_id: "{task_tool_call.id}"
      }
  → Lead agent receives subagent result as ToolMessage
  → Synthesizes subagent findings into final response
```

### 数据流总结

```
Lead agent LLM output
  │  Contains: tool_calls: [{name: "task", args: {subagent_type, description}}]
  │
  ├── task_tool: Resolve subagent config, filter tools
  │   Path: backend/packages/harness/deerflow/tools/builtins/task_tool.py
  │   Path: backend/packages/harness/deerflow/subagents/registry.py:42
  │
  ├── SubagentExecutor.execute_async()
  │   Path: backend/packages/harness/deerflow/subagents/executor.py:530
  │   ├── Thread pool isolation (separate event loop)
  │   ├── Subagent graph creation with subset middlewares
  │   │   Path: executor.py:169 (_create_agent)
  │   │   Path: executor.py:137 (build_subagent_runtime_middlewares)
  │   ├── Timeout enforcement
  │   └── Cooperative cancellation
  │
  ├── Subagent Result → ToolMessage
  │   ├── Streamed as custom event "subagent_result"
  │   └── Inserted into lead agent's message history
  │
  └── Lead agent continues processing
      └── retries, then next LLM loop iteration
```

### 并发模型

| 资源 | 限制 | 强制执行者 | 文件 |
|----------|-------|-------------|------|
| 并发子 Agent | 3（最大） | `SubagentLimitMiddleware` | `agents/middlewares/subagent_limit_middleware.py:40-67` |
| 调度线程池 | 3 个工作线程 | `ThreadPoolExecutor` | `subagents/executor.py:74` |
| 执行线程池 | 3 个工作线程 | `ThreadPoolExecutor` | `subagents/executor.py:76` |
| 隔离事件循环池 | 3 个工作线程 | `ThreadPoolExecutor` | `subagents/executor.py:78` |
| 子 Agent 超时 | 按类型可配置 | `asyncio.wait_for()` | `subagents/executor.py:570` |

---

## 流程 3：运行生命周期——"从请求到取消或完成"

### 概述

Agent 运行的完整生命周期——创建、流式传输、状态管理、取消和清理。此流程涵盖了前端 SDK 使用的 LangGraph 兼容运行 API。

### 序列图

```
Frontend            Gateway API            RunManager         StreamBridge       LangGraph
   │                     │                    │                    │                 │
   │ POST /runs/stream   │                    │                    │                 │
   │────────────────────▶│                    │                    │                 │
   │                     │ create_run()       │                    │                 │
   │                     │───────────────────▶│                    │                 │
   │                     │                    │ start()            │                 │
   │                     │                    │───────────────────▶│                 │
   │                     │                    │                    │ ainvoke()       │
   │                     │                    │                    │────────────────▶│
   │                     │                    │                    │                 │
   │ SSE subscribe       │                    │                    │                 │
   │◀──── event stream ──│◀─── sse_consumer ──│◀─── bridge events │◀── stream events│
   │                     │                    │                    │                 │
   │                     │                    │                    │                 │
   │ POST /runs/{id}/cancel                   │                    │                 │
   │────────────────────▶│                    │                    │                 │
   │                     │ cancel_run()       │                    │                 │
   │                     │───────────────────▶│                    │                 │
   │                     │                    │ interrupt          │                 │
   │                     │                    │───────────────────▶│                 │
   │                     │                    │                    │ Command(goto=END)│
   │                     │                    │                    │────────────────▶│
   │                     │                    │                    │ status=CANCELLED │
   │                     │                    │◀───────────────────│                 │
   │ {"status":"cancelled"}                   │                    │                 │
   │◀────────────────────│                    │                    │                 │
```

### 阶段 1：运行创建

**文件**：`backend/app/gateway/routers/thread_runs.py:94-128`

```
POST /api/threads/{thread_id}/runs → create_run()
POST /api/threads/{thread_id}/runs/stream → stream_run()

create_run(request: RunCreateRequest):
  ├── Validate: assistant_id, input
  ├── start_run(thread_id, request):
  │   ├── Create RunRecord: {run_id, thread_id, status="pending", task: None}
  │   │   └── RunManager: in-memory dict mapping run_id → RunRecord
  │   ├── _upsert_thread_in_store(): writes to LangGraph Store
  │   ├── build_run_config(): assembles RunnableConfig
  │   └── Launch: asyncio.create_task(run_agent(run_id, agent, config, input))
  │       └── Task reference stored in RunRecord.task
  └── Return: RunResponse {run_id, thread_id, status="pending", ...}
```

### 阶段 2：流式传输

**文件**：`backend/app/gateway/services.py:94-128`（stream_run）

```
stream_run(thread_id, request):
  ├── create_run() → get run_id
  ├── Subscribe to StreamBridge:
  │   └── stream_bridge.add_subscriber(run_id, queue)
  └── Return: StreamingResponse(sse_consumer(stream_bridge, run_id))

sse_consumer(stream_bridge, run_id) — services.py:355-386:
  ├── on_disconnect semantics: if "cancel" → cancel the run
  ├── Event loop:
  │   ├── Read from bridge queue (with heartbeat timeout)
  │   ├── Format SSE: format_sse(event, data)
  │   │   → "event: {event}\ndata: {json}\n\n"
  │   ├── Heartbeat: ":\n\n" (comment line prevents proxy timeout)
  │   └── End sentinel: "[DONE]\n\n"
  └── On client disconnect: set RunRecord.status = "disconnected"
```

### 阶段 3：运行取消

**文件**：`backend/app/gateway/routers/thread_runs.py:171-205`

```
POST /api/threads/{thread_id}/runs/{run_id}/cancel → cancel_run()

cancel_run(thread_id, run_id):
  ├── Get RunRecord from RunManager
  ├── Validate status: error if not in ["pending", "running"]
  ├── RunManager.cancel_run(run_id):
  │   └── Interrupt the LangGraph agent:
  │       └── Send Command(goto=END) through graph interrupt mechanism
  │           OR: Set cancel flag on RunRecord → agent checks in middleware loop
  └── Status transition: "running" → "cancelled"
```

**前端取消**（`frontend/src/core/threads/hooks.ts`）：
```
Stop button click → POST /api/threads/{tid}/runs/{rid}/cancel
  → LangGraph SDK: runs.cancel(threadId, runId)
  → On success: update UI state to "cancelled"
```

### 阶段 4：运行解析状态

| 状态 | 触发条件 | 下一状态 | 清理 |
|-------|---------|------------|---------|
| `pending` | 运行已创建，任务尚未启动 | `running` | — |
| `running` | Agent ainvoke() 活跃中 | `success` / `error` / `cancelled` | — |
| `success` | Agent 图正常完成 | （终态） | `_sync_thread_title_after_run()` |
| `error` | Agent 执行中发生异常 | （终态） | StreamBridge 中的错误消息 |
| `cancelled` | 用户发起的取消 | （终态） | 中断 Agent 图 |
| `timeout` | 运行超过时间限制（本地模式 120s，可配置） | （终态） | 强制停止 Agent |

### 阶段 5：运行重连/加入

**文件**：`backend/app/gateway/routers/thread_runs.py:208-238`

```
GET /api/threads/{thread_id}/runs/{run_id}/join → join_run()
POST /api/threads/{thread_id}/runs/{run_id}/stream → stream_existing_run()

join_run(thread_id, run_id):
  ├── Check RunRecord.status:
  │   ├── "running" → subscribe to existing StreamBridge stream
  │   ├── "success" → return cached result
  │   └── "cancelled" / "error" → return error
  └── Return: StreamingResponse (reconnecting to existing stream)

Frontend reconnection:
  └── hooks.ts: useStream() → reconnectOnMount
      └── Reads stored run_id from sessionStorage
      └── Calls join_run() to resume existing stream
```

### 数据流总结

```
RunCreateRequest
  ├── assistant_id: "lead_agent" | custom agent name
  ├── input: {messages: [...]} or {command: "..."}
  ├── config: {recursion_limit, ...}
  ├── context: {thinking_enabled, subagent_enabled, thread_id, agent_name}
  ├── stream_mode: ["values"] | ["values", "messages", "custom"]
  └── on_disconnect: "cancel" | "continue"

  │
  ├── Gateway: start_run() [services.py:256]
  │   ├── RunManager.create_run() → RunRecord (in-memory)
  │   ├── Store.upsert() → LangGraph Store entry
  │   └── asyncio.create_task(run_agent())
  │
  ├── Agent: make_lead_agent() + graph.ainvoke()
  │   ├── Events → StreamBridge
  │   └── Checkpoint → checkpointer (SQLite/Postgres/Memory)
  │
  ├── Streaming: sse_consumer() → SSE frames
  │   ├── values events: title, messages, artifacts
  │   ├── messages-tuple: text deltas
  │   └── end: token usage summary
  │
  ├── Cancel: RunManager.cancel_run()
  │   └── Command(goto=END) → agent interrupt
  │
  └── Post-run: _sync_thread_title_after_run()
      └── Store.patch() → update title in search index
```

### 关键文件参考

| 阶段 | 文件 | 行号 |
|-------|------|------|
| 运行创建 | `backend/app/gateway/services.py` | 256 |
| SSE 消费者 | `backend/app/gateway/services.py` | 355 |
| 流式端点 | `backend/app/gateway/routers/thread_runs.py` | 101 |
| 取消端点 | `backend/app/gateway/routers/thread_runs.py` | 171 |
| 加入端点 | `backend/app/gateway/routers/thread_runs.py` | 208 |
| RunManager | `backend/app/gateway/deps.py` | 52 |
| StreamBridge | `backend/app/gateway/deps.py` | 44 |
| 前端提交 | `frontend/src/core/threads/hooks.ts` | 326 |
| 前端流式 | `frontend/src/core/threads/hooks.ts` | 137 |
| 前端取消 | `frontend/src/core/threads/hooks.ts` | 280 |
