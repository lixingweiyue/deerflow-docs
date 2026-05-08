# 沙箱配置

## 概述

DeerFlow 支持三种沙箱模式，用于 agent 工具执行的隔离。沙箱模式由 `scripts/deploy.sh` 从 `config.yaml` 自动检测，并决定需要启动哪些基础设施组件。

## 沙箱模式检测

`scripts/deploy.sh:146-177` 使用 `awk` 解析 `config.yaml` 以确定沙箱模式：

```bash
detect_sandbox_mode() {
    sandbox_use=$(awk '/^[[:space:]]*sandbox:[[:space:]]*$/ { in_sandbox=1; next }
        in_sandbox && /^[^[:space:]#]/ { in_sandbox=0 }
        in_sandbox && /^[[:space:]]*use:[[:space:]]*/ {
            line=$0; sub(/^[[:space:]]*use:[[:space:]]*/, "", line); print line; exit
        }' "$DEER_FLOW_CONFIG_PATH")

    provisioner_url=$(awk '/^[[:space:]]*sandbox:[[:space:]]*$/ { in_sandbox=1; next }
        in_sandbox && /^[^[:space:]#]/ { in_sandbox=0 }
        in_sandbox && /^[[:space:]]*provisioner_url:[[:space:]]*/ {
            line=$0; sub(/^[[:space:]]*provisioner_url:[[:space:]]*/, "", line); print line; exit
        }' "$DEER_FLOW_CONFIG_PATH")

    if [[ "$sandbox_use" == *"deerflow.community.aio_sandbox:AioSandboxProvider"* ]]; then
        if [ -n "$provisioner_url" ]; then
            echo "provisioner"
        else
            echo "aio"
        fi
    else
        echo "local"
    fi
}
```

### 检测逻辑

| `config.yaml` 中的 `sandbox.use` | `sandbox.provisioner_url` | 检测到的模式 |
|------------------------------|---------------------------|---------------|
| 未设置 / 其他值 | （任意） | `local` |
| 包含 `deerflow.community.aio_sandbox:AioSandboxProvider` | 未设置 | `aio` |
| 包含 `deerflow.community.aio_sandbox:AioSandboxProvider` | 已设置 | `provisioner` |

## 模式对比

| 方面 | 本地模式 | AIO（Docker） | Provisioner（Kubernetes） |
|--------|-------|--------------|--------------------------|
| 隔离性 | 无（主机文件系统） | Docker 容器 | Kubernetes Pod |
| 是否需要 Docker 套接字 | 否 | 是 | 否（K8s API） |
| Provisioner 容器 | 否 | 否 | 是 |
| 基础设施 | 无 | Docker 守护进程 | Kubernetes 集群 + kubeconfig |
| 沙箱镜像 | 不适用 | 任意 Docker 镜像 | `all-in-one-sandbox:latest` |
| 网络访问 | 主机网络 | Docker 网络 | K8s Service NodePort |
| 持久化存储 | 主机文件系统 | Docker 卷 | K8s HostPath 或 PVC |

## 本地模式

### 架构

Agent 工具执行直接在主机文件系统上的 `DEER_FLOW_HOME` 目录结构中运行：

```
backend/.deer-flow/threads/{thread_id}/user-data/
├── workspace/     # Agent 工作目录
├── uploads/       # 用户上传的文件
└── outputs/       # 生成的输出文件
```

### 特性

- 无容器隔离 — agent 命令在与后端相同的环境中执行
- 文件操作直接映射到主机文件系统路径
- 无网络隔离 — agent 可以访问主机网络
- 最小的资源开销 — 无需容器运行时
- 仅适用于开发环境和可信环境

### 虚拟路径到物理路径的映射

| 虚拟路径（agent 视角） | 物理路径 |
|----------------------------|---------------|
| `/mnt/user-data/workspace` | `backend/.deer-flow/threads/{thread_id}/user-data/workspace` |
| `/mnt/user-data/uploads` | `backend/.deer-flow/threads/{thread_id}/user-data/uploads` |
| `/mnt/user-data/outputs` | `backend/.deer-flow/threads/{thread_id}/user-data/outputs` |
| `/mnt/skills` | `skills/`（项目根目录） |
| `/mnt/acp-workspace/` | `backend/.deer-flow/threads/{thread_id}/acp-workspace/` |

## AIO（Docker）模式

### 架构

`AioSandboxProvider`（`deerflow.community.aio_sandbox:AioSandboxProvider`）为每个线程创建一个 Docker 容器用于工具执行：

```
┌─────────────────────────────────────────────────────┐
│                  Gateway 容器                        │
│                                                     │
│  ┌───────────────────────────────────────────────┐  │
│  │  AioSandboxProvider                           │  │
│  │                                               │  │
│  │  ┌─────────────────────────────────────────┐  │  │
│  │  │  Docker API（通过 /var/run/docker.sock）  │  │  │
│  │  └──────────────┬──────────────────────────┘  │  │
│  │                 │                              │  │
│  │                 ▼                              │  │
│  │  ┌─────────────────────────────────────────┐  │  │
│  │  │  沙箱容器（每线程）                      │  │  │
│  │  │  - 隔离的文件系统                       │  │  │
│  │  │  - 隔离的网络                           │  │  │
│  │  │  - 工具执行                             │  │  │
│  │  └─────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────┘
```

