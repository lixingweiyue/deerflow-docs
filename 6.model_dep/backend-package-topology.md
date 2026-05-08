# 后端包依赖拓扑

```mermaid
---
title: 后端包分层依赖拓扑
---
%% 后端是一个 uv 工作区，包含两个包：app（网关+渠道）和 deerflow-harness（核心引擎）
%% 边界测试 test_harness_boundary.py 强制执行：harness 不得导入 app.*

graph TB
    %% ===== 样式 =====
    classDef gateway fill:#7b1fa2,stroke:#4a148c,stroke-width:2px,color:#fff
    classDef channel fill:#e65100,stroke:#bf360c,stroke-width:2px,color:#fff
    classDef harness fill:#1a73e8,stroke:#0d47a1,stroke-width:2px,color:#fff
    classDef config fill:#0097a7,stroke:#006064,stroke-width:2px,color:#fff
    classDef thirdparty fill:#424242,stroke:#212121,stroke-width:2px,color:#fff,stroke-dasharray:4 4
    classDef external fill:#2e7d32,stroke:#1b5e20,stroke-width:2px,color:#fff
    classDef boundary fill:#c62828,stroke:#b71c1c,stroke-width:3px,color:#fff

    subgraph ExternalSystems["外部系统与协议"]
        HTTPClient["httpx · aiohttp"]:::external
        LangGraphSDK["langgraph-sdk<br/>HTTP API 客户端"]:::external
    end

    subgraph AppLayer["应用层 (app.*) — 网关 API + IM 渠道"]
        direction TB

        Gateway["app.gateway<br/>FastAPI 应用"]:::gateway
        GatewayConfig["app.gateway.config<br/>GatewayConfig（主机/端口/CORS）"]:::gateway
        GatewayDeps["app.gateway.deps<br/>StreamBridge · RunManager<br/>Checkpointer · Store 单例"]:::gateway
        GatewayServices["app.gateway.services<br/>start_run · sse_consumer<br/>resolve_agent_factory"]:::gateway

        subgraph Routers["app.gateway.routers（13 个模块）"]
            TR["threads"]:::gateway
            RR["thread_runs"]:::gateway
            UR["uploads"]:::gateway
            SR["skills"]:::gateway
            MR["memory"]:::gateway
            ModR["models"]:::gateway
            MCPR["mcp"]:::gateway
            AR["agents"]:::gateway
            CR["channels"]:::gateway
            SuggR["suggestions"]:::gateway
            ArtR["artifacts"]:::gateway
            RunsR["runs"]:::gateway
            AcR["assistants_compat"]:::gateway
        end

        subgraph Channels["IM 渠道系统"]
            CM["app.channels.manager<br/>MessageBus 调度器"]:::channel
            CS["app.channels.service<br/>生命周期管理器"]:::channel
            CStore["app.channels.store<br/>ThreadID ↔ ChatID 映射"]:::channel
            PubSub["app.channels.message_bus<br/>入站/出站消息"]:::channel
            Feishu["FeishuChannel<br/>WebSocket · 流式"]:::channel
            Slack["SlackChannel<br/>Socket 模式"]:::channel
            Telegram["TelegramChannel<br/>长轮询"]:::channel
            WeCom["WeComChannel<br/>WebSocket · 流式"]:::channel
            Discord["DiscordChannel<br/>Gateway API"]:::channel
            WeChat["WechatChannel<br/>iLink 长轮询"]:::channel
        end
    end

    subgraph HarnessLayer["引擎层 (deerflow.*) — 核心 Agent 引擎"]
        direction TB

        HarnessBoundary["⚠ test_harness_boundary.py<br/>HARNESS 不得导入 app.*"]:::boundary

        subgraph Config["配置子系统"]
            AppConfig["config.app_config<br/>缓存单例 · mtime 热重载<br/>Pydantic 模型 · 环境变量解析"]:::config
            ModelC["config.model_config"]:::config
            ToolC["config.tool_config"]:::config
            SandboxC["config.sandbox_config"]:::config
            MemoryC["config.memory_config"]:::config
            SkillsC["config.skills_config"]:::config
            SubagentC["config.subagents_config"]:::config
            SumC["config.summarization_config"]:::config
            TitleC["config.title_config"]:::config
            ExtC["config.extensions_config"]:::config
            CheckC["config.checkpointer_config"]:::config
            GuardC["config.guardrails_config"]:::config
            AgentC["config.agents_config"]:::config
            AgentsAPIC["config.agents_api_config"]:::config
            StreamBridgeC["config.stream_bridge_config"]:::config
            TokenUsageC["config.token_usage_config"]:::config
            SkillEvoC["config.skill_evolution_config"]:::config
            ToolSearchC["config.tool_search_config"]:::config
            PathsC["config.paths"]:::config
            AcpC["config.acp_config"]:::config
        end

        subgraph AgentRuntime["Agent 运行时"]
            LeadAgent["agents.lead_agent.agent<br/>make_lead_agent()"]:::harness
            PromptEngine["agents.lead_agent.prompt<br/>apply_prompt_template()"]:::harness
            ThreadState["agents.thread_state<br/>ThreadState 模式"]:::harness
            Factory["agents.factory<br/>create_deerflow_agent()"]:::harness
            Checkpointer["agents.checkpointer<br/>SQLite · Postgres · 内存"]:::harness
        end

        subgraph Middlewares["中间件管道（18 个）"]
            MW["agents.middlewares（18 个模块）<br/>ThreadData → Sandbox → Uploads<br/>→ Dangling → Guardrail → Audit<br/>→ ToolError → LLMError → Summary<br/>→ Todo → TokenUsage → Title<br/>→ Memory → ViewImage → Deferred<br/>→ SubagentLimit → LoopDetect<br/>→ Clarification"]:::harness
        end

        subgraph Subagents["子 Agent 系统"]
            Executor["subagents.executor<br/>线程池执行"]:::harness
            Registry["subagents.registry<br/>配置解析"]:::harness
            SConfig["subagents.config<br/>SubagentConfig 数据类"]:::harness
        end

        subgraph Sandbox["沙箱系统"]
            SandboxProvider["sandbox.sandbox_provider<br/>单例工厂"]:::harness
            LocalSandbox["sandbox.local<br/>LocalSandbox + Provider"]:::harness
            SandboxTools["sandbox.tools<br/>bash · ls · glob · grep<br/>read/write file · str_replace"]:::harness
            SandboxSecurity["sandbox.security<br/>主机 bash 门控 · 审计"]:::harness
            FileLock["sandbox.file_operation_lock"]:::harness
        end

        subgraph Tools["工具系统"]
            ToolHub["tools.tools<br/>get_available_tools()"]:::harness
            Builtins["tools.builtins<br/>ask_clarification · present_file<br/>task · view_image · tool_search"]:::harness
            SkillTool["tools.skill_manage_tool"]:::harness
        end

        subgraph MCP["MCP 集成"]
            MCPCache["mcp.cache<br/>单例 · mtime 过期检查"]:::harness
            MCPClient["mcp.client<br/>MultiServerMCPClient"]:::harness
            MCPTools["mcp.tools<br/>异步→同步包装器"]:::harness
            MCPOAuth["mcp.oauth"]:::harness
        end

        subgraph Runtime["运行时基础设施"]
            RunHub["runtime<br/>RunManager · StreamBridge<br/>run_agent · ConflictError"]:::harness
        end

        subgraph Other["其他引擎模块"]
            Models["models.factory<br/>create_chat_model()"]:::harness
            Skills["skills<br/>加载器 · 安装器 · 类型"]:::harness
            Memory["agents.memory<br/>存储 · 更新器 · 队列"]:::harness
            Uploads["uploads.manager<br/>文件上传/转换"]:::harness
            Guardrails["guardrails<br/>内置 · 提供器"]:::harness
            Trace["tracing<br/>LangSmith 工厂"]:::harness
            Reflection["reflection<br/>resolve_variable()"]:::harness
            Client["client<br/>DeerFlowClient（嵌入式）"]:::harness
        end
    end

    subgraph ThirdPartyLibs["第三方库（来自 pyproject.toml）"]
        LangChain["langchain >=1.2.3<br/>langchain-core"]:::thirdparty
        LangGraph["langgraph >=1.0.6<br/>langgraph-api · langgraph-cli"]:::thirdparty
        FastAPI["fastapi · uvicorn<br/>sse-starlette · python-multipart"]:::thirdparty
        Pydantic["pydantic >=2.12.5"]:::thirdparty
        PyYAML["pyyaml"]:::thirdparty
        LLMProviders["langchain-openai · anthropic<br/>deepseek · google-genai<br/>ollama（可选）"]:::thirdparty
        LLMMCP["langchain-mcp-adapters"]:::thirdparty
        LangSmith["langfuse"]:::thirdparty
        K8s["kubernetes >=30.0.0"]:::thirdparty
        Docker["docker (Dockerfile)"]:::thirdparty
        SDKs["slack-sdk · lark-oapi<br/>python-telegram-bot<br/>wecom-aibot-python-sdk"]:::thirdparty
        ToolsLib["tavily-python · exa-py<br/>firecrawl-py · ddgs<br/>markitdown · pymupdf4llm"]:::thirdparty
    end

    %% ===== 依赖箭头 =====

    %% App 层 → 外部
    CM --> LangGraphSDK
    LangGraphSDK --> HTTPClient

    %% App 内部
    Gateway --> GatewayConfig
    Gateway --> GatewayDeps
    Gateway --> GatewayServices
    Gateway --> Routers
    CS --> CM
    CM --> CStore
    CM --> PubSub
    CM --> Feishu
    CM --> Slack
    CM --> Telegram
    CM --> WeCom
    CM --> Discord
    CM --> WeChat

    %% App 层 → 引擎层（网关边界）
    GatewayServices -. "from deerflow.runtime import<br/>run_agent · RunManager · StreamBridge<br/>END_SENTINEL · HEARTBEAT_SENTINEL" .-> RunHub
    GatewayServices -. "from deerflow.config.app_config<br/>import get_app_config" .-> AppConfig
    GatewayServices -. "(lazy) from deerflow.agents.lead_agent.agent<br/>import make_lead_agent" .-> LeadAgent
    GatewayDeps -. "from deerflow.runtime import<br/>RunManager · StreamBridge" .-> RunHub
    GatewayDeps -. "(lazy) from deerflow.agents.checkpointer<br/>import make_checkpointer" .-> Checkpointer
    CM -. "from deerflow.config.paths<br/>import get_paths" .-> PathsC
    CM -. "from deerflow.uploads.manager<br/>import claim_unique_filename" .-> Uploads

    %% 第三方 → 引擎（通过 pyproject.toml 依赖）
    LangGraph --- LeadAgent
    LangChain --- LeadAgent
    Pydantic --- AppConfig
    PyYAML --- AppConfig
    LLMProviders --- Models
    LLMMCP --- MCPClient
    LangSmith --- Trace
    K8s --- SandboxProvider
    Docker --- SandboxProvider
    ToolsLib --- SandboxTools
    SDKs --- Channels

    %% App 层 → 第三方（fastapi 网关）
    FastAPI --- Gateway
    Pydantic --- Gateway

    %% 引擎内部 — 配置是中心枢纽
    AppConfig --> ModelC
    AppConfig --> ToolC
    AppConfig --> SandboxC
    AppConfig --> MemoryC
    AppConfig --> SkillsC
    AppConfig --> SubagentC
    AppConfig --> SumC
    AppConfig --> TitleC
    AppConfig --> ExtC
    AppConfig --> CheckC
    AppConfig --> GuardC
    AppConfig --> AgentC
    AppConfig --> AgentsAPIC
    AppConfig --> StreamBridgeC
    AppConfig --> TokenUsageC
    AppConfig --> SkillEvoC
    AppConfig --> ToolSearchC
    AppConfig --> AcpC
    AppConfig --> PathsC

    %% Agent → 配置
    LeadAgent --> AppConfig
    LeadAgent --> AgentC
    LeadAgent --> MemoryC
    LeadAgent --> SumC
    PrompEngine --> AppConfig
    PrompEngine --> AgentC
    PrompEngine --> MemoryC
    PrompEngine --> Skills

    %% Agent → 中间件 + 工具 + 模型
    LeadAgent --> MW
    LeadAgent --> ToolHub
    LeadAgent --> Models
    LeadAgent --> ThreadState
    LeadAgent --> PrompEngine
    LeadAgent --> Factory

    %% 工具中心 → 子组件
    ToolHub --> Builtins
    ToolHub --> SkillTool
    ToolHub --> Reflection
    ToolHub --> SandboxSecurity
    ToolHub --> MCPCache

    %% 沙箱
    SandboxTools --> SandboxProvider
    SandboxTools --> SandboxSecurity
    SandboxTools --> FileLock
    SandboxTools --> LocalSandbox
    SandboxProvider --> AppConfig
    SandboxProvider --> SandboxC

    %% 子 Agent
    Executor --> Registry
    Executor --> SubagentC
    Executor --> SConfig
    Executor --> ThreadState
    Executor --> Models
    Registry --> AgentC

    %% MCP
    MCPCache --> MCPClient
    MCPClient --> MCPTools
    MCPClient --> MCPOAuth
    MCPCache --> ExtC

    %% 客户端
    Client --> LeadAgent
    Client --> PrompEngine
    Client --> AppConfig
    Client --> ExtC
    Client --> PathsC
    Client --> Models
    Client --> Skills
    Client --> Uploads
    Client --> Memory

    %% 护栏
    Guardrails --> GuardC

    %% 图例
    subgraph Legend["图例"]
        L1["网关 (FastAPI)"]:::gateway
        L2["IM 渠道"]:::channel
        L3["引擎业务逻辑"]:::harness
        L4["配置模块"]:::config
        L5["第三方库"]:::thirdparty
        L6["外部系统"]:::external
        L7["边界强制检查"]:::boundary
    end
```
