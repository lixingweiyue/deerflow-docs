# 运行生命周期——"从请求到取消或完成"

## 业务流程图

```mermaid
graph TB
    %% ========== 样式定义 ==========
    classDef start fill:#2ecc71,stroke:#1a9c54,stroke-width:2px,color:#fff,rx:20px,ry:20px
    classDef end fill:#e74c3c,stroke:#c0392b,stroke-width:2px,color:#fff,rx:20px,ry:20px
    classDef process fill:#3498db,stroke:#2176ad,stroke-width:2px,color:#fff
    classDef decision fill:#f39c12,stroke:#d68910,stroke-width:2px,color:#fff,shape:rhombus
    classDef subprocess fill:#9b59b6,stroke:#7d3c98,stroke-width:2px,color:#fff,stroke-dasharray:5
    classDef exception fill:#e67e22,stroke:#ca6f1e,stroke-width:2px,color:#fff,stroke-dasharray:3
    classDef terminal fill:#95a5a6,stroke:#7f8c8d,stroke-width:2px,color:#fff,rx:20px,ry:20px

    %% ========== 流程节点 ==========
    Start([前端发起运行请求]):::start

    %% 阶段1: 运行创建
    subgraph SG1 [阶段1：运行创建]
        direction TB
        ChooseMode{"选择请求模式"}:::decision
        CreateRun["POST /api/threads/{tid}/runs<br/>模块: gateway/routers/thread_runs.py:94-128<br/>职责: 创建运行并立即返回<br/>触发: 前端调用 create API"]:::process
        StreamRun["POST /api/threads/{tid}/runs/stream<br/>模块: gateway/routers/thread_runs.py:101<br/>职责: 创建运行并返回 SSE 流<br/>触发: 前端调用 stream API"]:::process
        ValidateRequest["校验请求参数<br/>模块: gateway/services.py<br/>职责: 验证 assistant_id / input 必填字段<br/>触发: 请求到达"]:::process
        CreateRecord["创建 RunRecord<br/>模块: RunManager deps.py:52<br/>职责: in-memory dict: {run_id, thread_id, status=pending, task=None}<br/>触发: 请求校验通过"]:::process
        UpsertThread["写入 LangGraph Store<br/>模块: services.py:191<br/>职责: Store.put threads/{tid} 元数据<br/>触发: RunRecord 创建"]:::process
        BuildConfig["构建 RunnableConfig<br/>模块: services.py:115<br/>职责: configurable.thread_id / agent_name / context<br/>触发: Store 写入完成"]:::process
        LaunchTask["启动 asyncio.Task<br/>模块: services.py<br/>职责: run_agent run_id agent config input<br/>触发: Config 构建完成"]:::subprocess
    end

    %% 阶段2: 流式传输
    subgraph SG2 [阶段2：流式传输]
        direction TB
        AgentInvoke["Agent 图 ainvoke 执行<br/>模块: make_lead_agent → graph.ainvoke<br/>职责: 完整的 Agent 处理循环<br/>触发: asyncio.Task 启动"]:::subprocess
        StreamToBridge["事件推送至 StreamBridge<br/>模块: StreamBridge deps.py:44<br/>职责: values / messages-tuple / custom / end 事件<br/>触发: Agent 图执行中"]:::process
        SubscribeBridge["订阅 StreamBridge 队列<br/>模块: services.py:355-386<br/>职责: stream_bridge.add_subscriber run_id queue<br/>触发: 流式请求"]:::process
        SSELoop["SSE 消费循环<br/>模块: sse_consumer<br/>职责: format_sse + heartbeat 0.35s + end sentinel<br/>触发: 订阅建立"]:::process
        CheckDisconnect{"客户端<br/>是否断开?"}:::decision
        OnDisconnect{"on_disconnect<br/>策略?"}:::decision
        CancelOnDisconnect["自动取消运行<br/>模块: services.py<br/>职责: status=disconnected → cancel_run<br/>触发: on_disconnect=cancel"]:::exception
        ContinueOnDisconnect["保留运行继续<br/>模块: services.py<br/>职责: status=disconnected 但任务继续<br/>触发: on_disconnect=continue"]:::process
        Heartbeat["发送心跳防止代理超时<br/>模块: sse_consumer<br/>职责: 注释行 :\\n\\n 阻止反向代理超时<br/>触发: 无新事件超过心跳间隔"]:::process
        EmitDone["发送 [DONE] 结束标记<br/>模块: sse_consumer<br/>职责: end sentinel + token 用量<br/>触发: Agent 图执行完成"]:::process
    end

    %% 阶段3: 运行取消
    subgraph SG3 [阶段3：运行取消]
        direction TB
        CancelTrigger{"取消触发来源"}:::decision
        UserCancel["用户点击停止按钮<br/>模块: frontend/src/core/threads/hooks.ts:280<br/>职责: POST /api/threads/{tid}/runs/{rid}/cancel<br/>触发: 前端 UI 交互"]:::process
        TimeoutCancel["运行超时自动取消<br/>模块: services.py 本地模式 120s<br/>职责: 超过时间限制强制停止<br/>触发: 计时器到期"]:::exception
        DisconnectCancel["客户端断开自动取消<br/>模块: services.py<br/>职责: on_disconnect=cancel 策略触发<br/>触发: SSE 连接断开"]:::exception
        CancelRun["取消运行<br/>模块: gateway/routers/thread_runs.py:171-205<br/>职责: cancel_run 处理取消请求<br/>触发: 任一取消来源"]:::subprocess
        ValidateCancel{"运行状态<br/>是否允许取消?"}:::decision
        CancelError([状态不允许取消，返回错误]):::exception
        SendInterrupt["发送 Command goto=END<br/>模块: RunManager.cancel_run<br/>职责: 通过 LangGraph 中断机制打断图执行<br/>触发: 状态校验通过"]:::process
        MarkCancelled["标记状态为 cancelled<br/>模块: RunRecord<br/>职责: running → cancelled 状态转换<br/>触发: 中断发送成功"]:::process
    end

    %% 阶段4: 运行重连/加入
    subgraph SG4 [阶段4：运行重连/加入]
        direction TB
        ReconnectTrigger{"重连触发来源"}:::decision
        PageRefresh["页面刷新/导航回来<br/>模块: frontend/src/core/threads/hooks.ts<br/>职责: reconnectOnMount + sessionStorage run_id<br/>触发: 前端重新挂载"]:::process
        JoinAPI["调用加入 API<br/>模块: gateway/routers/thread_runs.py:208-238<br/>职责: GET /api/threads/{tid}/runs/{rid}/join<br/>触发: 前端重连请求"]:::process
        StreamExisting["加入已有运行流<br/>模块: gateway/routers/thread_runs.py:208<br/>职责: POST /api/threads/{tid}/runs/{rid}/stream 到已有运行<br/>触发: 前端二次订阅"]:::process
        CheckStatus{"检查 RunRecord 状态"}:::decision
        SubscribeExisting["订阅已有 StreamBridge 流<br/>模块: join_run<br/>职责: 从当前进度继续接收事件<br/>触发: 状态=running"]:::process
        ReturnCached["返回缓存结果<br/>模块: join_run<br/>职责: 返回已完成运行的最终状态<br/>触发: 状态=success"]:::process
        ReturnError["返回错误响应<br/>模块: join_run<br/>职责: 告知运行已取消/失败<br/>触发: 状态=cancelled/error"]:::exception
    end

    %% 阶段5: 运行状态终结
    subgraph SG5 [阶段5：运行状态终结]
        direction TB
        CheckFinalStatus{"运行最终状态"}:::decision
        Success["success<br/>Agent 图正常完成"]:::terminal
        Error["error<br/>Agent 执行中发生异常"]:::terminal
        Cancelled["cancelled<br/>用户/系统主动取消"]:::terminal
        Timeout["timeout<br/>超过时间限制"]:::terminal

        %% 成功分支
        SyncTitle["同步线程标题到 Store<br/>模块: services.py:207<br/>职责: 读取 checkpoint 标题写入搜索索引<br/>触发: 状态=success"]:::process

        %% 错误分支
        EmitErrorMessage["StreamBridge 发射错误事件<br/>模块: services.py<br/>职责: 错误信息推送至前端<br/>触发: 状态=error"]:::exception

        %% 取消分支
        CleanupAgent["清理 Agent 状态<br/>模块: RunManager<br/>职责: 释放中断标志、清理 Task 引用<br/>触发: 状态=cancelled"]:::process

        %% 超时分支
        ForceStop["强制停止 Agent 图<br/>模块: services.py<br/>职责: 终止 asyncio.Task + 清理资源<br/>触发: 状态=timeout"]:::exception
    end

    End([运行生命周期结束]):::end

    %% ========== 连接关系 ==========
    Start --> ChooseMode
    ChooseMode -->|创建即返回| CreateRun
    ChooseMode -->|创建+流式| StreamRun

    CreateRun --> ValidateRequest
    StreamRun --> ValidateRequest
    ValidateRequest --> CreateRecord
    CreateRecord --> UpsertThread
    UpsertThread --> BuildConfig
    BuildConfig --> LaunchTask
    LaunchTask --> AgentInvoke

    AgentInvoke --> StreamToBridge

    StreamRun --> SubscribeBridge
    SubscribeBridge --> SSELoop
    SSELoop --> CheckDisconnect
    CheckDisconnect -->|是| OnDisconnect
    OnDisconnect -->|cancel| CancelOnDisconnect
    OnDisconnect -->|continue| ContinueOnDisconnect
    CheckDisconnect -->|否| Heartbeat
    Heartbeat --> SSELoop
    StreamToBridge --> SSELoop
    SSELoop -->|Agent完成| EmitDone

    CancelTrigger --> UserCancel
    CancelTrigger --> TimeoutCancel
    CancelTrigger --> DisconnectCancel
    UserCancel --> CancelRun
    TimeoutCancel --> CancelRun
    DisconnectCancel --> CancelRun
    CancelRun --> ValidateCancel
    ValidateCancel -->|running/pending| SendInterrupt
    ValidateCancel -->|其他状态| CancelError
    SendInterrupt --> MarkCancelled
    MarkCancelled --> CheckFinalStatus

    ReconnectTrigger --> PageRefresh
    ReconnectTrigger --> JoinAPI
    ReconnectTrigger --> StreamExisting
    PageRefresh --> JoinAPI
    JoinAPI --> CheckStatus
    StreamExisting --> CheckStatus
    CheckStatus -->|running| SubscribeExisting
    CheckStatus -->|success| ReturnCached
    CheckStatus -->|cancelled/error| ReturnError

    CheckFinalStatus -->|success| Success
    CheckFinalStatus -->|error| Error
    CheckFinalStatus -->|cancelled| Cancelled
    CheckFinalStatus -->|timeout| Timeout

    Success --> SyncTitle
    Error --> EmitErrorMessage
    Cancelled --> CleanupAgent
    Timeout --> ForceStop

    SyncTitle --> End
    EmitErrorMessage --> End
    CleanupAgent --> End
    ForceStop --> End
    ReturnCached --> End
    ReturnError --> End
    EmitDone --> End
    CancelOnDisconnect --> CancelRun
    ContinueOnDisconnect --> SSELoop
```

