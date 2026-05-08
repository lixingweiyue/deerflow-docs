# 子 Agent 委派——"Agent 委派复杂任务"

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

    %% ========== 流程节点 ==========
    Start([主导 Agent 识别复杂任务]):::start

    %% 阶段1: 任务分解与委派决策
    subgraph SG1 [阶段1：任务分解与委派决策]
        direction TB
        IdentifySubtasks["识别可并行化子任务<br/>模块: lead_agent 系统提示词<br/>职责: 根据 prompt.py 中的编排指导分解任务<br/>触发: LLM 推理判断"]:::process
        SelectAgentType{"选择子 Agent 类型"}:::decision
        ChooseGeneralPurpose["general-purpose 通用子 Agent<br/>模块: config.subagents.agents.general-purpose<br/>职责: 通用推理 + 工具使用<br/>超时: 1800s(30分钟) / max_turns: 160<br/>触发: 复杂多步骤任务"]:::process
        ChooseBashAgent["bash 命令行子 Agent<br/>模块: config.subagents.agents.bash<br/>职责: 纯命令行操作<br/>超时: 300s(5分钟) / max_turns: 80<br/>触发: 纯脚本执行任务"]:::process
        ChooseCustomAgent["custom 自定义子 Agent<br/>模块: config.subagents.custom_agents[]<br/>职责: 预定义的专用 Agent<br/>触发: 特定领域任务如 analysis"]:::process
    end

    %% 阶段2: task_tool 调用
    subgraph SG2 [阶段2：task_tool 调用]
        direction TB
        CallTaskTool["调用 task 工具<br/>模块: harness/deerflow/tools/builtins/task_tool.py<br/>职责: 接收 subagent_type / description / subagent_path<br/>触发: 主导 Agent 输出 tool_calls"]:::subprocess
        ResolveConfig["解析子 Agent 配置<br/>模块: subagents/registry.py:42<br/>职责: 内置 / 自定义 Agent 优先级查找<br/>触发: task_tool 被调用"]:::process
        FilterTools{"过滤可用工具"}:::decision
        ApplyAllowlist["应用工具白名单<br/>模块: registry.py<br/>职责: tools_allowlist ∩ subagent_config.tools<br/>触发: Agent 配置包含 tools 限制"]:::process
        BlockTools["禁止嵌套工具<br/>模块: task_tool.py<br/>职责: 禁用 task / ask_clarification / present_files<br/>触发: 所有子 Agent"]:::process
        BashFilter["bash 子 Agent 专用工具集<br/>模块: registry.py<br/>职责: 仅允许 bash / ls / read_file / write_file / str_replace<br/>触发: 子 Agent 类型为 bash"]:::process
    end

    %% 阶段3: 并发控制
    subgraph SG3 [阶段3：并发控制]
        direction TB
        CheckConcurrency{"当前并发子 Agent 数<br/>≥ 最大限制(3)?"}:::decision
        RejectTask([拒绝委派，返回错误]):::exception
        AllocateThread["分配工作线程<br/>模块: subagents/executor.py:74-78<br/>职责: ThreadPoolExecutor 调度/执行/事件循环池(各3 worker)<br/>触发: 并发检查通过"]:::process
        SetTimeout["设置超时定时器<br/>模块: executor.py:570<br/>职责: asyncio.wait_for + cancel_event<br/>触发: 子 Agent 启动"]:::process
    end

    %% 阶段4: 子 Agent 执行
    subgraph SG4 [阶段4：子 Agent 执行]
        direction TB
        CreateSubagentGraph["创建子 Agent 图<br/>模块: executor.py:169 _create_agent<br/>职责: 构建精简中间件链(6个 vs 主导18个)<br/>触发: 线程分配完成"]:::subprocess
        SubagentMiddleware["子 Agent 中间件链<br/>模块: executor.py:137<br/>职责: ThreadData → Sandbox → DanglingToolCall → LLMError → SandboxAudit → ToolError<br/>(无 Uploads / Summarization / Todo / Title / Memory)<br/>触发: 图创建"]:::process
        SubagentInvoke["子 Agent ainvoke 执行<br/>模块: executor.py:530-597<br/>职责: 在独立事件循环中执行 task_description<br/>触发: 中间件链构建完成"]:::process
        SubagentLoop{"子 Agent 内部<br/>LLM 循环"}:::decision
        SubagentToolCall["子 Agent 工具调用<br/>模块: sandbox/tools.py<br/>职责: 与主导 Agent 相同的安全检查 + 执行<br/>触发: 子 Agent LLM 输出 tool_calls"]:::process
        SubagentLoop2{"还有更多<br/>tool_calls?"}:::decision
        AppendSubagentTool["追加 ToolMessage 到子 Agent 历史<br/>模块: LangGraph 状态管理<br/>职责: 工具结果注入下一轮 LLM 调用<br/>触发: 工具执行完成"]:::process
    end

    %% 阶段5: 异常处理
    subgraph SG5 [阶段5：异常处理]
        direction TB
        CheckTimeout{"是否超时?"}:::decision
        TimeoutTask["超时取消<br/>模块: executor.py:570<br/>职责: cancel_event.set → 协程中断<br/>触发: 超过 timeout_seconds"]:::exception
        CheckError{"执行是否<br/>发生错误?"}:::decision
        CancelEvent["主动取消<br/>模块: executor.py<br/>职责: cooperative cancellation via cancel_event<br/>触发: 用户/父 Agent 请求取消"]:::exception
        MarkFailed["标记 FAILED<br/>模块: executor.py 状态机<br/>职责: 状态 RUNNING → FAILED<br/>触发: 未处理异常"]:::exception
    end

    %% 阶段6: 结果传播
    subgraph SG6 [阶段6：结果传播]
        direction TB
        EmitStreamEvent["发射 StreamBridge 事件<br/>模块: StreamBridge<br/>职责: 自定义事件类型 subagent_result<br/>触发: 子 Agent 完成"]:::process
        BuildToolMessage["构建 ToolMessage<br/>模块: task_tool.py<br/>职责: {role:tool, content:Subagent {task_id} completed..., tool_call_id}<br/>触发: 子 Agent 结果返回"]:::process
        ReturnToLead["返回至主导 Agent<br/>模块: LangGraph 状态管理<br/>职责: 将 ToolMessage 注入主导 Agent 消息历史<br/>触发: ToolMessage 构建完成"]:::process
        Synthesize["主导 Agent 综合结果<br/>模块: lead_agent LLM 循环<br/>职责: 将子 Agent 发现融入最终响应<br/>触发: 收到 ToolMessage"]:::process
        MoreTasks{"还有更多<br/>子任务?"}:::decision
        LoopBack["继续委派下一个子任务<br/>模块: task_tool<br/>职责: 回到阶段2<br/>触发: 仍有子任务待处理"]:::process
    end

    Done([所有子任务完成，主导 Agent 继续]):::end

    %% ========== 连接关系 ==========
    Start --> IdentifySubtasks
    IdentifySubtasks --> SelectAgentType

    SelectAgentType -->|复杂推理| ChooseGeneralPurpose
    SelectAgentType -->|纯命令行| ChooseBashAgent
    SelectAgentType -->|特定领域| ChooseCustomAgent

    ChooseGeneralPurpose --> CallTaskTool
    ChooseBashAgent --> CallTaskTool
    ChooseCustomAgent --> CallTaskTool

    CallTaskTool --> ResolveConfig
    ResolveConfig --> FilterTools
    FilterTools -->|有白名单| ApplyAllowlist
    ApplyAllowlist --> BlockTools
    FilterTools -->|无白名单| BlockTools
    BlockTools -->|类型=bash| BashFilter
    BlockTools -->|类型≠bash| CheckConcurrency
    BashFilter --> CheckConcurrency

    CheckConcurrency -->|≥3| RejectTask
    CheckConcurrency -->|<3| AllocateThread
    AllocateThread --> SetTimeout
    SetTimeout --> CreateSubagentGraph

    CreateSubagentGraph --> SubagentMiddleware
    SubagentMiddleware --> SubagentInvoke
    SubagentInvoke --> SubagentLoop

    SubagentLoop -->|有工具调用| SubagentToolCall
    SubagentToolCall --> SubagentLoop2
    SubagentLoop2 -->|是| AppendSubagentTool
    AppendSubagentTool --> SubagentLoop
    SubagentLoop2 -->|否| CheckTimeout

    SubagentLoop -->|无更多调用| CheckTimeout

    CheckTimeout -->|是| TimeoutTask
    TimeoutTask --> MarkFailed

    CheckTimeout -->|否| CheckError
    CheckError -->|是| CancelEvent
    CancelEvent --> MarkFailed
    CheckError -->|否| EmitStreamEvent

    EmitStreamEvent --> BuildToolMessage
    BuildToolMessage --> ReturnToLead
    ReturnToLead --> Synthesize
    Synthesize --> MoreTasks
    MoreTasks -->|是| LoopBack
    LoopBack --> SelectAgentType
    MoreTasks -->|否| Done
