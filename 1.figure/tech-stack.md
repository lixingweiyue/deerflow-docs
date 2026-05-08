# DeerFlow Backend — 技术栈详细分析

## 语言与运行时

### Python (3.12+)
- **特性使用**: 类型提示 (typing)、dataclass、Protocol (PEP 544)、async/await
- **类型系统**: 全面使用类型提示，Pydantic v2 数据验证
- **异步编程**: asyncio 原生，async/await 贯穿整个代码库
- **并发模型**: ThreadPoolExecutor (子 Agent 双线程池) + asyncio.Task (后台 Worker)

### TypeScript (前端)
- **版本**: 5.8+
- **框架**: Next.js 16 (App Router), React 19
- **CSS**: Tailwind v4
- **状态管理**: TanStack Query 5

---

## 核心框架

### LangGraph
- **版本**: langgraph-sdk >= 0.1.51
- **用途**: Agent 状态机编排、工作流定义、检查点持久化
- **关键 API**: `graph.astream(stream_mode=[...])`, `client.runs.stream()`, `client.runs.wait()`
- **状态管理**: 自定义 TypedDict `ThreadState` + 自定义 reducers

### FastAPI
- **版本**: >= 0.115.0
- **用途**: Gateway API 框架 (13 个路由模块，63 个端点)
- **特性**: Pydantic v2 验证、依赖注入 (Depends)、SSE 流式响应
- **生命周期**: lifespan 管理 (RunManager, StreamBridge, checkpointer)

### LangChain
- **版本**: langchain-core (间接通过 langgraph)
- **用途**: LLM 抽象、Tool 定义 (@tool 装饰器)、Prompt 模板、回调系统
- **关键组件**: BaseChatModel, StructuredTool, RunnableConfig, BaseMiddleware

---

## 数据层

### 配置存储
| 文件 | 格式 | 用途 | 热重载 |
|------|------|------|--------|
| config.yaml | YAML | 应用主配置 | ✓ mtime 检测 |
| extensions_config.json | JSON | MCP + Skills 扩展 | ✓ mtime 检测 |
| memory.json | JSON | 用户持久记忆 | 原子写入 |
| channel_store.json | JSON | IM 渠道 → Thread 映射 | 即时写入 |

### 检查点后端
| 类型 | 用途 | 依赖 |
|------|------|------|
| Memory | 开发/测试 | 无 |
| SQLite | 本地持久化 | langgraph-checkpoint-sqlite |
| PostgreSQL | 生产分布式 | langgraph-checkpoint-postgres |

### 流式后端
| 类型 | 用途 | 依赖 |
|------|------|------|
| Memory | 单机/开发 | asyncio.Queue |
| Redis | 分布式/生产 | redis.asyncio |

### 文档转换
| 格式 | 转换库 | 输出 |
|------|--------|------|
| PDF | pymupdf4llm | Markdown |
| PPT/Excel/Word | MarkItDown | Markdown |
| HTML | readabilipy + markdownify | Markdown |

---

## 网络与通信

### HTTP 客户端
| 库 | 用途 |
|----|------|
| httpx | 异步 HTTP 请求 (MCP OAuth, ACP Agent, InfoQuest) |
| langgraph-sdk | 与 LangGraph Server 通信 |

### IM 平台 SDK
| 平台 | SDK | 连接方式 |
|------|-----|----------|
| 飞书 | lark-oapi >= 1.4.0 | WebSocket (无需公网) |
| Slack | slack-sdk >= 3.33.0 | Socket Mode (无需公网) |
| Telegram | python-telegram-bot >= 21.0 | Long Polling |
| Discord | discord.py | Bot Gateway |
| 企业微信 | wecom-aibot-python-sdk >= 0.1.6 | WebSocket |
| 微信 | HTTP (iLink) | Long Polling + AES |

### 流式传输
| 技术 | 用途 |
|------|------|
| SSE-Starlette >= 2.1.0 | Server-Sent Events 流式响应 |
| StreamBridge | 事件总线 (解耦 Worker 与 SSE 端点) |
| Last-Event-ID | SSE 重连支持 |

---

## 可观测性

### 追踪提供商
| 提供商 | 集成方式 | 配置 |
|--------|----------|------|
| LangSmith | LangChainTracer callback | langsmith_api_key, project |
| Langfuse | LangfuseCallbackHandler | langfuse_secret_key, public_key |

### 日志
| 组件 | 用途 |
|------|------|
| Python logging | 应用日志 |
| Uvicorn logging | HTTP 请求日志 |
| Sandbox Audit Log | 沙箱操作安全审计日志 |

---

## 安全组件

