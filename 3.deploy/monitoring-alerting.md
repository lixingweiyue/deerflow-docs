# 监控与可观测性

## 概述

DeerFlow 通过标准 Python 日志记录、Docker 容器日志、Nginx 访问日志以及可选的 LangSmith 追踪实现轻量级可观测性。仓库中未定义集中式指标采集、告警系统或 APM 集成。

## 日志架构

### 后端日志

后端在整个代码库中使用 Python 标准的 `logging` 模块。每个模块定义自己的日志记录器：

```python
import logging
logger = logging.getLogger(__name__)
```

代码库中使用的日志级别：

| 级别 | 用途 | 示例 |
|-------|-------|---------|
| `logger.info()` | 服务生命周期事件、成功操作 | 服务启动、消息处理、文件上传 |
| `logger.warning()` | 非关键问题、回退、降级行为 | 模型回退、不支持的功能、大文件警告 |
| `logger.error()` | 需要关注的操作失败 | 发送失败、导入错误、API 失败 |
| `logger.exception()` | 带异常堆栈跟踪的错误 | WebSocket 错误、HTTP 失败、沙箱错误 |

关键日志位置：

| 模块 | 日志记录器 | 关键事件 |
|--------|--------|------------|
| `backend/app/channels/feishu.py` | `[Feishu]` 前缀 | 飞书频道生命周期、消息处理、卡片更新、文件上传 |
| `backend/app/channels/slack.py` | `[Slack]` 前缀 | Slack 频道生命周期、消息处理 |
| `backend/app/channels/telegram.py` | `[Telegram]` 前缀 | Telegram 频道生命周期、消息处理 |
| `backend/app/channels/manager.py` | `[Manager]` 前缀 | 频道管理器生命周期、IM 频道协调 |
| `backend/packages/harness/deerflow/agents/lead_agent/agent.py` | 模块级别 | 模型解析、思考模式检查、技能容器路径解析 |
| `backend/app/gateway/app.py` | 模块级别 | Gateway API 请求处理、中间件执行 |

### 开发模式日志重定向

开发 Compose 将服务标准输出/标准错误重定向到日志文件（`docker/docker-compose-dev.yaml`）：

| 服务 | 日志文件 |
|---------|----------|
| Gateway | `/app/logs/gateway.log`（通过绑定挂载到 `../logs/`） |
| LangGraph | `/app/logs/langgraph.log`（通过绑定挂载到 `../logs/`） |
| 前端 | `/app/logs/frontend.log`（通过绑定挂载到 `../logs/`） |

生产 Compose 不重定向日志；所有输出进入 Docker 容器的标准输出/标准错误，可通过 `docker compose logs` 查看。

### Nginx 日志

| 模式 | 访问日志 | 错误日志 |
|------|-----------|-----------|
| Docker（`nginx.conf`） | `/dev/stdout` | `/dev/stderr` |
| 本地（`nginx.local.conf`） | `logs/nginx-access.log` | `logs/nginx-error.log` |

Docker 模式下日志输出到标准输出/标准错误，以便被 `docker logs` 和容器编排工具捕获。本地模式写入 `logs/` 目录中的文件。

### DNS 解析器日志

Nginx Docker 配置包含 Docker 内部 DNS 解析器（`docker/nginx/nginx.conf:18`）：
```nginx
resolver 127.0.0.11 valid=10s ipv6=off;
```
这实现了动态服务名称解析，但不产生自己的日志输出。

## 健康检查

### Gateway 健康检查端点

`backend/app/gateway/app.py:222-229`：
```python
@app.get("/health", tags=["health"])
async def health_check() -> dict:
    return {"status": "healthy", "service": "deer-flow-gateway"}
```

可通过 `http://localhost:{PORT}/health`（经由 Nginx）或 `http://localhost:8001/health`（直接访问）访问。

### Provisioner 健康检查

在 Docker Compose 中定义（`docker/docker-compose.yaml:195-199`、`docker/docker-compose-dev.yaml:57-61`）：
```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:8002/health"]
  interval: 10s
  timeout: 5s
  retries: 6
  start_period: 15s  # 仅开发模式
```

如果端点在 6 次重试后（总计 60 秒）仍未响应，Docker 将把 provisioner 容器标记为不健康。

