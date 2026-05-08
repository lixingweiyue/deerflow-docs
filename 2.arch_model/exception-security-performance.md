# DeerFlow Backend — 异常处理 / 事务 / 安全 / 性能

## 1. 异常处理

### 1.1 工具调用异常 — ToolErrorHandlingMiddleware

**@see** `deerflow/agents/middlewares/tool_error_handling_middleware.py:19-65`

```python
class ToolErrorHandlingMiddleware(AgentMiddleware[AgentState]):
    def wrap_tool_call(self, request, handler):
        try:
            return handler(request)
        except GraphBubbleUp:
            # 保留 LangGraph 控制流信号 (interrupt/pause/resume)
            raise
        except Exception as exc:
            # 转换为 ToolMessage(status="error")
            content = f"Error: Tool '{tool_name}' failed with {exc.__class__.__name__}: {detail[:500]}"
            return ToolMessage(content=content, status="error")
```

**原理**: 通过 LangChain `AgentMiddleware.wrap_tool_call` 钩子拦截工具调用异常，转换为错误 `ToolMessage` 返回给 LLM，使 Agent 可以从错误中恢复并选择替代方案。异常详情截断至 500 字符，防止上下文爆炸。

### 1.2 LLM 调用异常 — LLMErrorHandlingMiddleware

**@see** `deerflow/agents/middlewares/llm_error_handling_middleware.py`

```python
class LLMErrorHandlingMiddleware(AgentMiddleware[AgentState]):
    # 可重试状态码: 408, 429, 5xx
    # 指数退避策略
    # 重试耗尽后返回用户友好的回退提示
```

### 1.3 运行级异常 — run_agent()

**@see** `deerflow/runtime/runs/worker.py:205-240`

```python
async def run_agent(...):
    try:
        # Agent 执行
    except asyncio.CancelledError:
        # 取消处理: interrupt 或 rollback
        if action == "rollback":
            await _rollback_to_pre_run_checkpoint(...)
        else:
            await run_manager.set_status(run_id, RunStatus.interrupted)
    except Exception as exc:
        # 异常捕获: 设置 error 状态 + 发布 error 事件
        await run_manager.set_status(run_id, RunStatus.error, error=str(exc))
        await bridge.publish(run_id, "error", {"message": str(exc), "name": type(exc).__name__})
    finally:
        await bridge.publish_end(run_id)
        asyncio.create_task(bridge.cleanup(run_id, delay=60))
```

### 1.4 护栏异常 — GuardrailMiddleware

**@see** `deerflow/guardrails/middleware.py:54-97`

```python
class GuardrailMiddleware(AgentMiddleware[AgentState]):
    def awrap_tool_call(self, request, handler):
        try:
            decision = await provider.aevaluate(gr)
        except GraphBubbleUp:
            raise  # 保留控制流
        except Exception:
            if self.fail_closed:
                # fail-closed: 拒绝调用
                decision = GuardrailDecision(allow=False, reason="guardrail provider error")
            else:
                # fail-open: 允许通过
                return await handler(request)

        if not decision.allow:
            return self._build_denied_message(request, decision)
        return await handler(request)
```

**fail-closed vs fail-open**:
- `fail_closed=True` (默认): 护栏异常时拒绝工具调用 — 安全优先
- `fail_closed=False`: 护栏异常时允许工具调用 — 可用优先

### 1.5 异常处理总览

| 层级 | 异常类型 | 处理方式 | 文件 |
|------|----------|----------|------|
| 工具调用 | 任意 Exception | → ToolMessage(error) 返回 LLM | `middlewares/tool_error_handling_middleware.py` |
| LLM 调用 | HTTP 408/429/5xx | 指数退避重试 + 回退提示 | `middlewares/llm_error_handling_middleware.py` |
| 工具授权 | GuardrailProvider 异常 | fail-closed 拒绝 / fail-open 放行 | `guardrails/middleware.py` |
| 运行级 | asyncio.CancelledError | 中断或回滚 checkpoint | `runtime/runs/worker.py` |
| 运行级 | 任意 Exception | 设置 error 状态 + 发布事件 | `runtime/runs/worker.py` |
| 启动级 | 配置加载失败 | 抛出 RuntimeError 阻止启动 | `app/gateway/app.py:47-53` |
| 依赖级 | 运行时单例未就绪 | 返回 HTTP 503 | `app/gateway/deps.py:44-69` |

