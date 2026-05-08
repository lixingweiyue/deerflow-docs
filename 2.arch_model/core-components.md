# DeerFlow Backend — 核心技术组件拆解

## 1. 配置系统 — AppConfig

### 选型原因
- **YAML 格式**: 支持注释、多行字符串、复杂嵌套结构，适合 AI Agent 场景下的 prompt 模板配置
- **Pydantic v2**: 运行时数据验证、类型提示、`extra="allow"` 支持动态扩展字段
- **mtime 热重载**: 无需重启进程即可生效新配置，符合 Agent 系统需要动态调整模型/工具的诉求

### 核心实现

```
deerflow/config/app_config.py
├── AppConfig (Pydantic BaseModel)        # 中央配置模型
│   ├── models: list[ModelConfig]         # LLM 提供商配置列表
│   ├── sandbox: SandboxConfig            # 沙箱提供者配置
│   ├── memory: MemoryConfig              # 记忆系统配置
│   ├── subagents: SubagentsAppConfig     # 子 Agent 配置
│   ├── guardrails: GuardrailsConfig      # 护栏配置
│   ├── checkpointer: CheckpointerConfig  # 检查点后端配置
│   ├── stream_bridge: StreamBridgeConfig # 流式后端配置
│   └── ... (共 22 个子配置字段)
│
├── resolve_config_path()                 # 四级优先级路径解析
│   1. config_path 参数
│   2. DEER_FLOW_CONFIG_PATH 环境变量
│   3. backend/config.yaml
│   4. 项目根目录/config.yaml (推荐)
│
├── resolve_env_variables()               # $VAR 环境变量递归解析
│   例如: api_key: $OPENAI_API_KEY → 运行时替换
│
├── get_app_config()                      # 缓存单例 + mtime 热重载
│   ├── _app_config (全局缓存)
│   ├── _app_config_mtime (文件 mtime)
│   ├── _current_app_config (ContextVar 运行时覆盖)
│   └── _current_app_config_stack (ContextVar 栈)
│
└── _check_config_version()               # 版本兼容性检查
    对比 config.yaml vs config.example.yaml 的 config_version
```

**@see** `deerflow/config/app_config.py:48-397`

### 热重载作用链路

```
用户编辑 config.yaml
    ↓
文件系统更新 mtime
    ↓
下次调用 get_app_config()
    ↓
比较 _app_config_mtime vs file.stat().st_mtime
    ↓  (不相等)
AppConfig.from_file() — 重新解析 YAML
    ↓
更新 _app_config + _app_config_mtime
    ↓
下次 Agent 创建时使用新配置 (make_lead_agent 每次调用时 get_app_config)
```

**关键设计**: Agent 不是预创建的，而是每次请求时通过 `make_lead_agent()` 动态构建，因此配置热重载自然生效。

---

## 2. 运行时引擎 — RunManager + StreamBridge

### 选型原因
- **无数据库依赖**: in-memory 设计避免外部组件依赖，降低部署复杂度
- **asyncio 原生**: 与 FastAPI/ASGI 生态天然契合
- **策略模式**: StreamBridge 支持 Memory/Redis 后端切换，满足不同规模部署需求

### RunManager — 运行注册表

**@see** `deerflow/runtime/runs/manager.py:40-209`

```python
class RunManager:
    _runs: dict[str, RunRecord]    # run_id → RunRecord
    _lock: asyncio.Lock             # 并发保护

    async def create_or_reject(self, thread_id, ..., multitask_strategy):
        """原子检查 + 创建，防 TOCTOU 竞争"""
        async with self._lock:
            inflight = [r for r in self._runs.values()
                        if r.thread_id == thread_id
                        and r.status in (pending, running)]

            if strategy == "reject" and inflight:
                raise ConflictError(...)  # 拒绝并发运行

            if strategy in ("interrupt", "rollback") and inflight:
                for r in inflight:
                    r.abort_event.set()    # 信号中断
                    r.task.cancel()         # 取消 Task
                    r.status = interrupted

            # 创建新 run
            record = RunRecord(...)
            self._runs[run_id] = record
```

**多任务策略**:
| 策略 | 行为 | 使用场景 |
|------|------|----------|
| `reject` | 有进行中 run 时抛 ConflictError | 默认，防止资源竞争 |
| `interrupt` | 取消进行中的 run，创建新 run | 用户发送新消息 |
| `rollback` | 取消 + 回滚 checkpoint，创建新 run | 用户要求撤销上次运行 |