### DooD（Docker-outside-of-Docker）

Gateway 和 LangGraph 容器通过绑定挂载的套接字访问主机 Docker 守护进程：

| Compose 文件 | 卷挂载 |
|--------------|--------------|
| 生产环境（`docker-compose.yaml:84`） | `${DEER_FLOW_DOCKER_SOCKET}:/var/run/docker.sock` |
| 开发环境（`docker-compose-dev.yaml:151`） | `/var/run/docker.sock:/var/run/docker.sock` |

Docker CLI 包含在两个后端 Docker 阶段中（`backend/Dockerfile:55`、`backend/Dockerfile:72`）：
```dockerfile
COPY --from=docker:cli /usr/local/bin/docker /usr/local/bin/docker
```

### 主机路径转换

Gateway 在沙箱的容器内路径和主机路径之间进行转换：

| 环境变量 | 用途 | 示例值 |
|---------------------|---------|---------------|
| `DEER_FLOW_SANDBOX_HOST` | 从沙箱可达的主机地址 | `host.docker.internal` |
| `DEER_FLOW_HOST_BASE_DIR` | 主机上线程数据的物理路径 | `$DEER_FLOW_HOME` |
| `DEER_FLOW_HOST_SKILLS_PATH` | 主机上技能的物理路径 | `$DEER_FLOW_REPO_ROOT/skills` |

在生产 Compose 中（`docker-compose.yaml:107-109`）：
```yaml
- DEER_FLOW_HOST_BASE_DIR=${DEER_FLOW_HOME}
- DEER_FLOW_HOST_SKILLS_PATH=${DEER_FLOW_REPO_ROOT}/skills
- DEER_FLOW_SANDBOX_HOST=host.docker.internal
```

### Docker 套接字校验

`scripts/deploy.sh:256-264` 对非本地模式校验 Docker 套接字可用性：
```bash
if [ "$sandbox_mode" != "local" ]; then
    if [ ! -S "$DEER_FLOW_DOCKER_SOCKET" ]; then
        echo "⚠ Docker socket not found at $DEER_FLOW_DOCKER_SOCKET"
        echo "  AioSandboxProvider (DooD) will not work."
        exit 1
    fi
fi
```

### CLI 自动认证挂载

Gateway 和 LangGraph 容器挂载 CLI 配置目录以实现自动认证：

| 挂载 | 用途 |
|-------|---------|
| `~/.claude:/root/.claude:ro` | Claude Code CLI 认证令牌 |
| `~/.codex:/root/.codex:ro` | Codex CLI 认证令牌 |

这些在生产环境和开发环境 Compose 文件中均定义，并设置 `create_host_path: true` 以自动创建缺失的目录。

## Provisioner（Kubernetes）模式

### 架构

Provisioner 服务管理 Kubernetes 集群中每个沙箱的 Pod 和 Service 生命周期：

```
┌─────────────────────────────────────────────────────────────┐
│                      Docker Compose                         │
│                                                             │
│  ┌─────────────────────┐        ┌───────────────────────┐   │
│  │  Gateway 容器        │        │  Provisioner 容器     │   │
│  │                     │        │                       │   │
│  │  工具执行            │        │  K8s API 调用         │   │
│  │  请求 ──────────────┼───────▶│  Pod 创建/删除        │   │
│  │                     │        │  Service 创建/删除    │   │
│  └─────────────────────┘        └───────────┬───────────┘   │
│                                             │               │
│                                             ▼               │
└─────────────────────────────────────────────────────────────┘
                                              │
                           ┌──────────────────┼──────────────────┐
                           │              Kubernetes              │
                           │                                      │
                           │  ┌────────────┐  ┌────────────────┐  │
                           │  │ 沙箱 Pod    │  │ 沙箱 Service   │  │
                           │  │（每线程）   │  │（NodePort）    │  │
                           │  │            │  │                │  │
                           │  └────────────┘  └────────────────┘  │
                           └──────────────────────────────────────┘
```

### Provisioner 服务

Provisioner 是一个运行在端口 8002 上的 Python FastAPI 服务（`docker/provisioner/app.py`），带有 `/health` 健康检查端点。

#### Docker 镜像

从 `docker/provisioner/Dockerfile` 构建，支持受限网络环境：
```yaml
build:
  context: ./provisioner
  dockerfile: Dockerfile
  args:
    APT_MIRROR: ${APT_MIRROR:-}
    PIP_INDEX_URL: ${PIP_INDEX_URL:-}
```

#### 环境配置