---

## 2. 事务管理

### 2.1 运行生命周期事务

DeerFlow 不使用传统数据库事务，而是通过 **RunManager + Checkpoint 快照** 实现运行级事务语义。

**@see** `deerflow/runtime/runs/manager.py:126-189`, `deerflow/runtime/runs/worker.py:259-343`

```python
# 事务语义: 创建运行 → 执行 → 提交或回滚
async def create_or_reject(self, thread_id, ..., multitask_strategy):
    """原子事务: 检查并发 + 创建 run"""
    async with self._lock:  # asyncio.Lock 保护
        # 1. 检查是否有进行中的 run (TOCTOU 防护)
        inflight = [...]

        # 2. 根据策略处理冲突
        if strategy == "reject" and inflight:
            raise ConflictError(...)  # 事务回滚

        if strategy == "rollback" and inflight:
            for r in inflight:
                r.abort_event.set()  # 发送取消信号
                r.task.cancel()

        # 3. 创建新 run (事务提交)
        record = RunRecord(...)
        self._runs[run_id] = record
```

### 2.2 Checkpoint 回滚

```python
# @see deerflow/runtime/runs/worker.py:259-343
async def _rollback_to_pre_run_checkpoint(...):
    """回滚到运行前的 checkpoint 快照"""
    # 1. 运行前捕获 checkpoint 快照
    ckpt_tuple = await checkpointer.aget_tuple(config)
    pre_run_snapshot = {
        "checkpoint": copy.deepcopy(ckpt_tuple.checkpoint),
        "metadata": copy.deepcopy(ckpt_tuple.metadata),
        "pending_writes": copy.deepcopy(ckpt_tuple.pending_writes),
    }

    # 2. 运行失败/取消时回滚
    restored_config = await checkpointer.aput(
        restore_config, pre_run_snapshot["checkpoint"], ...
    )

    # 3. 恢复 pending writes
    for task_id, writes in writes_by_task.items():
        await checkpointer.aput_writes(restored_config, writes, task_id=task_id)
```

### 2.3 记忆系统原子写入

**@see** `deerflow/agents/memory/updater.py`

```python
# 原子写入: temp file + os.rename()
# 保证 memory.json 不会被写坏
def _write_atomic(data, path):
    temp_path = path.with_suffix('.tmp')
    with open(temp_path, 'w') as f:
        json.dump(data, f)
    os.rename(temp_path, path)  # 原子操作
```

### 2.4 文件操作锁

**@see** `deerflow/sandbox/file_operation_lock.py`

```python
# per-sandbox-per-path 线程安全文件锁
# 使用 WeakValueDictionary 自动 GC
_locks = WeakValueDictionary()

def get_file_lock(sandbox_id, path):
    key = (sandbox_id, path)
    if key not in _locks:
        _locks[key] = threading.Lock()
    return _locks[key]
```

---

## 3. 安全防护

### 3.1 沙箱安全

#### 虚拟路径防穿越

**@see** `deerflow/config/paths.py`, `deerflow/sandbox/tools.py`

```python
# 所有文件操作前进行路径翻译 + 穿越检查
def replace_virtual_path(virtual_path, path_mappings):
    """虚拟路径 → 物理路径"""
    for mapping in path_mappings:
        if virtual_path.startswith(mapping.container_path):
            physical = virtual_path.replace(
                mapping.container_path, mapping.local_path
            )
            # 防穿越: 检查物理路径是否在允许的目录内
            resolved = Path(physical).resolve()
            if not resolved.is_relative_to(Path(mapping.local_path).resolve()):
                raise SecurityError("Path traversal detected")
            return resolved
```

#### 高危命令审计

**@see** `deerflow/agents/middlewares/sandbox_audit_middleware.py`

