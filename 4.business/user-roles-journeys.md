# 用户角色与核心旅程

## 用户角色模型

### 角色：最终用户（主要）

**描述**：通过 Web UI 或 IM 平台与 DeerFlow 交互以完成工作的人——提问、委派任务、管理对话。

**接触点**：
- Web UI：`frontend/src/app/workspace/chats/[thread_id]/page.tsx`
- 飞书：`backend/app/channels/feishu.py`
- Slack：`backend/app/channels/slack.py`
- Telegram：`backend/app/channels/telegram.py`
- 企业微信：`backend/app/channels/wecom.py`
- Discord：`backend/app/channels/discord.py`
- 微信：`backend/app/channels/wechat.py`

**核心权限**：
- 创建和管理对话线程
- 向 Agent 发送消息（文本 + 文件）
- 实时流式查看 Agent 响应
- 配置每会话设置（思考模式、计划模式、子 Agent 模式）
- 安装和启用/禁用技能
- 查看和管理记忆事实

---

### 角色：管理员（次要）

**描述**：负责配置 DeerFlow 系统的人——模型选择、MCP 服务器设置、沙箱提供商配置、IM 通道管理。

**接触点**：
- `config.yaml`：模型定义、工具、沙箱、护栏、记忆配置
- `extensions_config.json`：MCP 服务器定义
- Gateway API：`backend/app/gateway/routers/mcp.py`、`backend/app/gateway/routers/channels.py`

**核心权限**：
- 配置 AI 模型（提供商、API 密钥、能力）
- 注册和管理 MCP 服务器
- 选择并配置沙箱隔离模式
- 启用/禁用护栏和断路器
- 配置摘要、记忆和 Token 用量设置
- 启动/停止/重启 IM 通道
- 通过配置中的 `skill_evolution.enabled` 启用自我进化

---

### 角色：Agent（系统/自主）

**描述**：AI Agent 本身——进行推理、规划、使用工具、委派给子 Agent 并生成响应的自主实体。这是一个系统角色，而非人类角色。

**接触点**：
- `backend/packages/harness/deerflow/agents/lead_agent/agent.py:307-396`
- `backend/packages/harness/deerflow/subagents/executor.py:128-597`

**核心权限**：
- 在沙箱工作区中读写文件
- 在隔离沙箱中执行 bash 命令
- 搜索网络（如果已配置）
- 将任务委派给子 Agent（通用、bash、自定义）
- 创建和管理待办事项列表
- 修改 `skills/custom/` 下的技能（如果启用了自我进化）
- 通过 `ask_clarification` 向用户请求澄清

---

## 核心用户旅程（按优先级排序）

### P1：Agent 对话——"我让 Agent 做某件事"

**入口点**：Web UI 聊天输入框、IM 平台消息、API 调用
**出口点**：Agent 响应已显示、错误已展示
**频率**：每次用户交互

### P2：线程管理——"我组织我的对话"

**入口点**：Web UI 侧边栏、线程搜索、删除操作
**出口点**：线程已创建/已列出/已删除/已重命名
**频率**：每会话多次

### P3：工具执行——"Agent 使用工具执行任务"

**入口点**：Agent 决定使用工具（bash、文件、网络搜索）
**出口点**：工具结果已返回或错误已呈现
**频率**：嵌入大多数 Agent 对话中

### P4：技能配置——"我自定义 Agent 的知识"

**入口点**：Web UI 设置/技能面板、Gateway API
**出口点**：技能已安装/已启用/已禁用、内容已修改
**频率**：偶发管理操作

### P5：记忆管理——"我管理 Agent 对我的记忆"

**入口点**：Web UI 记忆面板、Gateway API
**出口点**：事实已创建/已删除/已更新、记忆已清除
**频率**：罕见管理操作

### P6：MCP/模型设置——"我将 Agent 连接到外部工具和模型"

**入口点**：`config.yaml`、`extensions_config.json`、Gateway API
**出口点**：服务器/模型已配置并可用的
**频率**：初始设置、定期更新

### P7：IM 通道设置——"我将 DeerFlow 连接到我的消息平台"

**入口点**：`config.yaml` 通道配置段
**出口点**：通道已激活并接收消息
**频率**：每个平台一次性设置

---

## 详细用户旅程：Agent 对话（P1）

### 场景：用户要求 Agent 分析代码库

