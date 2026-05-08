# DeerFlow Backend — 项目目录结构

## 顶层结构

```
backend/
├── packages/harness/deerflow/   ← 核心框架层 (143 .py 文件)
├── app/                         ← 应用层 (34 .py 文件)
├── tests/                       ← 测试套件 (117 .py 文件)
├── docs/                        ← 技术文档
├── pyproject.toml               ← uv workspace 根定义
├── Makefile                     ← 后端开发命令
├── langgraph.json               ← LangGraph 服务器配置
├── config.yaml                  ← 应用主配置 (运行时)
├── extensions_config.json       ← MCP + Skills 扩展配置
├── ruff.toml                    ← 代码规范配置
├── Dockerfile                   ← 容器化构建
├── .langgraph_api/              ← LangGraph API 运行时数据
└── .deer-flow/                  ← 运行时数据目录 (线程/内存)
```

---

## 核心框架层 — `packages/harness/deerflow/`

> **定位**: 可发布的 Agent 框架包 (`deerflow-harness`)，import 前缀 `deerflow.*`  
> **职责**: 包含构建和运行 Agent 所需的一切组件，不依赖 `app.*`

```
deerflow/
├── agents/              【业务】Agent 编排系统 (34 文件)
│   ├── lead_agent/      └─ 主 Agent 工厂、系统提示词构建
│   ├── middlewares/     └─ 18 个中间件组件 (错误处理/内存/沙箱审计等)
│   ├── memory/          └─ 全局记忆系统 (队列/存储/更新器/提示词)
│   ├── checkpointer/    └─ 检查点工厂 (Memory/SQLite/PostgreSQL)
│   ├── factory.py       └─ create_deerflow_agent() 纯参数工厂
│   ├── features.py      └─ RuntimeFeatures 特性开关
│   └── thread_state.py  └─ ThreadState 状态 schema + 自定义 reducers
│
├── config/              【基础】配置系统 (22 文件)
│   ├── app_config.py    └─ 中央配置加载器 (YAML → Pydantic)
│   ├── model_config.py  └─ LLM 提供商配置模型
│   ├── sandbox_config.py└─ 沙箱提供者配置
│   ├── memory_config.py └─ 记忆系统配置
│   ├── paths.py         └─ 虚拟路径 → 物理路径翻译
│   └── ...              └─ 22 个独立配置模块
│
├── models/              【基础】模型工厂 (10 文件)
│   ├── factory.py       └─ create_chat_model() 反射式实例化
│   ├── claude_provider.py      └─ Anthropic OAuth/缓存/凭证加载
│   ├── openai_codex_provider.py└─ OpenAI Codex Responses API
│   ├── vllm_provider.py └─ vLLM 0.19.0 兼容层 (reasoning 字段保留)
│   ├── mindie_provider.py└─ 华为 MindIE 适配
│   ├── patched_*.py     └─ Gemini/DeepSeek/MiniMax 思维模式兼容补丁
│   └── credential_loader.py └─ Claude Code / Codex CLI 凭证自动加载
│
├── sandbox/             【基础】沙箱执行系统 (14 文件)
│   ├── sandbox.py       └─ 抽象接口 (execute/read/write/list/glob/grep)
│   ├── sandbox_provider.py└─ 提供者抽象 (acquire/get/release)
│   ├── tools.py         └─ 7 个沙箱工具 (bash/ls/read/write/glob/grep/str_replace)
│   ├── middleware.py    └─ SandboxMiddleware 生命周期管理
│   ├── security.py      └─ allow_host_bash 安全检查
│   ├── search.py        └─ glob/grep 文件搜索工具
│   ├── file_operation_lock.py└─ per-path 线程安全文件锁
│   └── local/           └─ 本地文件系统实现 (sandbox + provider + list_dir)
│
├── tools/               【业务】工具系统 (11 文件)
│   ├── tools.py         └─ get_available_tools() 工具装配器
│   ├── skill_manage_tool.py└─ skill_manage 工具 (创建/演化技能)
│   └── builtins/        └─ 内置工具集
│       ├── task_tool.py        └─ task (子 Agent 委派)
│       ├── present_file_tool.py└─ present_files (输出文件展示)
│       ├── clarification_tool.py└─ ask_clarification (中断请求澄清)
│       ├── view_image_tool.py  └─ view_image (图片分析)
│       ├── setup_agent_tool.py └─ 自定义 Agent 创建
│       ├── tool_search.py      └─ 运行时工具搜索 (延迟加载)
│       └── invoke_acp_agent_tool.py└─ ACP 外部 Agent 调用
│
├── subagents/           【业务】子 Agent 委派系统 (7 文件)
│   ├── config.py        └─ SubagentConfig 数据模型
│   ├── registry.py      └─ 内置 + 自定义 Agent 注册表
│   ├── executor.py      └─ 双线程池执行引擎 (scheduler + execution, 各 3 worker)
│   └── builtins/        └─ 内置子 Agent
│       ├── general-purpose.py  └─ 通用多步任务处理
│       └── bash_agent.py       └─ Bash 命令执行专家
│
├── skills/              【业务】技能系统 (8 文件)
│   ├── loader.py        └─ 扫描 skills/{public,custom}/ 加载 SKILL.md
│   ├── parser.py        └─ YAML frontmatter 解析
│   ├── installer.py     └─ ZIP 安装 (安全扫描 + 权限处理)
│   ├── security_scanner.py└─ LLM 安全审查 (agent 管理的技能写入)
│   └── validation.py    └─ Frontmatter 校验
│
├── mcp/                 【基础】MCP 集成 (5 文件)
│   ├── client.py        └─ MultiServerMCPClient 参数构建 (stdio/SSE/HTTP)
│   ├── tools.py         └─ MCP 工具加载 (同步→异步包装)
│   ├── cache.py         └─ mtime 失效缓存
│   └── oauth.py         └─ OAuthTokenManager (client_credentials/refresh_token)
│
├── guardrails/          【基础】护栏系统 (4 文件)
│   ├── provider.py      └─ GuardrailProvider Protocol + 决策数据结构
│   ├── builtin.py       └─ AllowlistProvider (零依赖内置实现)
│   └── middleware.py    └─ 工具调用前授权检查
│
├── runtime/             【基础】运行时引擎 (14 文件)
│   ├── runs/            └─ RunManager (运行注册表) + run_agent() 后台执行
│   ├── store/           └─ 异步存储工厂 (Memory/SQLite/PostgreSQL)
│   └── stream_bridge/   └─ StreamBridge 事件总线 (Memory/Redis)
│
├── uploads/             【基础】上传管理 (2 文件)
│   └── manager.py       └─ 文件名规范化/路径遍历验证/文档转换集成
│
├── tracing/             【基础】可观测性 (2 文件)
│   └── factory.py       └─ LangSmith + Langfuse 回调构建
│
├── community/           【插件】社区工具提供商 (3 文件)
│   ├── exa/             └─ Exa 网页搜索
│   ├── infoquest/       └─ BytePlus InfoQuest (搜索+图片+抓取)
│   └── aio_sandbox/     └─ Docker 沙箱提供者 (AioSandboxProvider)
│
├── reflection/          【基础】反射工具 (2 文件)
│   └── resolvers.py     └─ resolve_class/resolve_variable (动态导入)
│
├── utils/               【基础】工具函数 (3 文件)
│   ├── file_conversion.py└─ PDF/PPT/Excel/Word → Markdown
│   ├── readability.py   └─ HTML 内容提取 (readabilipy → markdownify)
│   └── network.py       └─ PortAllocator 端口分配器
│
└── client.py            【基础】嵌入式客户端
    └─ DeerFlowClient (~1200 行) — 直接编程访问所有 Agent 能力
```

