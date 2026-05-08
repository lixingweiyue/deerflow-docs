# 部署架构

## 概述

DeerFlow 提供分层部署模型，涵盖本地开发、基于 Docker 的开发以及基于 Docker 的生产环境。系统作为 3-4 个协作进程运行，统一由 Nginx 反向代理接收流量，所有进程通过基于 bash 的服务编排器 `scripts/serve.sh` 或 Docker Compose 启动。

## 环境矩阵

| 环境 | 启动器 | 模式 | 热重载 | 构建 | 关键脚本 |
|-------------|----------|------|------------|-------|------------|
| **开发（本地）** | `make dev` → `serve.sh --dev` | 标准（4 进程） | 是 | `pnpm dev` + uvicorn `--reload` | `scripts/serve.sh` |
| **开发网关** | `make dev-pro` → `serve.sh --dev --gateway` | 网关（3 进程，无 LangGraph） | 是 | 同开发环境 | `scripts/serve.sh` |
| **开发守护进程** | `make dev-daemon` → `serve.sh --dev --daemon` | 标准，后台运行 | 是 | 同开发环境 | `scripts/serve.sh` |
| **开发 Docker** | `make docker-start` → `docker.sh start` | 标准，容器化 | 是（`--reload`） | `dev` 阶段（保留编译器） | `scripts/docker.sh` + `docker-compose-dev.yaml` |
| **开发 Docker 网关** | `make docker-start-pro` → `docker.sh start --gateway` | 网关，容器化 | 是（`--reload`） | `dev` 阶段 | `scripts/docker.sh` + `docker-compose-dev.yaml` |
| **生产（本地）** | `make start` → `serve.sh --prod` | 标准（4 进程） | 否 | `pnpm run preview`（自动构建） | `scripts/serve.sh` |
| **生产网关** | `make start-pro` → `serve.sh --prod --gateway` | 网关（3 进程） | 否 | 同生产环境 | `scripts/serve.sh` |
| **生产守护进程** | `make start-daemon` → `serve.sh --prod --daemon` | 标准，后台运行 | 否 | 同生产环境 | `scripts/serve.sh` |
| **生产 Docker** | `make up` → `deploy.sh` | 标准，容器化 | 否 | `prod`/`runtime` 阶段 | `scripts/deploy.sh` + `docker-compose.yaml` |
| **生产 Docker 网关** | `make up-pro` → `deploy.sh --gateway` | 网关，容器化 | 否 | `prod`/`runtime` 阶段 | `scripts/deploy.sh --gateway` + `docker-compose.yaml` |

## 运行时模式

### 标准模式（4 进程）

```
┌─────────────────────────────────────────────────────────┐
│                     Nginx :2026                         │
│                  （反向代理）                              │
└───┬───────────────────┬───────────────────┬─────────────┘
    │ /api/langgraph/*  │ /api/*            │ /
    ▼                   ▼                   ▼
┌───────────┐    ┌─────────────┐    ┌─────────────┐
│ LangGraph │    │   Gateway   │    │   前端      │
│  :2024    │    │   :8001     │    │   :3000     │
│ （agent   │    │ （REST API） │    │ (Next.js)   │
│  运行时）  │    │             │    │             │
└───────────┘    └─────────────┘    └─────────────┘
```

- `scripts/serve.sh:272-286` — 使用 `langgraph dev` 启动 LangGraph 服务器
- `scripts/serve.sh:289-291` — 使用 uvicorn 启动 Gateway
- `scripts/serve.sh:294-296` — 使用 `pnpm dev` 或 `pnpm preview` 启动前端
- `scripts/serve.sh:299-301` — 使用 `nginx.local.conf` 启动 Nginx

### 网关模式（3 进程，实验性）

```
┌─────────────────────────────────────────────────────────┐
│                     Nginx :2026                         │
│                  （反向代理）                              │
└───┬─────────────────────┬───────────────────────────────┘
    │ /api/langgraph-compat/*                             │ /
    ▼ （重写为 /api/*）                                     ▼
┌─────────────┐                                  ┌─────────────┐
│   Gateway   │                                  │   前端      │
│   :8001     │                                  │   :3000     │
│ （REST API +│                                  │ (Next.js)   │
│  嵌入式     │                                  │             │
│  运行时）   │                                  │             │
└─────────────┘                                  └─────────────┘
```