### StreamBridge — 事件桥

**@see** `deerflow/runtime/stream_bridge/memory.py:25-133`

```python
class MemoryStreamBridge(StreamBridge):
    _streams: dict[str, _RunStream]    # run_id → 事件流
    _counters: dict[str, int]           # run_id → 序列号
    _maxsize: int = 256                 # 每 run 最多保留 256 事件

    async def publish(self, run_id, event, data):
        stream = self._get_or_create_stream(run_id)
        entry = StreamEvent(id=f"{ts}-{seq}", event=event, data=data)
        async with stream.condition:
            stream.events.append(entry)
            if len(stream.events) > self._maxsize:
                overflow = len(stream.events) - self._maxsize
                del stream.events[:overflow]
                stream.start_offset += overflow
            stream.condition.notify_all()  # 唤醒所有订阅者

    async def subscribe(self, run_id, *, last_event_id=None, heartbeat_interval=15.0):
        """SSE 端点调用此方法消费事件"""
        while True:
            async with stream.condition:
                # 从 last_event_id 定位起始偏移
                next_offset = self._resolve_start_offset(stream, last_event_id)

                local_index = next_offset - stream.start_offset
                if 0 <= local_index < len(stream.events):
                    entry = stream.events[local_index]  # 有新事件
                    next_offset += 1
                elif stream.ended:
                    entry = END_SENTINEL                  # 流结束
                else:
                    await asyncio.wait_for(
                        stream.condition.wait(),
                        timeout=heartbeat_interval
                    )
                    entry = HEARTBEAT_SENTINEL           # 心跳
```

**核心机制**: `asyncio.Condition` 实现生产者-消费者模式，publish 时 notify_all 唤醒 subscribe 协程。

---

## 3. 沙箱系统 — SandboxProvider

### 选型原因
- **双模式**: LocalSandboxProvider (开发/可信环境) + AioSandboxProvider (生产/隔离环境)
- **虚拟路径**: Agent 使用统一虚拟路径 (`/mnt/user-data/*`)，底层自动翻译为物理路径
- **策略模式**: `SandboxProvider` 抽象接口支持运行时切换

### LocalSandboxProvider — 单例模式

**@see** `deerflow/sandbox/local/local_sandbox_provider.py:13-121`

```python
class LocalSandboxProvider(SandboxProvider):
    uses_thread_data_mounts = True

    def acquire(self, thread_id=None) -> str:
        global _singleton
        if _singleton is None:
            _singleton = LocalSandbox("local", path_mappings=self._path_mappings)
        return _singleton.id  # 返回 "local"
```

**路径映射机制**:

```python
# @see deerflow/sandbox/local/local_sandbox_provider.py:23-100
def _setup_path_mappings(self) -> list[PathMapping]:
    mappings = [
        # Skills 目录 — 只读挂载
        PathMapping(
            container_path="/mnt/skills",
            local_path=str(config.skills.get_skills_path()),
            read_only=True
        ),
    ]

    # 自定义挂载 (来自 config.yaml sandbox.mounts)
    for mount in config.sandbox.mounts:
        if mount.container_path 冲突保留前缀:  # /mnt/user-data, /mnt/skills, /mnt/acp-workspace
            continue  # 拒绝冲突
        mappings.append(PathMapping(...))
```

### 虚拟路径翻译

**@see** `deerflow/config/paths.py`

```
Agent 看到的路径                          物理路径
─────────────────────                    ─────────────────────────────────
/mnt/user-data/workspace/           →   backend/.deer-flow/threads/{id}/user-data/workspace/
/mnt/user-data/uploads/             →   backend/.deer-flow/threads/{id}/user-data/uploads/
/mnt/user-data/outputs/             →   backend/.deer-flow/threads/{id}/user-data/outputs/
/mnt/skills/                        →   项目根目录/skills/
/mnt/acp-workspace/                 →   {base}/threads/{id}/acp-workspace/
```

翻译由 `replace_virtual_path()` / `replace_virtual_paths_in_command()` 在 bash 命令执行前完成。

### Docker 沙箱 — AioSandboxProvider

**@see** `deerflow/community/aio_sandbox/`

- 基于 Docker SDK 的异步沙箱提供者
- 每个线程获取独立容器
- 虚拟路径通过 Docker Volume 挂载
- 应用关闭时统一清理所有容器

---

## 4. 模型工厂 — create_chat_model

