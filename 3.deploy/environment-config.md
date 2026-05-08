# DeerFlow Backend — 环境划分与配置管理

## 1. 环境划分

项目定义了三套独立运行环境，每套有明确的启动脚本、服务组合和资源配置：

| 环境 | 启动命令 | 进程/容器数 | 热重载 | 适用场景 |
|------|----------|------------|--------|----------|
| **开发环境 (Dev)** | `make dev` / `make docker-start` | 4 进程或 4-5 容器 | ✓ | 本地开发、调试 |
| **开发 + Gateway (Dev-Pro)** | `make dev-pro` / `make docker-start-pro` | 3 进程或 3-4 容器 | ✓ | Gateway 模式调试 |
| **生产环境 (Prod)** | `make start` / `make up` | 4 进程或 4-5 容器 | ✗ | 本地生产测试、私有化部署 |
| **生产 + Gateway (Prod-Pro)** | `make start-pro` / `make up-pro` | 3 进程或 3-4 容器 | ✗ | 生产 Gateway 模式 |
| **守护进程模式 (Daemon)** | `make dev-daemon` / `make start-daemon` | 后台运行 | 视模式 | CI/后台服务 |

### 运行时模式

| 模式 | LangGraph Server | Agent 运行时 | 进程差异 |
|------|------------------|-------------|----------|
| **Standard** | ✓ 独立进程 (2024) | LangGraph 进程内 | 4 进程 |
| **Gateway (实验性)** | ✗ 跳过 | 嵌入 Gateway (8001) | 3 进程 |

**@see** `scripts/serve.sh:114-127`, `scripts/deploy.sh:29-54`

---

## 2. 环境配置管理方案

### 2.1 配置文件体系

```
项目根目录/
├── config.yaml                    ← 运行时主配置 (gitignored, 从 example 复制)
├── config.example.yaml            ← 配置模板 (含 config_version)
├── extensions_config.json         ← MCP + Skills 扩展配置 (gitignored)
├── extensions_config.example.json ← 扩展配置模板
├── .env                           ← 环境变量 (gitignored, 包含 API Keys)
├── frontend/.env                  ← 前端环境变量
└── frontend/.env.local            ← 前端本地覆盖 (serve.sh 自动管理)
```

### 2.2 配置解析优先级

**主配置 (`config.yaml`)** — `@see deerflow/config/app_config.py:72-95`

```
1. config_path 参数 (最高优先级)
2. DEER_FLOW_CONFIG_PATH 环境变量
3. backend/config.yaml (backend 目录)
4. config.yaml (项目根目录 — 推荐)
```

**扩展配置 (`extensions_config.json`)** — `@see deerflow/config/extensions_config.py`

```
1. config_path 参数
2. DEER_FLOW_EXTENSIONS_CONFIG_PATH 环境变量
3. backend/extensions_config.json
4. extensions_config.json (项目根目录 — 推荐)
```

### 2.3 环境变量注入链路

```
.env 文件
  ↓
scripts/serve.sh: source .env (set -a / set +a)
  ↓
docker-compose.yaml: env_file 指令
  ↓
容器内环境变量
  ↓
deerflow/config/app_config.py: load_dotenv() + os.getenv()
  ↓
AppConfig 实例 ($VAR 值替换)
```

### 2.4 前端 .env.local 自动同步

**@see** `scripts/serve.sh:193-212`

```bash
# Gateway 模式下，自动修改前端路由指向 Gateway 兼容 API
sync_frontend_env() {
    if $GATEWAY_MODE; then
        # 写入 NEXT_PUBLIC_LANGGRAPH_BASE_URL=/api/langgraph-compat
        sed -i "s|^${ENV_KEY}=.*|${ENV_KEY}=/api/langgraph-compat|" .env.local
    else
        # 删除覆盖行，使用默认 /api/langgraph
        sed -i "/^${ENV_KEY}=/d" .env.local
    fi
}
```

### 2.5 配置热重载

**@see** `deerflow/config/app_config.py:300-329`

```python
def get_app_config() -> AppConfig:
    """缓存单例 + mtime 自动热重载"""
    global _app_config, _app_config_mtime

    # 1. ContextVar 运行时覆盖优先 (测试场景)
    runtime_override = _current_app_config.get()
    if runtime_override: return runtime_override

    # 2. 比较文件 mtime
    resolved_path = AppConfig.resolve_config_path()
    current_mtime = _get_config_mtime(resolved_path)

    # 3. 路径变更或 mtime 增大 → 重新加载
    if _app_config_mtime != current_mtime:
        _load_and_cache_app_config()

    return _app_config
```

