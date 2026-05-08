# 容器编排

## 概述

DeerFlow 使用 Docker Compose 进行容器编排，包含四个针对不同运行场景的 Compose 文件：生产环境、开发环境、仅镜像执行和调试模式。所有服务通过统一的 Nginx 反向代理对外提供，支持基于路径的路由、SSE 流式传输和 CORS 处理。

## Compose 文件矩阵

| 文件 | 目标 | 构建目标 | 热重载 | 卷 | 网络 |
|------|--------|---------------|------------|---------|---------|
| `docker/docker-compose.yaml` | 生产环境 | `prod`（后端）、`prod`（前端） | 否 | 配置 + 数据挂载 | `deer-flow`（桥接） |
| `docker/docker-compose-dev.yaml` | 开发环境 | `dev`（后端）、`dev`（前端） | 是（`--reload`） | 源代码 + `.venv` 卷 | `deer-flow-dev`（桥接，`192.168.200.0/24`） |
| `docker/docker-compose-run.yaml` | 预构建镜像 | 无（使用已有镜像） | 是（仅 gateway） | 源代码 + `.venv` 卷 | `deer-flow-dev`（桥接，`192.168.200.0/24`） |
| `docker/docker-compose-debug.yaml` | 调试覆盖 | 无（扩展 run.yaml） | 是 + debugpy | 同 run.yaml | 继承 |

## 服务拓扑（生产环境）

```
                     ┌─────────────────┐
                     │  Nginx :2026     │
                     │  (反向代理)       │
                     └────┬────┬───────┘
                          │    │
             ┌────────────┘    └─────────────┐
             │                               │
      ┌──────▼──────┐              ┌─────────▼──────────┐
      │  前端        │              │    Gateway :8001   │
      │  (Next.js)  │              │    (FastAPI)       │
      │   :3000     │              │                     │
      └─────────────┘              └─────────┬──────────┘
                                             │
                                    ┌────────▼──────────┐
                                    │  LangGraph :2024  │
                                    │  (langgraph dev)  │
                                    └───────────────────┘
```

所有服务通过 `deer-flow` 桥接网络通信，使用 Docker DNS（服务名称通过 `127.0.0.11` 解析为容器 IP）。

## Nginx 反向代理

### 配置文件

| 文件 | 用途 | 上游解析 |
|------|-------|---------------------|
| `docker/nginx/nginx.conf` | Docker/容器化部署 | 服务名称（`gateway:8001`、`frontend:3000`、`langgraph:2024`） |
| `docker/nginx/nginx.local.conf` | 本地开发（`make dev`） | `127.0.0.1`（localhost） |

### 基于路径的路由

| 位置模式 | 上游 | 备注 |
|-----------------|----------|-------|
| `/api/langgraph/` | `langgraph`（网关模式下为 `gateway`） | 重写由 `LANGGRAPH_UPSTREAM` + `LANGGRAPH_REWRITE` 环境变量控制；SSE 支持需 `proxy_buffering off` |
| `/api/langgraph-compat/` | `gateway` | 仅本地开发（`nginx.local.conf`）；重写为 `/api/$1` 以支持网关模式的 LangGraph 兼容性 |
| `/api/models` | `gateway` | 模型列表 |
| `/api/memory` | `gateway` | 内存管理 |
| `/api/mcp` | `gateway` | MCP 服务器配置 |
| `/api/skills` | `gateway` | Skills 配置 |
| `/api/agents` | `gateway` | Agent 配置 |
| `/api/threads` | `gateway` | 线程管理 |
| `/api/threads/{id}/uploads` | `gateway` | 文件上传；`client_max_body_size 100M`、`proxy_request_buffering off` |
| `/docs`、`/redoc`、`/openapi.json` | `gateway` | API 文档 |
| `/health` | `gateway` | 健康检查（`GET /health` → `{"status": "healthy", "service": "deer-flow-gateway"}`，位于 `backend/app/gateway/app.py:223`） |
| `/api/sandboxes` | `provisioner:8002` | 通过 `set $provisioner_upstream` 动态解析上游（允许 Nginx 在 provisioner 未运行时启动） |
| `/` | `frontend` | Next.js 全匹配；支持 WebSocket 升级 |

### 运行时模式切换

Nginx 通过容器启动时的 `envsubst` 在标准模式和网关模式之间切换：