### 选型原因
- **反射式实例化**: 通过 `resolve_class()` 从配置中的 class 路径动态导入，支持任意 LLM 提供商
- **Thinking 模式统一**: 不同模型的 thinking 开关通过 `when_thinking_enabled` 配置层统一
- **Tracing 集成**: 自动附加 LangSmith/Langfuse 回调

### 核心实现

**@see** `deerflow/models/factory.py`

```python
def create_chat_model(name=None, thinking_enabled=False, reasoning_effort=None):
    """反射式 LLM 实例化"""
    app_config = get_app_config()

    # 1. 解析模型配置
    model_config = app_config.get_model_config(name) if name else app_config.models[0]

    # 2. 通过反射导入提供商类
    provider_cls = resolve_class(model_config.use)
    # model_config.use 示例:
    #   "langchain_openai:ChatOpenAI"
    #   "langchain_anthropic:ChatAnthropic"
    #   "deerflow.models.vllm_provider:VllmChatModel"

    # 3. 合并 kwargs
    kwargs = {**model_config.kwargs}

    # 4. Thinking 模式处理
    if thinking_enabled:
        kwargs.update(model_config.when_thinking_enabled.extra_kwargs)

    # 5. 实例化
    model = provider_cls(**kwargs)

    # 6. 附加 tracing 回调
    callbacks = build_tracing_callbacks()
    if callbacks:
        model.callbacks = callbacks

    return model
```

### 提供商适配矩阵

| 提供商 | class 路径 | 特色适配 | 文件 |
|--------|-----------|----------|------|
| OpenAI | `langchain_openai:ChatOpenAI` | 标准支持 | 外部 |
| Anthropic | `langchain_anthropic:ChatAnthropic` | OAuth (sk-ant-oat)、Prompt Caching、Claude Code 凭证 | `models/claude_provider.py` |
| vLLM | `deerflow.models.vllm_provider:VllmChatModel` | reasoning 字段保留、vLLM 0.19.0 兼容 | `models/vllm_provider.py` |
| MindIE | `deerflow.models.mindie_provider:ChatMindIE` | 消息扁平化、XML 工具转换 | `models/mindie_provider.py` |
| Gemini | `PatchedChatOpenAI` | thought_signature 保留 | `models/patched_openai.py` |
| DeepSeek | `PatchedChatDeepSeek` | reasoning_content 保留 | `models/patched_deepseek.py` |
| MiniMax | `PatchedChatMiniMax` | reasoning_split 映射 | `models/patched_minimax.py` |
| OpenAI Codex | `OpenAICodexProvider` | Codex CLI OAuth、Responses API | `models/openai_codex_provider.py` |

---

## 5. MCP 集成 — langchain-mcp-adapters

### 选型原因
- **标准协议**: MCP (Model Context Protocol) 是 Anthropic 提出的开放标准
- **多服务器管理**: `MultiServerMCPClient` 统一管理多个 MCP 服务器
- **传输灵活**: 支持 stdio、SSE、HTTP 三种传输方式
- **OAuth 支持**: HTTP/SSE 传输支持 OAuth 2.0 令牌流

### 核心实现

**@see** `deerflow/mcp/cache.py`, `deerflow/mcp/oauth.py`

```
MCP 工具加载流程:
  1. extensions_config.json 变更
  2. get_cached_mcp_tools() 检测 mtime 变化
  3. mtime 不同 → 返回缓存
  4. mtime 变化 → reset_mcp_tools_cache()
  5. initialize_mcp_tools()
     ├── MultiServerMCPClient (langchain-mcp-adapters)
     │   ├── stdio 传输 → 启动子进程
     │   ├── SSE 传输 → HTTP SSE 连接
     │   └── HTTP 传输 → HTTP + OAuth
     └── 加载工具定义 → 缓存
```

### OAuth 令牌管理

**@see** `deerflow/mcp/oauth.py`

```python
class OAuthTokenManager:
    """OAuth 2.0 令牌管理"""
    # 支持的 grant_type:
    #   - client_credentials (客户端凭证流)
    #   - refresh_token (刷新令牌流)
    # 特性:
    #   - 自动令牌刷新 (skew-aware, 提前刷新避免过期)
    #   - Authorization header 自动注入
    #   - 内存缓存 (进程级)
```

---

## 6. 检查点系统 — Checkpointer