### Nginx 健康检查代理

Nginx 将 `/health` 代理到 gateway（`docker/nginx/nginx.conf:194-201`）：
```nginx
location /health {
    proxy_pass http://gateway;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    ...
}
```

Nginx 容器本身没有定义专门的健康检查（依赖 Docker 的进程监控）。

## 追踪

### LangSmith 追踪

在 Docker Compose 中默认禁用（`docker/docker-compose.yaml:160`）：
```yaml
# LangSmith 追踪：在 .env 中设置 LANGSMITH_TRACING=true 和 LANGSMITH_API_KEY 以启用。
```

要启用，请添加到 `.env`：
```
LANGSMITH_TRACING=true
LANGSMITH_API_KEY=your-api-key
```

LangSmith 追踪由 LangGraph 服务器内部处理（非 Gateway 或 Nginx）。

### OpenTelemetry 依赖

后端在 `uv.lock` 中包含了 OpenTelemetry 包：

| 包 | 版本 |
|---------|---------|
| `opentelemetry-api` | 1.40.0 |
| `opentelemetry-sdk` | 1.40.0 |
| `opentelemetry-exporter-otlp-proto-http` | 1.40.0 |
| `opentelemetry-proto` | 1.40.0 |
| `opentelemetry-semantic-conventions` | 0.61b0 |

这些是传递性依赖（可能来自 LangGraph/LangChain）。DeerFlow 代码库中未配置显式的 OpenTelemetry 工具。

### Structlog

`structlog` 25.5.0 作为依赖项包含在 `uv.lock` 中（可能来自 LangGraph 或其他包）。DeerFlow 代码库中未定义显式的 structlog 配置。

## Token 用量指标

`TokenUsageMiddleware` 在启用 token 跟踪时记录 token 用量指标（参见 `backend/CLAUDE.md:171`）。这是应用程序中唯一的显式指标采集点。

## 日志访问

| 环境 | 命令 |
|-------------|---------|
| Docker Compose | `make docker-logs` → `docker compose -f docker/docker-compose.yaml logs -f` |
| 单个服务 | `docker logs -f deer-flow-{gateway\|langgraph\|frontend\|nginx}` |
| 开发模式（文件） | `tail -f logs/{gateway,langgraph,frontend}.log` |
| Nginx（本地） | `tail -f logs/nginx-access.log` / `tail -f logs/nginx-error.log` |

## 沙箱审计日志

`SandboxAuditMiddleware` 在工具执行继续之前审计沙箱化的 shell 和文件操作以进行安全日志记录（参见 `backend/CLAUDE.md:167`）。这提供了沙箱内 agent 操作的审计轨迹。

## 未实现的功能

以下可观测性功能在代码库中**未实现**：

- **无 Prometheus 指标** — 无 `/metrics` 端点或 Prometheus 客户端
- **无 Grafana 面板** — 无面板定义或数据源配置
- **无告警规则** — 无 Alertmanager、PagerDuty、Slack webhook 或邮件告警
- **无分布式追踪** — 无显式 OpenTelemetry 工具或追踪上下文传播
- **无结构化日志流水线** — 无 JSON 日志、日志聚合（ELK、Loki）或日志传输
- **无 APM 集成** — 无 DataDog、New Relic、Sentry 或类似 APM 代理
- **无运行状态监控** — 无外部健康检查 ping（UptimeRobot、Pingdom）
- **无日志轮转** — 开发模式日志文件没有轮转配置
- **无错误率跟踪** — 无显式错误计数或 SLO 度量

## 生产环境推荐监控措施

对于生产部署，应添加以下内容：

1. **容器资源监控**：通过 cAdvisor/Prometheus 监控 CPU、内存和磁盘使用情况
2. **Nginx 访问日志分析**：请求速率、延迟百分位、错误率
3. **Gateway 健康监控**：定期健康检查探测，失败时告警
4. **LangSmith 追踪**：启用以实现 agent 执行可追溯性
5. **日志聚合**：将容器日志转发到集中式日志存储
6. **错误跟踪**：集成 Sentry 或类似工具以实现异常告警
7. **Token 用量面板**：通过指标端点暴露 `TokenUsageMiddleware` 数据