---

## 应用层 — `app/`

> **定位**: 未发布的应用代码，import 前缀 `app.*`  
> **职责**: FastAPI 网关 API + IM 平台集成

```
app/
├── gateway/             【业务】网关 API (14 文件)
│   ├── app.py           └─ FastAPI 应用创建，组装 13 个路由模块
│   ├── config.py        └─ GatewayConfig (host/port/CORS)
│   ├── deps.py          └─ 依赖注入 (RunManager/StreamBridge/checkpointer)
│   ├── path_utils.py    └─ 虚拟路径 → 文件系统路径解析 (防穿越)
│   ├── services.py      └─ 运行业务逻辑层 (SSE 帧格式化/事件消费)
│   └── routers/         └─ 13 个路由模块 (63 个端点)
│       ├── agents.py         (6 端点)  自定义 Agent CRUD
│       ├── artifacts.py      (1 端点)  制品文件服务
│       ├── assistants_compat.py(4 端点)  LangGraph 平台兼容存根
│       ├── channels.py       (2 端点)  IM 渠道管理
│       ├── mcp.py            (2 端点)  MCP 服务器 CRUD
│       ├── memory.py         (9 端点)  记忆 CRUD + 导入/导出
│       ├── models.py         (2 端点)  LLM 模型列表
│       ├── runs.py           (2 端点)  无状态运行 (stream/wait)
│       ├── skills.py         (9 端点)  技能管理 (安装/历史/回滚)
│       ├── suggestions.py    (1 端点)  后续问题建议
│       ├── thread_runs.py    (7 端点)  线程运行 API
│       ├── threads.py        (7 端点)  线程 CRUD + 状态 + 历史
│       └── uploads.py        (3 端点)  文件上传 (自动转换)
│
└── channels/            【业务】IM 渠道集成 (13 文件)
    ├── base.py          └─ Channel 抽象基类 (start/stop/send)
    ├── manager.py       └─ ChannelManager 核心调度器
    ├── message_bus.py   └─ 异步 Pub/Sub 消息总线
    ├── store.py         └─ JSON 文件持久化 (channel:chat → thread_id)
    ├── service.py       └─ ChannelService 生命周期编排
    ├── commands.py      └─ 共享斜杠命令定义 (/new /status /models /memory /help)
    ├── feishu.py        └─ 飞书 WebSocket (无需公网 IP)
    ├── slack.py         └─ Slack Socket Mode (无需公网 IP)
    ├── telegram.py      └─ Telegram 长轮询 + 用户访问控制
    ├── discord.py       └─ Discord bot + 2000 字符分割
    ├── wechat.py        └─ 微信 iLink 长轮询 + AES 解密 (1370 行)
    └── wecom.py         └─ 企业微信 WebSocket + 重连逻辑
```

