# 工具与沙箱架构

```mermaid
---
title: Tool & Sandbox Execution Architecture
---
graph TB
    %% ===== Styles =====
    classDef tool fill:#2e7d32,stroke:#1b5e20,stroke-width:2px,color:#fff
    classDef sandbox fill:#1565c0,stroke:#0d47a1,stroke-width:2px,color:#fff
    classDef security fill:#c62828,stroke:#b71c1c,stroke-width:2px,color:#fff
    classDef infra fill:#424242,stroke:#212121,stroke-width:2px,color:#fff
    classDef interface fill:#6a1b9a,stroke:#4a148c,stroke-width:2px,color:#fff
    classDef mcp fill:#e65100,stroke:#bf360c,stroke-width:2px,color:#fff
    classDef storage fill:#37474f,stroke:#263238,stroke-width:2px,color:#fff,stroke-dasharray:5 5

    %% ===== LLM → Tool Call =====
    LLM["LLM Response<br/>tool_calls: [{name, args, id}]"]:::infra

    %% ===== Tool Resolution =====
    subgraph ToolResolution["Tool Resolution & Loading"]
        direction TB
        GetTools["get_available_tools(config)<br/>""":::infra
        ConfigTools["Config-defined tools<br/>config.tools[] from config.yaml<br/>· web_search · bash · file ops"]:::tool
        BuiltinTools["Built-in tools<br/>· present_file · ask_clarification<br/>· task · view_image<br/>· tool_search · skill_manage"]:::tool
        MCPTools["MCP tools<br/>· get_cached_mcp_tools()<br/>· async→sync wrappers"]:::mcp
        ACPTools["ACP tools<br/>· invoke_acp_agent<br/>· ACP-compatible agents"]:::tool
        Dedup["Deduplication by name<br/>Config > Built-in > MCP > ACP"]:::infra
        HostFilter["Host bash filter<br/>· _is_host_bash_tool()<br/>· Block if !allow_host_bash"]:::security

        GetTools --> ConfigTools
        GetTools --> BuiltinTools
        GetTools --> MCPTools
        GetTools --> ACPTools
        GetTools --> Dedup
        GetTools --> HostFilter
        Dedup --> ToolOutput["Final tool list → bind_tools()"]:::tool
    end

    %% ===== Deferred Tool Loading =====
    subgraph DeferredLoading["Deferred MCP Tool Loading"]
        direction TB
        DTFEnable["tool_search.enabled=true</br>AND MCP tools exist"]:::infra
        DTFRegistry["DeferredToolRegistry<br/>· ContextVar-based isolation<br/>· register() all MCP tools"]:::mcp
        DTFSearch["LLM calls tool_search<br/>· +keyword: scored search<br/>· select:name1,name2: exact match"]:::mcp
        DTFPromote["promote(name)<br/>→ tool activated<br/>→ schema sent in next bind"]:::mcp
        DTFFilter["DeferredToolFilterMiddleware<br/>· wrap_model_call: strip from request.tools<br/>· wrap_tool_call: block unpromoted calls"]:::security

        DTFEnable --> DTFRegistry
        DTFRegistry --> DTFFilter
        LLM -- "tool_search call" --> DTFSearch
        DTFSearch --> DTFPromote
        DTFPromote -. "removes from deferred" .-> DTFFilter
    end

    %% ===== Sandbox Providers =====
    subgraph ProviderInterface["Sandbox Provider Interface"]
        direction TB
        AbstractSandbox["Abstract Sandbox<br/>· execute_command()<br/>· read_file() · write_file()<br/>· list_dir() · glob() · grep()"]:::interface
        AbstractProvider["Abstract SandboxProvider<br/>· acquire(thread_id) → id<br/>· get(id) → Sandbox<br/>· release(id)"]:::interface
        ProviderFactory["get_sandbox_provider()<br/>· Singleton factory<br/>· Resolve from config.sandbox.use"]:::infra
    end

    %% ===== LocalSandbox Internals =====
    subgraph LocalSandboxDetail["LocalSandbox (Host Filesystem)"]
        direction TB
        LocalProvider["LocalSandboxProvider<br/>· Singleton pattern<br/>· Path mapping setup"]:::sandbox
        LocalSandbox["LocalSandbox<br/>· PathMapping[] list<br/>· _resolve_path_with_mapping()<br/>  container→host (longest prefix)<br/>· _reverse_resolve_path()<br/>  host→container (mask output)"]:::sandbox
        ShellDetect["Shell Detection<br/>· zsh → bash → sh → pwsh"]:::sandbox
        Subprocess["Subprocess Execution<br/>· sh -c with 600s timeout<br/>· merge stdout/stderr<br/>· return exit code"]:::sandbox
        FileLock["File Operation Lock<br/>· per-(sandbox, path) lock<br/>· concurrent write safety"]:::sandbox
        PathValidation["Path Validation<br/>· _is_allowed_abs_path()<br/>· _ABSOLUTE_PATH_PATTERN regex<br/>· _LOCAL_BASH_CWD_COMMANDS<br/>· _LOCAL_BASH_ROOT_PATH_COMMANDS"]:::security
        OutputMask["Output Masking<br/>· _reverse_resolve_paths_in_output()<br/>· mask_local_paths_in_output()"]:::sandbox
        Truncation["Output Truncation<br/>· bash: middle (head+tail)<br/>· read_file: head<br/>· ls: head"]:::sandbox

        LocalSandbox --> ShellDetect
        LocalSandbox --> Subprocess
        LocalSandbox --> FileLock
        LocalSandbox --> PathValidation
        LocalSandbox --> OutputMask
        LocalSandbox --> Truncation
    end

    %% ===== MCP Integration =====
    subgraph MCPIntegration["MCP Tool Integration"]
        direction TB
        ExtConfig["ExtensionsConfig<br/>· from extensions_config.json<br/>· Always reads from disk"]:::infra
        ServerParams["build_server_params()<br/>· stdio: command + args + env<br/>· sse/http: url + headers"]:::mcp
        OAuth["OAuth Injection<br/>· Initial token injection<br/>· Interceptor per server"]:::mcp
        MultiClient["MultiServerMCPClient<br/>· Connect to all servers<br/>· Load tools via protocol"]:::mcp
        SyncWrap["_make_sync_tool_wrapper()<br/>· ThreadPoolExecutor<br/>· Prevent nested event loop"]:::mcp
        MCache["MCP Cache<br/>· Module singleton<br/>· mtime staleness check<br/>· Async init lock"]:::mcp

        ExtConfig --> ServerParams
        ServerParams --> OAuth
        OAuth --> MultiClient
        MultiClient --> SyncWrap
        SyncWrap --> MCache
    end

    %% ===== Sandbox Audit =====
    subgraph SecurityAudit["Sandbox Audit & Security"]
        direction TB
        AuditClassify["Classification<br/>· Block: rm -rf / · fork bomb<br/>· Warn: curl | bash · wget -O<br/>· Pass: benign commands"]:::security
        AuditBlock["Blocked: return error ToolMessage"]:::security
        AuditWarn["Warning: prefix message + allow"]:::security
        PathTraversal["Path Traversal Prevention<br/>· /mnt/skills: read-only<br/>· /mnt/acp-workspace: blocked<br/>· .. segments: detected"]:::security
        WriteGate["Write Security Gate<br/>· validate_local_tool_path()<br/>· Block writes to skills dirs"]:::security

        AuditClassify --> AuditBlock
        AuditClassify --> AuditWarn
    end

    %% ===== Tool Implementation Details =====
    subgraph ToolExec["Tool Execution Flow"]
        direction TB
        CallEnter["Tool call received<br/>from LLM"]:::infra
        SandboxInit["ensure_sandbox_initialized()<br/>· Lazy acquire sandbox<br/>· Store sandbox_id in runtime.state"]:::sandbox
        DirInit["ensure_thread_directories_exist()<br/>· Create workspace/uploads/outputs"]:::sandbox
        PathResolve["Path Resolution<br/>· Replace /mnt/user-data with host path<br/>· Replace /mnt/skills<br/>· Replace /mnt/acp-workspace"]:::sandbox
        Exec["Execute in sandbox"]:::sandbox
        MaskOut["Mask host paths in output<br/>· Agent sees virtual paths only"]:::sandbox
        Trunc["Truncate output<br/>· Middle: bash<br/>· Head: read_file/ls"]:::infra
        Return["Return result to LLM"]:::infra

        CallEnter --> SandboxInit
        SandboxInit --> DirInit
        DirInit --> PathResolve
        PathResolve --> Exec
        Exec --> MaskOut
        MaskOut --> Trunc
        Trunc --> Return
    end

    %% ===== Connections =====
    LLM --> GetTools
    LLM --> ToolExec

    GetTools --- ProviderFactory
    ProviderFactory --> AbstractProvider
    AbstractProvider --> LocalProvider
    AbstractProvider --> AioProvider["AioSandboxProvider<br/>(Docker)"]:::sandbox

    LocalProvider --> LocalSandbox

    MCache --> MultiClient

    %% Security audit connections
    Exec -. "audit before bash exec" .-> AuditClassify
    AuditBlock -. "interrupt on block" .-> Exec
    AuditWarn -. "warning on suspicious" .-> Exec
    PathResolve -. "validate path" .-> PathValidation
    PathResolve -. "write gate" .-> WriteGate

    %% Legend
    subgraph Legend["Legend"]
        L1["Tool"]:::tool
        L2["Sandbox Provider"]:::sandbox
        L3["Security / Audit"]:::security
        L4["MCP Integration"]:::mcp
        L5["Infrastructure / Helper"]:::infra
        L6["Interface / Abstract"]:::interface
    end
