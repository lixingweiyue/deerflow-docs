# DeerFlow Backend — 模块依赖关系图

## 模块依赖总览

```
app/gateway/routers/ ──────┐
                           ↓
app/gateway/services.py ←─ deerflow/runtime/
                           ↓
app/gateway/deps.py ←───── deerflow/agents/
                           ↓
app/channels/ ←─────────── deerflow/config/
                           ↓
deerflow/models/ ←──────── deerflow/reflection/
                           ↓
deerflow/sandbox/ ←─────── deerflow/utils/
                           ↓
deerflow/mcp/ ←─────────── deerflow/uploads/
                           ↓
deerflow/guardrails/
deerflow/tracing/
deerflow/skills/
deerflow/subagents/
deerflow/tools/
```

---

## 详细模块依赖

### 1. 应用层 → 框架层 (依赖方向: 单向)

```
app/gateway/routers/
├── agents.py          → deerflow.config.agents_config
│                         deerflow.skills.*
│                      → deerflow.config.acp_config
│
├── artifacts.py       → deerflow.config.paths
│                         deerflow.uploads.*
│
├── mcp.py             → deerflow.config.extensions_config
│                         deerflow.mcp.*
│
├── memory.py          → deerflow.config.memory_config
│                         deerflow.agents.memory.*
│
├── models.py          → deerflow.config.model_config
│                         deerflow.config.token_usage_config
│
├── skills.py          → deerflow.skills.*
│                         deerflow.config.skills_config
│
├── threads.py         → deerflow.config.app_config
│                         deerflow.agents.checkpointer.*
│
├── thread_runs.py     → deerflow.runtime.runs.*
│                         deerflow.runtime.stream_bridge.*
│
├── uploads.py         → deerflow.uploads.*
│                         deerflow.config.paths
│
└── channels.py        → app.channels.service

app/channels/
├── manager.py         → deerflow.config.app_config
│                         deerflow.config.paths
│                      → langgraph-sdk (外部)
│
├── feishu.py          → lark-oapi (外部)
├── slack.py           → slack-sdk (外部)
├── telegram.py        → python-telegram-bot (外部)
├── discord.py         → discord.py (外部)
├── wechat.py          → HTTP 库
└── wecom.py           → wecom-aibot-python-sdk (外部)
```

### 2. 框架层内部依赖

```
deerflow/agents/
├── lead_agent/agent.py    → deerflow.models.factory
│                             deerflow.agents.middlewares.*
│                             deerflow.tools.tools
│                             deerflow.config.app_config
│
├── middlewares/           → deerflow.agents.memory.*
│                             deerflow.sandbox.middleware
│                             deerflow.config.*
│
├── memory/updater.py      → deerflow.models.factory
│                             deerflow.agents.memory.prompt
│                             deerflow.agents.memory.storage
│                             deerflow.agents.memory.queue
│
└── checkpointer/          → langgraph-checkpoint (外部)
                              langgraph-checkpoint-sqlite (外部)
                              langgraph-checkpoint-postgres (外部)

deerflow/tools/
├── tools.py               → deerflow.sandbox.tools
│                             deerflow.tools.builtins.*
│                             deerflow.mcp.cache
│                             deerflow.subagents.*
│                             deerflow.community.*
│
└── builtins/              → deerflow.sandbox.*
│                             deerflow.skills.*
│                             deerflow.config.paths
│
deerflow/subagents/
├── executor.py            → deerflow.runtime.stream_bridge.*
│                             deerflow.agents.factory
│
└── registry.py            → deerflow.config.subagents_config
                              deerflow.sandbox.security

deerflow/sandbox/
├── local/local_sandbox    → deerflow.config.paths
│                             deerflow.sandbox.security
│
└── middleware.py          → deerflow.config.sandbox_config
                              deerflow.sandbox.sandbox_provider

deerflow/mcp/
├── tools.py               → langchain-mcp-adapters (外部)
│                             deerflow.mcp.client
│                             deerflow.mcp.oauth
│
└── cache.py               → deerflow.config.extensions_config

deerflow/models/
├── factory.py             → deerflow.reflection.resolvers
│                             deerflow.config.model_config
│                             deerflow.tracing.factory
│
├── claude_provider.py     → anthropic (外部)
│                             deerflow.models.credential_loader
│
└── vllm_provider.py       → langchain-openai (外部)

deerflow/runtime/
├── runs/manager.py        → deerflow.runtime.runs.schemas
│
├── runs/worker.py         → deerflow.runtime.stream_bridge.*
│                             langgraph (外部)
│
└── stream_bridge/         → redis.asyncio (可选, 外部)
```