- **标准模式**（默认）：`LANGGRAPH_UPSTREAM=langgraph:2024`、`LANGGRAPH_REWRITE=/` → `/api/langgraph/*` 代理到 LangGraph 服务器，路径被剥离
- **网关模式**：`LANGGRAPH_UPSTREAM=gateway:8001`、`LANGGRAPH_REWRITE=/api/` → `/api/langgraph/*` 代理到 Gateway 兼容 API，保留 `/api/` 前缀

环境变量处理位于 `docker-compose.yaml:37-39`：
```bash
envsubst '$LANGGRAPH_UPSTREAM $LANGGRAPH_REWRITE' \
  < /etc/nginx/nginx.conf.template > /etc/nginx/nginx.conf
```

### CORS 处理

Nginx 集中管理所有路由的 CORS（`docker/nginx/nginx.conf:44-57`）：
- 通过 `proxy_hide_header` 隐藏上游 CORS 头以防止重复
- 添加 `Access-Control-Allow-Origin: *` 以及完整的方法/头白名单
- 对 `OPTIONS` 预检请求返回 `204`

### SSE/流式传输支持

LangGraph 代理位置（`docker/nginx/nginx.conf:76-86`）：
- `proxy_buffering off` — 禁用响应缓冲
- `proxy_cache off` — 禁用缓存
- `proxy_set_header X-Accel-Buffering no` — 防止上游缓冲
- `chunked_transfer_encoding on` — 启用分块传输编码
- 600 秒超时用于长时间运行的 agent 执行

### IPv6 回退

Docker 开发 Compose（`docker/docker-compose-dev.yaml:84`）在缺少 IPv6 内核支持时移除 IPv6 监听器：
```bash
test -e /proc/net/if_inet6 || sed -i '/listen \[::\]:2026/d' /etc/nginx/nginx.conf
```

## 后端多阶段构建

`backend/Dockerfile` 定义三个阶段：

### 阶段 1：`builder`（`python:3.12-slim-bookworm`）

- 安装 `build-essential`、Node.js 22 和 `uv`
- 使用 `--mount=type=cache,target=/root/.cache/uv` 运行 `uv sync` 以启用构建缓存
- 可选构建参数 `APT_MIRROR` 和 `UV_INDEX_URL` 用于受限网络环境

### 阶段 2：`dev`（扩展 `builder`）

- 保留编译器工具链以便在开发容器中启动时运行 `uv sync`
- 包含 Docker CLI（DooD：`COPY --from=docker:cli`）
- 暴露 `8001`（gateway）和 `2024`（langgraph）

### 阶段 3：`runtime`（`python:3.12-slim-bookworm`）

- 不包含 `build-essential` 的干净镜像（约小 200 MB）
- 从 builder 复制 Node.js（用于 `npx` MCP 服务器支持）
- 从 `docker:cli` 复制 Docker CLI
- 使用 `uv run --no-sync`（依赖项已在 builder 中预安装）

### 受限网络支持

| 构建参数 | 默认值 | 用途 |
|-----------|---------|---------|
| `APT_MIRROR` | （空） | 替换 apt 源中的 `deb.debian.org` |
| `UV_IMAGE` | `ghcr.io/astral-sh/uv:0.7.20` | 覆盖 uv 源镜像 |
| `UV_INDEX_URL` | `https://pypi.org/simple` | 覆盖 PyPI 索引 |

## 前端多阶段构建

`frontend/Dockerfile` 定义四个阶段：

### 阶段 1：`base`（`node:22-alpine`）

- 启用 `corepack` 并安装 `pnpm@10.26.2`
- 配置 pnpm 存储目录和可选的 registry 覆盖
- 复制前端源代码

### 阶段 2：`dev`（扩展 `base`）

- 运行 `pnpm install --frozen-lockfile`
- 暴露 `3000`
- CMD 由 docker-compose 覆盖为运行 `pnpm dev`

### 阶段 3：`builder`（扩展 `base`）

- 运行 `pnpm install --frozen-lockfile`
- 运行 `SKIP_ENV_VALIDATION=1 pnpm build`（环境变量在运行时注入）

### 阶段 4：`prod`（`node:22-alpine`）

- 最小运行时，包含从 builder 复制的预构建输出
- CMD：`pnpm start`
- 未指定 `--target` 时的默认目标

### 受限网络支持

