# 运行生命周期——时序图

## 参与方说明

| 参与方 | 类型 | 说明 |
|--------|------|------|
| Frontend | 客户端 | Web UI (`frontend/src/core/threads/hooks.ts`) |
| Gateway API | 服务端 | FastAPI 路由层 (`backend/app/gateway/routers/thread_runs.py`) |
| RunManager | 内存组件 | 运行状态管理 (`backend/app/gateway/deps.py:52`) |
| StreamBridge | 内存组件 | 事件桥接分发 (`backend/app/gateway/deps.py:44`) |
| LangGraph Agent | 运行时 | Agent 图 (`harness/deerflow/agents/lead_agent/`) |
| LangGraph Store | 存储 | 线程元数据持久化 |
| Checkpointer | 存储 | 运行检查点 (SQLite/Postgres/InMemory) |

## 时序图

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant GW as Gateway API
    participant RM as RunManager
    participant SB as StreamBridge
    participant AG as LangGraph Agent
    participant STORE as LangGraph Store
    participant CP as Checkpointer

    Note over FE,CP: ===== 阶段1：运行创建 =====
    FE->>GW: POST /api/threads/{tid}/runs/stream<br/>{ assistant_id, input, config, context }
    activate FE
    activate GW
    GW->>GW: create_run() 校验请求参数
    GW->>RM: RunManager.create_run()
    activate RM
    RM->>RM: RunRecord { run_id, thread_id, status="pending", task=None }
    RM-->>GW: run_id
    deactivate RM

    GW->>GW: _upsert_thread_in_store() 写入线程元数据
    GW->>STORE: Store.put(("threads",), tid, metadata)
    STORE-->>GW: 写入确认

    GW->>GW: build_run_config() 构建 RunnableConfig
    GW->>AG: asyncio.create_task(run_agent(run_id, agent, config, input))
    activate AG
    AG->>AG: make_lead_agent() 初始化 Agent
    GW->>RM: RunRecord.task = Task 引用
    GW-->>FE: HTTP 200 OK + run_id

    Note over FE,SB: ===== 阶段2：流式订阅建立 =====
    GW->>SB: stream_bridge.add_subscriber(run_id, queue)
    activate SB
    GW-->>FE: StreamingResponse(sse_consumer(run_id))
    FE->>FE: useStream() 建立 SSE 连接

    Note over AG,CP: ===== 阶段3：Agent 执行与事件流 =====
    loop Agent 图执行循环
        AG->>AG: 中间件钩子 → LLM 调用 → 工具执行
        AG->>SB: emit("values", { title, messages, artifacts })
        SB->>SB: 推送至订阅者队列
        SB-->>GW: sse_consumer 取出事件
        GW-->>FE: SSE 帧: event: values → 更新 UI
    end

    Note over AG,CP: ===== 阶段4：Agent 完成 =====
    AG->>AG: after_agent 中间件钩子
    AG->>AG: TitleMiddleware: 生成线程标题
    AG->>GW: _sync_thread_title_after_run()
    GW->>STORE: Store.patch(("threads",), tid, { title })
    STORE-->>GW: 更新确认

    AG->>SB: emit("end", { usage: {input, output, total} })
    SB-->>GW: end sentinel → "[DONE]\n\n"
    GW-->>FE: SSE [DONE] → 显示 Token 用量
    AG->>CP: 保存检查点状态
    AG-->>GW: run_agent() 完成
    deactivate AG
    GW->>RM: RunRecord.status = "success"
    GW-->>FE: HTTP 连接关闭
    deactivate FE
    deactivate GW

    Note over FE,CP: ===== 阶段5：运行取消 =====
    FE->>GW: POST /api/threads/{tid}/runs/{rid}/cancel<br/>[用户点击停止按钮]
    activate GW
    GW->>RM: RunManager.cancel_run(run_id)
    activate RM
    RM->>RM: 检查 RunRecord.status
    alt status = "running" / "pending"
        RM->>RM: 设置 cancel 标志
        RM->>AG: Command(goto=END) / 中断图执行
        AG->>AG: 捕获中断 → 停止当前操作
        AG-->>RM: 中断确认
        RM->>RM: RunRecord.status = "cancelled"
        RM-->>GW: 取消成功
    else status = "success" / "error"
        RM-->>GW: 返回错误: 运行已结束
    end
    deactivate RM
    GW-->>FE: { status: "cancelled" }
    deactivate GW

    Note over FE,CP: ===== 阶段6：运行重连/加入 =====
    FE->>GW: GET /api/threads/{tid}/runs/{rid}/join<br/>[页面刷新/导航回来]
    activate GW
    GW->>RM: 检查 RunRecord.status
    activate RM
    alt status = "running"
        RM-->>GW: 运行仍在进行中
        GW->>SB: 订阅已有 StreamBridge 队列
        SB-->>GW: 从当前位置推送剩余事件
        GW-->>FE: StreamingResponse (重连成功)
    else status = "success"
        RM-->>GW: 运行已完成
        GW-->>FE: 返回缓存的最终结果
    else status = "cancelled" / "error"
        RM-->>GW: 运行已终止
        GW-->>FE: 返回错误: 运行已 {status}
    end
    deactivate RM
    deactivate GW

    Note over FE,CP: ===== 异常场景：客户端断开 =====
    alt 客户端 SSE 连接断开
        FE-->>GW: HTTP 连接断开
        GW->>GW: sse_consumer 检测到 disconnect
        alt on_disconnect = "cancel"
            GW->>RM: cancel_run(run_id)
            RM->>AG: Command(goto=END) 中断
            AG-->>RM: 中断确认
            RM->>RM: status = "cancelled"
        else on_disconnect = "continue"
            GW->>RM: status = "disconnected"
            Note right of GW: Agent 继续在后台执行<br/>事件仍推送到 StreamBridge<br/>客户端可通过 join API 重连
        end
    end

    Note over FE,CP: ===== 异常场景：运行超时 =====
    alt 运行超过时间限制
        GW->>GW: 超时检测 (本地模式默认 120s，可配置)
        GW->>RM: cancel_run(run_id)
        RM->>AG: 强制停止 asyncio.Task
        AG-->>RM: Task 终止
        RM->>RM: status = "timeout"
        GW-->>FE: SSE error 事件: { status: "timeout" }
    end

    Note over FE,CP: ===== 异常场景：Agent 执行异常 =====
    alt Agent 图执行中发生未捕获异常
        AG->>AG: 异常被中间件链捕获 (LLMError/ToolError/SandboxAudit)
        AG->>SB: emit("error", { message, stack_trace })
        SB-->>GW: SSE error 事件
        GW-->>FE: 显示错误提示
        AG-->>GW: run_agent() 抛出异常
        GW->>RM: status = "error"
    end