```
STAGE 1: INITIATION
  User types "Analyze the backend structure and create a report"
  [Trigger: User action in Web UI or IM platform]
  
  ├── Web UI Path:
  │   └── frontend/src/app/workspace/chats/[thread_id]/page.tsx → useThreadStream() → sendMessage()
  │       └── frontend/src/core/threads/hooks.ts:326-388
  │
  └── IM Platform Path:
      └── backend/app/channels/feishu.py:572-692 → ChannelManager.dispatch()
          └── backend/app/channels/manager.py:560-900
  
STAGE 2: SUBMISSION
  Message is submitted to LangGraph runtime
  [Trigger: sendMessage() or ChannelManager dispatch]
  
  ├── Web UI:
  │   └── thread.submit() with messages + config + context
  │       └── @langchain/langgraph-sdk/react → POST /api/threads/{tid}/runs/stream
  │
  └── IM:
      └── ChannelManager → langgraph_sdk.runs.stream()
          
STAGE 3: AGENT REASONING
  Lead agent receives message and begins thinking
  [Trigger: create_run() in services.py:256]
  
  ├── System Prompt Assembly
  │   └── agent.py:307 → prompt.py:706 (apply_prompt_template)
  │       ├── Agent soul from agents/{name}/SOUL.md
  │       ├── Memory context via _get_memory_context()
  │       ├── Skill instructions via _build_skills_section()
  │       └── Tool schema via bind_tools()
  │
  ├── Model Call
  │   └── LLM processes (input + system prompt)
  │       └── Returns: text response OR tool calls
  │
  └── Middleware Chain Execution (18 layers)
      └── agent.py:241-303
  
STAGE 4: TOOL EXECUTION (if needed)
  Agent calls tools to fulfill the request
  [Trigger: LLM returns tool_calls in response]
  
  ├── bash_tool: listing directories, searching files
  │   └── sandbox/tools.py:1222-1268 → local_sandbox.py:300
  │
  ├── read_file_tool: reading source files
  │   └── sandbox/tools.py:1438-1490 → local_sandbox.py:31
  │
  ├── write_file_tool: creating the report
  │   └── sandbox/tools.py:1493-1530 → local_sandbox.py:56
  │
  └── Subagent delegation (for complex subtasks)
      └── task_tool → SubagentExecutor.execute_async()
          └── subagents/executor.py:530-597
  
STAGE 5: RESPONSE DELIVERY
  Final response is streamed back to user
  [Trigger: LLM returns final text response]
  
  ├── Web UI:
  │   └── SSE stream → useStream.onUpdateEvent
  │       └── frontend/src/core/threads/hooks.ts:137-280
  │           ├── messages-tuple: incremental text deltas
  │           ├── values: title updates, artifact list
  │           └── end: token usage summary
  │
  └── IM:
      └── ChannelManager._handle_streaming_chat()
          └── backend/app/channels/manager.py:470-555
              ├── Throttled message updates (0.35s interval)
              └── Final message with full response
```

---

## 详细用户旅程：线程管理（P2）

### 场景：用户管理多个对话线程

```
STAGE 1: THREAD CREATION
  User starts first message or creates a new thread
  [Trigger: sendMessage() with new thread_id or "New Chat" button]
  
  ├── New Thread from First Message:
  │   └── hooks.ts:sendMessage() → thread.submit()
  │       └── LangGraph SDK auto-creates thread
  │           └── Gateway: threads.py:247-315 → POST /api/threads
  │               └── services.py:_upsert_thread_in_store() at line 191
  │                   └── Writes to LangGraph Store for searchability
  │
  └── After run completes:
      └── hooks.ts:onFinish → queryClient.invalidateQueries(["threads", "search"])
          └── hooks.ts:storeThreadIdInWorkspace() for sidebar navigation

STAGE 2: THREAD TITLE GENERATION
  TitleMiddleware generates a concise title for the thread
  [Trigger: First complete user+assistant exchange]
  
  └── middlewares/title_middleware.py:109-143
      ├── Async path: Small LLM call to generate title (max_words=6, max_chars=60)
      └── Fallback: First 50 characters of user message

STAGE 3: THREAD LISTING & SEARCH
  User browses conversation history in sidebar
  [Trigger: Sidebar mount or scroll to load more]
  
  └── frontend/src/core/threads/hooks.ts:useThreads() (line 533)
      └── LangGraph SDK: POST /api/threads/search
          └── threads.py:317-418 → search_threads()
              ├── Phase 1: Query from LangGraph Store (fast, metadata-based)
              ├── Phase 2: Lazy migration — threads from checkpointer only
              │   └── _backfill_store_from_checkpointer() at line 79
              └── Merge, deduplicate, sort by updated_at desc
          └── Returns: {thread_id, status, metadata, created_at, updated_at, values}

STAGE 4: THREAD SELECTION
  User clicks a thread in sidebar
  [Trigger: User click on sidebar thread item]
  
  └── Web UI navigates to /workspace/chats/{thread_id}
      └── useStream() from @langchain/langgraph-sdk/react
          ├── Connects to LangGraph Server for real-time updates
          ├── Stream subscription mode: values + messages + custom
          └── Initial load: get_thread_state() for latest checkpoint

STAGE 5: THREAD PATCH / RENAME
  User manually renames a thread
  [Trigger: User edit title action]
  
  └── frontend/src/core/threads/hooks.ts:useRenameThread() (line 641)
      └── LangGraph SDK: threads.updateState()
          └── threads.py:557-637 → update_thread_state()
              └── Writes new checkpoint with updated values

STAGE 6: THREAD DELETION
  User removes a thread permanently
  [Trigger: User delete action]
  
  └── frontend/src/core/threads/hooks.ts:useDeleteThread() (line 600)
      └── LangGraph SDK: threads.delete()
      └── Gateway: DELETE /api/threads/{thread_id}
          └── threads.py:217-245 → delete_thread_data()
              ├── Deletes from LangGraph Store
              ├── Deletes checkpointer entries
              ├── Removes thread user-data directory (fs)
              └── Returns: {success: true}
```

