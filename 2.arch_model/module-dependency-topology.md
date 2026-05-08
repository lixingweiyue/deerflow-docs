# DeerFlow Backend — 模块依赖拓扑

## 模块依赖总览

```
                         ┌─────────────────────────┐
                         │   app/gateway/routers/   │
                         │   (13 路由模块 / 63 端点) │
                         └────┬──────────────┬─────┘
                              │              │
                   ┌──────────▼──┐    ┌──────▼──────────┐
                   │app/gateway/ │    │  app/channels/   │
                   │  services.py│    │  (6 IM 适配器)   │
                   └──────┬──────┘    └──────┬──────────┘
                          │                  │
                          ▼                  ▼
               ┌─────────────────────────────────────────┐
               │        app/gateway/deps.py              │
               │   langgraph_runtime() 生命周期           │
               │   StreamBridge / RunManager             │
               │   Checkpointer / Store                  │
               └──────────────────┬──────────────────────┘
                                  │
               ┌──────────────────▼──────────────────────┐
               │   deerflow/runtime/                     │
               │   runs/manager.py + runs/worker.py      │
               │   stream_bridge/ + store/               │
               └──────────────────┬──────────────────────┘
                                  │
               ┌──────────────────▼──────────────────────┐
               │   deerflow/agents/                      │
               │   lead_agent/ + middlewares/ + memory/  │
               └──────┬───────────┬──────────┬──────────┘
                      │           │          │
           ┌──────────▼─┐  ┌──────▼─────┐ ┌─▼──────────┐
           │models/     │  │tools/      │ │subagents/  │
           │factory.py  │  │tools.py    │ │executor.py │
           └──────┬─────┘  └─────┬──────┘ └─────┬──────┘
                  │              │               │
           ┌──────▼──────────────▼───────────────▼──────┐
           │        deerflow/config/                    │
           │   app_config.py (中央配置枢纽)              │
           │   22 个子配置模块                            │
           └──────────────────┬─────────────────────────┘
                              │
               ┌──────────────▼─────────────────────────┐
               │   deerflow/reflection/ + utils/         │
               │   resolvers.py (动态导入)                │
               │   file_conversion.py (文档转换)          │
               │   readability.py (HTML 提取)             │
               │   network.py (端口分配)                  │
               └─────────────────────────────────────────┘
```

---

## 核心模块依赖矩阵

### 1. 应用层 → 框架层 (单向依赖, CI 强制检查)

```
模块                    依赖的 Harness 模块                        依赖的外部库
──────────────────────  ──────────────────────────────────────────  ──────────────────
app/gateway/app.py      deerflow.config.app_config                  fastapi, uvicorn
app/gateway/deps.py     deerflow.runtime (RunManager, StreamBridge)
                        deerflow.agents.checkpointer.async_provider
                        deerflow.runtime (make_store, make_stream_bridge)
app/gateway/services.py deerflow.runtime.runs.*, stream_bridge.*     langgraph (graph)
app/gateway/routers/    各路由模块依赖不同的 harness 子模块           fastapi (HTTPException)

routers/models.py       deerflow.config.model_config
                        deerflow.config.token_usage_config
routers/mcp.py          deerflow.config.extensions_config
routers/memory.py       deerflow.config.memory_config
                        deerflow.agents.memory.*
routers/skills.py       deerflow.skills.*
                        deerflow.config.skills_config
routers/agents.py       deerflow.config.agents_config
                        deerflow.config.acp_config
                        deerflow.skills.*
routers/threads.py      deerflow.config.app_config
                        deerflow.agents.checkpointer.*
routers/thread_runs.py  deerflow.runtime.runs.*, stream_bridge.*
routers/runs.py         deerflow.runtime.runs.*, stream_bridge.*
routers/uploads.py      deerflow.uploads.*, config.paths
routers/artifacts.py    deerflow.uploads.*, config.paths
routers/suggestions.py  deerflow.models.factory (create_chat_model)
routers/channels.py     app.channels.service

app/channels/manager.py deerflow.config.app_config, config.paths    langgraph-sdk (外部)
app/channels/feishu.py  —                                          lark-oapi (外部)
app/channels/slack.py   —                                          slack-sdk (外部)
app/channels/telegram.py—                                          python-telegram-bot
app/channels/wechat.py  —                                          HTTP 库 + AES 解密
```

