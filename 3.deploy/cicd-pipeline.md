# CI/CD 流水线

## 概述

DeerFlow 使用 GitHub Actions 进行持续集成，包含四个独立的工作流。仓库中未定义 CD 流水线——部署通过 `scripts/deploy.sh`、`Makefile` 目标或 Docker Compose 手动执行。

## 工作流矩阵

| 工作流 | 文件 | 触发条件 | 运行器 | 超时时间 |
|----------|------|---------|--------|---------|
| 后端单元测试 | `.github/workflows/backend-unit-tests.yml` | 推送到 `main`、PR（非草稿） | `ubuntu-latest` | 15 分钟 |
| 前端单元测试 | `.github/workflows/frontend-unit-tests.yml` | 推送到 `main`、PR（非草稿） | `ubuntu-latest` | 15 分钟 |
| 代码检查 | `.github/workflows/lint-check.yml` | 推送到 `main`、PR（任意分支） | `ubuntu-latest` | 默认 |
| E2E 测试 | `.github/workflows/e2e-tests.yml` | 推送到 `main`（前端路径）、PR（非草稿，前端路径） | `ubuntu-latest` | 15 分钟 |

所有工作流使用并发组以在新推送时取消进行中的运行：
```yaml
concurrency:
  group: <workflow-name>-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true
```

## 后端单元测试

### 流水线步骤

1. **检出代码** — `actions/checkout@v6`
2. **Python 设置** — `actions/setup-python@v6`，Python 3.12
3. **uv 设置** — `astral-sh/setup-uv@v7`
4. **依赖安装** — `cd backend && uv sync --group dev`
5. **测试** — `cd backend && make test`

### 测试执行

`backend/` 中的 `make test` 运行：
```bash
PYTHONPATH=. uv run pytest
```

测试套件包括：
- `tests/test_harness_boundary.py` — 强制 Harness（`deerflow.*`）→ App（`app.*`）导入防火墙
- `tests/test_client.py` — 77 个单元测试 + `TestGatewayConformance`
- `tests/test_docker_sandbox_mode_detection.py` — 沙箱检测回归测试
- `tests/test_provisioner_kubeconfig.py` — Provisioner kubeconfig 处理回归测试

### 依赖范围

`uv sync --group dev` 同时安装运行时和开发依赖项。开发组包括 `pytest`、`ruff` 及其他测试/代码检查工具。

## 前端单元测试

### 流水线步骤

1. **检出代码** — `actions/checkout@v6`
2. **Node.js 设置** — `actions/setup-node@v4`，Node.js 22
3. **启用 Corepack** — `corepack enable`
4. **激活 pnpm** — `corepack prepare pnpm@10.26.2 --activate`
5. **依赖安装** — `cd frontend && pnpm install --frozen-lockfile`
6. **测试** — `cd frontend && make test`

### 测试执行

`frontend/` 中的 `make test` 运行：
```bash
pnpm test
```

使用 Vitest 作为测试运行器。测试文件位于 `tests/unit/` 下，镜像 `src/` 目录结构。

## 代码检查

### 后端代码检查任务

1. **检出代码** — `actions/checkout@v6`
2. **Python 设置** — `actions/setup-python@v6`，Python 3.12
3. **uv 设置** — `astral-sh/setup-uv@v7`
4. **依赖安装** — `cd backend && uv sync --group dev`
5. **代码检查** — `cd backend && make lint`

`make lint` 运行：
```bash
uv run ruff check .
```

Ruff 配置位于 `backend/pyproject.toml`（或 `backend/ruff.toml`）。

### 前端代码检查任务

1. **检出代码** — `actions/checkout@v6`
2. **Node.js 设置** — `actions/setup-node@v4`，Node.js 22
3. **启用 Corepack** — `corepack enable`
4. **激活 pnpm** — `corepack prepare pnpm@10.26.2 --activate`
5. **依赖安装** — `cd frontend && pnpm install --frozen-lockfile`
6. **格式检查** — `cd frontend && pnpm format`（Prettier）
7. **代码检查** — `cd frontend && pnpm lint`（ESLint）
8. **类型检查** — `cd frontend && pnpm typecheck`（`tsc --noEmit`）
9. **构建** — `cd frontend && BETTER_AUTH_SECRET=local-dev-secret pnpm build`（Next.js 生产构建）