- `scripts/serve.sh:114-116` — 设置 `SKIP_LANGGRAPH_SERVER=1` 以跳过 LangGraph
- `scripts/serve.sh:197-203` — 将 `frontend/.env.local` 同步为 `NEXT_PUBLIC_LANGGRAPH_BASE_URL=/api/langgraph-compat`
- Agent 运行时通过 `RunManager` + `StreamBridge` 嵌入在 Gateway 中

## 服务启动顺序

`scripts/serve.sh` 以严格的顺序和端口就绪检查编排所有进程：

### 启动顺序

| 步骤 | 服务 | 端口 | 超时时间 | 命令 |
|------|---------|------|---------|---------|
| 1 | LangGraph | 2024 | 60 秒 | `langgraph dev --no-browser --n-jobs-per-worker 10` |
| 2 | Gateway | 8001 | 30 秒 | `uvicorn app.gateway.app:app --port 8001 [--reload]` |
| 3 | 前端 | 3000 | 120 秒 | `pnpm dev`（开发）或 `pnpm run preview`（生产） |
| 4 | Nginx | 2026 | 10 秒 | `nginx -c nginx.local.conf` |

在网关模式下跳过 `LangGraph`。每个服务在启动下一个之前使用 `scripts/wait-for-port.sh` 进行就绪检查。

### 进程生命周期

- **前台模式**：`trap cleanup INT TERM` 捕获信号并调用 `stop_all()`，后者按名称和端口杀死所有子进程
- **守护进程模式**：`nohup sh -c "$cmd" > /dev/null 2>&1 &` 启动每个服务，分离并退出
- **停止函数**（`serve.sh:80-96`）：使用按进程名称的 `pkill` + `_kill_port()` 强制杀死端口 2024/8001/3000 上的任何进程，然后调用 `cleanup-containers.sh` 清理沙箱容器

### 网关模式前端同步

`serve.sh:196-210` 管理 `frontend/.env.local` 以正确路由前端 API 调用：

| 模式 | `NEXT_PUBLIC_LANGGRAPH_BASE_URL` | Nginx 路由 |
|------|----------------------------------|-------------|
| 标准 | （未设置，回退到 `/api/langgraph`） | `/api/langgraph/*` → LangGraph:2024 |
| 网关 | `/api/langgraph-compat` | `/api/langgraph-compat/*` → Gateway:8001 → `/api/*` |

## 配置管理架构

### 解析优先级

定义在 `backend/packages/harness/deerflow/config/app_config.py:300-329`：

```
CLI 参数（--config-path）
  │
  ▼
DEER_FLOW_CONFIG_PATH 环境变量
  │
  ▼
backend/config.yaml（相对于当前目录）
  │
  ▼
config.yaml（当前目录）
  │
  ▼
config.yaml（父目录）
```

### 带自动重载的单例缓存

`AppConfig` 使用模块级单例模式，支持基于 mtime 的热重载：

```python
# app_config.py:272-328
_app_config: AppConfig | None = None          # 缓存单例
_app_config_path: Path | None = None           # 追踪文件位置
_app_config_mtime: float | None = None         # 追踪修改时间

def get_app_config() -> AppConfig:
    resolved_path = AppConfig.resolve_config_path()
    current_mtime = _get_config_mtime(resolved_path)
    
    should_reload = (
        _app_config is None                    # 首次调用
        or _app_config_path != resolved_path    # 路径变更
        or _app_config_mtime != current_mtime   # 文件修改
    )
    if should_reload:
        _load_and_cache_app_config(str(resolved_path))
    return _app_config
```

关键行为：
- **自动检测文件变更**：文件修改后，下一次调用 `get_app_config()` 将触发重载
- **通过 ContextVar 实现线程安全**：`_current_app_config` 允许为测试进行按上下文覆盖
- **自定义配置绕过**：`_app_config_is_custom` 标志阻止手动设置配置的自动重载
- **强制重载**：`reload_app_config()` 始终从磁盘重载
- **重置**：`reset_app_config()` 为测试清除缓存

### 配置版本管理

`config_upgrade.sh` 使用内联 Python 和 PyYAML 实现：

