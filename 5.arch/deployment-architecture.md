# 部署架构

tHwira7sqtQA

```mermaid
---
title: DeerFlow Deployment Architecture — Service Topology
---
graph TB
    %% ===== Styles =====
    classDef core fill:#1a73e8,stroke:#0d47a1,stroke-width:2px,color:#fff
    classDef proxy fill:#6a1b9a,stroke:#4a148c,stroke-width:2px,color:#fff
    classDef channel fill:#e65100,stroke:#bf360c,stroke-width:2px,color:#fff
    classDef sandbox fill:#2e7d32,stroke:#1b5e20,stroke-width:2px,color:#fff
    classDef external fill:#424242,stroke:#212121,stroke-width:3px,color:#fff
    classDef storage fill:#37474f,stroke:#263238,stroke-width:2px,color:#fff,stroke-dasharray:5 5
    classDef scenario fill:#1565c0,stroke:#0d47a1,stroke-width:1px,color:#fff,stroke-dasharray:3 3

    %% ===== User Access =====
    User["🧑 User"]:::external
    Browser["🌐 Browser"]:::external
    FEISHU["💬 Feishu"]:::external
    SLACK["💬 Slack"]:::external
    TELEGRAM["💬 Telegram"]:::external
    WECOM["💬 WeCom"]:::external

    %% ===== Port 2026 =====
    subgraph ReverseProxy["Reverse Proxy (Nginx :2026)"]
        direction TB
        Nginx["nginx:alpine<br/>· Path-based routing<br/>· CORS management<br/>· SSE streaming support<br/>· envsubst config templating<br/>· 600s timeouts"]:::proxy

        subgraph Routes["Nginx Route Table"]
            LGRoute["/api/langgraph/* → langgraph:2024<br/>(rewrite stripped path)"]:::proxy
            GWRoute["/api/models /api/memory /api/mcp<br/>/api/skills /api/agents /api/threads<br/>→ gateway:8001"]:::proxy
            UploadRoute["/api/threads/*/uploads<br/>→ gateway:8001<br/>· client_max_body_size 100M"]:::proxy
            SandboxRoute["/api/sandboxes → provisioner:8002<br/>(dynamic upstream resolution)"]:::proxy
            FrontRoute["/ → frontend:3000<br/>· WebSocket upgrade"]:::proxy
            HealthRoute["/health → gateway:8001"]:::proxy
            DocsRoute["/docs /redoc /openapi.json<br/>→ gateway:8001"]:::proxy
        end
    end

    %% ===== Standard Mode (4 containers) =====
    subgraph StandardMode["Standard Mode (default)"]
        direction TB
        ModeStdTitle["Services: nginx + frontend + gateway + langgraph"]:::scenario
        StdLangGraph["LangGraph Server (:2024)<br/>· langgraph dev<br/>· 10 jobs/worker<br/>· Agent runtime<br/>· LangSmith tracing"]:::core
        StdGateway["Gateway API (:8001)<br/>· uvicorn 4 workers<br/>· REST API + business logic"]:::core
        StdFrontend["Frontend (:3000)<br/>· Next.js production<br/>· pnpm start"]:::core
    end

    %% ===== Gateway Mode (3 containers) =====
    subgraph GatewayMode["Gateway Mode (experimental)"]
        direction TB
        ModeGWT["Services: nginx + frontend + gateway"]:::scenario
        GWGateway["Gateway API (:8001)<br/>· uvicorn 4 workers<br/>· REST API + embedded agent runtime<br/>· RunManager + StreamBridge in-process"]:::core
        GWFrontend["Frontend (:3000)<br/>· Nginx rewrites /api/langgraph/*<br/>  to gateway compat API"]:::core
    end

    %% ===== Development Mode (local processes) =====
    subgraph DevMode["Development Mode (make dev)"]
        direction TB
        DevTitle["4 local processes via serve.sh --dev"]:::scenario
        DevLG["LangGraph process<br/>· uv run langgraph dev<br/>· --n-jobs-per-worker 10<br/>· Hot reload"]:::core
        DevGW["Gateway process<br/>· uv run uvicorn --reload<br/>· Hot reload on *.yaml .env"]:::core
        DevFE["Frontend process<br/>· pnpm run dev<br/>· WATCHPACK_POLLING"]:::core
        DevNginx["Nginx process<br/>· nginx.local.conf<br/>· upstream 127.0.0.1"]:::proxy
    end

    %% ===== Sandbox Layer =====
    subgraph SandboxInfra["Sandbox Infrastructure"]
        LocalSandbox["LocalSandbox<br/>Host filesystem<br/>· Path virtualization<br/>· Security gating"]:::sandbox
        DockerSandbox["AioSandbox (Docker)<br/>Container per thread<br/>· DooD via /var/run/docker.sock<br/>· Isolated filesystem"]:::sandbox
        K8sSandbox["Provisioner (K8s)<br/>Pod per thread<br/>· K8s API management<br/>· PVC or HostPath storage"]:::sandbox
        SandboxSelector["Sandbox auto-detection<br/>deploy.sh / docker.sh<br/>parse config.yaml sandbox.use"]:::infra
    end

    %% ===== Storage =====
    subgraph StorageLayer["Storage Layer"]
        SQLiteDB[("SQLite<br/>checkpoints.db")]:::storage
        MemJSON[("memory.json<br/>Facts & Context")]:::storage
        ThreadUserData[("Thread Data<br/>.deer-flow/threads/{tid}/<br/>user-data/{workspace,uploads,outputs}")]:::storage
        SkillsDir[("Skills<br/>skills/{public,custom}/<br/>SKILL.md files")]:::storage
        AgentDefs[("Agent Definitions<br/>agents/{name}/<br/>SOUL.md + config.yaml")]:::storage
    end

    %% ======== Production Docker =========
    subgraph ProductionDocker["Production Docker (make up)"]
        ProdTitle["docker-compose.yaml"]:::scenario
        ProdFE["Frontend Container<br/>· build target: prod<br/>· pnpm start"]:::core
        ProdGW["Gateway Container<br/>· build target: runtime<br/>· uvicorn 4 workers"]:::core
        ProdLG["LangGraph Container<br/>· build target: runtime<br/>· langgraph dev"]:::core
        ProdNGINX["Nginx Container<br/>· nginx:alpine<br/>· envsubst config"]:::proxy
        ProdProv["Provisioner Container<br/>(conditional, provisioner<br/>mode only)"]:::core
    end

    %% ======== Dev Docker =========
    subgraph DevDocker["Development Docker (make docker-start)"]
        DevDockTitle["docker-compose-dev.yaml"]:::scenario
        DevDFE["Frontend Container<br/>· build target: dev<br/>· pnpm dev · source mount"]:::core
        DevDGW["Gateway Container<br/>· build target: dev<br/>· uvicorn --reload<br/>· .venv + uv-cache volumes"]:::core
        DevDLG["LangGraph Container<br/>· build target: dev<br/>· uv sync at startup<br/>· .venv + uv-cache volumes"]:::core
        DevDNGINX["Nginx Container<br/>· IPv6 auto-detect<br/>· DNS 8.8.8.8"]:::proxy
        DevDProv["Provisioner Container<br/>(conditional, K8s mode)"]:::core
    end

    %% ===== Connections =====
    Browser --> Nginx
    FEISHU --> DevMode
    SLACK --> DevMode

    Nginx --> Routes
    Routes -- Standard Mode --> StdLangGraph
    Routes -- Standard Mode --> StdGateway
    Routes -- Standard Mode --> StdFrontend
    Routes -- Gateway Mode --> GWGateway
    Routes -- Gateway Mode --> GWFrontend

    %% Runtime modes
    StdGateway -- "standard nginx routing"--> LGRoute
    GWGateway -- "gateway nginx routing:<br/>LANGGRAPH_UPSTREAM=gateway:8001<br/>LANGGRAPH_REWRITE=/api/" --> Nginx

    %% Sandbox connections
    StdLangGraph --- SandboxSelector
    StdGateway --- SandboxSelector
    SandboxSelector --> LocalSandbox
    SandboxSelector --> DockerSandbox
    SandboxSelector --> K8sSandbox

    %% Storage connections
    StdLangGraph --- SQLiteDB
    StdGateway --- SQLiteDB
    StdGateway --- ThreadUserData
    StdGateway --- MemJSON
    StdGateway --- SkillsDir
    StdGateway --- AgentDefs

    %% Dev mode detailed
    DevTitle --> DevLG
    DevTitle --> DevGW
    DevTitle --> DevFE
    DevTitle --> DevNginx

    %% Legend
    subgraph Legend["Legend"]
        L1["Core Service"]:::core
        L2["Proxy / Gateway"]:::proxy
        L3["Sandbox Provider"]:::sandbox
        L4["Storage / Persistence"]:::storage
        L5["External System"]:::external
        L6["Scenario Header"]:::scenario
    end