**约束**: `tests/test_harness_boundary.py` 在 CI 中扫描 `packages/harness/deerflow/` 目录下的所有 `.py` 文件，检查是否 import `app.*` 或 `from app`。发现则测试失败。

**@see** `backend/tests/test_harness_boundary.py`

---

### 2. 框架层内部依赖

#### Agent 编排层

```
deerflow/agents/lead_agent/agent.py
  ├── deerflow.models.factory (create_chat_model)
  ├── deerflow.tools (get_available_tools)
  ├── deerflow.agents.middlewares.* (18 个中间件)
  ├── deerflow.agents.lead_agent.prompt (apply_prompt_template)
  ├── deerflow.agents.memory.summarization_hook (memory_flush_hook)
  ├── deerflow.config.app_config (get_app_config)
  ├── deerflow.config.agents_config (load_agent_config)
  ├── deerflow.config.memory_config (get_memory_config)
  ├── deerflow.config.summarization_config (get_summarization_config)
  └── langchain.agents (create_agent)

deerflow/agents/middlewares/tool_error_handling_middleware.py
  ├── deerflow.agents.middlewares.llm_error_handling_middleware
  ├── deerflow.agents.middlewares.thread_data_middleware
  ├── deerflow.sandbox.middleware (SandboxMiddleware)
  ├── deerflow.agents.middlewares.uploads_middleware
  ├── deerflow.agents.middlewares.dangling_tool_call_middleware
  ├── deerflow.agents.middlewares.sandbox_audit_middleware
  ├── deerflow.config.guardrails_config
  ├── deerflow.guardrails.middleware (GuardrailMiddleware)
  └── deerflow.reflection (resolve_variable)
  ── 作用: 共享中间件构建器 (_build_runtime_middlewares)
     build_lead_runtime_middlewares() → 主 Agent 用
     build_subagent_runtime_middlewares() → 子 Agent 用
```

#### 运行时引擎层

```
deerflow/runtime/runs/manager.py
  └── asyncio (Lock, Event)
  ── 作用: in-memory run 注册表, 所有操作由 asyncio.Lock 保护
  ── 核心方法:
     create() → 创建 pending run
     create_or_reject() → 原子检查 + 创建 (防 TOCTOU 竞争)
     cancel() → 设置 abort_event + 取消 asyncio.Task
     set_status() → 状态转移

deerflow/runtime/runs/worker.py
  ├── deerflow.runtime.serialization (serialize)
  ├── deerflow.runtime.stream_bridge (StreamBridge)
  ├── deerflow.runtime.runs.manager (RunManager)
  └── langchain_core.runnables (RunnableConfig)
      langgraph.runtime (Runtime)
  ── 核心流程:
     1. 标记 running 状态
     2. 捕获 pre-run checkpoint 快照 (用于回滚)
     3. 发布 metadata 事件
     4. 构建 Agent (agent_factory)
     5. 附加 checkpointer + store
     6. graph.astream() 流式执行
     7. abort_event 检测 → 取消/回滚
     8. 最终状态 + bridge.publish_end + 延迟清理

deerflow/runtime/stream_bridge/memory.py
  └── asyncio (Condition)
  ── 核心机制:
     - per-run _RunStream (events list + asyncio.Condition)
     - publish(): append event → notify_all (Condition)
     - subscribe(): wait on Condition → yield events
     - 256 事件 bounded buffer (溢出时删除最旧事件)
     - Last-Event-ID 重连支持 (线性扫描 events 列表定位)
     - heartbeat 15s (wait_for timeout)
```

#### 子 Agent 执行引擎

