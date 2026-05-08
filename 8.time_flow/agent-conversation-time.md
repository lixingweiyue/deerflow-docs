# Agent 对话——时序图

## 参与方说明

| 参与方 | 类型 | 说明 |
|--------|------|------|
| User | 外部 | 最终用户 |
| Frontend/IM | 客户端 | Web UI (`frontend/src/core/threads/hooks.ts`) 或 IM Channel (`backend/app/channels/`) |
| Gateway API | 服务端 | FastAPI 网关 (`backend/app/gateway/routers/thread_runs.py`) |
| RunManager | 内存组件 | 运行状态管理器 (`backend/app/gateway/deps.py:52`) |
| StreamBridge | 内存组件 | 事件桥接分发器 (`backend/app/gateway/deps.py:44`) |
| LangGraph Agent | 运行时 | Agent 图执行 (`harness/deerflow/agents/lead_agent/agent.py`) |
| Middleware Chain | 中间件 | 18个中间件链 (`harness/deerflow/agents/middlewares/`) |
| Sandbox | 沙箱 | 工具执行环境 (`harness/deerflow/sandbox/`) |
| LLM Provider | 外部 | LLM API 提供商 |

## 时序图

```mermaid
sequenceDiagram
    participant User as 用户
    participant FE as Frontend/IM
    participant GW as Gateway API
    participant RM as RunManager
    participant SB as StreamBridge
    participant AG as LangGraph Agent
    participant MW as Middleware Chain
    participant SBX as Sandbox
    participant LLM as LLM Provider

    Note over User,LLM: ===== 阶段1：消息提交 =====
    User->>FE: 输入文本消息 (+ 可选文件)
    activate FE
    FE->>FE: sendMessage() 验证输入
    FE->>FE: uploadFiles() 上传文件至虚拟路径
    FE->>FE: 构建载荷 { messages, config, context }
    FE->>GW: POST /api/threads/{tid}/runs/stream<br/>[同步 HTTP POST]
    deactivate FE
    activate GW

    Note over GW,LLM: ===== 阶段2：运行创建 =====
    GW->>GW: create_run() 解析 Agent 工厂
    GW->>GW: build_run_config() 构建 RunnableConfig
    GW->>RM: RunManager.create_run()
    RM-->>GW: RunRecord { run_id, status="pending" }
    GW->>GW: _upsert_thread_in_store() 写入 LangGraph Store
    GW->>GW: asyncio.create_task(run_agent())
    GW->>RM: RunRecord.task = Task 引用

    Note over GW,LLM: ===== 阶段3：流式订阅建立 =====
    GW->>SB: stream_bridge.add_subscriber(run_id, queue)
    GW-->>FE: StreamingResponse(sse_consumer)
    activate FE
    FE->>FE: useStream() 建立 SSE 连接

    Note over GW,LLM: ===== 阶段4：Agent 初始化 =====
    GW->>AG: run_agent() → make_lead_agent()
    activate AG
    AG->>AG: _resolve_model_name() 解析模型
    AG->>AG: create_chat_model() 实例化 LLM 客户端
    AG->>AG: _build_middlewares() 构建18个中间件
    AG->>AG: get_available_tools() 获取工具列表
    AG->>AG: apply_prompt_template() 组装系统提示词

    Note over AG,LLM: ===== 阶段5：LLM 处理循环 =====
    loop 工具调用循环
        AG->>MW: before_model 中间件钩子
        activate MW
        MW->>MW: Summarization: 检查 Token 数
        MW->>MW: DanglingToolCall: 修复缺失 ToolMessage
        MW->>MW: Clarification: 拦截 ask_clarification
        MW-->>AG: 处理后的状态
        deactivate MW

        AG->>LLM: model.invoke(messages) [同步 API 调用]
        activate LLM
        LLM-->>AG: { text_response } 或 { tool_calls: [...] }
        deactivate LLM

        alt LLM 调用失败
            AG->>MW: LLMErrorMiddleware 拦截
            activate MW
            MW->>LLM: 指数退避重试 (最多3次)
            LLM-->>MW: 重试结果
            MW-->>AG: 重试成功返回 / 重试耗尽抛出异常
            deactivate MW
        end

        alt 返回 tool_calls
            AG->>MW: after_model 中间件钩子
            activate MW
            MW->>MW: SubagentLimit: 检查并发数 ≤ 3
            MW->>MW: LoopDetection: 检测重复模式
            MW->>MW: TokenUsage: 记录用量
            MW-->>AG: 中间件处理完成
            deactivate MW

            loop 遍历每个 tool_call
                AG->>SBX: 执行工具 (bash/read_file/write_file/...)
                activate SBX
                SBX->>SBX: validate_local_tool_path() 安全检查
                SBX->>SBX: ensure_sandbox_initialized()
                SBX->>SBX: 执行工具并截断输出
                SBX-->>AG: 工具执行结果
                deactivate SBX
            end
            AG->>AG: 追加 ToolMessage 到消息历史
        else 返回 text_response
            AG->>AG: 无 tool_calls，准备结束
        end
    end

    Note over AG,SB: ===== 阶段6：事件流推送 =====
    AG->>SB: StreamBridge.emit(event, data)
    activate SB
    SB->>SB: 向所有订阅者队列推送事件
    SB-->>GW: sse_consumer 从队列取出事件
    GW-->>FE: SSE 帧: "event: {type}\ndata: {json}\n\n"
    deactivate SB

    Note over FE,User: ===== 阶段7：前端渲染 =====
    FE->>FE: 解析 events:
    FE->>FE: "messages-tuple" → AI text deltas
    FE->>FE: "values" → title/messages/artifacts 快照
    FE->>FE: "custom" → task_running / llm_retry 元数据
    FE-->>User: 渲染流式响应

    Note over AG,LLM: ===== 阶段8：运行后处理 =====
    AG->>MW: after_agent 中间件钩子
    activate MW
    MW->>MW: TitleMiddleware: 生成/回退线程标题
    MW->>MW: MemoryMiddleware: 排队记忆更新 (防抖30s)
    MW->>MW: TokenUsage: 统计总用量
    MW-->>AG: 后处理完成
    deactivate MW

    AG->>SB: StreamBridge.emit("end", {usage: {...}})
    activate SB
    SB-->>GW: end sentinel → "[DONE]\n\n"
    GW-->>FE: SSE [DONE] 标记
    FE-->>User: 显示完整响应 + Token 用量
    deactivate SB

    AG-->>GW: run_agent() 完成
    deactivate AG
    GW->>RM: 更新 RunRecord.status = "success"
    GW-->>FE: HTTP 连接关闭
    deactivate GW
    deactivate FE

    Note over User,LLM: ===== 异常场景：客户端断开 =====
    alt 客户端 SSE 断开
        FE-->>GW: HTTP 连接断开
        GW->>GW: sse_consumer 检测到 disconnect
        alt on_disconnect = "cancel"
            GW->>RM: RunManager.cancel_run(run_id)
            RM->>AG: Command(goto=END) 中断图执行
            AG-->>RM: 中断确认
            RM-->>GW: status = "cancelled"
        else on_disconnect = "continue"
            GW->>GW: 设置 RunRecord.status = "disconnected"
            GW->>GW: run_agent() 继续后台执行
        end
    end

    Note over User,LLM: ===== 异常场景：LLM 持续失败 =====
    alt LLM 重试耗尽 (3次均失败)
        LLM-->>AG: 返回认证错误 / 配额错误
        AG->>MW: LLMErrorMiddleware 判定为不可重试
        MW-->>AG: 标记 error
        AG->>SB: StreamBridge.emit("error", {message: "LLM failed"})
        AG-->>GW: run_agent() 抛出异常
        GW->>RM: 更新 RunRecord.status = "error"
        GW-->>FE: SSE error 事件 → 前端显示错误提示
    end
```

