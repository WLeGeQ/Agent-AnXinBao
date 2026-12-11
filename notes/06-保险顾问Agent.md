# Day06 · 保险顾问 Agent

把 Day05 的能力接到安心保：Postgres 持久记忆、FastAPI 生命周期、SSE 流式对话、会话历史、保险查询工具（及方案保存扩展）。

## 学习目标

- 用 `AsyncPostgresSaver` 替代内存 Checkpointer
- 在 FastAPI 生命周期中创建/关闭 Agent 与连接池
- 实现 SSE 流式对话接口
- 读写/删除会话历史；注册业务 Tool

---

## 核心内容

### 1. 为什么换 PostgreSQL Checkpointer

| | InMemorySaver | AsyncPostgresSaver |
|--|---------------|-------------------|
| 重启 | 记忆丢失 | 持久化 |
| 多进程 | 不共享 | 共享同一 DB |
| 适用 | 学习 | 安心保 Web 服务 |

依赖：

```bash
uv add langgraph-checkpoint-postgres "psycopg[binary,pool]"
```

注意：SQLAlchemy 用 `postgresql+asyncpg`，Checkpointer 用 `postgresql://`（psycopg）。同一库、两种 URL：

```python
@property
def url(self) -> str:
    return self.build_url("postgresql+asyncpg")

@property
def checkpoint_url(self) -> str:
    return self.build_url("postgresql")
```

启动时 `await checkpointer.setup()` 建表；用连接池包一层再交给 Agent。

### 2. FastAPI 生命周期管理 Agent

```mermaid
flowchart TB
  Start[lifespan startup] --> Pool[建 DB / Checkpoint 池]
  Pool --> Agent[create_agent + tools]
  Agent --> App[app.state.agent]
  App --> Req[请求使用]
  Req --> Stop[lifespan shutdown 释放池]
```

要点：Agent 单例挂在 `app.state`；请求里用同一 `thread_id`（会话 UUID）。

### 3. 基础对话 → SSE

同步 `invoke` 适合调试；前端要打字机效果用 **SSE**。

| 模式 | 行为 |
|------|------|
| 普通 JSON | 等全部生成再返回 |
| SSE | `text/event-stream`，按 `stream_events` 增量推送 |

Service 侧：`agent.stream_events(..., version="v3")`，把 `message.text` 写成 `data: ...\n\n`；结束发 `[DONE]` 或等价事件。

Router：`StreamingResponse`，媒体类型 `text/event-stream`，关闭缓冲。

### 4. 会话历史

Checkpointer 可按 `thread_id` **列出消息**或**删除状态**：

- 查询历史：给前端回放气泡
- 删除历史：用户点「清空」或删会话时调用

Day04 删 `chat_threads` 时，应级联清 Checkpointer。

### 5. 保险查询工具

```python
@tool
def search_insurance_products(risk_type: str, budget: float | None = None) -> str:
    """按险种与预算查询候选保险产品。risk_type 如 medical/accident。"""
    # 调 Repository / 业务 API，返回精简 JSON 字符串
    ...
```

注册进 `create_agent(tools=[...])`。描述写清枚举与返回字段，模型才选得准。

### 6. 生成并保存方案（扩展）

- 自定义 `context` 注入 `user_id`
- Tool 内写 `insurance_plans` 表
- 对话中「帮我保存方案」→ 模型调保存工具

---

## 关键代码骨架

```python
from langgraph.checkpoint.postgres.aio import AsyncPostgresSaver

async with AsyncPostgresSaver.from_conn_string(settings.db.checkpoint_url) as cp:
    await cp.setup()
    agent = create_agent(
        model=model,
        tools=[search_insurance_products],
        system_prompt="你是安心保保险顾问，用语专业简洁。",
        checkpointer=cp,
    )
    config = {"configurable": {"thread_id": thread_id}}
    async for ev in agent.astream_events(
        {"messages": [("user", user_text)]}, config, version="v3"
    ):
        ...
```

（具体事件字段以当前 LangChain 版本文档为准，Day05 的 `stream.messages` 写法需与版本对齐。）

---

## 要点小结

1. 生产记忆 = Postgres Checkpointer + 稳定 `thread_id`。
2. Agent 放 lifespan，避免每请求重建。
3. SSE 是前端体验关键；错误也要有可读事件。
4. Tool 描述 = 产品需求文档的缩微版。

---

## 常见坑

1. asyncpg URL 误用于 Checkpointer。
2. 忘记 `setup()` → 缺表。
3. SSE 被 Nginx 缓冲 → 需关掉 proxy buffering。
4. 工具返回超大 JSON → 占上下文；只返回必要字段。
5. 删会话未清 checkpoint → 旧记忆复活。
