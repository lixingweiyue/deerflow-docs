# DeerFlow Backend — 架构图

## 1. 系统架构总览

```mermaid
graph TB
    subgraph 用户层
        Web[Web 浏览器<br/>Next.js :3000]
        Feishu[飞书<br/>lark-oapi WS]
        Slack[Slack<br/>Socket Mode]
        Telegram[Telegram<br/>Long Polling]
        WeChat[微信<br/>iLink WS]
        WeCom[企业微信<br/>WebSocket]
        Discord[Discord<br/>Bot Gateway]
    end

    subgraph 网关层
        Nginx[Nginx 反向代理<br/>:2026]
    end

    subgraph 服务层
        LG[LangGraph Server<br/>:2024]
        GW[Gateway API<br/>FastAPI :8001]
    end

    subgraph Harness 框架层
        Agents[Agent 编排<br/>18 中间件链]
        Tools[工具系统<br/>23 个工具]
        Subagents[子 Agent 委派<br/>双线程池]
        Sandbox[沙箱执行<br/>本地/Docker]
        Memory[记忆系统<br/>持久化]
        MCP[MCP 集成<br/>多服务器]
        Skills[技能系统<br/>热插拔]
        Models[模型工厂<br/>多提供商]
        Guardrails[护栏系统<br/>授权检查]
    end

    subgraph 基础设施层
        SQLite[(SQLite)]
        PG[(PostgreSQL)]
        Redis[(Redis)]
        Docker[(Docker 容器)]
    end

    Web --> Nginx
    Feishu --> GW
    Slack --> GW
    Telegram --> GW
    WeChat --> GW
    WeCom --> GW
    Discord --> GW

    Nginx -->|/api/langgraph/*| LG
    Nginx -->|/api/*| GW
    Nginx -->|/| Web

    GW --> Agents
    LG --> Agents

    Agents --> Tools
    Agents --> Subagents
    Agents --> Memory
    Agents --> Guardrails

    Tools --> Sandbox
    Tools --> MCP
    Tools --> Skills

    Sandbox --> Docker
    Agents --> Models

    Models --> SQLite
    Agents --> Redis
    LG --> PG
```

---

## 2. 中间件链数据流

```mermaid
graph LR
    A[用户输入] --> B[ThreadData<br/>创建线程目录]
    B --> C[Uploads<br/>注入上传文件]
    C --> D[Sandbox<br/>获取沙箱环境]
    D --> E[DanglingTool<br/>修复悬空调用]
    E --> F[LLMError<br/>重试/回退]
    F --> G[Guardrail<br/>授权检查]
    G --> H[SandboxAudit<br/>安全审计]
    H --> I[ToolError<br/>异常转消息]
    I --> J[Summarization<br/>上下文压缩]
    J --> K[TodoList<br/>任务跟踪]
    K --> L[TokenUsage<br/>统计]
    L --> M[Title<br/>生成标题]
    M --> N[Memory<br/>队列入队]
    N --> O[ViewImage<br/>图片注入]
    O --> P[DeferredFilter<br/>隐藏延迟工具]
    P --> Q[SubagentLimit<br/>截断超额调用]
    Q --> R[LoopDetection<br/>循环检测]
    R --> S[Clarification<br/>澄清拦截]
    S --> T[LLM 模型调用]
    T --> U[工具执行]
    U --> V[响应返回]
```

---

## 3. Harness ↔ App 依赖关系

```mermaid
graph TB
    subgraph AppLayer["App 层 (app.*)"]
        Routers["Gateway Routers<br/>13 模块 / 63 端点"]
        Channels["IM Channels<br/>6 个适配器"]
        Services["Services<br/>业务逻辑层"]
    end

    subgraph HarnessLayer["Harness 层 (deerflow.*)"]
        Config["Config<br/>22 配置模型"]
        Agents["Agents<br/>Agent 编排"]
        Runtime["Runtime<br/>RunManager/StreamBridge"]
        Sandbox["Sandbox<br/>沙箱系统"]
        Models["Models<br/>模型工厂"]
        Tools["Tools<br/>工具系统"]
        MCP["MCP<br/>协议集成"]
    end

    Routers -. "import deerflow.*" .-> Agents
    Routers -. "import deerflow.*" .-> Config
    Routers -. "import deerflow.*" .-> Runtime
    Channels -. "import deerflow.*" .-> Config
    Services -. "import deerflow.*" .-> Runtime
    Services -. "import deerflow.*" .-> Agents

    Agents --> Config
    Agents --> Models
    Agents --> Tools
    Agents --> Sandbox
    Agents --> MCP

    classDef forbidden stroke:#f44,stroke-dasharray: 5 5

```

> **约束**: Harness 层永远不 import App 层代码，由 `test_harness_boundary.py` 在 CI 中强制执行。

---

## 4. IM 渠道消息流

```mermaid
sequenceDiagram
    participant U as 用户
    participant C as IM Channel
    participant MB as MessageBus
    participant CM as ChannelManager
    participant LG as LangGraph SDK
    participant SB as StreamBridge

    U->>C: 发送消息
    C->>MB: publish_inbound()
    MB->>CM: 消费队列
    CM->>CM: 查找/创建 thread_id
    CM->>LG: runs.stream() 或 runs.wait()
    LG-->>LG: Agent 处理 (中间件链)
    LG-->>CM: 流式响应 / 最终结果
    CM->>MB: publish_outbound()
    MB->>C: 回调发送
    C-->>U: 回复消息
```