## 核心接口清单

| 调用方向 | 接口/方法 | 核心参数 | 返回结果 | 同步/异步 |
|---------|----------|---------|---------|----------|
| FE → GW | POST /runs/stream | thread_id, messages, config, context, on_disconnect | StreamingResponse (SSE) | 同步建立连接，异步流式 |
| GW → RM | create_run() | thread_id, request | RunRecord { run_id, status, task } | 同步 |
| GW → GW | build_run_config() | context 字典, thread_id | RunnableConfig | 同步 |
| GW → Store | _upsert_thread_in_store() | thread_id, metadata | Store 写入结果 | 同步 |
| GW → SB | add_subscriber() | run_id, queue | 无 | 同步 |
| GW → AG | run_agent() | run_id, agent, config, input | Agent 执行完成 | 异步 (asyncio.Task) |
| AG → MW | before_model() | messages, state | 处理后的 state | 同步 |
| AG → LLM | model.invoke() | messages | text_response / tool_calls | 同步 |
| AG → SBX | execute_tool() | tool_name, tool_args | 工具执行结果 | 同步 |
| AG → SB | emit() | event_type, data | 无 | 同步 |
| SB → GW | sse_consumer() | run_id | SSE 帧迭代器 | 异步生成器 |
| GW → RM | cancel_run() | run_id | 中断确认 | 同步 |
