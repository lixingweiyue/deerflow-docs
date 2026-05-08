# 业务领域模型

## 领域地图

```
┌──────────────────────────────────────────────────────────────────┐
│                        DeerFlow System                           │
│                                                                  │
│  ┌──────────────────┐  ┌──────────────────┐  ┌───────────────┐   │
│  │   Agent Runtime  │  │   Thread &       │  │  Tool &       │   │
│  │   (Core Engine)  │  │   Conversation   │  │  Sandbox      │   │
│  │                  │  │   Management     │  │  Execution    │   │
│  └────────┬─────────┘  └────────┬─────────┘  └───────┬───────┘   │
│           │                     │                    │           │
│  ┌────────┴─────────┐  ┌────────┴─────────┐  ┌───────┴───────┐   │
│  │  Skill & Memory  │  │  Model & MCP     │  │  Multi-Channel│   │
│  │  Management      │  │  Configuration   │  │  IM Gateway   │   │
│  └──────────────────┘  └──────────────────┘  └───────────────┘   │
└──────────────────────────────────────────────────────────────────┘
```

---

## 1. Agent 运行时（核心引擎）

### 核心职责

DeerFlow 的核心大脑——一个基于 LangGraph 的多智能体系统，负责接收用户消息、通过工具调用进行推理、将任务委派给子 Agent，并生成响应。该领域协调所有 LLM 交互、工具调用和中间件处理。

### 边界

- **输入**：用户文本消息（可选文件附件）、系统配置（模型、工具、技能、记忆）
- **输出**：流式 AI 响应、工具执行结果、结构化事件（工件、标题、Token 用量）
- **外部依赖**：LLM 提供商（OpenAI、Anthropic 等）、沙箱提供商、LangGraph 平台

### 核心业务能力

| 能力 | 描述 | 关键文件 |
|------------|-------------|-----------|
| **消息处理** | 接收用户输入，组装带上下文的系统提示词，通过 LLM 进行路由 | `backend/packages/harness/deerflow/agents/lead_agent/agent.py:307-396` |
| **工具编排** | 根据 LLM 决策选择并调用工具，验证参数，处理错误 | `backend/packages/harness/deerflow/sandbox/tools.py:43-1581` |
| **中间件管道** | 18 层处理链，涵盖沙箱、安全、摘要、待办事项、记忆等 | `backend/packages/harness/deerflow/agents/lead_agent/agent.py:241-303` |
| **子 Agent 委派** | 将复杂任务拆分给通用/bash 子 Agent，强制执行并发限制 | `backend/packages/harness/deerflow/subagents/executor.py:128-597` |
| **流式输出** | 通过 SSE/协议向客户端投递增量文本片段和事件 | `backend/app/gateway/services.py:355-386` |
| **上下文管理** | 具备技能保留的摘要、记忆注入、待办事项追踪 | `backend/packages/harness/deerflow/agents/middlewares/summarization_middleware.py:176-222` |

### 子领域

| 子领域 | 描述 | 关键模块 |
|-----------|-------------|------------|
| **提示词组装** | 构建包含 Agent 灵魂、记忆、技能、延迟工具、子 Agent 指令的系统提示词 | `backend/packages/harness/deerflow/agents/lead_agent/prompt.py:633-756` |
| **中间件** | 安全、错误处理、状态管理、用户体验增强 | `backend/packages/harness/deerflow/agents/middlewares/` |
| **子 Agent 执行** | 基于线程池的并发子 Agent 管理，支持超时/取消 | `backend/packages/harness/deerflow/subagents/executor.py` |
| **状态管理** | ThreadState 模式——沙箱状态、线程数据、工件、待办事项 | `backend/packages/harness/deerflow/agents/lead_agent/thread_state.py:48-60` |

---

## 2. 线程与会话管理

### 核心职责

对话线程的生命周期管理——创建、搜索、历史检索、状态检查点以及人工介入的中断处理。作为 Web UI 和 IM 通道会话的支柱。

### 边界

- **输入**：线程 CRUD 操作、消息提交、状态查询
- **输出**：线程元数据、消息历史、检查点快照、流式运行事件
- **外部依赖**：LangGraph 检查点器（SQLite/Postgres）、LangGraph Store、Nginx 反向代理

### 核心业务能力