---

## 详细用户旅程：Agent 配置（P4）

### 场景：用户使用自定义技能配置 Agent

```
STAGE 1: MODEL/TOOL SELECTION
  Admin configures models and tools in config.yaml
  [Trigger: File edit or API call]
  
  └── config.yaml → models: [] section
      └── Each entry: name, use (import path), model, api_key, capabilities
          └── Parsed by: AppConfig._resolve_model_fields()
              └── backend/packages/harness/deerflow/config/app_config.py

STAGE 2: SKILL INSTALLATION
  User installs a new skill from .skill archive
  [Trigger: Web UI upload or API call to POST /api/skills/install]
  
  └── skills.py:113-136 → install_skill()
      ├── Extracts .skill ZIP to skills/custom/ directory
      ├── Reads SKILL.md for metadata (name, description, license)
      ├── Registers skill in enabled/disabled tracking
      └── Returns: {success: true, skill_name, message}

STAGE 3: SKILL ENABLING
  User enables the installed skill
  [Trigger: Web UI toggle or API call to PUT /api/skills/{name}]
  
  └── skills.py:315-362 → update_skill()
      └── Sets enabled=true in skill tracking
          └── Next agent run injects skill instructions into system prompt
              └── prompt.py:603-632 via _build_skills_section()

STAGE 4: MEMORY CONFIGURATION
  User/Admin configures memory settings
  [Trigger: config.yaml memory: section edit]
  
  └── config.yaml → memory: {enabled, max_facts, fact_confidence_threshold, injection_enabled}
      └── At runtime: MemoryMiddleware queues conversation for async memory update
          └── middlewares/memory_middleware.py:46-98
              └── Debounce: waits 30s before processing queue
              └── LLM extracts facts with confidence scoring

STAGE 5: AGENT CREATION (Advanced)
  Admin creates a custom agent with SOUL.md
  [Trigger: API call or Web UI agent creation form]
  
  └── agents.py:183-247 → create_agent_endpoint()
      ├── Saves agents/{name}/SOUL.md
      ├── Saves agents/{name}/config.yaml (model, tools, skills)
      └── Agent available in next run (if agents_api.enabled)
```

---

## 角色 × 旅程矩阵

| 旅程 | 最终用户 | 管理员 | Agent（系统） |
|---------|----------|-------|----------------|
| Agent 对话 | 主要参与者——发送消息 | 预先配置模型 | 自主推理 + 响应 |
| 线程管理 | 创建、浏览、删除线程 | 不适用 | 自动创建检查点 |
| 工具执行 | 查看工具进度/工件 | 配置沙箱模式 | 调用工具、解释结果 |
| 技能配置 | 安装和启用技能 | 配置 skill_evolution | 创建/改进技能（如果启用） |
| 记忆管理 | 查看/管理个人事实 | 配置记忆系统 | 提取和使用记忆 |
| MCP/模型设置 | 不适用 | 主要参与者——服务器配置 | 使用已配置的工具/模型 |
| IM 通道设置 | 使用通道进行交互 | 主要参与者——连接平台 | 通过通道进行响应 |