| 变量 | 默认值 | 用途 |
|----------|---------|---------|
| `K8S_NAMESPACE` | `deer-flow` | 沙箱 Pod 的 Kubernetes 命名空间 |
| `SANDBOX_IMAGE` | `enterprise-public-cn-beijing.cr.volces.com/vefaas-public/all-in-one-sandbox:latest` | 沙箱 Pod 的容器镜像 |
| `SKILLS_HOST_PATH` | `${DEER_FLOW_REPO_ROOT}/skills` | 技能的主机路径（K8s HostPath 卷） |
| `THREADS_HOST_PATH` | `${DEER_FLOW_HOME}/threads` | 线程数据的主机路径（K8s HostPath 卷） |
| `KUBECONFIG_PATH` | `/root/.kube/config` | 容器内 kubeconfig 的路径 |
| `NODE_HOST` | `host.docker.internal` | 从 gateway 可达的 K8s 节点主机名 |
| `K8S_API_SERVER` | `https://host.docker.internal:26443` | 覆盖 K8s API 服务器 URL |

#### Kubeconfig 挂载

```yaml
volumes:
  - ~/.kube/config:/root/.kube/config:ro
```

kubeconfig 以只读方式从主机挂载。

### K8s API 服务器覆盖

由于 kubeconfig 通常为 API 服务器引用 `127.0.0.1`（从容器内部不可达），provisioner 会进行覆盖：

```yaml
environment:
  - K8S_API_SERVER=https://host.docker.internal:26443
```

这假设 K8s API 服务器在 Docker 主机网关上通过端口 26443 可访问。

### 存储：HostPath 与 PVC

开发 Compose（`docker/docker-compose-dev.yaml:40-43`）同时支持 HostPath 和 PersistentVolumeClaim 存储：

```yaml
# 生产环境：使用 PVC 代替 hostPath 以避免节点故障时数据丢失。
# 设置后，上述 hostPath 变量将被忽略，转而使用对应的卷。
# USERDATA_PVC_NAME 自动使用 subPath（threads/{thread_id}/user-data）。
# - SKILLS_PVC_NAME=deer-flow-skills-pvc
# - USERDATA_PVC_NAME=deer-flow-userdata-pvc
```

- **HostPath**（开发环境）：直接挂载主机目录 — 简单但节点故障时数据丢失
- **PVC**（生产环境）：Kubernetes PersistentVolumeClaim — 节点故障时数据不丢失，需要 PVC 配置

### 后端到沙箱的通信

在 provisioner 模式下，后端通过 K8s Service NodePort 直接访问沙箱容器：

```
Gateway → host.docker.internal:{NodePort} → K8s Service → 沙箱 Pod
```

`NODE_HOST` 环境变量（`host.docker.internal`）由 provisioner 用于配置沙箱 Service，以便 gateway 可以访问它。

### Provisioner API

Provisioner 在端口 8002 上暴露 REST API 用于沙箱生命周期管理，通过 Nginx 代理到 `/api/sandboxes`（`docker/nginx/nginx.conf:206-214`）：

```nginx
location /api/sandboxes {
    set $provisioner_upstream provisioner:8002;
    proxy_pass http://$provisioner_upstream;
    ...
}
```

使用 `set` 指令实现动态上游解析，因此即使 provisioner 容器未运行，Nginx 也可以启动。

### 服务启动

Provisioner 由 `scripts/deploy.sh:246-248` 条件性地包含在服务列表中：
```bash
if [ "$sandbox_mode" = "provisioner" ]; then
    services="$services provisioner"
fi
```

这意味着 provisioner 容器仅在 `config.yaml` 指定了 provisioner URL 时启动。

## 沙箱工具接口

后端沙箱子系统向 agent 提供以下工具：

| 工具 | 描述 |
|------|-------------|
| `bash` | 在沙箱内执行 shell 命令 |
| `ls` | 列出目录内容 |
| `read_file` | 读取文件内容 |
| `write_file` | 写入文件内容 |
| `str_replace` | 在文件中执行字符串替换 |

这些工具在所有沙箱模式下均可用；模式决定了工具执行在何处以及如何进行隔离。

## 安全考虑

| 模式 | 隔离性 | 风险等级 |
|------|-----------|------------|
| 本地模式 | 无 — 命令在主机上运行 | **高** — agent 拥有完整主机访问权限 |
| AIO（Docker） | 容器隔离 | **中** — 取决于 Docker 安全性和镜像加固 |
| Provisioner（K8s） | Pod 隔离 + 网络策略 | **低** — K8s 命名空间隔离，可配置资源限制 |

### AIO 模式安全说明

- Docker 套接字挂载使沙箱容器拥有完整的 Docker API 访问权限（DooD 风险）
- 沙箱容器应使用最小基础镜像，不包含不必要的工具
- 如果处理敏感数据，应使用网络策略限制沙箱容器出口流量

### Provisioner 模式安全说明

- Kubeconfig 挂载使 provisioner 在配置的 RBAC 范围内拥有完整的 K8s API 访问权限
- 沙箱 Pod 应使用受限的安全上下文（非 root、只读根文件系统）
- 考虑使用 NetworkPolicy 限制沙箱 Pod 的网络访问
- 推荐使用 PVC 存储而非 HostPath，以获得更好的数据持久性和访问控制