| 能力 | 描述 | 关键文件 |
|------------|-------------|-----------|
| **线程生命周期** | 创建、搜索、更新、删除线程；自动生成线程标题 | `backend/app/gateway/routers/threads.py:247-682` |
| **运行管理** | 每个线程的运行创建/流式/等待/列出/获取/取消/加入 | `backend/app/gateway/routers/thread_runs.py:94-267` |
| **状态持久化** | 基于检查点的状态快照；支持中断/恢复以实现人工介入 | `backend/app/gateway/routers/threads.py:508-557` |
| **消息历史** | 分页检查点历史检索，附带元数据 | `backend/app/gateway/routers/threads.py:640-678` |
| **无状态运行** | 无需预先存在线程的临时 Agent 调用 | `backend/app/gateway/routers/runs.py:34-87` |
| **后续建议** | AI 生成的对话延续提示 | `backend/app/gateway/routers/suggestions.py:95-132` |

### 子领域

| 子领域 | 描述 | 关键模块 |
|-----------|-------------|------------|
| **运行生命周期** | 运行创建、SSE 流式、异步等待、取消、重连 | `backend/app/gateway/services.py:256-386` |
| **线程搜索** | 两阶段搜索（Store → 检查点器延迟迁移） | `backend/app/gateway/routers/threads.py:317-418` |
| **标题生成** | 基于 LLM 的异步生成或基于首条消息的回退标题 | `backend/packages/harness/deerflow/agents/middlewares/title_middleware.py:109-143` |

---

## 3. 工具与沙箱执行

### 核心职责

Agent 工具（bash 命令、文件操作、搜索）的隔离执行环境，支持路径虚拟化、安全审计和输出截断。支持多种隔离提供商（本地文件系统、Docker 容器、Kubernetes Pod）。

### 边界

- **输入**：来自 LLM 的工具调用定义、沙箱提供商配置
- **输出**：工具执行结果（文本输出、文件内容、目录列表、glob/grep 结果）
- **外部依赖**：Docker 守护进程（AIO 模式）、Kubernetes API（provisioner 模式）、主机文件系统（本地模式）

### 核心业务能力

| 能力 | 描述 | 关键文件 |
|------------|-------------|-----------|
| **Bash 执行** | 使用路径虚拟化、输出屏蔽和安全审计执行 shell 命令 | `backend/packages/harness/deerflow/sandbox/tools.py:1222-1268` |
| **文件操作** | 读取/写入/创建/追加/str_replace，支持并发访问锁定 | `backend/packages/harness/deerflow/sandbox/tools.py:1438-1581` |
| **文件搜索** | Glob 模式匹配和 grep 文本搜索，带结果数量限制 | `backend/packages/harness/deerflow/sandbox/tools.py:1318-1435` |
| **沙箱生命周期** | 获取/释放每线程沙箱实例、路径映射、目录创建 | `backend/packages/harness/deerflow/sandbox/local/local_sandbox_provider.py:13-121` |
| **安全审计** | Bash 命令审计（拦截/警告/放行）、路径遍历防护、只读强制执行 | `backend/packages/harness/deerflow/sandbox/security.py` |
| **输出管理** | 截断（中间/开头）、主机路径屏蔽、MIME 类型检测 | `backend/packages/harness/deerflow/sandbox/tools.py:1146-1199` |
| **Provisioner 集成** | 用于生产环境沙箱隔离的 Kubernetes Pod 配置 | `docker/provisioner/app.py` |

### 子领域

| 子领域 | 描述 | 关键模块 |
|-----------|-------------|------------|
| **沙箱提供商** | 抽象提供商模式；从配置解析；单例管理 | `backend/packages/harness/deerflow/sandbox/sandbox_provider.py:44-96` |
| **本地沙箱** | 带路径虚拟化的主机文件系统执行 | `backend/packages/harness/deerflow/sandbox/local/local_sandbox.py:29-436` |
| **AIO 沙箱** | 每线程 Docker 容器隔离（外部社区包） | `deerflow.community.aio_sandbox:AioSandboxProvider` |
| **文件锁定** | 基于（沙箱，路径）的文件操作锁，保障并发写入安全 | `backend/packages/harness/deerflow/sandbox/file_operation_lock.py` |

---

## 4. 技能与记忆管理

### 核心职责

通过技能（可复用的 Agent 指令）和持久化用户记忆（事实存储、上下文构建）实现角色驱动能力。支持自我进化（Agent 创建技能）和个性化对话。