1. 比较 `config.yaml`（用户）和 `config.example.yaml`（规范）之间的 `config_version`
2. 应用版本特定的**迁移**（对重命名路径的文本替换）
3. 从示例配置中递归**合并缺失字段**到用户配置
4. **备份**当前配置到 `config.yaml.bak`
5. 更新 `config_version` 以匹配示例配置

迁移定义在 `config-upgrade.sh:78-93`：
```python
MIGRATIONS = {
    1: {
        'description': '将 src.* 模块路径重命名为 deerflow.*',
        'replacements': [
            ('src.community.', 'deerflow.community.'),
            ('src.sandbox.', 'deerflow.sandbox.'),
            ('src.models.', 'deerflow.models.'),
            ('src.tools.', 'deerflow.tools.'),
        ],
    },
}
```

### 环境变量链

环境变量通过多层注入流水线流动：

```
┌──────────────┐
│ .env 文件    │  用户定义的密钥和配置
└──────┬───────┘
       │ set -a; source .env; set +a   （serve.sh:38-42）
       ▼
┌──────────────┐
│ Shell 环境   │  可用于所有子进程
└──────┬───────┘
       │ docker-compose env_file:      （docker-compose.yaml:111）
       │ container environment:         （docker-compose.yaml:99-114）
       ▼
┌──────────────┐
│ 容器环境变量  │  运行时环境
└──────┬───────┘
       │ load_dotenv() + resolve_env_vars()
       ▼
┌──────────────┐
│ AppConfig    │  以 $ 开头的值从环境变量解析
│ (Pydantic)   │  例如：api_key: $OPENAI_API_KEY
└──────────────┘
```

## 构建与打包流程

### 本地开发构建

无显式构建步骤 — 所有依赖项在启动时安装：

```
make dev/dev-pro/start
  │
  ├── scripts/check.py          ← 工具链验证
  │
  └── scripts/serve.sh
        │
        ├── config-upgrade.sh     ← 配置版本检查与升级
        │
        ├── uv sync --quiet       ← 后端依赖（Python 3.12+）
        │
        ├── pnpm install --silent ← 前端依赖（Node 22, pnpm 10.26.2）
        │
        ├── sync_frontend_env     ← .env.local 路由覆盖
        │
        └── 启动服务              ← 4 个有序进程
```

### Docker 构建（生产环境）

```
┌─────────────────────────────────────────────────────────────┐
│                    docker-compose.yaml                      │
│                          或者                                │
│                 scripts/deploy.sh                           │
│                                                             │
│  ┌─────────────────┐               ┌─────────────────────┐  │
│  │ 后端构建         │               │ 前端构建            │  │
│  │ (backend/       │               │ (frontend/          │  │
│  │  Dockerfile)    │               │  Dockerfile)        │  │
│  ├─────────────────┤               ├─────────────────────┤  │
│  │ builder 阶段    │               │ base 阶段           │  │
│  │ ├─ python:3.12  │               │ ├─ node:22-alpine   │  │
│  │ ├─ build-essential              │ ├─ corepack+pnpm    │  │
│  │ ├─ Node.js 22   │               │ ├─ COPY 源代码      │  │
│  │ ├─ uv install   │               ├─────────────────────┤  │
│  │ └─ uv sync      │               │ dev 阶段 (--target  │  │
│  │                 │               │ ├─ FROM base        │  │
│  │ dev 阶段        │               │ └─ pnpm install     │  │
│  │ ├─ FROM builder │               ├─────────────────────┤  │
│  │ ├─ + Docker CLI │               │ builder 阶段        │  │
│  │ └─ (保留        │               │ ├─ FROM base        │  │
│  │    build-ess.)  │               │ ├─ pnpm install     │  │
│  │                 │               │ └─ pnpm build       │  │
│  │ runtime 阶段    │               ├─────────────────────┤  │
│  │ ├─ python:3.12  │               │ prod 阶段           │  │
│  │ │   -slim       │               │ ├─ node:22-alpine   │  │
│  │ ├─ COPY --from= │               │ ├─ corepack+pnpm    │  │
│  │ │   builder     │               │ └─ COPY --from=     │  │
│  │ ├─ + Node.js    │               │      builder        │  │
│  │ ├─ + Docker CLI │               └─────────────────────┘  │
│  │ └─ ~200MB 节省  │                                         │
│  └─────────────────┘                                         │
└─────────────────────────────────────────────────────────────┘
```

