# Agent 对话——"用户发送消息，Agent 响应"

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
    classDef note fill:#ecf0f1,stroke:#bdc3c7,stroke-width:1px,color:#333

    %% ========== 流程节点 ==========
    Start([用户输入消息]):::start

    %% 阶段1: 消息提交
    subgraph SG1 [阶段1：消息提交]
        direction TB
        ValidateInput["验证输入内容<br/>模块: Frontend UI<br/>职责: 检查空消息/长度限制<br/>触发: 用户点击发送"]:::process
        UploadFiles{"是否有附件?"}:::decision
        UploadToVirtual["上传文件至虚拟路径<br/>模块: frontend/src/core/threads/hooks.ts<br/>职责: uploadFiles → 解析为 /mnt/user-data/...<br/>触发: 检测到文件"]:::subprocess
        BuildPayload["构建请求载荷<br/>模块: frontend/src/core/threads/hooks.ts:326-388<br/>职责: 组装 messages + config + context<br/>触发: 输入验证通过"]:::process
    end

    %% 阶段2: 运行创建与路由
    subgraph SG2 [阶段2：运行创建与路由]
        direction TB
        PostRun["POST /api/threads/{tid}/runs/stream<br/>模块: Gateway API<br/>职责: 接收并转发请求<br/>触发: 前端提交"]:::process
        ResolveAgent["解析 Agent 工厂<br/>模块: gateway/services.py:256-353<br/>职责: resolve_agent_factory → make_lead_agent<br/>触发: 请求到达"]:::subprocess
        BuildConfig["构建 RunnableConfig<br/>模块: gateway/services.py:115<br/>职责: 绑定 thread_id / agent_name / context<br/>触发: Agent 解析完成"]:::process
        UpsertThread["写入 Thread 状态到 Store<br/>模块: gateway/services.py:191<br/>职责: Store.put 记录线程元数据<br/>触发: Config 构建完成"]:::process
    end

    %% 阶段3: Agent 初始化
    subgraph SG3 [阶段3：Agent 初始化]
        direction TB
        MakeAgent["make_lead_agent 初始化<br/>模块: harness/deerflow/agents/lead_agent/agent.py:307<br/>职责: 组装 LLM / 工具 / 中间件 / 系统提示词<br/>触发: create_run 调用"]:::subprocess
        ResolveModel{"模型支持思考模式?"}:::decision
        DisableThinking["降级: 禁用思考模式并记录告警<br/>模块: agent.py 初始化阶段<br/>职责: 兼容性降级处理<br/>触发: 模型不支持但 thinking_enabled=true"]:::exception
        BuildPrompt["构建系统提示词<br/>模块: harness/deerflow/agents/lead_agent/prompt.py:706<br/>职责: soul + memory + skills + subagents + clarification<br/>触发: make_lead_agent 调用"]:::process
        GetTools["获取可用工具列表<br/>模块: harness/deerflow/tools/tools.py:35<br/>职责: 内置工具 + MCP + 条件工具去重<br/>触发: make_lead_agent 调用"]:::process
        BuildMiddleware["构建中间件链<br/>模块: agent.py:241-303<br/>职责: 18个中间件按序注入<br/>触发: make_lead_agent 调用"]:::process
    end

    %% 阶段4: LLM 处理循环
    subgraph SG4 [阶段4：LLM 处理循环]
        direction TB
        BeforeModel["执行 before_model 中间件<br/>模块: harness/deerflow/agents/middlewares<br/>职责: 历史压缩 / 悬空工具修复 / 澄清拦截<br/>触发: ainvoke 开始"]:::subprocess
        Summarize{"消息历史<br/>Token数超标?"}:::decision
        CompressHistory["压缩历史消息<br/>模块: summarization_middleware.py:176<br/>职责: 保留近期技能上下文，压缩旧对话<br/>触发: Token数超过阈值"]:::process
        LLMCall["调用 LLM API<br/>模块: create_chat_model → model.invoke<br/>职责: 发送消息至 LLM 获取响应<br/>触发: before_model 完成"]:::process
        LLMError{"LLM 调用<br/>是否失败?"}:::decision
        RetryLLM["指数退避重试(最多3次)<br/>模块: llm_error_handling_middleware.py:66<br/>职责: transient重试 / quota等待 / auth失败<br/>触发: LLM 返回错误"]:::exception
        LLMFail([LLM 调用失败]):::end
        CheckToolCalls{"是否包含<br/>tool_calls?"}:::decision
    end

    %% 阶段5: 工具调用执行
    subgraph SG5 [阶段5：工具调用执行]
        direction TB
        SandboxPathCheck["路径安全检查<br/>模块: sandbox/tools.py:584<br/>职责: 禁止写入 /mnt/skills /mnt/acp-workspace<br/>触发: 工具调用执行前"]:::process
        InitSandbox["确保沙箱已初始化<br/>模块: sandbox/tools.py:1050<br/>职责: SandboxProvider.acquire → sandbox_id<br/>触发: 首次工具调用"]:::subprocess
        CreateDirs["创建线程工作目录<br/>模块: sandbox/tools.py:1109<br/>职责: workspace/ uploads/ outputs/<br/>触发: 沙箱初始化后"]:::process
        ExecuteTool["在沙箱中执行工具<br/>模块: sandbox/tools.py bash/read_file/write_file/str_replace/ls<br/>职责: 执行并截断输出<br/>触发: 安全检查通过"]:::subprocess
        ToolLoop{"还有更多<br/>tool_calls?"}:::decision
        AppendToolResult["追加 ToolMessage 到消息历史<br/>模块: LangGraph 状态管理<br/>职责: 将工具结果注入下一轮 LLM 调用<br/>触发: 工具执行完成"]:::process
    end

    %% 阶段6: 后处理
    subgraph SG6 [阶段6：运行后处理]
        direction TB
        TitleGen{"线程无标题?"}:::decision
        GenerateTitle["小模型生成标题<br/>模块: title_middleware.py:109<br/>职责: max 6词/60字符<br/>触发: 运行完成后"]:::subprocess
        FallbackTitle["使用消息前50字符<br/>模块: title_middleware.py<br/>职责: 降级方案<br/>触发: 小模型调用失败"]:::exception
        MemoryQueue["排队记忆更新<br/>模块: memory_middleware.py:46<br/>职责: 防抖30秒后抽取置信度≥0.7的事实<br/>触发: 运行完成后"]:::process
        SyncTitle["同步标题到 Store<br/>模块: services.py:207<br/>职责: 更新搜索索引<br/>触发: 标题生成完成"]:::process
        EmitUsage["发送 token 用量统计<br/>模块: StreamBridge end 事件<br/>职责: input_tokens / output_tokens / total_tokens<br/>触发: 运行结束"]:::process
    End([对话完成]):::end

    %% ========== 连接关系 ==========
    Start --> ValidateInput
    ValidateInput --> UploadFiles
    UploadFiles -->|是| UploadToVirtual
    UploadToVirtual --> BuildPayload
    UploadFiles -->|否| BuildPayload

    BuildPayload --> PostRun
    PostRun --> ResolveAgent
    ResolveAgent --> BuildConfig
    BuildConfig --> UpsertThread
    UpsertThread --> MakeAgent

    MakeAgent --> ResolveModel
    ResolveModel -->|否| DisableThinking
    DisableThinking --> BuildPrompt
    ResolveModel -->|是| BuildPrompt
    BuildPrompt --> GetTools
    GetTools --> BuildMiddleware
    BuildMiddleware --> BeforeModel

    BeforeModel --> Summarize
    Summarize -->|是| CompressHistory
    CompressHistory --> LLMCall
    Summarize -->|否| LLMCall

    LLMCall --> LLMError
    LLMError -->|是| RetryLLM
    RetryLLM -->|重试成功| LLMCall
    RetryLLM -->|重试耗尽| LLMFail
    LLMError -->|否| CheckToolCalls

    CheckToolCalls -->|是| SandboxPathCheck
    SandboxPathCheck --> InitSandbox
    InitSandbox --> CreateDirs
    CreateDirs --> ExecuteTool
    ExecuteTool --> ToolLoop
    ToolLoop -->|是| SandboxPathCheck
    ToolLoop -->|否| AppendToolResult
    AppendToolResult --> BeforeModel

    CheckToolCalls -->|否| TitleGen
    TitleGen -->|是| GenerateTitle
    GenerateTitle -->|成功| MemoryQueue
    GenerateTitle -->|失败| FallbackTitle
    FallbackTitle --> MemoryQueue
    TitleGen -->|否| MemoryQueue
    MemoryQueue --> SyncTitle
    SyncTitle --> EmitUsage
    EmitUsage --> End

    %% ========== 异常分支标注 ==========
    classDef retryLoop fill:#e8d5b7,stroke:#e67e22,stroke-width:2px,color:#333,stroke-dasharray:3
```

## 流程说明

| 阶段 | 职责模块 | 关键文件 | 说明 |
|------|---------|---------|------|
| 阶段1 | Frontend UI | `frontend/src/core/threads/hooks.ts:326-388` | 消息验证、文件上传、载荷构建 |
| 阶段2 | Gateway API | `backend/app/gateway/services.py:256-353` | Agent 解析、配置构建、线程状态持久化 |
| 阶段3 | Agent Harness | `backend/packages/harness/deerflow/agents/lead_agent/agent.py:307` | LLM 实例化、系统提示词、工具列表、中间件链 |
| 阶段4 | LLM + 中间件 | `middlewares/*.py` | before_model 钩子、LLM 调用、工具调用检测 |
| 阶段5 | Sandbox/Tools | `backend/packages/harness/deerflow/sandbox/tools.py` | 安全检查、沙箱初始化、工具执行 |
| 阶段6 | 后处理中间件 | `title_middleware.py` / `memory_middleware.py` | 标题生成、记忆抽取、Token 统计 |