### 代码检查与测试分离

代码检查工作流运行 `format`、`lint`、`typecheck` 和 `build` 检查，但不运行单元测试。这样可以将代码检查失败与测试失败独立捕获，同时构建步骤可以捕获 TypeScript 类型检查可能遗漏的编译错误。

## E2E 测试

### 流水线步骤

1. **检出代码** — `actions/checkout@v6`
2. **Node.js 设置** — `actions/setup-node@v4`，Node.js 22
3. **启用 Corepack** — `corepack enable`
4. **激活 pnpm** — `corepack prepare pnpm@10.26.2 --activate`
5. **依赖安装** — `cd frontend && pnpm install --frozen-lockfile`
6. **Playwright 浏览器** — `cd frontend && npx playwright install chromium --with-deps`
7. **E2E 测试** — `cd frontend && pnpm exec playwright test`，设置 `SKIP_ENV_VALIDATION=1`
8. **报告上传** — `actions/upload-artifact@v4` 上传 `frontend/playwright-report/`（保留 7 天）

### 路径过滤

E2E 测试仅在以下路径变更时触发：
- `frontend/**`
- `.github/workflows/e2e-tests.yml`

这可以避免仅在后端代码变更时运行不必要的 E2E 测试。

### 测试环境

- `SKIP_ENV_VALIDATION=1` 在测试执行期间禁用 Next.js 环境变量验证
- 测试使用模拟后端运行（无实际 LangGraph/Gateway 服务）
- 仅使用 Playwright Chromium 浏览器（无 Firefox/Webkit）

## 触发条件

### PR 过滤

| 工作流 | PR 类型 | 草稿 PR |
|----------|----------|-----------|
| 后端单元测试 | `opened, synchronize, reopened, ready_for_review` | 跳过（`if: github.event.pull_request.draft == false`） |
| 前端单元测试 | `opened, synchronize, reopened, ready_for_review` | 跳过（`if: github.event.pull_request.draft == false`） |
| 代码检查 | 所有 PR（任意分支） | 不过滤（在草稿上运行） |
| E2E 测试 | `opened, synchronize, reopened, ready_for_review` | 跳过（`if: github.event_name != 'pull_request' || github.event.pull_request.draft == false`） |

### 推送过滤

- 后端/前端/代码检查：推送到 `main` 时触发（所有路径）
- E2E：推送到 `main` 时仅在 `frontend/**` 或工作流文件变更时触发

## 权限

所有工作流使用最小权限：
```yaml
permissions:
  contents: read
```

## 无 CD 流水线

仓库未定义 CD 工作流。生产部署通过以下方式处理：

1. **手动脚本**：`scripts/deploy.sh`（通过 Docker Compose 构建 + 启动）
2. **Makefile 目标**：`make docker-start`、`make up`、`make down`
3. **Docker Compose**：直接使用 `docker compose -f docker/docker-compose.yaml` 命令

`.github/workflows/` 中未定义自动发布工作流、容器镜像推送或部署到云基础设施。

## 版本锁定

所有 GitHub Actions 使用显式版本标签：

| Action | 版本 |
|--------|---------|
| `actions/checkout` | `v6` |
| `actions/setup-python` | `v6` |
| `actions/setup-node` | `v4` |
| `astral-sh/setup-uv` | `v7` |
| `actions/upload-artifact` | `v4` |

## CI 中的依赖版本

| 组件 | 版本 | 管理方式 |
|-----------|---------|------------|
| Python | 3.12 | `actions/setup-python` |
| Node.js | 22 | `actions/setup-node` |
| pnpm | 10.26.2 | `corepack prepare pnpm@10.26.2 --activate` |
| uv | 通过 `setup-uv@v7` 使用最新版 | `astral-sh/setup-uv` |