### 受限网络环境的构建参数

| 参数 | 使用方 | 用途 | 示例 |
|-----|---------|---------|---------|
| `APT_MIRROR` | 后端 Dockerfile | 替换 `deb.debian.org` | `mirrors.aliyun.com` |
| `UV_INDEX_URL` | 后端 Dockerfile | 覆盖 PyPI 索引 | `https://mirrors.aliyun.com/pypi/simple` |
| `UV_IMAGE` | 后端 Dockerfile | 覆盖 uv 镜像源 | 私有 registry |
| `NPM_REGISTRY` | 前端 Dockerfile | 覆盖 npm registry | `https://registry.npmmirror.com` |
| `PNPM_STORE_PATH` | 前端 Dockerfile | 覆盖 pnpm 缓存目录 | 自定义路径 |
| `PIP_INDEX_URL` | Provisioner Dockerfile | 覆盖 pip 索引 | 私有 registry |

### 开发 Docker 容器启动顺序

开发模式容器在启动时运行初始的 `uv sync` 和 `pip install debugpy`（条件性）：

```bash
# docker-compose-dev.yaml gateway 命令：
cd backend && (
  uv sync || (uv venv --allow-existing .venv && uv sync)
) &&
PYTHONPATH=. uv run uvicorn app.gateway.app:app --host 0.0.0.0 --port 8001 --reload
```

卷通过命名 Docker 卷（`gateway-venv`、`langgraph-venv`）在重启间保留 `.venv`，而 `.cache/uv` 使用独立的 `gateway-uv-cache` 卷以避免 macOS 上的符号链接问题。

## 负载均衡与高可用性

### 当前状态：单实例

所有服务作为单实例运行。没有多实例部署、超出 Nginx 轮询上游解析之外的负载均衡，也没有自动故障转移。

### Nginx 负载均衡

Nginx 使用 Docker DNS 进行上游名称解析：

```nginx
# docker/nginx/nginx.conf:25-35
upstream gateway {
    server gateway:8001;
}

upstream langgraph {
    server ${LANGGRAPH_UPSTREAM};
}

upstream frontend {
    server frontend:3000;
}
```

- Docker DNS（`resolver 127.0.0.11 valid=10s`）将服务名称解析为容器 IP
- 上游在 Nginx 启动时解析，并在部署生命周期内保持有效
- 上游服务器无主动健康检查（标准 nginx:alpine 不支持 `zone`/`resolve`）
- 无 `max_fails`/`fail_timeout` 配置用于自动故障转移

### 进程级弹性

- 所有 Docker Compose 服务设置 `restart: unless-stopped`（失败或守护进程重启时自动重启）
- `scripts/serve.sh` 使用 `wait-for-port.sh` 进行启动就绪验证
- 本地（非 Docker）部署无进程管理器（systemd、supervisord）
- 无多副本水平扩展

### 超时配置

Nginx 对长时间运行的 agent 请求应用 600 秒超时：

```nginx
proxy_connect_timeout 600s;
proxy_send_timeout 600s;
proxy_read_timeout 600s;
```

这可以防止在长时间 agent 执行期间连接断开（模型可能需要数分钟来生成工具调用和响应）。

### 未实现的功能

- **无多实例扩展**：所有服务每个环境最多运行 1 个实例
- **无自动故障转移**：无健康感知的上游轮换
- **无会话持久性**：无粘性会话（agent 状态在服务器上是线程绑定的）
- **无速率限制**：无请求限流
- **无水平扩展策略**：Gateway 使用 `--workers 4`（`docker-compose.yaml:77`）进行多进程处理，但仅在单个容器内
- **无数据库高可用**：SQLite checkpointer（`checkpoints.db`）是单文件数据库，无复制

## CI/CD 流水线 → 部署流程