```python
class SandboxAuditMiddleware(AgentMiddleware):
    # 检测模式:
    HIGH_RISK_PATTERNS = [
        "rm -rf /",       # 删除根目录
        "dd if=",         # 磁盘写入
        "mkfs",           # 格式化
        ":(){:|:&};:",    # Fork bomb
    ]
    # 行为: 记录日志 + 返回警告给 Agent
```

#### allow_host_bash 控制

**@see** `deerflow/sandbox/security.py`

```python
def is_local_sandbox(sandbox_id):
    """检测是否使用非隔离的本地沙箱"""
    return sandbox_id == "local"

def check_sandbox_security(sandbox_id):
    if is_local_sandbox(sandbox_id) and not config.sandbox.allow_host_bash:
        raise SecurityError("Host bash not allowed in local sandbox")
```

### 3.2 护栏系统 (Guardrails)

**@see** `deerflow/guardrails/middleware.py`, `deerflow/guardrails/builtin.py`

```python
class AllowlistProvider(GuardrailProvider):
    """内置白名单/黑名单护栏"""
    def evaluate(self, request: GuardrailRequest) -> GuardrailDecision:
        if request.tool_name in self.allowlist:
            return GuardrailDecision(allow=True)
        if request.tool_name in self.denylist:
            return GuardrailDecision(allow=False, reason="tool denied")
        # 默认策略
        return GuardrailDecision(allow=not self.fail_closed)
```

### 3.3 API 安全

#### CORS 处理

**@see** `app/gateway/app.py:180`

```python
# CORS 由 Nginx 处理，FastAPI 不启用 CORS 中间件
# 避免双重 CORS 逻辑
```

#### 路径遍历防护

**@see** `app/gateway/path_utils.py`, `deerflow/uploads/manager.py`

```python
def validate_path_traversal(path, allowed_base):
    """检查路径是否在允许的基目录内"""
    resolved = Path(path).resolve()
    if not resolved.is_relative_to(allowed_base):
        raise HTTPException(400, "Path traversal not allowed")
    return resolved
```

#### 上传安全

**@see** `app/gateway/routers/uploads.py`, `deerflow/uploads/manager.py`

```python
def normalize_filename(filename):
    """文件名规范化 — 移除路径穿越字符"""
    return Path(filename).name  # 仅保留文件名

def validate_path_traversal(path):
    """禁止目录上传"""
    if path.is_dir():
        raise ValueError("Cannot upload a directory")
```

### 3.4 技能安全扫描

**@see** `deerflow/skills/security_scanner.py`

```python
def scan_skill_content(content):
    """LLM 安全审查 — Agent 管理的技能写入"""
    # 使用 LLM 审查技能内容是否包含恶意指令
    # 返回 ScanResult(decision: allow/block, reason: str)
```

### 3.5 子 Agent Prompt 安全

**@see** `tests/test_subagent_prompt_security.py`

- 子 Agent 的 system prompt 经过安全过滤，防止 prompt 注入
- 子 Agent 工具集根据配置白名单/黑名单严格过滤

---

## 4. 性能优化

### 4.1 MCP 工具缓存

**@see** `deerflow/mcp/cache.py`

```python
# mtime 失效缓存 — 避免重复加载 MCP 工具
_mcp_tools_cache: dict[str, list[BaseTool]] = {}
_config_mtime: float | None = None

def get_cached_mcp_tools():
    current_mtime = get_config_mtime()
    if current_mtime != _config_mtime:
        # 配置文件变更 → 重新加载
        reset_mcp_tools_cache()
        initialize_mcp_tools()
    return _mcp_tools_cache
```

### 4.2 技能缓存

**@see** `deerflow/agents/lead_agent/prompt.py`

```python
# LRU 缓存技能列表，线程安全
@lru_cache(maxsize=1)
def _get_skills_cache_key():
    # 返回 skills 目录的 mtime hash
    ...
```

### 4.3 记忆防抖队列

**@see** `deerflow/agents/memory/queue.py`