### 边界

- **输入**：技能定义（SKILL.md 文件）、记忆事实、用户档案内容
- **输出**：已加载的技能提示词、注入记忆的系统上下文、记忆 CRUD 操作
- **外部依赖**：技能文件系统（`.skill` ZIP 归档）、记忆 JSON 存储

### 核心业务能力

| 能力 | 描述 | 关键文件 |
|------------|-------------|-----------|
| **技能管理** | 列出、从归档安装、启用/禁用、自定义技能的 CRUD 操作 | `backend/app/gateway/routers/skills.py:98-315` |
| **技能历史/回滚** | 技能修改的审计追踪，支持回滚能力 | `backend/app/gateway/routers/skills.py:234-260` |
| **技能注入** | 渐进式技能加载到系统提示词中，具备基于时效性感知的摘要保留 | `backend/packages/harness/deerflow/agents/lead_agent/prompt.py:603-632` |
| **记忆 CRUD** | 事实的创建/读取/更新/删除，含置信度评分和去抖持久化 | `backend/app/gateway/routers/memory.py:109-353` |
| **记忆注入** | 在 Token 预算内将相关上下文注入系统提示词 | `backend/packages/harness/deerflow/agents/lead_agent/prompt.py:539-601` |
| **记忆导出/导入** | 基于 JSON 的记忆数据可移植性 | `backend/app/gateway/routers/memory.py:259-288` |
| **技能自我进化** | Agent 在 `skills/custom/` 下创建的技能，支持可选的 LLM 安全审核 | `config.example.yaml:790-792` |

### 子领域

| 子领域 | 描述 | 关键模块 |
|-----------|-------------|------------|
| **技能加载器** | 解析 SKILL.md，提取元数据，管理启用/禁用状态 | `backend/packages/harness/deerflow/skills/` |
| **记忆存储** | 基于 JSON 文件的存储，支持去抖写入、冲突解决、按 Agent 名称作用域 | `backend/packages/harness/deerflow/agents/memory/storage.py` |

---

## 5. 模型与 MCP 配置

### 核心职责

管理 LLM 模型配置和 MCP（Model Context Protocol）服务器集成。提供模型能力内省（思考、视觉、推理力度）、多提供商支持以及动态 MCP 工具加载（含高效的延迟加载）。

### 边界

- **输入**：`config.yaml` 中的模型条目、`extensions_config.json` 中的 MCP 服务器定义
- **输出**：模型元数据（名称、能力）、MCP 工具模式、已解析的 API 密钥
- **外部依赖**：LLM API 端点、MCP 服务器（stdio/SSE/HTTP）

### 核心业务能力

| 能力 | 描述 | 关键文件 |
|------------|-------------|-----------|
| **模型发现** | 列出可用模型及其能力标记（思考、视觉、推理） | `backend/app/gateway/routers/models.py:33-133` |
| **模型解析** | 带优先级的模型选择：请求覆盖 > Agent 默认 > 全局默认 > 首个模型 | `backend/packages/harness/deerflow/agents/lead_agent/agent.py:38-55` |
| **MCP 服务器配置** | 获取/更新 MCP 服务器配置，支持 OAuth | `backend/app/gateway/routers/mcp.py:66-169` |
| **MCP 工具加载** | 连接 MCP 服务器、加载工具、异步转同步、基于 mtime 失效的缓存 | `backend/packages/harness/deerflow/mcp/tools.py:57-135` |
| **延迟工具加载** | 在显式通过 `tool_search` 请求之前，将 MCP 工具从模型上下文中隐藏 | `backend/packages/harness/deerflow/tools/builtins/tool_search.py:1-202` |
| **模型错误处理** | 带指数退避的重试、断路器、错误分类（临时/限流/配额/认证） | `backend/packages/harness/deerflow/agents/middlewares/llm_error_handling_middleware.py:66-307` |

### 子领域

| 子领域 | 描述 | 关键模块 |
|-----------|-------------|------------|
| **模型工厂** | 通过配置路径动态实例化模型（例如 `langchain_openai:ChatOpenAI`） | `backend/packages/harness/deerflow/models/` |
| **MCP 缓存** | 三层缓存：模块级单例、异步锁、基于 mtime 的过期检测 | `backend/packages/harness/deerflow/mcp/cache.py:1-142` |
| **延迟注册表** | 按请求隐藏工具；`tool_search` 按需提升工具 | `backend/packages/harness/deerflow/tools/builtins/tool_search.py:39-158` |