---

## 测试层 — `tests/`

```
tests/
├── conftest.py               ← pytest fixture 配置
├── test_client.py            ← 77 单元测试 + TestGatewayConformance
├── test_harness_boundary.py  ← Harness→App 导入防火墙检查
├── test_docker_sandbox_*.py  ← Docker 沙箱模式检测回归
├── test_provisioner_*.py     ← KubeConfig / PVC 卷回归
└── test_*.py                 ← 113 个其他测试文件 (按模块组织)
```

---

## 目录分类总结

### 业务目录 (Domain/Business Logic)
| 目录 | 核心职责 |
|------|----------|
| `deerflow/agents/` | Agent 编排、中间件链、记忆系统 |
| `deerflow/tools/` | 工具装配与内置工具 |
| `deerflow/subagents/` | 子 Agent 注册与执行 |
| `deerflow/skills/` | 技能发现、加载、安装 |
| `app/gateway/routers/` | REST API 路由定义 |
| `app/channels/` | IM 平台适配器 |

### 基础组件目录 (Infrastructure/Platform)
| 目录 | 核心职责 |
|------|----------|
| `deerflow/config/` | 配置加载、验证、热重载 |
| `deerflow/models/` | LLM 模型工厂与提供商适配 |
| `deerflow/sandbox/` | 沙箱抽象与实现 |
| `deerflow/mcp/` | MCP 协议客户端 |
| `deerflow/guardrails/` | 工具调用护栏 |
| `deerflow/runtime/` | 运行时引擎 (RunManager/StreamBridge) |
| `deerflow/reflection/` | 动态类/变量解析 |
| `deerflow/uploads/` | 上传管理 |
| `deerflow/tracing/` | 可观测性回调 |
| `deerflow/utils/` | 通用工具函数 |
