# Agent 运行时架构

```mermaid
---
title: Agent Runtime Architecture — LangGraph Multi-Agent System
---
graph TB
    %% ===== Styles =====
    classDef agent fill:#1a73e8,stroke:#0d47a1,stroke-width:2px,color:#fff
    classDef middleware fill:#f57c00,stroke:#e65100,stroke-width:2px,color:#fff
    classDef tool fill:#2e7d32,stroke:#1b5e20,stroke-width:2px,color:#fff
    classDef infra fill:#424242,stroke:#212121,stroke-width:2px,color:#fff
    classDef state fill:#6a1b9a,stroke:#4a148c,stroke-width:2px,color:#fff
    classDef subagent fill:#1565c0,stroke:#0d47a1,stroke-width:2px,color:#fff

    %% ===== Entry =====
    UserInput["User Message<br/>(text + optional files)"]:::infra
    ThreadStateInput["ThreadState<br/>(previous messages,<br/>sandbox_id, thread_data)"]:::state

    %% ===== System Prompt Assembly =====
    subgraph PromptAssembly["System Prompt Assembly"]
        direction TB
        ApplyPrompt["apply_prompt_template()<br/>700+ lines template engine"]:::agent
        Soul["load_agent_soul()<br/>SOUL.md → agent persona"]:::agent
        Memory["_get_memory_context()<br/>Memory facts → context section"]:::agent
        Skills["_build_skills_section()<br/>Progressive loading pattern"]:::agent
        Deferred["get_deferred_tools_prompt_section()<br/>Deferred MCP tool list"]:::agent
        Subagent["_build_subagent_section()<br/>Orchestration strategy"]:::agent
        Clarification["Clarification rules<br/>CLARIFY → PLAN → ACT"]:::agent

        ApplyPrompt --> Soul
        ApplyPrompt --> Memory
        ApplyPrompt --> Skills
        ApplyPrompt --> Deferred
        ApplyPrompt --> Subagent
        ApplyPrompt --> Clarification
    end

    %% ===== Lead Agent =====
    subgraph LeadAgentCore["Lead Agent Core"]
        direction TB
        MakeAgent["make_lead_agent(config)"]:::agent
        RuntimeConfig["_get_runtime_config()<br/>thinking · plan mode · subagent<br/>reasoning_effort · agent_name"]:::infra
        ModelResolve["_resolve_model_name()<br/>Priority: request > agent > global > fallback"]:::infra
        ModelCreate["create_chat_model()<br/>Instantiate LLM from config<br/>Apply thinking/reasoning toggles"]:::agent
        ToolResolve["get_available_tools()<br/>Config + built-in + MCP + ACP<br/>Deduplication by name"]:::tool
        LangGraphAgent["create_agent(model, tools,<br/>system_prompt, middlewares,<br/>checkpointer, state_schema)"]:::agent

        MakeAgent --> RuntimeConfig
        MakeAgent --> ModelResolve
        MakeAgent --> ModelCreate
        MakeAgent --> ToolResolve
        MakeAgent --> ApplyPrompt
        MakeAgent --> LangGraphAgent
    end

    %% ===== Middleware Chain =====
    subgraph MiddlewarePipeline["Middleware Pipeline (18 layers — ordered by execution)"]
        direction TB
        MW0["0: ThreadDataMiddleware<br/>· before_agent hook<br/>· Create workspace/uploads/outputs dirs"]:::middleware
        MW1["1: SandboxMiddleware<br/>· Sandbox env setup"]:::middleware
        MW2["2: UploadsMiddleware<br/>· before_agent hook<br/>· Inject <uploaded_files> into messages"]:::middleware
        MW3["3: DanglingToolCallMiddleware<br/>· wrap_model_call<br/>· Patch missing ToolMessages"]:::middleware
        MW4["4: GuardrailMiddleware<br/>· Pre-execution auth<br/>· OAP / Allowlist / Custom"]:::middleware
        MW5["5: SandboxAuditMiddleware<br/>· wrap_tool_call<br/>· Bash command classification (block/warn/pass)"]:::middleware
        MW6["6: ToolErrorHandlingMiddleware<br/>· wrap_tool_call<br/>· Exception → ToolMessage"]:::middleware
        MW7["7: LLMErrorHandlingMiddleware<br/>· wrap_model_call<br/>· Retry ×3 · Circuit breaker (5/60s)<br/>· Error classification"]:::middleware
        MW8["8: SummarizationMiddleware<br/>· before_model<br/>· Token-compression · Skill rescue"]:::middleware
        MW9["9: TodoMiddleware<br/>· before/after_model<br/>· Context-loss detection · Premature-exit prevention"]:::middleware
        MW10["10: TokenUsageMiddleware<br/>· after_model<br/>· Input/output/total token logging"]:::middleware
        MW11["11: TitleMiddleware<br/>· after_model<br/>· LLM-based title · Fallback (first 50 chars)"]:::middleware
        MW12["12: MemoryMiddleware<br/>· after_agent<br/>· Debounced fact extraction (30s)"]:::middleware
        MW13["13: ViewImageMiddleware<br/>· before_model<br/>· Inject base64 image as HumanMessage"]:::middleware
        MW14["14: DeferredToolFilterMiddleware<br/>· wrap_model/tool_call<br/>· Strip deferred MCP tools · Block unpromoted calls"]:::middleware
        MW15["15: SubagentLimitMiddleware<br/>· after_model<br/>· Truncate task tool calls to max 3"]:::middleware
        MW16["16: LoopDetectionMiddleware<br/>· after_model<br/>· Hash-based (≥5 same multiset → stop)<br/>· Frequency-based (≥50 same tool → stop)"]:::middleware
        MW17["17: ClarificationMiddleware<br/>· wrap_tool_call<br/>· Intercept ask_clarification → Command(goto=END)"]:::middleware

        MW0 --> MW1 --> MW2 --> MW3 --> MW4 --> MW5 --> MW6 --> MW7 --> MW8 --> MW9 --> MW10 --> MW11 --> MW12 --> MW13 --> MW14 --> MW15 --> MW16 --> MW17
    end

    %% ===== Subagent System =====
    subgraph SubagentSystem["Subagent System"]
        direction TB
        RegBuiltin["Built-in Subagents<br/>· general-purpose<br/>· bash"]:::subagent
        RegCustom["Custom Subagents<br/>· From config.subagents.custom_agents"]:::subagent
        Registry["SubagentRegistry<br/>· get_subagent_config(name)<br/>· get_available_subagent_names()"]:::infra

        ExeCreate["_create_agent()<br/>· Subset middleware chain<br/>· (no Uploads/Summary/Todo/Memory)"]:::subagent
        ExeSync["execute(task)<br/>· Sync wrapper<br/>· Isolated event loop"]:::subagent
        ExeAsync["execute_async(task)<br/>· Thread pools (3 workers each)<br/>· Timeout · Cancel event"]:::subagent

        GP["general-purpose Agent<br/>· All tools (no task/clarify)<br/>· Max 100 turns · 15 min"]:::subagent
        Bash["bash Agent<br/>· Sandbox tools only<br/>· Max 60 turns · 5 min"]:::subagent

        Registry --> RegBuiltin
        Registry --> RegCustom
        ExeCreate --> GP
        ExeCreate --> Bash
    end

    %% ===== LLM Processing Loop =====
    subgraph LLMLoop["LLM Processing Loop"]
        direction TB
        LoopStart["invoke model"]:::infra
        LoopCheck["Check response"]:::infra
        LoopTools["Execute tool calls"]:::tool
        LoopEnd["Return final response"]:::infra

        LoopStart --> LoopCheck
        LoopCheck -->|"tool_calls present"| LoopTools
        LoopCheck -->|"text response"| LoopEnd
        LoopTools --> LoopStart
    end

    %% ===== Connections =====
    UserInput --> MakeAgent
    ThreadStateInput --> LangGraphAgent

    LangGraphAgent --> MiddlewarePipeline
    MiddlewarePipeline --> LLMLoop

    LLMLoop -- "Tool call" --> TaskTool
    TaskTool["task_tool"]:::tool --> Registry
    Registry --> ExeSync
    Registry --> ExeAsync
    ExeAsync --> ExeCreate

    %% Subgraphs connection
    GP -. "inherit parent tools" .-> ToolResolve
    Bash -. "filtered tools" .-> ToolResolve

    %% Legend
    subgraph Legend["Legend"]
        L1["Agent / Business Module"]:::agent
        L2["Middleware"]:::middleware
        L3["Tool"]:::tool
        L4["Infrastructure / Helper"]:::infra
        L5["State / Data"]:::state
        L6["Subagent"]:::subagent
    end