```
┌──────────────────────────────────────────────────────────────┐
│                    GitHub Actions CI                         │
│                                                              │
│  ┌────────────────┐  ┌────────────────┐  ┌───────────────┐   │
│  │ 后端测试        │  │ 前端测试        │  │  代码检查     │   │
│  │ (pytest)       │  │ (vitest)       │  │ (ruff+eslint  │   │
│  │                │  │                │  │  +prettier    │   │
│  │                │  │                │  │  +tsc+构建)   │   │
│  └────────────────┘  └────────────────┘  └───────────────┘   │
│                                                              │
│  ┌────────────────┐                                          │
│  │ E2E 测试       │  （仅前端变更时触发）                      │
│  │ (Playwright)   │                                          │
│  └────────────────┘                                          │
└────────────────────────────┬─────────────────────────────────┘
                              │
                              │ （无自动 CD）
                              │
               ┌──────────────┴──────────────┐
               │                             │
     ┌─────────▼──────────┐        ┌────────▼───────────┐
     │  本地部署           │        │  Docker 部署        │
     │  (serve.sh)        │        │  (deploy.sh /       │
     │                    │        │   docker-compose)    │
     │  make dev          │        │                     │
     │  make start        │        │  make up            │
     │  make dev-daemon   │        │  make docker-start  │
     └────────────────────┘        └──────────────────────┘
```

### 发布流程

**无正式的发布流程或版本标记**。该项目未定义：
- 发布分支
- 语义版本标签（git 标签）
- 变更日志生成
- 容器镜像发布到 registry
- 部署到云基础设施（AWS、GCP、Azure 等）

### 回滚策略

- **Docker Compose**：回滚需要停止当前容器并从之前的镜像构建或之前的配置重新启动。无内置回滚命令。
- **本地（serve.sh）**：`make stop` → 使用之前的配置重新启动。无进程快照或状态检查点。
- **配置回滚**：`config-upgrade.sh` 在变更前会创建 `config.yaml.bak`，提供手动恢复途径。

### Docker 镜像版本管理

后端 Dockerfile 使用显式的 UV 版本锁定（`ghcr.io/astral-sh/uv:0.7.20`）和 Python 基础镜像（`python:3.12-slim-bookworm`）。前端 Dockerfile 使用 `node:22-alpine` 和 `pnpm@10.26.2`。

## 监控与可观测性

### 日志基础设施

```
┌─────────────────────────────────────────────────────────────┐
│                      日志来源                                │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  LangGraph   │  │   Gateway    │  │   前端       │      │
│  │  (Python     │  │  (Python     │  │  (Next.js    │      │
│  │   logging)   │  │   logging)   │  │   console)   │      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
│         │                 │                 │               │
│         └────────┬────────┴────────┬────────┘               │
│                  │                 │                         │
│         ┌────────▼─────────────────▼─────────┐              │
│         │         日志输出                     │              │
│         ├─────────────────────────────────────┤              │
│         │ 本地：logs/{service}.log             │              │
│         │ Docker：stdout/stderr (docker logs)  │              │
│         └─────────────────────────────────────┘              │
│                                                             │
│  ┌──────────────┐                                           │
│  │    Nginx     │                                           │
│  │  （访问日志 + │                                           │
│  │   错误日志）  │                                           │
│  └──────┬───────┘                                           │
│         │                                                    │
│  ┌──────▼───────┐                                           │
│  │ Docker：      │                                           │
│  │ /dev/stdout  │                                           │
│  │ 本地：logs/   │                                           │
│  │ nginx*.log   │                                           │
│  └──────────────┘                                           │
└─────────────────────────────────────────────────────────────┘
```

### 健康检查端点

| 服务 | 端点 | 方法 | 响应 |
|---------|----------|--------|----------|
| Gateway | `GET /health` | 通过 Nginx 代理到 `:2026/health` 或直接访问 `:8001/health` | `{"status": "healthy", "service": "deer-flow-gateway"}` |
| Provisioner | `GET /health` | 直接访问 `:8002/health`（仅 Docker 健康检查） | HTTP 200 |

### 中间件级别的仪表化

agent 运行时中的 18 中间件链包含内置的可观测性点：

| 中间件 | 用途 | 配置方式 |
|------------|---------|---------------|
| `TokenUsageMiddleware` | 记录每次模型调用的输入/输出/总 token 数 | `token_usage.enabled: true` 在 `config.yaml` 中 |
| `SandboxAuditMiddleware` | 审计沙箱化的 shell/文件操作以进行安全日志记录 | 始终激活 |
| `LLMErrorMiddleware` | 捕获并记录 LLM 提供商错误 | 始终激活 |
| `ToolErrorMiddleware` | 捕获并记录工具执行错误 | 始终激活 |
| `GuardrailMiddleware` | 执行前的工具调用授权检查 | `guardrails.enabled: true` 在 `config.yaml` 中 |

