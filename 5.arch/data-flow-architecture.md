# 数据流架构

```mermaid
---
title: DeerFlow Data Flow — End-to-End Run Lifecycle
---
sequenceDiagram
    participant U as User
    participant FE as Frontend (Next.js)
    participant NG as Nginx (:2026)
    participant GW as Gateway API (:8001)
    participant MG as RunManager
    participant SB as StreamBridge
    participant AG as LangGraph Agent
    participant MW as Middleware Chain
    participant LLM as LLM Provider
    participant TK as Tool/Sandbox
    participant ST as LangGraph Store
    participant CP as Checkpointer
    participant FS as Filesystem

    U->>FE: Type message + optional files
    Note over FE: sendMessage() at hooks.ts:326

    alt Has file attachments
        FE->>GW: POST /api/threads/{tid}/uploads
        GW->>FS: Write uploaded files to user-data/uploads/
        GW-->>FE: {success, files: [{virtual_path, filename}]}
    end

    FE->>NG: POST /api/threads/{tid}/runs/stream
    NG->>GW: Rewrite to gateway:8001

    Note over GW: services.py:256 start_run()
    GW->>MG: create_run(thread_id) → RunRecord
    GW->>ST: _upsert_thread_in_store()
    Note over ST: Store entry: {thread_id, metadata, status, updated_at}
    ST-->>GW: Store key confirmed

    GW->>SB: Subscribe run_id → queue
    SB-->>GW: Subscriber registered

    GW->>AG: asyncio.create_task(run_agent())
    Note over AG: agent.py:307 make_lead_agent()

    AG->>AG: _resolve_model_name() → model
    AG->>AG: create_chat_model() → LLM instance
    AG->>AG: get_available_tools() → tool list
    AG->>AG: apply_prompt_template() → system prompt
    Note over AG: prompt.py:706: soul + memory + skills + deferred tools

    AG->>MW: Enter middleware chain
    Note over MW: before_model hooks execute

    MW->>AG: Pass processed messages to model

    LLMLoop->>+LLM: model.invoke(messages)
    Note over LLM: with thinking/reasoning config

    alt LLM returns text response
        LLM-->>-AG: AIMessage(content="Final response")
        AG->>MW: after_model hooks
        Note over MW: TokenUsage, Title, Memory, LoopDetection
        MW->>MW: Summarization check → compress if needed

        AG->>SB: StreamEvent("values", {messages, title})
        AG->>SB: StreamEvent("messages-tuple", delta)
        SB->>GW: Forward events to subscriber queue

        GW->>NG: sse_consumer() → SSE frames
        NG->>FE: Event stream
        Note over FE: useStream.onUpdateEvent → render response

    else LLM returns tool_calls
        LLM-->>-AG: AIMessage(content="", tool_calls=[...])

        loop For each tool_call
            AG->>MW: before_tool hooks
            Note over MW: SandboxAudit, Guardrail

            AG->>TK: Execute tool (e.g., bash_tool)
            Note over TK: sandbox/tools.py:1222

            TK->>FS: execute_command("ls -la")
            FS-->>TK: stdout/stderr string

            TK->>TK: Mask host paths, truncate output
            TK-->>AG: ToolMessage(content, tool_call_id)

            AG->>MW: after_tool hooks
            Note over MW: ToolError, ViewImage
        end

        AG->>AG: Continue LLM loop with tool results
        AG->>LLM: model.invoke(messages + tool_results)
    end

    Note over AG: Loop continues until final text response

    par Post-processing
        AG->>MW: TitleMiddleware → generate thread title
        MW-->>CP: Write checkpoint with title

        AG->>MW: MemoryMiddleware → queue facts
        MW-->>FS: Debounced write to memory.json

        AG->>ST: _sync_thread_title_after_run()
        ST-->>ST: Update thread metadata
    end

    AG->>SB: StreamEvent("end", {usage})
    SB->>GW: End sentinel

    Note over MG: RunRecord.status = "success"

    par Cleanup
        GW->>SB: Remove subscriber
        GW->>MG: Release run_id
    end

    Note over NG: SSE stream closes gracefully
    FE-->>U: Display complete response + artifacts

    alt User requests clarification
        AG->>MW: ClarificationMiddleware intercepts
        MW->>AG: Command(goto=END)
        AG-->>SB: StreamEvent("custom", {type:"clarification"})
    end

    alt Run cancelled by user
        U->>FE: Click stop button
        FE->>NG: POST /api/threads/{tid}/runs/{rid}/cancel
        NG->>GW: cancel_run()
        GW->>MG: cancel_run(run_id)
        MG->>AG: Send interrupt signal
        AG-->>SB: StreamEvent("end", {status:"cancelled"})
    end