---

## 5. 子 Agent 执行流程

```mermaid
graph TB
    A[主 Agent 调用 task 工具] --> B{SubagentLimit<br/>检查并发数}
    B -->|<=3| C[SubagentExecutor<br/>双线程池调度]
    B -->|>3| D[截断多余调用<br/>返回错误]
    C --> E[scheduler_pool<br/>3 workers]
    E --> F[execution_pool<br/>3 workers]
    F --> G[后台 Agent 执行<br/>graph.astream]
    G --> H[事件通过 StreamBridge<br/>发布]
    H --> I[SSE 端点接收]
    I --> J[前端实时更新]
    G -->|超时 15min| K[task_timed_out]
    G -->|异常| L[task_failed]
    G -->|成功| M[task_completed]
```

---

## 6. 记忆系统工作流

```mermaid
graph LR
    A[用户对话] --> B[MemoryMiddleware<br/>过滤用户+AI消息]
    B --> C[MemoryUpdateQueue<br/>防抖队列 30s]
    C --> D[后台线程]
    D --> E[LLM 事实提取<br/>MemoryUpdater]
    E --> F[原子写入<br/>temp + rename]
    F --> G[memory.json<br/>持久化]
    G --> H[下次对话注入<br/>Top 15 facts]

    I[Summarization<br/>上下文压缩] -. 触发前 .-> J[memory_flush_hook<br/>提取对话到队列]
    J --> C
```

---

## 7. MCP 工具加载流程

```mermaid
graph TB
    A[extensions_config.json<br/>变更] --> B{mtime 检测}
    B -->|变化| C[reset_mcp_tools_cache]
    B -->|未变| D[返回缓存]
    C --> E[MultiServerMCPClient<br/>连接所有服务器]
    E --> F{传输类型}
    F -->|stdio| G[启动子进程]
    F -->|SSE| H[HTTP SSE 连接]
    F -->|HTTP| I[HTTP + OAuth]
    I --> J{OAuth 需要?}
    J -->|是| K[OAuthTokenManager<br/>获取/刷新 token]
    J -->|否| L[直接连接]
    G --> M[加载工具定义]
    H --> M
    K --> M
    L --> M
    M --> N[缓存工具<br/>供 Agent 使用]
```

---

## 8. 沙箱虚拟路径映射

```mermaid
graph LR
    A[Agent 看到的路径] --> B[路径翻译层]
    B --> C[实际物理路径]

    A1["/mnt/user-data/workspace/"] --> B
    A2["/mnt/user-data/uploads/"] --> B
    A3["/mnt/user-data/outputs/"] --> B
    A4["/mnt/skills/"] --> B
    A5["/mnt/acp-workspace/"] --> B

    B --> C1["backend/.deer-flow/threads/{id}/user-data/workspace/"]
    B --> C2["backend/.deer-flow/threads/{id}/user-data/uploads/"]
    B --> C3["backend/.deer-flow/threads/{id}/user-data/outputs/"]
    B --> C4["项目根目录/skills/"]
    B --> C5["{base}/threads/{id}/acp-workspace/"]

    B -. "Docker 模式" .-> C6["容器内 /mnt/user-data/..."]
```

---

## 9. 配置热重载机制

```mermaid
graph TB
    A[config.yaml<br/>文件写入] --> B[文件 mtime 变化]
    B --> C[get_app_config]
    C --> D{缓存 mtime<br/>vs 文件 mtime}
    D -->|相同| E[返回缓存配置]
    D -->|文件更新| F[重新解析 YAML]
    F --> G[更新缓存 mtime]
    G --> H[返回新配置]
    H --> I[Agent 下次调用<br/>生效新配置]

    J[extensions_config.json<br/>变更] --> K[MCP cache mtime 检测]
    K --> L[重置 MCP 工具缓存]
    L --> M[下次工具加载<br/>使用新配置]
```

---

## 10. Gateway 模式 vs 标准模式

```mermaid
graph TB
    subgraph 标准模式 make dev
        S1[Nginx :2026] --> S2[LangGraph Server :2024]
        S1 --> S3[Gateway API :8001]
        S1 --> S4[Frontend :3000]
        S3 -. HTTP .-> S2
    end

    subgraph Gateway 模式 make dev-pro
        G1[Nginx :2026] --> G2[Gateway API :8001<br/>内嵌 Agent 运行时]
        G1 --> G3[Frontend :3000]
        G2 -. RunManager .-> G4[后台 Agent Worker]
        G4 -. StreamBridge .-> G2
    end

    style S2 fill:#bbf
    style G4 fill:#bfb
```

| 对比项 | 标准模式 | Gateway 模式 |
|--------|----------|-------------|
| 进程数 | 4 | 3 |
| LangGraph Server | 独立进程 | 无 |
| Agent 运行时 | 外部 | 嵌入 Gateway |
| 通信方式 | HTTP (langgraph-sdk) | 内存 (RunManager + StreamBridge) |
| 延迟 | 较高 (网络往返) | 较低 (内存通信) |
| 稳定性 | 高 (进程隔离) | 中 (共享进程) |
| 状态 | 生产就绪 | 实验性 |
