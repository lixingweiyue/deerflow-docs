# 引擎内部模块依赖拓扑

```mermaid
---
title: deerflow-harness 内部模块依赖拓扑
---
%% 展示所有 deerflow.* 模块之间的内部依赖关系。
%% 关键架构特性：
%%   - config.app_config 是中心枢纽（导入 20+ 个配置子模块）
%%   - agents.lead_agent.agent 是组合根（导入工具、模型、中间件、配置）
%%   - tools.tools 是工具装配中心
%%   - sandbox.tools 是松耦合的独立工具集群

graph TB
    %% ===== 样式 =====
    classDef agent fill:#1565c0,stroke:#0d47a1,stroke-width:2px,color:#fff
    classDef config fill:#00838f,stroke:#004d40,stroke-width:2px,color:#fff
    classDef tool fill:#2e7d32,stroke:#1b5e20,stroke-width:2px,color:#fff
    classDef sandbox fill:#558b2f,stroke:#33691e,stroke-width:2px,color:#fff
    classDef subagent fill:#6a1b9a,stroke:#4a148c,stroke-width:2px,color:#fff
    classDef memory fill:#c62828,stroke:#b71c1c,stroke-width:2px,color:#fff
    classDef skill fill:#f57c00,stroke:#e65100,stroke-width:2px,color:#fff
    classDef mcp fill:#4e342e,stroke:#3e2723,stroke-width:2px,color:#fff
    classDef infra fill:#424242,stroke:#212121,stroke-width:2px,color:#fff
    classDef upload fill:#00bfa5,stroke:#00897b,stroke-width:2px,color:#fff
    classDef reflection fill:#5d4037,stroke:#3e2723,stroke-width:2px,color:#fff
    classDef client fill:#1a237e,stroke:#1a237e,stroke-width:2px,color:#fff

    %% ===== 配置中心枢纽 =====
    subgraph ConfigHub["配置子系统（config/）"]
        AppConfig["config.app_config<br/>🌸 单例中心枢纽<br/>缓存 · mtime 热重载<br/>Pydantic 模型 · 环境变量解析"]:::config

        ModelC["config.model_config"]:::config
        ToolC["config.tool_config<br/>ToolConfig · ToolGroupConfig"]:::config
        SandboxC["config.sandbox_config"]:::config
        MemoryC["config.memory_config"]:::config
        SkillsC["config.skills_config"]:::config
        SubagentC["config.subagents_config"]:::config
        SumC["config.summarization_config"]:::config
        TitleC["config.title_config"]:::config
        ExtC["config.extensions_config"]:::config
        CheckC["config.checkpointer_config"]:::config
        GuardC["config.guardrails_config"]:::config
        AgentsConfig["config.agents_config"]:::config
        Paths["config.paths<br/>虚拟路径常量"]:::config
        AcpC["config.acp_config"]:::config
        ToolSearchC["config.tool_search_config"]:::config
        TokenUsageC["config.token_usage_config"]:::config
        SkillEvoC["config.skill_evolution_config"]:::config
        AgentsAPIC["config.agents_api_config"]:::config
        SBridgeC["config.stream_bridge_config"]:::config
    end

    %% 中心枢纽 → 所有子模块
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
    AppConfig --> AgentsConfig
    AppConfig --> Paths
    AppConfig --> AcpC
    AppConfig --> ToolSearchC
    AppConfig --> TokenUsageC
    AppConfig --> SkillEvoC
    AppConfig --> AgentsAPIC
    AppConfig --> SBridgeC

    %% ===== Agent 工厂中心枢纽 =====
    subgraph AgentCompositionRoot["Agent 组合根（agents/lead_agent/）"]
        MakeAgent["agents.lead_agent.agent<br/>🌸 组合中心<br/>make_lead_agent(config)<br/>解析模型 · 工具 · 中间件<br/>创建 LangGraph Agent"]:::agent
        Prompt["agents.lead_agent.prompt<br/>apply_prompt_template()<br/>Soul + Memory + Skills + Deferred<br/>+ Subagents + Clarification"]:::agent
        ThreadState["agents.thread_state<br/>ThreadState 模式<br/>sandbox · thread_data · title<br/>artifacts · todos · viewed_images"]:::infra
        Factory["agents.factory<br/>create_deerflow_agent()<br/>替代 SDK 工厂"]:::agent
        Features["agents.features<br/>RuntimeFeatures 数据类"]:::agent
        CP["agents.checkpointer<br/>SQLite · Postgres · 内存"]:::infra
        CPProvider["agents.checkpointer.provider<br/>get_checkpointer()"]:::infra
        CPAsync["agents.checkpointer.async_provider"]:::infra
    end

    %% Agent 组合导入
    MakeAgent --> AppConfig
    MakeAgent --> AgentsConfig
    MakeAgent --> MemoryC
    MakeAgent --> SumC
    MakeAgent --> Prompt
    MakeAgent --> ThreadState
    MakeAgent --> Factory
    Prompt --> AgentsConfig
    Prompt --> Paths

    %% ===== 中间件管道 =====
    subgraph MiddlewarePipeline["中间件管道（agents/middlewares/）"]
        TBW["thread_data_middleware<br/>before_agent: 创建目录"]:::infra
        SBW["sandbox_middleware<br/>沙箱环境设置"]:::infra
        UPW["uploads_middleware<br/>before_agent: 注入文件"]:::upload
        DCL["dangling_tool_call_middleware<br/>wrap_model_call: 修补消息"]:::infra
        GRW["guardrails_middleware<br/>执行前授权"]:::infra
        AUDIT["sandbox_audit_middleware<br/>wrap_tool_call: bash 审计"]:::sandbox
        TERR["tool_error_handling_middleware<br/>wrap_tool_call: 异常→消息"]:::infra
        LERR["llm_error_handling_middleware<br/>wrap_model_call: 重试×3 + 断路器"]:::infra
        SUM["summarization_middleware<br/>before_model: 压缩历史"]:::memory
        TODO["todo_middleware<br/>before/after_model: 上下文丢失预防"]:::infra
        TKU["token_usage_middleware<br/>after_model: 计数 token"]:::infra
        TITLE["title_middleware<br/>after_model: 生成标题"]:::infra
        MEMW["memory_middleware<br/>after_agent: 防抖事实提取"]:::memory
        VIM["view_image_middleware<br/>before_model: 注入 base64 图片"]:::agent
        DTF["deferred_tool_filter_middleware<br/>wrap_model/tool_call: MCP 隐藏/提升"]:::mcp
        SAL["subagent_limit_middleware<br/>after_model: 截断多余任务调用"]:::subagent
        LOOP["loop_detection_middleware<br/>after_model: 基于哈希+频率的停止"]:::infra
        CLAR["clarification_middleware<br/>wrap_tool_call: 询问→结束"]:::infra
    end

    MakeAgent --> TBW
    MakeAgent --> SBW
    MakeAgent --> UPW
    MakeAgent --> DCL
    MakeAgent --> GRW
    MakeAgent --> AUDIT
    MakeAgent --> TERR
    MakeAgent --> LERR
    MakeAgent --> SUM
    MakeAgent --> TODO
    MakeAgent --> TKU
    MakeAgent --> TITLE
    MakeAgent --> MEMW
    MakeAgent --> VIM
    MakeAgent --> DTF
    MakeAgent --> SAL
    MakeAgent --> LOOP
    MakeAgent --> CLAR

    %% ===== 工具装配中心 =====
    subgraph ToolSystem["工具系统（tools/）"]
        ToolHub["tools.tools<br/>🌸 工具装配中心<br/>get_available_tools()<br/>按名称去重<br/>配置 > 内置 > MCP > ACP"]:::tool
        Builtins["tools.builtins<br/>ask_clarification · present_file<br/>task · view_image · tool_search<br/>setup_agent"]:::tool
        SkillTool["tools.skill_manage_tool"]:::skill
        Deferred["tools.builtins.tool_search<br/>DeferredToolRegistry · ContextVar"]:::mcp

        subgraph MCPIntegration["MCP 集成"]
            MCPCache["mcp.cache<br/>get_cached_mcp_tools()"]:::mcp
            MCPClient["mcp.client<br/>build_server_params()"]:::mcp
            MCPTools["mcp.tools<br/>get_mcp_tools()"]:::mcp
            MCPOAuth["mcp.oauth"]:::mcp
        end

        subgraph ACPIntegration["ACP 集成"]
            ACPTool["tools.builtins.invoke_acp_agent_tool"]:::tool
        end
    end

    ToolHub --> AppConfig
    ToolHub --> Builtins
    ToolHub --> SkillTool
    ToolHub --> MCPCache
    ToolHub --> Deferred
    ToolHub --> ACPTool
    Deferred --> ExtC
    MCPCache --> MCPClient
    MCPCache --> ExtC
    MCPClient --> MCPTools
    MCPTools --> MCPOAuth
    ACPTool --> AcpC

    %% ===== 沙箱系统 =====
    subgraph SandboxSystem["沙箱系统（sandbox/）"]
        SandboxProvider["sandbox_provider<br/>get_sandbox_provider()<br/>单例工厂"]:::sandbox
        AbstractSandbox["sandbox.sandbox<br/>抽象沙箱 ABC"]:::sandbox
        LocalProvider["local.local_sandbox_provider<br/>LocalSandboxProvider"]:::sandbox
        LocalSandbox["local.local_sandbox<br/>路径虚拟化 · 安全"]:::sandbox
        SandboxTools["sandbox.tools<br/>bash · ls · glob · grep<br/>read_file · write_file · str_replace"]:::sandbox
        SSecurity["sandbox.security<br/>主机 bash 门控"]:::sandbox
        SExceptions["sandbox.exceptions"]:::infra
        FLock["sandbox.file_operation_lock"]:::infra
        Search["sandbox.search<br/>GrepMatch 辅助"]:::infra
    end

    SandboxProvider --> AppConfig
    SandboxProvider --> SandboxC
    LocalProvider --> LocalSandbox
    SandboxTools --> Paths
    SandboxTools --> SandboxProvider
    SandboxTools --> AbstractSandbox
    SandboxTools --> SSecurity
    SandboxTools --> SExceptions
    SandboxTools --> FLock
    SandboxTools --> Search
    SandboxTools --> ThreadState

    %% ===== 子 Agent 系统 =====
    subgraph SubagentSystem["子 Agent 系统（subagents/）"]
        Exe["subagents.executor<br/>SubagentExecutor<br/>· 线程池 (3×3)<br/>· 超时 + 取消"]:::subagent
        Reg["subagents.registry<br/>get_subagent_config()<br/>· 内置 · 自定义覆盖"]:::subagent
        SConfig["subagents.config<br/>SubagentConfig 数据类"]:::subagent
        GP["subagents.builtins.general_purpose"]:::subagent
        Bash["subagents.builtins.bash_agent"]:::subagent
    end

    Exe --> Reg
    Exe --> SConfig
    Exe --> ThreadState
    Reg --> SubagentC
    Reg --> AgentsConfig

    %% ===== 记忆系统 =====
    subgraph MemorySystem["记忆系统（agents/memory/）"]
        MStorage["agents.memory.storage<br/>MemoryStorage · 基于文件"]:::memory
        MUpdater["agents.memory.updater<br/>基于 LLM 的事实提取"]:::memory
        MQueue["agents.memory.queue<br/>防抖处理队列"]:::memory
        MProcessing["agents.memory.message_processing"]:::memory
        MSumHook["agents.memory.summarization_hook<br/>memory_flush_hook"]:::memory
        MPrompt["agents.memory.prompt"]:::memory
    end

    MStorage --> MemoryC
    MStorage --> Paths
    MStorage --> AgentsConfig
    MUpdater --> Models
    MQueue --> MProcessing
    MSumHook --> AppConfig
    MSumHook --> MemoryC

    %% ===== 技能系统 =====
    subgraph SkillsSystem["技能系统（skills/）"]
        SLoader["skills.loader<br/>load_skills()"]:::skill
        SInstaller["skills.installer<br/>install_skill_from_archive()"]:::skill
        SManager["skills.manager<br/>技能启用/禁用"]:::skill
        SParser["skills.parser<br/>SKILL.md 解析器"]:::skill
        STypes["skills.types<br/>Skill 数据类"]:::skill
        SScanner["skills.security_scanner"]:::skill
        SValidation["skills.validation"]:::skill
    end

    SLoader --> Paths
    SLoader --> STypes

    %% ===== 其他支持模块 =====
    Models["models.factory<br/>create_chat_model()"]:::agent
    Models --> ModelC

    Uploads["uploads.manager<br/>文件上传/转换"]:::upload
    Uploads --> Paths

    Client["client<br/>DeerFlowClient（嵌入式）"]:::client
    Client --> MakeAgent
    Client --> AppConfig
    Client --> ExtC
    Client --> Paths
    Client --> Models
    Client --> SInstaller
    Client --> Uploads
    Client --> MUpdater
    Client --> SLoader

    RunHub["runtime<br/>RunManager · StreamBridge<br/>run_agent · 序列化"]:::infra
    RunHub --> AppConfig
    RunHub --> SBridgeC

    Guard["guardrails<br/>内置 · 提供器"]:::infra
    Guard --> GuardC

    Reflection["reflection.resolvers<br/>resolve_variable()"]:::reflection
    Trace["tracing.factory<br/>LangSmith"]:::infra

    %% ===== 图例 =====
    subgraph Legend["图例"]
        L1["🌸 组合/装配中心"]:::agent
        L2["Agent 模块"]:::agent
        L3["配置模块"]:::config
        L4["工具模块"]:::tool
        L5["沙箱模块"]:::sandbox
        L6["子 Agent 模块"]:::subagent
        L7["记忆模块"]:::memory
        L8["技能模块"]:::skill
        L9["MCP 集成"]:::mcp
        L10["基础设施/工具"]:::infra
        L11["上传/文件模块"]:::upload
        L12["客户端（嵌入式 API）"]:::client
    end
```
