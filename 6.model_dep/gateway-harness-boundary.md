# 网关 ↔ 引擎依赖边界

```mermaid
---
title: 应用层 → 引擎层依赖边界
---
%% 展示应用层从引擎层导入的内容。
%% 关键约束：test_harness_boundary.py 强制执行引擎→app == 0 导入。
%% 应用层仅接触引擎的有限子集：runtime、config、uploads、paths。

graph LR
    %% ===== 样式 =====
    classDef gateway fill:#7b1fa2,stroke:#4a148c,stroke-width:2px,color:#fff
    classDef harness fill:#1a73e8,stroke:#0d47a1,stroke-width:2px,color:#fff
    classDef config fill:#00838f,stroke:#004d40,stroke-width:2px,color:#fff
    classDef runtime fill:#424242,stroke:#212121,stroke-width:2px,color:#fff
    classDef channel fill:#e65100,stroke:#bf360c,stroke-width:2px,color:#fff
    classDef prohibited fill:#c62828,stroke:#b71c1c,stroke-width:4px,color:#fff,stroke-dasharray:8 4
    classDef external fill:#2e7d32,stroke:#1b5e20,stroke-width:2px,color:#fff

    %% ===== 应用层（左侧） =====
    subgraph AppLayer["应用层 (app.*)"]
        direction TB
        GateApp["app.gateway.app<br/>create_app()"]:::gateway
        GateServices["app.gateway.services<br/>start_run · sse_consumer"]:::gateway
        GateDeps["app.gateway.deps<br/>langgraph_runtime()"]:::gateway
        GateRouters["app.gateway.routers（13 个）"]:::gateway
        ChanMan["app.channels.manager<br/>ChannelManager"]:::channel
        ChanService["app.channels.service"]:::channel
    end

    %% ===== 引擎层（右侧） =====
    subgraph HarnessLayer["引擎层 (deerflow.*)"]
        direction TB

        subgraph ConfigAccess["配置（由 app 导入）"]
            AcApp["config.app_config<br/>get_app_config()<br/>reload_app_config()"]:::config
            AcPaths["config.paths<br/>get_paths()<br/>VIRTUAL_PATH_PREFIX"]:::config
            AcExt["config.extensions_config<br/>ExtensionsConfig"]:::config
        end

        subgraph RuntimeAccess["运行时（由 app 导入）"]
            Rt["runtime<br/>RunManager · StreamBridge<br/>run_agent · run_record<br/>END_SENTINEL · HEARTBEAT_SENTINEL<br/>ConflictError · DisconnectMode"]:::runtime
        end

        subgraph UploadAccess["上传（由 app 导入）"]
            UpMgr["uploads.manager<br/>claim_unique_filename()<br/>ensure_uploads_dir()<br/>normalize_filename()"]:::config
        end

        subgraph AgentAccess["Agent 工厂（由 app 延迟导入）"]
            MakeLead["agents.lead_agent.agent<br/>make_lead_agent()"]:::harness
            MakeLead
        end

        subgraph CheckpointAccess["检查点（由 app 延迟导入）"]
            CP["agents.checkpointer<br/>async_provider<br/>make_checkpointer()"]:::harness
        end

        subgraph HarnessInternal["引擎内部（未被 app 导入）"]
            Subagents["subagents.*"]:::harness
            Sandbox["sandbox.*"]:::harness
            Tools["tools.*"]:::harness
            Skills["skills.*"]:::harness
            Memory["agents.memory.*"]:::harness
            Models["models.*"]:::harness
            MCP["mcp.*"]:::harness
            Guardrails["guardrails.*"]:::harness
            Client["client.*"]:::harness
            Reflection["reflection.*"]:::harness
            Middlewares["agents.middlewares.*"]:::harness
            Prompts["agents.lead_agent.prompt"]:::harness
            Factory["agents.factory"]:::harness
            AllConfig["config（所有子模块）"]:::config
        end
    end

    %% ===== 依赖箭头：App → 引擎 =====

    GateApp -->|"from deerflow.config.app_config<br/>import get_app_config"| AcApp

    GateServices -->|"from deerflow.runtime import<br/>run_agent · RunManager<br/>· StreamBridge · END_SENTINEL<br/>· HEARTBEAT_SENTINEL"| Rt
    GateServices -..->|"lazy: from deerflow.agents<br/>.lead_agent.agent import<br/>make_lead_agent"| MakeLead

    GateDeps -->|"from deerflow.runtime import<br/>RunManager · StreamBridge"| Rt
    GateDeps -..->|"lazy: from deerflow.agents<br/>.checkpointer import<br/>make_checkpointer"| CP

    ChanMan -..->|"from deerflow.config.paths<br/>import get_paths"| AcPaths
    ChanMan -..->|"from deerflow.uploads.manager<br/>import claim_unique_filename<br/>· ensure_uploads_dir"| UpMgr

    %% ===== 引擎内部（禁止边界） =====

    HarnessInternal ---|"❌ test_harness_boundary.py<br/>强制执行零导入<br/>from deerflow.* → app.*"| ProhibitedZone["禁止<br/>Harness → App"]:::prohibited

    %% ===== 边界影响说明 =====
    subgraph ImpactNotes["边界影响说明"]
        N1["· app.channels.manager 使用 langgraph-sdk<br/>  （单独的 HTTP 包）调用 LangGraph<br/>  服务器，而非直接使用引擎内部组件"]:::channel
        N2["· app.gateway.services 延迟导入<br/>  make_lead_agent 以创建 Agent 实例"]:::gateway
        N3["· app.gateway.deps 从引擎延迟导入<br/>  make_checkpointer"]:::gateway
        N4["· 所有工具/沙箱/记忆/技能逻辑<br/>  均封装在引擎中 — app 仅能<br/>  看到 Agent 工厂接口"]:::harness
    end

    %% ===== 外部：langgraph-sdk =====
    subgraph External["外部（通过 langgraph-sdk）"]
        LS["langgraph-sdk<br/>HTTP 客户端<br/>连接 LangGraph 服务器"]:::external
        LS2["LangGraph Server<br/>（独立进程<br/>或嵌入式）"]:::external
    end

    ChanMan ---|"uses langgraph_sdk.runs.stream()"| LS
    LS --- LS2
```
