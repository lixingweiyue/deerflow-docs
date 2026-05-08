# DeerFlow Backend — 标准分层架构

## 架构图

```
┌──────────────────────────────────────────────────────────────────────────┐
│  Layer 1: 接入层 (Ingress)                                                │
│                                                                          │
│  输入: HTTP/WebSocket 请求                                               │
│  输出: 路由到对应服务                                                     │
│                                                                          │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────────────┐ │
│  │   Nginx    │  │ IM SDK WS  │  │ LangGraph  │  │   Nginx CORS/SSL   │ │
│  │ :2026 反向  │  │ 飞书/Slack │  │   CLI      │  │   TLS 终止          │ │
│  │ 代理        │  │ /TG/微信   │  │ (dev mode) │  │                    │ │
│  └───┬────┬───┘  └─────┬──────┘  └─────┬──────┘  └──────────┬─────────┘ │
│      │    │             │               │                    │           │
│      │    └─────────────┴───────────────┘                    │           │
│      │  路由: /api/langgraph/* → LG, /api/* → GW, / → FE     │           │
│      └───────────────────────────────────────────────────────┘           │
└──────────────────────────────────────────────────────────────────────────┘
       │                              │
       ▼                              ▼
┌──────────────────┐    ┌─────────────────────────────────────────────────┐
│  Layer 2:        │    │  Layer 3: 应用服务层 (App Service)               │
│  API 路由层      │    │                                                  │
│                  │    │  输入: HTTP Request / 消息事件                    │
│  输入: HTTP      │    │  输出: SSE Stream / JSON Response                │
│  输出: JSON/SSE  │    │                                                  │
│                  │    │  ┌───────────────────────────────────────────┐  │
│  ┌────────────┐  │    │  │ app/gateway/app.py                        │  │
│  │routers/*.py│  │    │  │   FastAPI create_app() + lifespan          │  │
│  │ 13 modules │  │    │  │   挂载 13 个路由模块 + health 端点         │  │
│  │ 63 端点    │  │    │  │   @see app/gateway/app.py:91-231          │  │
│  │            │  │    │  └───────────────────────────────────────────┘  │
│  @see          │    │                                                  │
│  app/gateway/  │    │  ┌───────────────────────────────────────────┐  │
│  routers/      │    │  │ app/gateway/deps.py                       │  │
│  (13 文件)     │    │  │   langgraph_runtime() 生命周期管理          │  │
│                  │    │  │   StreamBridge/RunManager/Checkpointer   │  │
│                  │    │  │   Store 初始化与依赖注入                   │  │
│                  │    │  │   @see app/gateway/deps.py:19-69         │  │
│                  │    │  └───────────────────────────────────────────┘  │
│                  │    │                                                  │
│                  │    │  ┌───────────────────────────────────────────┐  │
│                  │    │  │ app/gateway/services.py                   │  │
│                  │    │  │   运行业务逻辑层                            │  │
│                  │    │  │   create_run/stream_run/wait_run           │  │
│                  │    │  │   SSE 帧格式化 / 事件消费                  │  │
│                  │    │  │   @see app/gateway/services.py            │  │
│                  │    │  └───────────────────────────────────────────┘  │
└──────────────────┘    └─────────────────────────────────────────────────┘
                                 │
                                 ▼
┌──────────────────────────────────────────────────────────────────────────┐
│  Layer 4: Agent 编排层 (Agent Orchestration)                              │
│                                                                          │
│  输入: RunnableConfig + graph_input                                      │
│  输出: StreamEvent (values/messages-tuple/custom/end)                     │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │ deerflow/agents/lead_agent/agent.py                              │   │
│  │   make_lead_agent(config) — Agent 入口工厂                        │   │
│  │   1. 解析 runtime config (thinking/model/plan_mode/subagent)     │   │
│  │   2. create_chat_model() — 实例化 LLM                            │   │
│  │   3. get_available_tools() — 装配工具集                           │   │
│  │   4. _build_middlewares() — 构建中间件链                          │   │
│  │   5. apply_prompt_template() — 生成系统提示词                     │   │
│  │   6. create_agent() — LangGraph Agent 创建                       │   │
│  │   @see deerflow/agents/lead_agent/agent.py:307-386               │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  ┌─────────────────────────────┐  ┌──────────────────────────────────┐  │
│  │ 中间件链 (18 个, 固定顺序)   │  │ deerflow/agents/thread_state.py  │  │
│  │                             │  │   ThreadState TypedDict           │  │
│  │ [1] ThreadDataMiddleware    │  │   自定义 reducers:                │  │
│  │ [2] UploadsMiddleware       │  │     merge_artifacts (去重)        │  │
│  │ [3] SandboxMiddleware       │  │     merge_viewed_images (合并)    │  │
│  │ [4] DanglingToolCallMW      │  │   @see deerflow/agents/          │  │
│  │ [5] LLMErrorHandlingMW      │  │     thread_state.py              │  │
│  │ [6] GuardrailMiddleware     │  │                                  │  │
│  │ [7] SandboxAuditMiddleware  │  │                                  │  │
│  │ [8] ToolErrorHandlingMW     │  │                                  │  │
│  │ [9] SummarizationMiddleware │  │                                  │  │
│  │ [10] TodoMiddleware         │  │                                  │  │
│  │ [11] TokenUsageMiddleware   │  │                                  │  │
│  │ [12] TitleMiddleware        │  │                                  │  │
│  │ [13] MemoryMiddleware       │  │                                  │  │
│  │ [14] ViewImageMiddleware    │  │                                  │  │
│  │ [15] DeferredToolFilterMW   │  │                                  │  │
│  │ [16] SubagentLimitMiddleware│  │                                  │  │
│  │ [17] LoopDetectionMiddleware│  │                                  │  │
│  │ [18] ClarificationMiddleware│  │                                  │  │
│  │                             │  │                                  │  │
│  │ @see deerflow/agents/       │  │                                  │  │
│  │   middlewares/              │  │                                  │  │
│  │   lead_agent/agent.py:241   │  │                                  │  │
│  └─────────────────────────────┘  └──────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
┌──────────────────────────────────────────────────────────────────────────┐
│  Layer 5: 运行时引擎层 (Runtime Engine)                                   │
│                                                                          │
│  输入: agent_factory + graph_input + config                              │
│  输出: StreamBridge 事件流                                               │
│                                                                          │
│  ┌────────────────────────────┐  ┌──────────────────────────────────┐   │
│  │ deerflow/runtime/runs/     │  │ deerflow/runtime/runs/           │   │
│  │   manager.py               │  │   worker.py                      │   │
│  │   RunManager               │  │   run_agent()                    │   │
│  │   - in-memory run 注册表    │  │   - asyncio.Task 后台执行         │   │
│  │   - asyncio.Lock 并发保护   │  │   - graph.astream() 流式执行     │   │
│  │   - create/set_status/     │  │   - 预运行 checkpoint 快照        │   │
│  │     cancel/create_or_reject│  │   - 取消回滚机制 (rollback)       │   │
│  │   @see runtime/runs/       │  │   - abort_event 协作取消          │   │
│  │     manager.py:40-209      │  │   @see runtime/runs/             │   │
│  │                            │  │     worker.py:36-240             │   │
│  └────────────────────────────┘  └──────────────────────────────────┘   │
│                                                                          │
│  ┌──────────────────────────┐  ┌──────────────────────────────┐ │
│  │ deerflow/runtime/stream_bridge/  │  │ deerflow/runtime/store/      │ │
│  │   memory.py                      │  │   provider.py                │ │
│  │   MemoryStreamBridge             │  │   get_store() / store_context│ │
│  │   - per-run 事件日志              │  │   - Memory/SQLite/PostgreSQL │ │
│  │   - asyncio.Condition 同步       │  │   - 镜像 checkpointer 配置   │ │
│  │   - 256 事件 bounded buffer      │  │   - singleton + context mgr  │ │
│  │   - Last-Event-ID 重连支持       │  │   @see runtime/store/        │ │
│  │   - heartbeat 15s                │  │     provider.py:103-187      │ │
│  │   @see runtime/stream_bridge/    │  │                              │ │
│  │     memory.py:25-133             │  └──────────────────────────────┘ │
│  └──────────────────────────────────┘                                   │
└──────────────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
┌──────────────────────────────────────────────────────────────────────────┐
│  Layer 6: 工具与扩展层 (Tools & Extensions)                               │
│                                                                          │
│  输入: 工具调用请求                                                       │
│  输出: 工具执行结果                                                       │
│                                                                          │
│  ┌───────────────┐  ┌───────────────┐  ┌────────────────────────────┐   │
│  │ 沙箱工具       │  │ 内置工具      │  │ MCP 工具                    │   │
│  │ (7 个)        │  │ (6 个)        │  │ (动态加载)                  │   │
│  │ bash/ls/glob/ │  │ task/present_ │  │ langchain-mcp-adapters      │   │
│  │ grep/read/    │  │ files/view_   │  │ MultiServerMCPClient        │   │
│  │ write/str_rpl │  │ image/ask_    │  │ OAuth TokenManager          │   │
│  │               │  │ clar/setup    │  │ mtime 缓存失效               │   │
│  │ @see sandbox/ │  │               │  │ @see mcp/cache.py           │   │
│  │   tools.py    │  │ @see tools/   │  │   mcp/oauth.py              │   │
│  └───────────────┘  │   builtins/   │  └────────────────────────────┘   │
│                     └───────────────┘                                   │
│                     ┌───────────────┐  ┌────────────────────────────┐   │
│                     │ 子 Agent 工具  │  │ 社区工具提供商               │   │
│                     │ (task)        │  │ (7 个)                      │   │
│                     │ 双线程池执行   │  │ InfoQuest/Jina/Firecrawl/   │   │
│                     │ 3 scheduler + │  │ Exa/Tavily/DDG/ImageSearch  │   │
│                     │ 3 execution   │  │ @see community/             │   │
│                     │ @see subagents│  └────────────────────────────┘   │
│                     │   /executor.py│                                   │
│                     └───────────────┘                                   │
└──────────────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
┌──────────────────────────────────────────────────────────────────────────┐
│  Layer 7: 基础设施层 (Infrastructure)                                     │
│                                                                          │
│  ┌───────────────┐  ┌───────────────┐  ┌────────────────────────────┐   │
│  │ 模型工厂       │  │ 配置系统       │  │ 反射解析器                   │   │
│  │ create_chat_  │  │ AppConfig     │  │ resolve_class/resolve_      │   │
│  │ model()       │  │ - YAML 加载   │  │   variable                  │   │
│  │ - 8 提供商适配 │  │ - 环境变量解析│  │ - importlib 动态导入        │   │
│  │ - thinking 模式│  │ - mtime 热重载│  │ - 安装提示 (ImportError)    │   │
│  │ - vLLM 兼容   │  │ - ContextVar  │  │ @see reflection/resolvers.py│   │
│  │ @see models/  │  │   线程级覆盖  │  └────────────────────────────┘   │
│  │   factory.py  │  │ @see config/  │                                   │
│  └───────────────┘  │   app_config  │                                   │
│                     │   .py         │                                   │
│                     └───────────────┘                                   │
│                     ┌───────────────┐  ┌────────────────────────────┐   │
│                     │ 检查点         │  │ 追踪系统                     │   │
│                     │ Checkpointer  │  │ build_tracing_callbacks()   │   │
│                     │ - Memory/     │  │ - LangSmith (LangChainTracer│   │
│                     │   SQLite/PG   │  │ - Langfuse (CallbackHandler)│   │
│                     │ - 同步+异步   │  │ @see tracing/factory.py     │   │
│                     │   双工厂      │  └────────────────────────────┘   │
│                     │ @see agents/  │                                   │
│                     │   checkpointer│                                   │
│                     └───────────────┘                                   │
└──────────────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
┌──────────────────────────────────────────────────────────────────────────┐
│  Layer 8: 持久化层 (Persistence)                                          │
│                                                                          │
│  ┌───────────────┐  ┌───────────────┐  ┌────────────────────────────┐   │
│  │ SQLite        │  │ PostgreSQL    │  │ 文件系统                     │   │
│  │ checkpointer  │  │ checkpointer  │  │ - memory.json (记忆)        │   │
│  │ + store       │  │ + store       │  │ - .deer-flow/threads/       │   │
│  │               │  │               │  │   (线程数据/上传/输出)       │   │
│  │               │  │               │  │ - channel_store.json        │   │
│  │               │  │               │  │   (IM→Thread 映射)           │   │
│  │               │  │               │  │ - extensions_config.json    │   │
│  │               │  │               │  │   (MCP+Skills)              │   │
│  └───────────────┘  └───────────────┘  └────────────────────────────┘   │
│                                                                          │
│  ┌───────────────┐  ┌───────────────┐                                   │
│  │ Redis (可选)   │  │ Docker 容器   │                                   │
│  │ StreamBridge  │  │ AioSandbox    │                                   │
│  │ 分布式事件队列 │  │ Provider      │                                   │
│  │               │  │ 沙箱隔离执行   │                                   │
│  └───────────────┘  └───────────────┘                                   │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 各层职责边界

| 层级 | 输入 | 输出 | 核心组件 | 文件路径 |
|------|------|------|----------|----------|
| **1. 接入层** | HTTP/WebSocket | 路由分发 | Nginx, IM SDK WebSocket | nginx.conf, app/channels/ |
| **2. API 路由层** | HTTP Request | JSON/SSE Response | 13 个路由模块 | `app/gateway/routers/*.py` |
| **3. 应用服务层** | 路由调用 | 运行生命周期管理 | FastAPI app, deps, services | `app/gateway/app.py`, `deps.py`, `services.py` |
| **4. Agent 编排层** | RunnableConfig | StreamEvent | make_lead_agent, 中间件链 | `deerflow/agents/lead_agent/agent.py` |
| **5. 运行时引擎层** | agent_factory | 事件流 | RunManager, run_agent, StreamBridge | `deerflow/runtime/` |
| **6. 工具与扩展层** | 工具调用 | 执行结果 | 沙箱/内置/MCP/社区工具 | `deerflow/tools/`, `sandbox/`, `mcp/`, `community/` |
| **7. 基础设施层** | 配置/模型请求 | 实例化对象 | 模型工厂, 配置系统, 反射器 | `deerflow/models/`, `config/`, `reflection/` |
| **8. 持久化层** | 读写请求 | 持久化数据 | SQLite/PG/Redis/Docker/文件系统 | 外部依赖 + `.deer-flow/` |