**生效时机**: 每次 `make_lead_agent()` 调用时都会调用 `get_app_config()`，因此配置变更在下次 Agent 创建时自动生效。

### 2.6 配置版本管理

**@see** `deerflow/config/app_config.py:169-211`

```python
def _check_config_version(cls, config_data, config_path):
    """对比用户 config.yaml vs config.example.yaml 的版本号"""
    user_version = int(config_data.get("config_version", 0))
    example_version = int(example_data.get("config_version", 0))

    if user_version < example_version:
        logger.warning(
            "Your config.yaml (version %d) is outdated — run `make config-upgrade`",
            user_version, example_version
        )
```

---

## 3. 构建打包流程

### 3.1 本地开发构建

```
make dev (scripts/serve.sh --dev)
  ↓
1. scripts/check.py — 检查 Python/Node/nginx/pnpm/uv 是否安装
  ↓
2. scripts/config-upgrade.sh — 合并新配置字段
  ↓
3. cd backend && uv sync — 安装 Python 依赖
   cd frontend && pnpm install — 安装前端依赖
  ↓
4. sync_frontend_env() — 同步前端 .env.local
  ↓
5. stop_all() — 清理残留进程
  ↓
6. 启动 4 个服务 (LangGraph → Gateway → Frontend → Nginx)
   - 每个服务通过 wait-for-port.sh 等待端口就绪
   - 日志输出到 logs/{langgraph,gateway,frontend,nginx}.log
```

### 3.2 Docker 生产构建

**后端 Dockerfile 三阶段构建** — `@see backend/Dockerfile`

```
Stage 1: Builder (python:3.12-slim-bookworm)
  ├── apt-get install build-essential nodejs
  ├── COPY --from=uv-source /uv /uvx
  ├── COPY backend ./backend
  └── uv sync (带 cache mount)

Stage 2: Dev (继承 Builder)
  ├── COPY --from=docker:cli /usr/local/bin/docker
  └── CMD: uvicorn --reload (开发用)

Stage 3: Runtime (python:3.12-slim-bookworm)
  ├── COPY --from=builder /usr/bin/node + node_modules
  ├── COPY --from=docker:cli /usr/local/bin/docker (DooD)
  ├── COPY --from=uv-source /uv /uvx
  ├── COPY --from=builder /app/backend ./backend (含预构建 .venv)
  └── CMD: uv run --no-sync uvicorn (生产用, 无需重新安装依赖)
```

**前端 Dockerfile 三阶段构建** — `@see frontend/Dockerfile`

```
Stage 1: Base (node:22-alpine)
  ├── corepack install pnpm@10.26.2
  └── COPY frontend ./frontend

Stage 2: Dev
  └── pnpm install --frozen-lockfile
      CMD: pnpm dev

Stage 3: Builder
  ├── pnpm install --frozen-lockfile
  └── SKIP_ENV_VALIDATION=1 pnpm build

Stage 4: Prod (node:22-alpine)
  └── COPY --from=builder /app/frontend ./frontend
      CMD: pnpm start
```

### 3.3 构建参数 (受限网络支持)

| 参数 | 默认值 | 用途 |
|------|--------|------|
| `APT_MIRROR` | (空) | Debian apt 源镜像 (如 `mirrors.aliyun.com`) |
| `UV_IMAGE` | `ghcr.io/astral-sh/uv:0.7.20` | uv 工具源镜像 |
| `UV_INDEX_URL` | `https://pypi.org/simple` | Python 包索引 |
| `NPM_REGISTRY` | (空) | npm/pnpm 源镜像 (如 `registry.npmmirror.com`) |
| `PNPM_STORE_PATH` | `/root/.local/share/pnpm/store` | pnpm 缓存目录 |

**@see** `backend/Dockerfile:14-17,46-47`, `frontend/Dockerfile:16-22`

### 3.4 构建产物

| 产物 | 来源 | 用途 |
|------|------|------|
| Backend Docker Image | `docker compose build` (backend/Dockerfile) | Gateway + LangGraph 容器 |
| Frontend Docker Image | `docker compose build` (frontend/Dockerfile) | Next.js 容器 |
| Provisioner Docker Image | `docker compose build` (docker/provisioner/Dockerfile) | Kubernetes 沙箱调配器 |
| .venv | `uv sync` | Python 虚拟环境 |
| node_modules | `pnpm install` | 前端依赖 |
| frontend/.next/ | `pnpm build` | Next.js 构建产物 |
