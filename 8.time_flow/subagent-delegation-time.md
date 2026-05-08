# 子 Agent 委派——时序图

## 参与方说明

| 参与方 | 类型 | 说明 |
|--------|------|------|
| Lead Agent | 运行时 | 主导 Agent 图 (`harness/deerflow/agents/lead_agent/`) |
| task_tool | 工具 | 子 Agent 委派工具 (`harness/deerflow/tools/builtins/task_tool.py`) |
| Subagent Registry | 配置 | 子 Agent 注册表 (`harness/deerflow/subagents/registry.py`) |
| SubagentExecutor | 执行器 | 子 Agent 执行引擎 (`harness/deerflow/subagents/executor.py`) |
| ThreadPoolExecutor | 线程池 | 调度/执行/事件循环隔离 (各3 worker) |
| SubagentLimit MW | 中间件 | 并发上限控制 (`middlewares/subagent_limit_middleware.py`) |
| Sub Agent | 子运行时 | general-purpose / bash / custom Agent |
| Sandbox | 沙箱 | 子 Agent 工具执行环境 |
| StreamBridge | 事件桥 | 事件分发 (`backend/app/gateway/deps.py:44`) |
| Gateway API | 服务端 | 将事件推送至前端 |
| Frontend | 客户端 | 接收并展示子 Agent 进度 |

## 时序图

```mermaid
sequenceDiagram
    participant LA as Lead Agent
    participant TT as task_tool
    participant REG as Subagent Registry
    participant LIM as SubagentLimit MW
    participant SE as SubagentExecutor
    participant TP as ThreadPoolExecutor
    participant SA as Sub Agent
    participant SBX as Sandbox
    participant SB as StreamBridge
    participant GW as Gateway API
    participant FE as Frontend

    Note over LA,FE: ===== 阶段1：主导 Agent 识别并决定委派 =====
    LA->>LA: LLM 推理判断任务可并行化
    LA->>LA: 根据 prompt.py 指导分解子任务
    LA->>TT: 返回 tool_call: task(subagent_type, description, subagent_path)

    Note over TT,REG: ===== 阶段2：task_tool 配置解析 =====
    activate TT
    TT->>REG: get_subagent_config(subagent_type)
    activate REG
    REG->>REG: 优先级查找:
    REG->>REG: 1. 内置 Agent (general-purpose, bash)
    REG->>REG: 2. 自定义 Agent (config.subagents.custom_agents[])
    REG-->>TT: SubagentConfig { timeout, max_turns, model, skills, tools }
    deactivate REG

    TT->>TT: 过滤可用工具列表
    alt Agent 配置包含 tools 白名单
        TT->>TT: tools_allowlist ∩ subagent_config.tools
    else bash 子 Agent
        TT->>TT: 仅允许 bash/ls/read_file/write_file/str_replace
    end
    TT->>TT: 禁止嵌套工具: task / ask_clarification / present_files

    Note over LIM,TP: ===== 阶段3：并发控制 =====
    TT->>LIM: 请求委派 (触发 SubagentLimit 中间件)
    activate LIM
    LIM->>LIM: 检查当前并发子 Agent 数
    alt 并发数 ≥ 3
        LIM-->>TT: 拒绝: TooManySubagentsError
        TT-->>LA: 返回 ToolMessage: 委派失败
        Note over LA: Lead Agent 收到失败后自行处理
    else 并发数 < 3
        LIM->>LIM: 登记新的委派请求
        LIM-->>TT: 放行
        deactivate LIM
        TT->>SE: execute_async(task_description)
        deactivate TT
    end

    activate SE
    SE->>TP: 分配工作线程 (scheduler_pool 3 worker)
    activate TP
    TP-->>SE: 线程分配完成
    SE->>SE: 设置超时定时器 (asyncio.wait_for)
    SE->>SE: 创建 cancel_event

    Note over SE,SBX: ===== 阶段4：子 Agent 图创建 =====
    SE->>SE: _create_agent() 构建子 Agent 图
    SE->>SE: build_subagent_runtime_middlewares()
    Note right of SE: 精简中间件链(6个):<br/>ThreadData → Sandbox →<br/>DanglingToolCall → LLMError →<br/>SandboxAudit → ToolError<br/>(无 Uploads/Summarization/Todo/Title/Memory)
    SE->>SE: 注入过滤后的工具列表
    SE->>SA: 子 Agent 图就绪

    Note over SA,SBX: ===== 阶段5：子 Agent 执行循环 =====
    SE->>SA: ainvoke({messages: [{role: human, content: task_description}]})
    activate SA

    loop 子 Agent LLM 循环
        SA->>LLM: model.invoke(messages) [同步调用]
        activate LLM
        LLM-->>SA: text_response 或 tool_calls
        deactivate LLM

        alt 返回 tool_calls
            SA->>SBX: 执行工具调用
            activate SBX
            SBX->>SBX: 安全检查 + 执行 + 截断输出
            SBX-->>SA: 工具结果
            deactivate SBX
            SA->>SA: 追加 ToolMessage → 继续循环
        else 返回 text_response
            SA->>SA: 无 tool_calls，准备结束
        end
    end

    alt 子 Agent 超时
        SE->>SE: cancel_event.set() (超时定时器触发)
        SE->>SA: 协程中断
        SA-->>SE: TimeoutError
        SE->>SE: SubagentResult { status: TIMED_OUT }
    else 子 Agent 执行成功
        SA-->>SE: text_response
        deactivate SA
        SE->>SE: SubagentResult { status: COMPLETED, result_text }
    else 子 Agent 执行失败
        SA-->>SE: Exception
        SE->>SE: SubagentResult { status: FAILED, error }
    end

    Note over SE,FE: ===== 阶段6：结果传播 =====
    SE->>SE: 释放沙箱资源
    SE-->>TT: 返回 SubagentResult
    deactivate SE
    deactivate TP

    TT->>TT: 构建 ToolMessage
    TT->>TT: content = "Subagent {task_id} completed with status: {status}\n\n{result_text}"

    alt 结果通过 StreamBridge 可见
        TT->>SB: emit("custom", {event: "subagent_result", ...})
        activate SB
        SB-->>GW: SSE 事件
        GW-->>FE: 前端显示子 Agent 进度
        deactivate SB
    end

    TT-->>LA: 返回 ToolMessage {role: tool, content, tool_call_id}
    activate LA
    LA->>LA: 将子 Agent 结果注入消息历史

    Note over LA,FE: ===== 阶段7：主导 Agent 综合结果 =====
    alt 还有更多子任务委派
        LA->>TT: 再次调用 task() 委派下一个子任务
    else 所有子任务完成
        LA->>LLM: model.invoke() 综合所有子 Agent 结果
        activate LLM
        LLM-->>LA: 最终响应文本
        deactivate LLM
        LA->>LA: 继续正常对话流程
        LA->>SB: emit("values", {messages: [...], ...})
        SB-->>GW: SSE → FE 展示最终响应
    end
    deactivate LA

    Note over LA,FE: ===== 异常场景：子 Agent 嵌套委派 =====
    alt 子 Agent 尝试调用 task() 进行嵌套委派
        SA->>TT: task(subagent_type, description)
        TT->>TT: 检查 disallowed tools 列表
        TT-->>SA: 拒绝: task 工具在子 Agent 中被禁用
        SA->>SA: 收到错误 ToolMessage → 尝试其他方式处理
    end

    Note over LA,FE: ===== 异常场景：并发上限触发 =====
    alt 已有3个子 Agent 在运行
        LA->>TT: task() 请求委派
        TT->>LIM: SubagentLimitMiddleware 检查
        LIM-->>TT: TooManySubagentsError
        TT-->>LA: ToolMessage: "Cannot create more subagents: limit is 3"
        LA->>LA: Lead Agent 收到限制错误 → 可选择等待后重试或串行处理
    end

    Note over LA,FE: ===== 异常场景：子 Agent 超时 =====
    alt 子 Agent 执行超过 timeout_seconds
        SE->>SE: asyncio.wait_for 超时
        SE->>SE: cancel_event.set()
        SE->>SA: 协程取消
        SA-->>SE: CancelledError
        SE->>SE: SubagentResult { status: TIMED_OUT }
        SE-->>TT: 超时结果
        TT->>TT: 构建 ToolMessage (status=TIMED_OUT)
        TT-->>LA: 返回超时 ToolMessage
        LA->>LA: Lead Agent 收到超时 → 可决定重试或向用户报告
    end
```