```

## 流程说明

| 阶段 | 职责模块 | 关键文件 | 说明 |
|------|---------|---------|------|
| 阶段1 | 主导 Agent 系统提示词 | `lead_agent/prompt.py:197-280` | 识别可并行化任务，选择子 Agent 类型 |
| 阶段2 | task_tool | `tools/builtins/task_tool.py` + `subagents/registry.py:42` | 解析配置、过滤工具、防止嵌套委派 |
| 阶段3 | SubagentLimitMiddleware | `middlewares/subagent_limit_middleware.py:40-67` | 并发上限控制(最多3个) |
| 阶段4 | SubagentExecutor | `subagents/executor.py:169/530-597` | 创建子 Agent 图、精简中间件链、独立执行 |
| 阶段5 | Executor 状态机 | `subagents/executor.py:570` | 超时取消、错误捕获、状态转换 |
| 阶段6 | StreamBridge + LangGraph | `task_tool.py` + `StreamBridge` | 结果传播、ToolMessage 构建、主导 Agent 综合 |

### 并发模型

| 资源 | 限制 | 强制执行者 | 文件 |
|------|------|-----------|------|
| 并发子 Agent | 3（最大） | SubagentLimitMiddleware | `middlewares/subagent_limit_middleware.py:40-67` |
| 调度线程池 | 3 worker | ThreadPoolExecutor | `executor.py:74` |
| 执行线程池 | 3 worker | ThreadPoolExecutor | `executor.py:76` |
| 事件循环池 | 3 worker | ThreadPoolExecutor | `executor.py:78` |
| 子 Agent 超时 | 按类型配置 | asyncio.wait_for | `executor.py:570` |
