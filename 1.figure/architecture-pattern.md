# DeerFlow Backend — 架构模式分析

## 架构总览

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           用户入口层                                    │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐ │
│  │  Web UI  │  │  飞书    │  │  Slack   │  │ Telegram │  │  微信    │ │
│  │ Next.js  │  │  lark    │  │  socket  │  │ polling  │  │  iLink   │ │
│  │ :3000    │  │  WS      │  │  mode    │  │          │  │          │ │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘ │
│       │              │              │              │              │       │
│       └──────────────┴──────────────┴──────────────┴──────────────┘       │
│                                  │                                        │
│                           ┌──────▼──────┐                                 │
│                           │   Nginx     │  :2026                          │
│                           │ 反向代理     │                                 │
│                           └──┬──────┬───┘                                 │
│                   /api/langgraph/*  │  /api/*    /                        │
│                  ┌───▼────┐    ┌───▼───┐  ┌───────┐                       │
│                  │LangGraph│    │Gateway│  │  前端  │                       │
│                  │ Server  │    │  API  │  │  Next  │                       │
│                  │ :2024   │    │ :8001 │  │        │                       │
│                  └─────────┘    └───┬───┘  └───────┘                       │
│                                     │                                      │
└─────────────────────────────────────┼──────────────────────────────────────┘
                                      │
                    ┌─────────────────┼─────────────────┐
                    │     Harness 层 (deerflow.*)       │
                    │                                   │
                    │  ┌──────────┐  ┌──────────────┐  │
                    │  │  Agents  │←→│ Middlewares  │  │
                    │  │ (主Agent)│  │  (18个链路)  │  │
                    │  └────┬─────┘  └──────────────┘  │
                    │       │                           │
                    │  ┌────▼────┐  ┌──────────────┐   │
                    │  │ Tools   │  │  Subagents   │   │
                    │  │ (23个)  │  │  (双线程池)  │   │
                    │  └─────────┘  └──────────────┘   │
                    │                                   │
                    │  ┌──────────┐  ┌──────────────┐  │
                    │  │ Sandbox  │  │    MCP       │  │
                    │  │ (本地/   │  │  (多服务器)  │  │
                    │  │  Docker) │  │              │  │
                    │  └──────────┘  └──────────────┘  │
                    │                                   │
                    │  ┌──────────┐  ┌──────────────┐  │
                    │  │ Skills   │  │   Models     │  │
                    │  │ (技能)   │  │  (多提供商)  │  │
                    │  └──────────┘  └──────────────┘  │
                    └─────────────────┬─────────────────┘
                                      │
                    ┌─────────────────┼─────────────────┐
                    │     基础设施层                      │
                    │  ┌──────┐ ┌────┐ ┌─────┐ ┌──────┐ │
                    │  │SQLite│ │ PG │ │Redis│ │Docker│ │
                    │  └──────┘ └────┘ └─────┘ └──────┘ │
                    └───────────────────────────────────┘
```

---

## 1. 分层架构 (Layered Architecture)

### 分层结构
```
┌───────────────────────────────────────────────────────────┐
│  表示层 (Presentation)                                     │
│  app/gateway/routers/     ← 13 个 REST API 路由模块        │
│  app/channels/            ← 6 个 IM 渠道适配器             │
├───────────────────────────────────────────────────────────┤
│  服务层 (Service)                                          │
│  app/gateway/services.py  ← 运行生命周期、SSE 帧格式化     │
│  app/gateway/deps.py      ← 依赖注入 (单例对象)            │
├───────────────────────────────────────────────────────────┤
│  领域层 (Domain)                                           │
│  deerflow/agents/         ← Agent 编排、中间件、记忆       │
│  deerflow/tools/          ← 工具装配                       │
│  deerflow/subagents/      ← 子 Agent 委派                  │
│  deerflow/skills/         ← 技能系统                       │
├───────────────────────────────────────────────────────────┤
│  基础设施层 (Infrastructure)                               │
│  deerflow/config/         ← 配置系统                       │
│  deerflow/models/         ← LLM 模型工厂                   │
│  deerflow/sandbox/        ← 沙箱执行                       │
│  deerflow/mcp/            ← MCP 协议客户端                  │
│  deerflow/runtime/        ← 运行时引擎                     │
│  deerflow/guardrails/     ← 护栏系统                       │
│  deerflow/uploads/        ← 上传管理                       │
│  deerflow/tracing/        ← 可观测性                       │
│  deerflow/reflection/     ← 动态导入                       │
│  deerflow/utils/          ← 工具函数                       │
└───────────────────────────────────────────────────────────┘
```

### 依赖方向 (严格单向)
```
表示层 → 服务层 → 领域层 → 基础设施层
                              ↑
         deerflow (Harness) ─┘
```

**关键约束**: `packages/harness/deerflow/` **永远不** import `app.*`  
强制执行: `tests/test_harness_boundary.py` (CI 中运行)

### 判断依据
1. **明确的包边界**: Harness (`deerflow.*`) vs App (`app.*`) 两个命名空间
2. **单向依赖**: App 可以 import Harness，反之禁止
3. **可独立测试**: Harness 的测试不依赖 App 代码
4. **发布能力**: Harness 被声明为 uv workspace member (`deerflow-harness`)，可独立发布

---

## 2. 插件化架构 (Plugin Architecture)

### 可热插拔组件
| 插件类型 | 注册机制 | 运行时更新 |
|----------|----------|-----------|
| **工具 (Tools)** | `config.yaml` `tools[]` + `get_available_tools()` | MCP 工具通过 mtime 缓存失效 |
| **技能 (Skills)** | `skills/{public,custom}/` 目录扫描 | `POST /api/skills/install` 安装 ZIP |
| **MCP 服务器** | `extensions_config.json` `mcpServers` | `PUT /api/mcp/config` 热更新 |
| **IM 渠道** | `config.yaml` `channels` 配置 | `POST /api/channels/{name}/restart` |
| **Guardrails** | `config.yaml` `guardrails.provider` class 路径 | 配置热重载 |
| **模型 (Models)** | `config.yaml` `models[]` `use` class 路径 | 配置热重载 |
| **子 Agent** | `config.yaml` `custom_agents[]` | 配置热重载 |

### 判断依据
1. **反射式解析**: `resolve_class()` / `resolve_variable()` 从字符串路径动态导入
2. **配置驱动**: 几乎所有扩展通过 YAML/JSON 配置声明
3. **运行时热更新**: `get_app_config()` 检测 mtime 变化自动重载
4. **MCP 标准**: 遵循 Model Context Protocol 实现多服务器动态接入

---

## 3. 中间件链模式 (Middleware Chain)

```
请求 ──→ [1] ThreadData    创建线程目录
         [2] Uploads       注入新上传文件
         [3] Sandbox       获取沙箱环境
         [4] DanglingTool  修复悬空工具调用
         [5] LLMError      LLM 调用重试/回退
         [6] Guardrail     工具调用授权检查
         [7] SandboxAudit  沙箱操作安全审计
         [8] ToolError     工具异常→错误消息
         [9] Summarization 上下文压缩 (可选)
        [10] TodoList      任务跟踪 (可选)
        [11] TokenUsage    Token 统计 (可选)
        [12] Title         自动生成标题
        [13] Memory        记忆队列入队
        [14] ViewImage     图片注入 (可选)
        [15] DeferredFilter隐藏延迟工具
        [16] SubagentLimit 截断超额子Agent调用
        [17] LoopDetection 检测工具调用循环
        [18] Clarification 澄清请求拦截 (必须最后)
         ──→ LLM 模型调用
```

### 判断依据
1. **固定顺序组装**: `_build_middlewares()` 按 append 顺序严格组装
2. **条件启用**: 部分中间件通过配置开关 (plan_mode/token_tracking/vision/subagents)
3. **共享中间接口**: 所有中间件遵循 LangChain `BaseMiddleware` 协议

---

## 4. 策略模式 (Strategy Pattern)

### 可切换实现
| 策略接口 | 可选实现 | 配置位置 |
|----------|----------|----------|
| **SandboxProvider** | LocalSandboxProvider / AioSandboxProvider (Docker) | `config.yaml` `sandbox.use` |
| **Checkpointer** | Memory / SQLite / PostgreSQL | `config.yaml` `checkpointer` |
| **StreamBridge** | Memory / Redis | `config.yaml` `stream_bridge` |
| **Store** | Memory / SQLite / PostgreSQL | 跟随 checkpointer 配置 |
| **GuardrailProvider** | AllowlistProvider / OAP 外部提供商 / 自定义 | `config.yaml` `guardrails.provider` |
| **Model Provider** | OpenAI / Anthropic / vLLM / MindIE / 补丁提供商 | `config.yaml` `models[].use` |

### 判断依据
1. **抽象基类/协议**: `Sandbox`, `SandboxProvider`, `GuardrailProvider` (Protocol)
2. **运行时选择**: 配置文件中声明 class 路径，`resolve_class()` 动态实例化
3. **统一接口**: 所有策略实现相同的方法签名

---

## 5. 门面模式 (Facade Pattern)

```
┌──────────────────────────────────────────────────────┐
│                  DeerFlowClient                       │
│  (~1200 行，嵌入式统一入口)                            │
│                                                      │
│  chat(message, thread_id)      ← 同步对话             │
│  stream(message, thread_id)    ← 流式事件             │
│  list_models()                 ← 模型列表             │
│  get_mcp_config()              ← MCP 配置             │
│  update_mcp_config(servers)    ← 更新 MCP             │
│  list_skills()                 ← 技能列表             │
│  get_memory()                  ← 获取记忆             │
│  reload_memory()               ← 重载记忆             │
│  upload_files(thread_id, files)← 上传文件             │
│  get_artifact(thread_id, path) ← 获取制品             │
│  reset_agent()                 ← 重置 Agent           │
└──────────────────┬───────────────────────────────────┘
                   │
                   ├──→ 内部复用 deerflow.* 模块
                   ├──→ 与 LangGraph Server 共享同一配置
                   └──→ 返回值与 Gateway API Pydantic 模型对齐
```

### 判断依据
1. **统一入口**: 一个类封装所有 Agent 能力
2. **隐藏复杂性**: 不暴露 FastAPI/Agent 内部细节
3. **返回值对齐**: 与 Gateway API 响应模型一致，消费者代码可无缝切换

---

## 6. 工厂模式 (Factory Pattern)

| 工厂函数 | 产出 | 位置 |
|----------|------|------|
| `create_chat_model(name, thinking_enabled)` | LLM 实例 | `models/factory.py` |
| `make_lead_agent(config)` | LangGraph Agent | `agents/lead_agent/agent.py` |
| `create_deerflow_agent(...)` | 纯参数 Agent | `agents/factory.py` |
| `get_checkpointer()` / `make_checkpointer()` | 检查点实例 | `agents/checkpointer/` |
| `get_sandbox_provider()` | 沙箱提供者 | `sandbox/sandbox_provider.py` |
| `build_tracing_callbacks()` | LangChain 回调 | `tracing/factory.py` |
| `build_lead_runtime_middlewares()` | 中间件列表 | `middlewares/tool_error_handling_middleware.py` |
| `get_cached_mcp_tools()` | MCP 工具 | `mcp/cache.py` |

---

## 7. 观察者模式 (Observer Pattern)

### StreamBridge 事件总线
```
Agent Worker ──→ StreamBridge.publish(event)
                       │
              ┌────────┼────────┐
              │        │        │
         SSE Endpoint  │    其他订阅者
              │        │
         前端浏览器     │
```

### MessageBus (IM 渠道)
```
IM 平台 ──→ Channel ──→ MessageBus.publish_inbound(InboundMessage)
                              │
                         ChannelManager
                              │
                    ┌─────────┼─────────┐
                    │                   │
              LangGraph SDK      本地命令处理
              (创建/运行线程)     (/new /status 等)
                    │
              MessageBus.publish_outbound(OutboundMessage)
                    │
               Channel callbacks ──→ IM 平台回复
```

### 判断依据
1. **发布/订阅**: `MessageBus` 异步 Pub/Sub 枢纽
2. **事件驱动**: `StreamBridge` 解耦 Agent Worker 与 SSE 端点
3. **回调注册**: IM 渠道通过回调接收 outbound 消息

---

## 架构模式总结

| 模式 | 存在性 | 核心体现 |
|------|--------|----------|
| **分层架构** | ✓ 强 | Harness/App 严格分层，依赖单向 |
| **插件化** | ✓ 强 | 工具/技能/MCP/模型/渠道均可热插拔 |
| **中间件链** | ✓ 强 | 18 个中间件固定顺序管道 |
| **策略模式** | ✓ 强 | 沙箱/检查点/流式后端/模型均可切换 |
| **门面模式** | ✓ 强 | DeerFlowClient 统一编程接口 |
| **工厂模式** | ✓ 强 | 8 个以上工厂函数 |
| **观察者模式** | ✓ 强 | StreamBridge + MessageBus |
| **单体 MVC** | ✗ | 非 Web MVC，是 Agent 状态机 |
| **DDD 分层** | 部分 | 有领域层概念，但非严格 DDD |
| **微服务** | ✗ | 单进程内多组件，非分布式服务 |
| **Serverless** | ✗ | 自有常驻进程 |