```python
class MemoryUpdateQueue:
    """防抖队列 — 避免频繁 LLM 调用"""
    def __init__(self, debounce_seconds=30):
        self.debounce = debounce_seconds

    def enqueue(self, thread_id, messages):
        """入队 — 同一 thread_id 的消息合并"""
        # 如果 30s 内有同线程的待处理消息，追加而非新建
        # 30s 空闲后触发批处理
```

### 4.4 子 Agent 线程池

**@see** `deerflow/subagents/executor.py:73-81`

```python
# 三池隔离 — 避免事件循环冲突
_scheduler_pool = ThreadPoolExecutor(max_workers=3)  # 调度
_execution_pool = ThreadPoolExecutor(max_workers=3)  # 执行
_isolated_loop_pool = ThreadPoolExecutor(max_workers=3)  # 隔离事件循环
```

### 4.5 流式响应优化

**@see** `deerflow/runtime/runs/worker.py:154-181`

```python
# 单模式优化: 不使用 tuple 模式，减少元组解包开销
if len(lg_modes) == 1 and not stream_subgraphs:
    # 单模式: astream 直接 yield 原始 chunk
    async for chunk in agent.astream(..., stream_mode=single_mode):
        await bridge.publish(run_id, sse_event, serialize(chunk))
else:
    # 多模式: astream yield (mode, chunk) tuple
    async for item in agent.astream(..., stream_mode=lg_modes):
        mode, chunk = _unpack_stream_item(item, lg_modes)
        await bridge.publish(run_id, sse_event, serialize(chunk))
```

### 4.6 StreamBridge 事件窗口

**@see** `deerflow/runtime/stream_bridge/memory.py:32`

```python
_maxsize: int = 256  # 每 run 最多保留 256 事件
# 超出时删除最旧事件，防止内存无限增长
if len(stream.events) > self._maxsize:
    overflow = len(stream.events) - self._maxsize
    del stream.events[:overflow]
    stream.start_offset += overflow
```

### 4.7 配置热重载 (免重启)

**@see** `deerflow/config/app_config.py:300-329`

```python
def get_app_config():
    # mtime 检测 → 仅在文件变更时重新加载
    # 避免每次请求都解析 YAML
    current_mtime = _get_config_mtime(resolved_path)
    if _app_config_mtime != current_mtime:
        _load_and_cache_app_config()
    return _app_config
```

### 4.8 文档转换异步阈值

**@see** `deerflow/utils/file_conversion.py`

```python
# 大文件使用 asyncio.to_thread 在后台线程转换
# 避免阻塞事件循环
async def convert_to_markdown(file_path):
    file_size = file_path.stat().st_size
    if file_size > ASYNC_THRESHOLD:
        # 大文件: 后台线程
        result = await asyncio.to_thread(_do_convert, file_path)
    else:
        # 小文件: 直接同步
        result = _do_convert(file_path)
```

### 4.9 性能优化总览

| 优化项 | 技术 | 效果 | 文件 |
|--------|------|------|------|
| MCP 缓存 | mtime 失效 | 避免重复加载 | `mcp/cache.py` |
| 技能缓存 | LRU + 线程安全 | 减少磁盘扫描 | `lead_agent/prompt.py` |
| 记忆防抖 | 30s 队列去重 | 降低 LLM 调用成本 | `memory/queue.py` |
| 线程池隔离 | 3 池分离 | 避免事件循环冲突 | `subagents/executor.py` |
| 流式优化 | 单模式直出 | 减少元组解包 | `runtime/runs/worker.py` |
| 事件窗口 | 256 有界缓冲 | 防止内存泄漏 | `stream_bridge/memory.py` |
| 配置缓存 | mtime 检测 | 避免重复解析 | `config/app_config.py` |
| 文档转换 | 异步阈值 | 避免阻塞事件循环 | `utils/file_conversion.py` |
| 关闭超时保护 | 5s bounded | 防止 uvicorn reload 卡死 | `app/gateway/app.py:39` |
| 工具错误截断 | 500 字符 | 防止上下文爆炸 | `middlewares/tool_error_handling.py` |