## 流程说明

| 阶段 | 职责模块 | 关键文件 | 说明 |
|------|---------|---------|------|
| 阶段1 | Gateway API | `services.py:256` + `thread_runs.py:94-128` | 请求校验、RunRecord 创建、Agent Task 启动 |
| 阶段2 | StreamBridge + SSE | `services.py:355-386` + `deps.py:44` | 事件桥接、SSE 消费、心跳维持、断连处理 |
| 阶段3 | 取消管理 | `thread_runs.py:171-205` + `deps.py:52` | 多来源取消触发、状态校验、图中断 |
| 阶段4 | 重连/加入 | `thread_runs.py:208-238` | 运行状态检查、已有流订阅、缓存返回 |
| 阶段5 | 终态处理 | `services.py:207` + 各中间件 | 标题同步、错误传播、资源清理 |

### 运行状态转换表

| 状态 | 触发条件 | 下一状态 | 清理动作 |
|------|---------|---------|---------|
| `pending` | 运行已创建，Task 尚未启动 | `running` | — |
| `running` | Agent ainvoke 活跃中 | `success` / `error` / `cancelled` | — |
| `success` | Agent 图正常完成 | 终态 | `_sync_thread_title_after_run` |
| `error` | Agent 执行中发生异常 | 终态 | StreamBridge 错误事件 |
| `cancelled` | 用户/系统发起取消 | 终态 | Agent 图中断 |
| `timeout` | 超过时间限制(本地120s可配置) | 终态 | 强制停止 Task |
| `disconnected` | 客户端 SSE 断开 | 取决于策略 | 可能触发 `cancel` 或 `continue` |