```
deerflow/subagents/executor.py
  ├── concurrent.futures (ThreadPoolExecutor × 3)
  │   _scheduler_pool (3 workers) — 调度
  │   _execution_pool (3 workers) — 执行
  │   _isolated_loop_pool (3 workers) — 隔离事件循环
  ├── deerflow.agents.thread_state (ThreadState)
  ├── deerflow.models (create_chat_model)
  └── langchain.agents (create_agent)
  ── 执行流程:
     execute_async() → _scheduler_pool.submit(run_task)
       run_task() → _execution_pool.submit(execute)
         execute() → 检测运行事件循环
           有 → _isolated_loop_pool.submit(_execute_in_isolated_loop)
           无 → asyncio.run(_aexecute)
     _aexecute() → agent.astream() 流式执行
     超时: execution_future.result(timeout=config.timeout_seconds)
     取消: result.cancel_event.set() (协作式)
```

#### 配置系统

```
deerflow/config/app_config.py (中央配置枢纽)
  ├── 22 个子配置模块 (全部 import)
  ├── yaml (safe_load)
  ├── os.getenv (环境变量解析)
  └── ContextVar (运行时配置覆盖)
  ── 热重载机制:
     _app_config (全局缓存) + _app_config_mtime (文件修改时间)
     get_app_config():
       1. 检查 ContextVar 运行时覆盖
       2. 比较 resolved_path + current_mtime
       3. 路径不同或 mtime 增大 → 重新加载
       4. 否则返回缓存
     @see deerflow/config/app_config.py:300-329
```

---

## 模块间调用规则

### 规则 1: 依赖注入通过 FastAPI Depends

```python
# @see app/gateway/deps.py:44-69
def get_stream_bridge(request: Request) -> StreamBridge:
    bridge = getattr(request.app.state, "stream_bridge", None)
    if bridge is None:
        raise HTTPException(status_code=503, detail="Stream bridge not available")
    return bridge
```

所有路由器通过 FastAPI `Depends()` 获取运行时单例，未初始化时返回 503。

### 规则 2: 配置通过 get_app_config() 全局访问

```python
# @see deerflow/config/app_config.py:300-329
def get_app_config() -> AppConfig:
    # 1. ContextVar 运行时覆盖优先
    # 2. 全局缓存 + mtime 热重载
    # 3. 返回 AppConfig 实例
```

### 规则 3: Agent 通过工厂函数延迟创建

```python
# @see deerflow/agents/lead_agent/agent.py:307
def make_lead_agent(config: RunnableConfig):
    # 每次调用时根据 runtime config 动态构建 Agent
    # 包括模型选择、工具装配、中间件链、提示词生成
```

### 规则 4: 工具通过 get_available_tools() 动态装配

```python
# @see deerflow/tools/tools.py
def get_available_tools(groups, include_mcp, model_name, subagent_enabled):
    # 1. 配置定义的工具 (resolve_variable)
    # 2. MCP 工具 (mtime 缓存)
    # 3. 内置工具
    # 4. 子 Agent 工具 (条件)
```

### 规则 5: 事件通过 StreamBridge 异步发布

```python
# @see deerflow/runtime/stream_bridge/memory.py:68
async def publish(self, run_id: str, event: str, data: Any) -> None:
    # append to events list → asyncio.Condition.notify_all
```

---

## 通信方式汇总

| 通信路径 | 方式 | 协议/机制 | 文件 |
|----------|------|-----------|------|
| 前端 → Gateway | HTTP REST | JSON | `app/gateway/routers/` |
| Gateway → 前端 | SSE | Server-Sent Events | `app/gateway/services.py` |
| 前端 → LangGraph | HTTP (via Nginx) | langgraph-sdk | 外部 |
| IM 平台 → Channel | WebSocket/Long Polling | 各平台 SDK | `app/channels/` |
| Channel → Agent | HTTP (langgraph-sdk) | runs.stream() | `app/channels/manager.py` |
| Agent → 前端 (Gateway模式) | StreamBridge | asyncio.Condition | `runtime/stream_bridge/` |
| Agent → 前端 (标准模式) | HTTP (langgraph-sdk) | runs.stream() | 外部 |
| Run Worker → Bridge | 内存 publish() | asyncio.Queue | `runtime/stream_bridge/memory.py` |
| 子 Agent → 主 Agent | ThreadPool → poll | _background_tasks dict | `subagents/executor.py` |
| 模块 → 配置 | 函数调用 | get_app_config() 缓存 | `config/app_config.py` |