### 3. 配置模块依赖

```
deerflow/config/
├── app_config.py          → 聚合所有子配置模块
│   ├── model_config.py
│   ├── sandbox_config.py
│   ├── memory_config.py
│   ├── skills_config.py
│   ├── tool_config.py
│   ├── guardrails_config.py
│   ├── tracing_config.py
│   ├── subagents_config.py
│   ├── summarization_config.py
│   ├── title_config.py
│   ├── checkpointer_config.py
│   ├── stream_bridge_config.py
│   ├── acp_config.py
│   ├── tool_search_config.py
│   ├── token_usage_config.py
│   ├── agents_api_config.py
│   ├── skill_evolution_config.py
│   ├── agents_config.py
│   └── paths.py
│
└── extensions_config.py   → 独立加载 extensions_config.json
```

### 4. 外部依赖汇总

| 外部库 | 被哪些模块使用 |
|--------|---------------|
| **langgraph** | agents/, runtime/, checkpointer/ |
| **langchain** | tools/, mcp/, models/, agents/ |
| **langchain-mcp-adapters** | mcp/ |
| **langchain-openai** | models/ (OpenAI/vLLM 提供商) |
| **anthropic** | models/claude_provider.py |
| **fastapi** | app/gateway/ |
| **uvicorn** | app/gateway/ (ASGI 服务器) |
| **sse-starlette** | app/gateway/ (SSE 流式) |
| **httpx** | channels/, mcp/, client.py |
| **pydantic** | config/ 所有模块 |
| **ruff** | 开发工具 (lint/format) |
| **pytest** | tests/ |
| **lark-oapi** | channels/feishu.py |
| **slack-sdk** | channels/slack.py |
| **python-telegram-bot** | channels/telegram.py |
| **discord.py** | channels/discord.py |
| **wecom-aibot-python-sdk** | channels/wecom.py |
| **pymupdf4llm / markitdown** | utils/file_conversion.py |
| **readabilipy** | utils/readability.py |
| **docker** | community/aio_sandbox/ |
| **redis** | runtime/stream_bridge/ |

---

## 循环依赖检查

| 潜在风险 | 状态 | 说明 |
|----------|------|------|
| agents ↔ config | ✅ 安全 | agents import config，config 不 import agents |
| tools ↔ sandbox | ✅ 安全 | tools import sandbox，sandbox 不 import tools |
| runtime ↔ agents | ✅ 安全 | runtime 不 import agents，agents 不 import runtime |
| mcp ↔ config | ✅ 安全 | mcp import extensions_config，config 不 import mcp |
| models ↔ reflection | ✅ 安全 | models import reflection，reflection 不 import models |
| **harness → app** | ✅ 强制禁止 | `test_harness_boundary.py` 在 CI 中拦截 |

---

## 模块耦合度分析

| 模块 | 扇入 (被依赖数) | 扇出 (依赖数) | 耦合度 |
|------|-----------------|---------------|--------|
| **config/app_config** | 12+ | 18 | 高 (枢纽) |
| **config/paths** | 8+ | 0 | 中 (工具) |
| **reflection/resolvers** | 3+ | 0 | 低 (工具) |
| **models/factory** | 4+ | 3 | 中 |
| **sandbox/tools** | 1+ | 3 | 中 |
| **tools/tools** | 2+ | 6 | 高 (装配器) |
| **mcp/cache** | 2+ | 2 | 低 |
| **runtime/stream_bridge** | 3+ | 1 | 低 |
| **agents/lead_agent** | 2+ | 5 | 高 |
| **subagents/executor** | 1+ | 4 | 中 |

> **扇入高**: 被多个模块依赖，变更影响面广 — 需格外注意向后兼容
> **扇出高**: 依赖多个模块，自身稳定性依赖外部 — 需关注依赖更新