| 构建参数 | 默认值 | 用途 |
|-----------|---------|---------|
| `NPM_REGISTRY` | （空） | 配置 `COREPACK_NPM_REGISTRY` 和 `pnpm config set registry` |
| `PNPM_STORE_PATH` | `/root/.local/share/pnpm/store` | 覆盖 pnpm 缓存目录 |

## 开发模式卷策略

开发 Compose 使用命名 Docker 卷以防止主机目录覆盖（shadowing）：

| 卷 | 用途 |
|--------|---------|
| `gateway-venv` | 保留镜像构建时创建的 `.venv`（会被 `../backend/:/app/backend/` 挂载覆盖） |
| `langgraph-venv` | 同上，用于 LangGraph 容器 |
| `gateway-uv-cache` | Docker 管理的 uv 缓存（避免 macOS/Docker Desktop 上的符号链接问题） |
| `langgraph-uv-cache` | 同上，用于 LangGraph 容器 |

源代码通过绑定挂载实现热重载（`docker/docker-compose-dev.yaml:104-107`）：
```yaml
volumes:
  - ../frontend/src:/app/frontend/src
  - ../frontend/public:/app/frontend/public
  - ../frontend/next.config.js:/app/frontend/next.config.js:ro
```

## 调试模式

`docker/docker-compose-debug.yaml` 扩展 `docker-compose-run.yaml`，添加 `debugpy` 支持：

| 服务 | 调试端口 | 命令 |
|---------|-----------|---------|
| Gateway | `5678` → `5678` | `python -m debugpy --listen 0.0.0.0:5678 --wait-for-client -m uvicorn ...` |
| LangGraph | `5679` → `5678` | `python -m debugpy --listen 0.0.0.0:5678 --wait-for-client langgraph dev ...` |

首次启动时自动安装 `debugpy`（如未安装）。设置 `restart: "no"` 以防止调试期间重启循环。

使用方法：
```bash
docker compose -p deer-flow-dev \
  -f docker/docker-compose-run.yaml \
  -f docker/docker-compose-debug.yaml up -d
```

## 生产部署脚本

`scripts/deploy.sh` 通过以下命令编排生产部署：

| 命令 | 描述 |
|---------|-------------|
| `deploy.sh` | 构建 + 以标准模式启动（默认） |
| `deploy.sh --gateway` | 构建 + 以网关模式启动 |
| `deploy.sh build` | 仅构建镜像（模式无关） |
| `deploy.sh start [--gateway]` | 启动预构建镜像 |
| `deploy.sh down` | 停止并移除容器 |

### 自动检测流程

1. **沙箱模式**：通过 `awk` 从 `config.yaml` 提取 `sandbox.use` 和 `sandbox.provisioner_url`
2. **服务选择**：
   - 标准模式：`frontend gateway langgraph nginx`
   - 网关模式：`frontend gateway nginx`（无 langgraph 容器）
   - Provisioner 沙箱：添加 `provisioner` 服务
3. **Docker 套接字校验**：`aio` 和 `provisioner` 沙箱模式必需

### 密钥管理

`BETTER_AUTH_SECRET` 通过 `python3 -c 'import secrets; print(secrets.token_hex(32))'` 生成一次，并持久化到 `$DEER_FLOW_HOME/.better-auth-secret`（权限 `chmod 600`）。后续启动从文件加载。

### 配置播种

如果 `config.yaml` 不存在，`deploy.sh` 从 `config.example.yaml` 播种并警告用户运行 `make setup` 或手动编辑。

## DooD（Docker-outside-of-Docker）

Gateway 和 LangGraph 容器访问主机 Docker 守护进程以进行沙箱管理：

| 组件 | 卷 | 环境变量 |
|-----------|--------|-----------------|
| Docker 套接字 | `${DEER_FLOW_DOCKER_SOCKET}:/var/run/docker.sock` | `DEER_FLOW_SANDBOX_HOST=host.docker.internal` |
| CLI 认证（自动认证） | `~/.claude:/root/.claude:ro`、`~/.codex:/root/.codex:ro` | — |
| 主机路径转换 | — | `DEER_FLOW_HOST_BASE_DIR`、`DEER_FLOW_HOST_SKILLS_PATH` |

`host.docker.internal` 通过 `extra_hosts: "host.docker.internal:host-gateway"` 映射以实现跨平台兼容（Linux 需要显式映射；macOS/Windows 自动解析）。
