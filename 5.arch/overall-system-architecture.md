# DeerFlow 整体系统架构

```mermaid
---
title: DeerFlow Overall System Architecture
---
graph TB
    %% ===== Styles =====
    classDef business fill:#1a73e8,stroke:#0d47a1,stroke-width:2px,color:#fff
    classDef infra fill:#424242,stroke:#212121,stroke-width:2px,color:#fff
    classDef external fill:#2e7d32,stroke:#1b5e20,stroke-width:2px,color:#fff
    classDef gateway fill:#6a1b9a,stroke:#4a148c,stroke-width:2px,color:#fff
    classDef channel fill:#e65100,stroke:#bf360c,stroke-width:2px,color:#fff
    classDef storage fill:#37474f,stroke:#263238,stroke-width:2px,color:#fff,stroke-dasharray: 5 5

    %% ===== External Layer =====
    subgraph External["External Layer"]
        User["🧑 User"]:::external
        Browser["🌐 Web Browser"]:::external
        IM[("📱 IM Platforms<br/>Feishu · Slack · Telegram<br/>WeCom · Discord · WeChat")]:::external
        LLM[("🤖 LLM Providers<br/>OpenAI · Anthropic · DeepSeek<br/>Gemini · Ollama · vLLM")]:::external
        MCP_Server[("🔌 External MCP Servers<br/>stdio / SSE / HTTP")]:::external
        Docker_Daemon[("🐳 Docker Daemon")]:::external
        K8s[("☸️ Kubernetes Cluster")]:::external
    end

    %% ===== Presentation & Channel Layer =====
    subgraph Presentation["Presentation & Channel Layer"]
        direction TB
        Frontend["Frontend<br/>Next.js 16 · React 19<br/>Tailwind v4 · Shadcn UI"]:::business
        FeishuChannel["FeishuChannel<br/>WebSocket · Streaming"]:::channel
        SlackChannel["SlackChannel<br/>Socket Mode"]:::channel
        TelegramChannel["TelegramChannel<br/>Long-Polling"]:::channel
        WeComChannel["WeComChannel<br/>WebSocket · Streaming"]:::channel
        DiscordChannel["DiscordChannel<br/>Gateway API"]:::channel
        WechatChannel["WechatChannel<br/>iLink Long-Polling"]:::channel
        ChannelManager["ChannelManager<br/>MessageBus · Dispatcher"]:::channel
        ChannelService["ChannelService<br/>Lifecycle Manager"]:::channel
        
        ChannelManager --- FeishuChannel
        ChannelManager --- SlackChannel
        ChannelManager --- TelegramChannel
        ChannelManager --- WeComChannel
        ChannelManager --- DiscordChannel
        ChannelManager --- WechatChannel
        ChannelService --- ChannelManager
    end

    %% ===== API Gateway Layer =====
    subgraph APIGateway["API Gateway Layer"]
        direction TB
        Nginx["Nginx Reverse Proxy<br/>Path-based Routing · CORS · SSE<br/>SSL Termination · Load Balancing"]:::gateway

        subgraph Routes["FastAPI Routers (13 modules)"]
            direction TB
            ThreadsRouter["Threads Router<br/>CRUD · Search · State · History"]:::gateway
            RunsRouter["Runs Router<br/>Create · Stream · Cancel · Join"]:::gateway
            ModelsRouter["Models Router<br/>List · Get Model Config"]:::gateway
            SkillsRouter["Skills Router<br/>Install · Enable · Rollback"]:::gateway
            MemoryRouter["Memory Router<br/>Facts · Export · Import"]:::gateway
            MCPRouter["MCP Config Router<br/>Get · Update"]:::gateway
            AgentsRouter["Agents Router<br/>Custom Agent CRUD"]:::gateway
            UploadsRouter["Uploads Router<br/>Upload · List · Delete"]:::gateway
            SuggestionsRouter["Suggestions Router<br/>Follow-up Questions"]:::gateway
            ChannelsRouter["Channels Router<br/>Status · Restart"]:::gateway
            ArtifactsRouter["Artifacts Router<br/>Serve Files"]:::gateway
        end

        GatewayServices["Gateway Services<br/>start_run · sse_consumer<br/>resolve_agent_factory · build_run_config"]:::gateway
        GatewayDeps["Gateway Dependencies<br/>StreamBridge · RunManager<br/>Checkpointer · Store"]:::infra
    end

    %% ===== Agent Runtime Layer =====
    subgraph AgentRuntime["Agent Runtime Layer"]
        direction TB

        subgraph LeadAgent["Lead Agent (LangGraph)"]
            PromptEngine["Prompt Engine<br/>apply_prompt_template()<br/>Soul · Memory · Skills · Tools"]:::business
            ThreadState["ThreadState<br/>messages · sandbox · thread_data<br/>todos · artifacts · viewed_images"]:::infra
            AgentFactory["make_lead_agent()<br/>create_agent() factory"]:::business
        end

        subgraph MiddlewareChain["18-Layer Middleware Pipeline"]
            M_ThreadData["① ThreadDataMiddleware<br/>Creates workspace/outputs/uploads dirs"]:::infra
            M_Sandbox["② SandboxMiddleware<br/>Sandbox lifecycle management"]:::infra
            M_Uploads["③ UploadsMiddleware<br/>Injects uploaded files context"]:::business
            M_Dangling["④ DanglingToolCallMiddleware<br/>Patches orphaned tool calls"]:::infra
            M_Guardrail["⑤ GuardrailMiddleware<br/>Pre-execution authorization"]:::business
            M_Audit["⑥ SandboxAuditMiddleware<br/>Bash security auditing"]:::business
            M_ToolError["⑦ ToolErrorHandlingMiddleware<br/>Tool exception → ToolMessage"]:::infra
            M_LLMError["⑧ LLMErrorHandlingMiddleware<br/>Retry · Circuit Breaker"]:::infra
            M_Summary["⑨ SummarizationMiddleware<br/>Token-budget compression"]:::business
            M_Todo["⑩ TodoMiddleware<br/>Todo tracking · Premature-exit prevention"]:::business
            M_TokenUsage["⑪ TokenUsageMiddleware<br/>Token counting"]:::infra
            M_Title["⑫ TitleMiddleware<br/>Auto-title generation"]:::business
            M_Memory["⑬ MemoryMiddleware<br/>Fact extraction · Debounced update"]:::business
            M_ViewImage["⑭ ViewImageMiddleware<br/>Image injection for vision models"]:::business
            M_Deferred["⑮ DeferredToolFilterMiddleware<br/>MCP tool hide/promote"]:::infra
            M_Subagent["⑯ SubagentLimitMiddleware<br/>Max 3 concurrent subagents"]:::infra
            M_Loop["⑰ LoopDetectionMiddleware<br/>Hash-based · Frequency-based"]:::infra
            M_Clarify["⑱ ClarificationMiddleware<br/>ask_clarification intercept"]:::business
        end

        subgraph Subagents["Subagent System"]
            GPSubagent["general-purpose Subagent<br/>Complex multi-step tasks<br/>· All tools":::business
            BashSubagent["bash Subagent<br/>Shell command chains<br/>· bash · ls · read/write · str_replace":::business
            CustomSubagent["Custom Subagents<br/>User-defined executors<br/>· Custom tools · Skills":::business
            SubagentExecutor["SubagentExecutor<br/>· Thread pools (max 3)<br/>· Timeout enforcement<br/>· Cooperative cancellation"]:::infra
            SubagentRegistry["SubagentRegistry<br/>· Built-in resolution<br/>· Config override merge"]:::infra
        end
    end

    %% ===== Tool & Sandbox Layer =====
    subgraph ToolSandbox["Tool & Sandbox Layer"]
        direction TB

        subgraph Tools["Tool System"]
            BashTool["bash_tool<br/>Shell execution · Path validation<br/>Output masking · Truncation"]:::business
            ReadTool["read_file_tool<br/>File read · Line range"]:::business
            WriteTool["write_file_tool<br/>Write · Create · Append]:::business
            StrReplace["str_replace_tool<br/>Substring replacement · Locking"]:::business
            GlobTool["glob_tool<br/>Pattern matching · Max results"]:::business
            GrepTool["grep_tool<br/>Text search · Regex · Literal"]:::business
            LSTool["ls_tool<br/>Directory listing · Tree format"]:::business
            WebSearch["web_search_tool<br/>DuckDuckGo · Tavily · Exa<br/>Firecrawl · InfoQuest"]:::business
            WebFetch["web_fetch_tool<br/>Jina AI · Exa · Firecrawl"]:::business
            TaskTool["task_tool<br/>Subagent delegation"]:::business
            ViewImage["view_image_tool<br/>Image viewing"]:::business
            Clarify["ask_clarification_tool<br/>User clarification"]:::business
            ToolSearch["tool_search<br/>Deferred MCP discovery"]:::business
        end

        subgraph SandboxProviders["Sandbox Providers"]
            LocalProvider["LocalSandboxProvider<br/>Host filesystem execution<br/>Path virtualization · Security"]:::infra
            AioProvider["AioSandboxProvider<br/>Docker containers (per thread)<br/>DooD via socket mount"]:::infra
            ProvisionerProvider["Provisioner<br/>K8s Pods (Kubernetes mode)<br/>PVC · HostPath storage"]:::infra
        end

        subgraph MCP["MCP Integration"]
            MCPCache["MCP Tools Cache<br/>· Module singleton<br/>· mtime staleness check<br/>· Async init lock"]:::infra
            MCPClient["MultiServerMCPClient<br/>· stdio transport<br/>· SSE/HTTP transport<br/>· OAuth injection"]:::infra
            MCPConfig["extensions_config.json<br/>MCP server definitions"]:::storage
        end
    end

    %% ===== Infrastructure Layer =====
    subgraph Infrastructure["Infrastructure Layer"]
        direction TB
        Config["AppConfig<br/>Pydantic model · mtime hot-reload<br/>Singleton cache · env resolution"]:::infra
        ExtConfig["ExtensionsConfig<br/>MCP + Skills config<br/>JSON file adapter"]:::infra
        Checkpointer["Checkpointer<br/>SQLite · Postgres · Memory<br/>Thread state persistence"]:::storage
        Store["LangGraph Store<br/>Thread indexing · Metadata search"]:::storage
        StreamBridge["StreamBridge<br/>Subscriber pattern<br/>SSE event routing"]:::infra
        RunManager["RunManager<br/>RunRecord lifecycle<br/>In-memory tracking"]:::infra

        subgraph ConfigStorage["Configuration Files"]
            ConfigYAML["config.yaml<br/>Models · Tools · Sandbox<br/>Memory · Channels · Skills"]:::storage
            ExtJSON["extensions_config.json<br/>MCP servers · Skills"]:::storage
            EnvFile[".env<br/>API keys · Secrets"]:::storage
        end

        subgraph RuntimeStorage["Runtime Storage"]
            SQLite[(SQLite DB<br/>checkpoints.db)]:::storage
            MemoryJSON[(memory.json<br/>Facts · Context)]:::storage
            ThreadData[("Thread Data<br/>.deer-flow/threads/{id}/<br/>user-data/{workspace,uploads,outputs}")]:::storage
        end
    end

    %% ===== Call Relationships =====

    %% External → Presentation
    Browser -- "HTTPS :2026" --> Nginx
    IM -- "WebSocket / Polling" --> Presentation
    User -- "Uses" --> Browser

    %% Nginx → Routes
    Nginx -- "/api/langgraph/* → /api/*":::.5 --> RunsRouter
    Nginx -- "/api/*" --> ModelsRouter
    Nginx -- "/api/*" --> SkillsRouter
    Nginx -- "/api/*" --> MemoryRouter
    Nginx -- "/api/threads/*" --> ThreadsRouter
    Nginx -- "/api/threads/*/uploads" --> UploadsRouter

    %% Routes → Services
    RunsRouter -- "start_run() → sse_consumer()" --> GatewayServices
    ThreadsRouter -- "upsert_thread_in_store()" --> GatewayDeps
    RunsRouter -- "get_run_manager() → get_stream_bridge()" --> GatewayDeps

    %% Gateway → Agent Runtime
    GatewayServices -- "make_lead_agent()" --> AgentFactory
    AgentFactory -- "get_available_tools()" --> Tools
    AgentFactory -- "apply_prompt_template()" --> PromptEngine
    AgentFactory -- "build_middlewares()" --> MiddlewareChain
    AgentFactory -- "ThreadState" --> ThreadState

    %% Agent → Subagents
    TaskTool -- "execute_async()" --> SubagentExecutor
    SubagentExecutor -- "get_subagent_config()" --> SubagentRegistry
    SubagentExecutor -- "create_agent()" --> GPSubagent
    SubagentExecutor -- "create_agent()" --> BashSubagent
    SubagentRegistry -- "config.yaml" --> ConfigYAML

    %% Middleware chain order
    M_ThreadData --> M_Sandbox --> M_Uploads --> M_Dangling --> M_Guardrail --> M_Audit --> M_ToolError --> M_LLMError --> M_Summary --> M_Todo --> M_TokenUsage --> M_Title --> M_Memory --> M_ViewImage --> M_Deferred --> M_Subagent --> M_Loop --> M_Clarify

    %% Agent → Tools
    LeadAgent -- "invoke tool" --> BashTool
    LeadAgent -- "invoke tool" --> ReadTool
    LeadAgent -- "invoke tool" --> WriteTool
    LeadAgent -- "invoke tool" --> StrReplace
    LeadAgent -- "invoke tool" --> GlobTool
    LeadAgent -- "invoke tool" --> GrepTool
    LeadAgent -- "invoke tool" --> LSTool
    LeadAgent -- "invoke tool" --> WebSearch
    LeadAgent -- "invoke tool" --> WebFetch
    LeadAgent -- "invoke tool" --> TaskTool
    LeadAgent -- "invoke tool" --> ViewImage
    LeadAgent -- "invoke tool" --> Clarify
    LeadAgent -- "invoke tool" --> ToolSearch

    %% Tools → Sandbox
    BashTool -- "execute_command()" --> LocalProvider
    ReadTool -- "read_file()" --> LocalProvider
    WriteTool -- "write_file()" --> LocalProvider
    LocalProvider -- "acquire() / get() / release()" --> LocalProvider
    AioProvider -- "acquire() / get() / release()" --> AioProvider
    ProvisionerProvider -- "acquire() / get() / release()" --> ProvisionerProvider

    %% MCP
    MCPCache -- "get_tools()" --> MCPClient
    MCPClient -- "connect" --> MCP_Server
    ToolSearch -- "register() / promote() / search()" --> MCPCache

    %% Infrastructure
    GatewayDeps -- "get_checkpointer()" --> Checkpointer
    GatewayDeps -- "get_store()" --> Store
    GatewayDeps -- "get_stream_bridge()" --> StreamBridge
    GatewayDeps -- "get_run_manager()" --> RunManager

    %% Config
    Config -- "reads" --> ConfigYAML
    Config -- "reads" --> EnvFile
    ExtConfig -- "reads" --> ExtJSON
    ConfigYAML -- "config_version control" --> Config

    %% Storage
    Checkpointer -- "persists" --> SQLite
    MemoryMiddleware -- "writes" --> MemoryJSON
    SandboxProviders -- "reads/writes" --> ThreadData

    %% LLM
    LeadAgent -- "model.invoke()" --> LLM_Providers
    AgentsRouter -- "writes" --> ThreadData
    ThreadsRouter -- "deletes" --> ThreadData
    ChannelService -- "reads/writes" --> ThreadData

    %% External connections
    Docker_Daemon -..- AioProvider
    K8s -..- ProvisionerProvider
    LLM_Providers[("🤖 LLM Providers")]:::external
    LLM -- "API calls" --> LLM_Providers