### 选型原因
- **LangGraph 原生**: Checkpointer 是 LangGraph 框架的核心组件
- **多后端**: Memory/SQLite/PostgreSQL，覆盖开发到生产全场景
- **同步 + 异步双工厂**: 分别适配 CLI 场景和 ASGI 场景

### 实现架构

**@see** `deerflow/agents/checkpointer/provider.py`, `deerflow/agents/checkpointer/async_provider.py`

```
Checkpointer 后端:
├── Memory (InMemoryCheckpointer)
│   └── 用途: 开发/测试
├── SQLite (SqliteSaver)
│   ├── 依赖: langgraph-checkpoint-sqlite
│   ├── 连接串: resolve_sqlite_conn_str() — 自动解析文件路径
│   └── 用途: 单机持久化
└── PostgreSQL (PostgresSaver)
    ├── 依赖: langgraph-checkpoint-postgres + psycopg
    ├── 连接串: config.checkpointer.connection_string
    └── 用途: 生产分布式

工厂模式:
├── sync: get_checkpointer() — CLI 场景单例
├── async: make_checkpointer() — ASGI 场景 context manager
└── 两者镜像同一配置 (checkpointer 与 store 使用相同后端)
```

**Gateway 生命周期管理** (`@see app/gateway/deps.py:19-36`):

```python
@asynccontextmanager
async def langgraph_runtime(app: FastAPI):
    async with AsyncExitStack() as stack:
        app.state.stream_bridge = await stack.enter_async_context(make_stream_bridge())
        app.state.checkpointer = await stack.enter_async_context(make_checkpointer())
        app.state.Store = await stack.enter_async_context(make_store())
        app.state.run_manager = RunManager()
        yield
    # 退出时自动清理所有 context manager 资源
```

---

## 7. 记忆系统 — MemoryMiddleware + MemoryUpdateQueue

### 选型原因
- **防抖批处理**: 避免每次对话都触发 LLM 提取，降低 API 成本
- **原子写入**: temp file + rename 保证数据一致性
- **异步队列**: 不阻塞 Agent 主循环，后台线程处理

### 核心实现

**@see** `deerflow/agents/memory/queue.py`, `deerflow/agents/memory/updater.py`

```
记忆系统工作流:

用户对话
  ↓
MemoryMiddleware.after_model()
  - 过滤: 仅保留用户输入 + 最终 AI 响应
  - 队列入队 (MemoryUpdateQueue)
  ↓
MemoryUpdateQueue (debounce 30s)
  - per-thread 去重
  - 空闲 30s 后触发批处理
  ↓
后台线程 (ThreadPoolExecutor)
  ↓
MemoryUpdater.process()
  - LLM 调用: 提取事实/偏好/上下文
  - 事实去重: 修剪前后空白后比较
  - 原子写入: temp file + os.rename()
  ↓
memory.json (JSON 文件持久化)
  - UserContext: workContext, personalContext, topOfMind
  - History: recentMonths, earlierContext, longTermBackground
  - Facts: id, content, category, confidence (0-1), createdAt, source

下次对话:
  - MemoryMiddleware.before_model()
  - 注入 Top 15 facts + context 到 <memory> 标签
```

---

## 8. 日志监控系统

### 选型原因
- **Python logging**: 标准库，零依赖
- **LangSmith/Langfuse**: 行业标准的 LLM 可观测性平台
- **回调集成**: 通过 LangChain callback 机制无缝注入

### 日志配置

**@see** `app/gateway/app.py:27-34`

```python
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s - %(name)s - %(levelname)s - %(message)s",
    datefmt="%Y-%m-%d %H:%M:%S",
)
```

### Tracing 集成

**@see** `deerflow/tracing/factory.py`

```python
def build_tracing_callbacks():
    callbacks = []
    config = get_app_config()

    # LangSmith
    if config.tracing.langsmith.enabled:
        from langsmith import LangChainTracer
        callbacks.append(LangChainTracer(...))

    # Langfuse
    if config.tracing.langfuse.enabled:
        from langfuse.callback import LangfuseCallbackHandler
        callbacks.append(LangfuseCallbackHandler(...))

    return callbacks
```

### 作用链路

```
create_chat_model() ──→ model.callbacks = build_tracing_callbacks()
                                               ↓
                                每次 LLM 调用自动发送 tracing 事件
                                               ↓
                          ┌────────────────────┼────────────────────┐
                          ↓                    ↓                    ↓
                   LangSmith UI          Langfuse UI         本地日志
```