## 核心接口清单

| 调用方向 | 接口/方法 | 核心参数 | 返回结果 | 同步/异步 |
|---------|----------|---------|---------|----------|
| LA → TT | task_tool() | subagent_type, description, subagent_path | ToolMessage (异步返回) | 同步调用，异步执行 |
| TT → REG | get_subagent_config() | subagent_type | SubagentConfig | 同步 |
| TT → LIM | SubagentLimitMiddleware | 当前并发计数 | 放行 / TooManySubagentsError | 同步 |
| TT → SE | execute_async() | task_description | SubagentResult (Future) | 异步 |
| SE → TP | submit() | coroutine | Future 引用 | 同步 |
| SE → SA | _create_agent() | config, tools | LangGraph 图实例 | 同步 |
| SE → SA | ainvoke() | messages, config | Agent 响应 | 异步 |
| SA → SBX | execute_tool() | tool_name, args | 工具结果 | 同步 |
| TT → SB | emit() | "subagent_result" 事件 | 无 | 同步 |
| SE → SE | cancel_event.set() | — | 协程取消信号 | 同步 |

## 并发模型

| 资源 | 限制 | 强制执行者 | 说明 |
|------|------|-----------|------|
| 并发子 Agent | 3 | SubagentLimitMiddleware | 全局上限，所有类型共享 |
| 调度线程池 | 3 worker | ThreadPoolExecutor | 任务调度队列 |
| 执行线程池 | 3 worker | ThreadPoolExecutor | 实际执行子 Agent 的线程 |
| 事件循环池 | 3 worker | ThreadPoolExecutor | 隔离 asyncio 事件循环 |
| general-purpose 超时 | 1800s (30min) | asyncio.wait_for | 可单独配置 |
| bash 超时 | 300s (5min) | asyncio.wait_for | 纯命令行场景 |