### 沙箱安全
| 机制 | 描述 |
|------|------|
| 路径翻译 | 虚拟路径 → 物理路径，防止穿越 |
| allow_host_bash | 配置项控制是否允许主机 bash |
| SandboxAuditMiddleware | 高危命令审计 (rm -rf /, dd, mkfs) |
| file_operation_lock | per-path 线程安全文件锁 |
| LocalSandbox detection | 检测是否使用非隔离沙箱 |

### API 安全
| 机制 | 描述 |
|------|------|
| CORS | GatewayConfig 配置允许的来源 |
| 路径遍历防护 | uploads/artifacts 路径验证 |
| 文件上传限制 | 目录拒绝、20MB 图片限制 |
| Skill 安全扫描 | LLM 审查 agent 管理的技能写入 |

### 护栏系统
| 提供商 | 描述 |
|--------|------|
| AllowlistProvider | 内置白名单/黑名单 (零依赖) |
| OAP 外部提供商 | aport-agent-guardrails 等 |
| 自定义提供商 | GuardrailProvider Protocol 实现 |

### OAuth
| 用途 | 描述 |
|------|------|
| MCP HTTP/SSE | OAuthTokenManager (client_credentials, refresh_token) |
| Claude Code CLI | OAuth 凭证自动加载 (~/.claude/.credentials.json) |
| Codex CLI | OAuth 凭证自动加载 (~/.codex/auth.json) |

---

## 工程化

### 包管理
| 工具 | 用途 |
|------|------|
| uv | Python 包管理 + 工作空间 |
| pnpm 10.26.2 | 前端包管理 (corelock) |

### 代码质量
| 工具 | 配置 | 规则 |
|------|------|------|
| ruff | ruff.toml | 行长度 240，双引号，空格缩进 |
| ruff format | ruff.toml | 代码格式化 |

### 测试
| 工具 | 用途 |
|------|------|
| pytest | 单元测试框架 |
| pytest-asyncio | 异步测试支持 |
| Vitest | 前端单元测试 |
| Playwright | 前端 E2E 测试 (Chromium) |

### CI/CD
| Workflow | 触发 | 内容 |
|----------|------|------|
| backend-unit-tests | PR/Push | uv sync + make test |
| frontend-unit-tests | PR/Push | pnpm install + make test |
| lint-check | PR/Push | ruff + prettier + tsc |
| e2e-tests | PR/Push (frontend/*) | Playwright Chromium |

### 容器化
| 文件 | 用途 |
|------|------|
| Dockerfile | 后端容器构建 |
| docker-compose | Docker 开发环境 |
| setup-sandbox | Docker 沙箱设置 |

---

## LLM 提供商支持

| 提供商 | 实现方式 | 特色功能 |
|--------|----------|----------|
| **OpenAI** | ChatOpenAI (langchain-openai) | 标准支持 |
| **Anthropic** | ChatAnthropic + 自定义扩展 | OAuth (sk-ant-oat)、Prompt Caching、Claude Code 凭证 |
| **vLLM** | VllmChatModel (ChatOpenAI 子类) | vLLM 0.19.0 兼容、reasoning 字段保留 |
| **MindIE** | ChatMindIE (BaseChatModel 子类) | 华为 MindIE、消息扁平化、XML 工具转换 |
| **Gemini** | PatchedChatOpenAI | thought_signature 保留 |
| **DeepSeek** | PatchedChatDeepSeek | reasoning_content 保留 |
| **MiniMax** | PatchedChatMiniMax | reasoning_split 映射 |
| **OpenAI Codex** | OpenAICodexProvider | Codex CLI OAuth、Responses API |

---

## 依赖版本矩阵 (核心)

| 依赖 | 最低版本 | 用途 |
|------|----------|------|
| Python | 3.12 | 运行时 |
| deerflow-harness | workspace | 框架包 |
| fastapi | 0.115.0 | API 框架 |
| httpx | 0.28.0 | HTTP 客户端 |
| python-multipart | 0.0.26 | 文件上传 |
| sse-starlette | 2.1.0 | SSE 流式 |
| uvicorn | 0.34.0 | ASGI 服务器 |
| lark-oapi | 1.4.0 | 飞书 SDK |
| slack-sdk | 3.33.0 | Slack SDK |
| python-telegram-bot | 21.0 | Telegram SDK |
| langgraph-sdk | 0.1.51 | LangGraph 客户端 |
| markdown-to-mrkdwn | 0.3.1 | Slack 格式转换 |
| wecom-aibot-python-sdk | 0.1.6 | 企业微信 SDK |
| debugpy | 1.8.0 | 调试 (dev) |
| prompt-toolkit | 3.0.0 | 交互式调试 (dev) |
| pytest | 9.0.3 | 测试 (dev) |
| pytest-asyncio | 1.3.0 | 异步测试 (dev) |
| ruff | 0.14.11 | Lint (dev) |