---

## 6. 多通道 IM 网关

### 核心职责

IM 平台（飞书、Slack、Telegram、企业微信、Discord、微信）与 DeerFlow Agent 运行时之间的双向桥接。处理消息接收、平台特定渲染、流式投递和通道生命周期管理。

### 边界

- **输入**：来自 IM 平台的入站消息（文本、图片、文件）、斜杠命令
- **输出**：出站 Agent 响应（文本、流式、文件附件）、表情回复、运行卡片
- **外部依赖**：平台特定的 API/SDK、LangGraph Server、ChannelStore

### 核心业务能力

| 能力 | 描述 | 关键文件 |
|------------|-------------|-----------|
| **消息接收** | 通过 WebSocket/长轮询/网关从 6 个 IM 平台接收消息 | `backend/app/channels/manager.py:560-960` |
| **响应投递** | 向平台发送文本、流式更新（0.35 秒节流）、文件附件 | `backend/app/channels/manager.py:200-555` |
| **线程映射** | 通过 ChannelStore 实现持久的 channel:chat_id+topic_id → thread_id 映射 | `backend/app/channels/store.py` |
| **命令处理** | 解析并执行斜杠命令（`/bootstrap`、`/new`、`/status`、`/models`、`/memory`、`/help`） | `backend/app/channels/commands.py` |
| **文件传输** | 将入站文件下载到沙箱上传目录，将出站文件上传到平台 | `backend/app/channels/feishu.py:226-388` |
| **通道生命周期** | 启动/停止/重启单个通道；聚合状态报告 | `backend/app/channels/service.py` |
| **IM 流式输出** | 支持平台特定的流式输出，含增量消息更新 | `backend/app/channels/manager.py:470-555` |

### 通道对比

| 通道 | 连接方式 | 流式支持 | 文件支持 | 自动认证 |
|---------|-----------|-----------|-------------|-----------|
| 飞书 | WebSocket | 是（运行卡片） | 是（图片 + 文件） | `app_id` + `app_secret` |
| 企业微信 | WebSocket | 是 | 部分支持 | `bot_id` + `bot_secret` |
| Slack | Socket Mode | 否 | 否 | `bot_token` + `app_token` |
| Telegram | 长轮询 | 否 | 否 | `bot_token` |
| Discord | discord.py Gateway | 否 | 否 | `bot_token` |
| 微信 | iLink 长轮询 | 否 | 否 | `bot_token` |

---

## 领域交互图

```
                         ┌─────────────────────┐
                         │   Multi-Channel     │
                         │   IM Gateway        │
                         └──────────┬──────────┘
                                    │ InboundMessage/OutboundMessage
                                    ▼
 ┌──────────────┐         ┌─────────────────────┐         ┌──────────────┐
 │  Model & MCP │────────▶│   Agent Runtime     │◀────────│  Skill &     │
 │  Config      │  model  │   (Core Engine)     │  prompt  │  Memory      │
 └──────────────┘         └──────────┬──────────┘         └──────────────┘
                                    │ tool calls
                                    ▼
                         ┌─────────────────────┐
                         │  Tool & Sandbox     │
                         │  Execution          │
                         └──────────┬──────────┘
                                    │ thread data
                                    ▼
                         ┌─────────────────────┐
                         │  Thread &           │
                         │  Conversation Mgmt  │
                         └─────────────────────┘
```

---

## 领域职责总结

| 领域 | 回答的核心问题 | 主要执行者 |
|--------|----------------------|---------------|
| Agent 运行时 | "系统如何进行思考和响应？" | `make_lead_agent()` |
| 线程与会话 | "对话如何存储和检索？" | `ThreadState` + LangGraph 检查点器 |
| 工具与沙箱 | "Agent 操作如何安全执行？" | `SandboxProvider` + `tools.py` |
| 技能与记忆 | "系统如何记忆和个性化？" | 提示词注入 + JSON 存储 |
| 模型与 MCP | "哪些 AI 模型和工具可用？" | `get_available_tools()` + `create_chat_model()` |
| IM 网关 | "外部平台如何与 DeerFlow 通信？" | `ChannelManager` 分发器 |
