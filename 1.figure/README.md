# DeerFlow Backend — 项目基础画像

> 生成时间：2026-05-07 | 分析范围：`backend/` 目录

## 项目概述

| 属性 | 值 |
|------|-----|
| **项目名称** | DeerFlow |
| **项目类型** | LangGraph 驱动的多 Agent 超级智能体系统 |
| **版本** | 0.1.0 |
| **许可证** | Apache-2.0 |
| **语言要求** | Python ≥ 3.12 |
| **包管理器** | uv (Python), pnpm 10.26.2 (前端) |
| **核心定位** | AI Agent 运行时框架 + 网关 API + 多平台 IM 集成 |

---

## 1. 核心技术栈

### 编程语言与运行时
| 层级 | 技术 | 版本 |
|------|------|------|
| 后端语言 | Python | 3.12+ |
| 包管理 | uv | 最新 |
| 前端语言 | TypeScript | 5.8+ |
| 前端包管理 | pnpm | 10.26.2 |

### 核心框架
| 框架/库 | 用途 |
|---------|------|
| **LangGraph** | Agent 状态机编排与工作流执行 |
| **FastAPI** | 网关 REST API 框架 |
| **LangChain** | LLM 抽象层、Tool 定义、Prompt 模板 |
| **Pydantic** | 数据验证与配置模型 |
| **SSE-Starlette** | Server-Sent Events 流式响应 |
| **Uvicorn** | ASGI 服务器 |

### 关键依赖
| 类别 | 依赖 | 用途 |
|------|------|------|
| IM 集成 | lark-oapi, slack-sdk, python-telegram-bot, discord.py, wecom-aibot-python-sdk | 飞书/Slack/Telegram/Discord/企微/微信 |
| HTTP 客户端 | httpx | 异步 HTTP 请求 |
| MCP | langchain-mcp-adapters | Model Context Protocol 多服务器管理 |
| 文档转换 | pymupdf4llm, markitdown | PDF/PPT/Excel/Word → Markdown |
| 沙箱 | Docker SDK, asyncio | 容器化代码执行 |
| 持久化 | SQLite / PostgreSQL (via langgraph-store) | 检查点与状态存储 |
| 流式后端 | Memory / Redis | StreamBridge 事件队列 |
| 追踪 | LangSmith, Langfuse | 可观测性回调 |
| Lint/Format | ruff | 代码检查与格式化 |
| 测试 | pytest, pytest-asyncio | 单元测试框架 |

### 中间件与基础设施
| 组件 | 作用 |
|------|------|
| **Nginx** (端口 2026) | 反向代理统一入口 |
| **LangGraph Server** (端口 2024) | Agent 运行时与工作流执行 |
| **Gateway API** (端口 8001) | REST API 网关 |
| **Docker** | 沙箱隔离执行环境 |
| **Redis** (可选) | 流式事件分布式后端 |
| **PostgreSQL** (可选) | 检查点分布式存储 |

---

## 2. 工程化方案

### 构建与依赖管理
```
backend/                      # uv workspace
├── pyproject.toml            # 根项目定义 (deer-flow)
└── packages/harness/         # workspace member (deerflow-harness)
    └── pyproject.toml        # harness 包定义
```

### 测试体系
| 工具 | 用途 |
|------|------|
| `pytest` + `pytest-asyncio` | 单元 + 异步测试 |
| `PYTHONPATH=. uv run pytest` | 测试执行命令 |
| `make test` | Makefile 封装 |
| 117 个测试文件 | 覆盖所有核心模块 |

### CI/CD
| Workflow | 触发条件 | 内容 |
|----------|----------|------|
| `backend-unit-tests.yml` | PR / Push | `uv sync --group dev` → `make test` |
| `lint-check.yml` | PR / Push | `make lint` (ruff) |
| `frontend-unit-tests.yml` | PR / Push | `pnpm test` (Vitest) |
| `e2e-tests.yml` | PR / Push | Playwright E2E (Chromium) |

### 代码规范
| 工具 | 规则 |
|------|------|
| **ruff** | Lint + Format |
| 行长度 | 240 字符 |
| 引号 | 双引号 |
| 缩进 | 空格 |
| 类型提示 | 强制 (Python 3.12+) |

---

## 3. 架构模式

本项目采用 **分层架构 + 插件化 + 前后端分离** 的混合模式：

| 模式 | 判断依据 |
|------|----------|
| **前后端分离** | 后端 (FastAPI) 与前端 (Next.js) 独立部署，通过 HTTP API 通信 |
| **分层架构** | Harness (框架层) ↔ App (应用层) 严格依赖方向，Harness 不依赖 App |
| **插件化架构** | 工具 (23 个)、技能 (Skills)、MCP 服务器、IM 渠道、Guardrails 均可运行时热插拔 |
| **中间件链模式** | 18 个中间件按固定顺序组装，形成请求处理管道 |
| **工厂模式** | `create_chat_model()`, `make_lead_agent()`, `create_deerflow_agent()` |
| **策略模式** | 沙箱提供者 (Local/Docker)、检查点后端 (Memory/SQLite/PostgreSQL)、流式后端 (Memory/Redis) |
| **观察者模式** | StreamBridge 事件总线 + MessageBus 异步发布/订阅 |
| **门面模式** | `DeerFlowClient` 封装所有 Agent 能力，提供统一编程接口 |

详见 → [architecture-pattern.md](./architecture-pattern.md)

---

## 4. 项目规模评估

| 指标 | 数量 | 评估 |
|------|------|------|
| Python 源文件 | **177** (harness 143 + app 34) | 中大型 |
| 测试文件 | **117** | 高覆盖 |
| HTTP API 端点 | **63** (14 个路由模块) | 中大型 |
| Pydantic 模型 | **77** | 中大型 |
| Dataclass | **17+** | — |
| LangChain 工具 | **23** (@tool 装饰器) | 丰富 |
| 核心业务模块 | **18** (harness 子包) | 复杂 |
| IM 渠道 | **6** (飞书/Slack/Telegram/Discord/企微/微信) | 广泛 |
| 中间件 | **18** | 丰富 |
| 子 Agent | **2** 内置 + 自定义扩展 | 可扩展 |
| 社区工具提供商 | **7** (InfoQuest/Jina/Firecrawl/Exa/DDG/Tavily/ImageSearch) | 丰富 |

**总体规模：中大型 AI Agent 系统** — 具备企业级多租户、多平台、多模型支撑能力。