### LangSmith 追踪

通过 LangSmith 的可选追踪（默认禁用）：
```
LANGSMITH_TRACING=true
LANGSMITH_API_KEY=<key>
```

### 告警

**未定义任何告警基础设施。** 系统没有：
- 外部运行状态监控告警
- 错误率阈值告警
- 资源耗尽告警（CPU、内存、磁盘）
- 通知集成（Slack、邮件、PagerDuty）

## 目录布局 — 运行时数据

```
backend/.deer-flow/
├── threads/              # 每线程状态
│   └── {thread_id}/
│       └── user-data/
│           ├── workspace/    # Agent 工作目录
│           ├── uploads/      # 用户上传的文件
│           └── outputs/      # 生成的输出文件
├── .better-auth-secret  # 持久化的认证密钥（chmod 600）
├── checkpoints.db       # SQLite 检查点（配置时启用）
├── memory.json          # 全局内存存储
└── wechat/              # 微信频道状态
    └── state/
```

## 进程表汇总

### 本地开发/生产

| 进程 | 二进制文件 | 源码目录 | 端口 | 管理方式 |
|---------|--------|--------|------|------------|
| langgraph | `uv run langgraph dev` | `backend/` | 2024 | serve.sh |
| gateway | `uv run uvicorn app.gateway.app:app` | `backend/` | 8001 | serve.sh |
| frontend | `pnpm dev` / `pnpm run preview` | `frontend/` | 3000 | serve.sh |
| nginx | `nginx`（系统二进制） | `docker/nginx/nginx.local.conf` | 2026 | serve.sh |

### Docker 生产环境

| 容器 | 镜像 | 端口（内部） | 重启策略 |
|-----------|-------|------------------|----------------|
| nginx | `nginx:alpine` | 2026（主机映射） | `unless-stopped` |
| frontend | 从 `frontend/Dockerfile` 构建（prod 阶段） | 3000 | `unless-stopped` |
| gateway | 从 `backend/Dockerfile` 构建（runtime 阶段） | 8001（4 个 uvicorn worker） | `unless-stopped` |
| langgraph | 从 `backend/Dockerfile` 构建（runtime 阶段） | 2024（10 个任务/worker） | `unless-stopped` |
| provisioner | 从 `docker/provisioner/Dockerfile` 构建 | 8002 | `unless-stopped` + Docker 健康检查 |

### Docker 开发环境

| 容器 | 镜像 | 与生产环境的主要差异 |
|-----------|-------|---------------------------|
| nginx | `nginx:alpine` | IPv6 自动检测；DNS `8.8.8.8` |
| frontend | 从 `frontend/Dockerfile` 构建（dev 阶段） | 源代码挂载；`WATCHPACK_POLLING=true` |
| gateway | 从 `backend/Dockerfile` 构建（dev 阶段） | `--reload`；源代码挂载；`.venv` 卷；启动时 `uv sync` |
| langgraph | 从 `backend/Dockerfile` 构建（dev 阶段） | `--reload`（默认）；源代码挂载；`.venv` 卷；启动时 `uv sync` |
| provisioner | 从 `docker/provisioner/Dockerfile` 构建 | 基于主机的卷使用 `SKILLS/THREADS_HOST_PATH` |

### DNS 配置

| DNS 设置 | 生产环境（docker-compose.yaml） | 开发环境（docker-compose-dev.yaml） |
|-------------|----------------------------------|---------------------------------------|
| 解析器 | Docker 内部 `127.0.0.11` | `8.8.8.8`（外部 DNS） |
| 网络 | `deer-flow`（默认桥接设置） | `deer-flow-dev`（桥接，`192.168.200.0/24` 固定子网） |

### CLI 认证自动挂载

Gateway 和 LangGraph 容器均挂载：
| 主机路径 | 容器路径 | 模式 | 用途 |
|-----------|---------------|------|---------|
| `~/.claude/` | `/root/.claude/` | `ro` | Claude Code CLI 凭据 |
| `~/.codex/` | `/root/.codex/` | `ro` | Codex CLI 凭据 |

配置了 `create_host_path: true` 以在主机上自动创建缺失的目录。