```

## 核心接口清单

| 调用方向 | 接口/方法 | 核心参数 | 返回结果 | 同步/异步 |
|---------|----------|---------|---------|----------|
| FE → GW | POST /runs/stream | assistant_id, input, config, context | StreamingResponse (SSE) | 同步建立，异步流式 |
| GW → RM | create_run() | thread_id, request | RunRecord { run_id, status } | 同步 |
| GW → STORE | _upsert_thread_in_store() | tid, metadata | 写入确认 | 同步 |
| GW → AG | run_agent() | run_id, agent, config, input | Agent 执行完成 | 异步 (asyncio.Task) |
| GW → SB | add_subscriber() | run_id, queue | 无 | 同步 |
| AG → SB | emit() | event_type, data | 无 | 同步 |
| SB → GW | sse_consumer() | run_id | SSE 帧迭代器 | 异步生成器 |
| GW → STORE | _sync_thread_title_after_run() | thread_id | 更新确认 | 异步 |
| FE → GW | POST /runs/{rid}/cancel | thread_id, run_id | { status: "cancelled" } | 同步 |
| FE → GW | GET /runs/{rid}/join | thread_id, run_id | StreamingResponse / 缓存结果 / 错误 | 同步 |

## 运行状态转换

| 状态 | 触发事件 | 下一状态 | 清理动作 |
|------|---------|---------|---------|
| `pending` | run_agent() 开始执行 | `running` | — |
| `running` | Agent 图正常完成 | `success` | 标题同步、记忆排队 |
| `running` | 用户取消 / on_disconnect=cancel | `cancelled` | 图中断 |
| `running` | 超时检测触发 | `timeout` | 强制停止 Task |
| `running` | 未捕获异常 | `error` | 错误事件推送 |
| `running` | 客户端断开 / on_disconnect=continue | `disconnected` | 无，继续后台执行 |
| `disconnected` | Agent 完成 | `success` | 正常后处理 |
| `disconnected` | Agent 异常 | `error` | 错误事件推送 |
