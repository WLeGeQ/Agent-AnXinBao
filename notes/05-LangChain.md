# Day05. LangChain

《安心保》智能客服不止聊天，还要对接投保、理赔等业务能力——这类应用称为 **Agent（智能体）**。工业界最常用的 Agent 框架是 LangChain。

## 学习目标

- 理解 Agent 与 LLM 的区别，掌握 ToolCalling / ReAct 循环
- 会用 `create_agent` 组装模型与工具
- 掌握 Models / Messages / Tools / MCP / 短期记忆 / 流式输出
- 能把上述能力映射到《安心保》保险顾问

---

## 核心内容

### 1. Agent 是什么

Harrison Chase 的技术定义：

> Agent 是用 LLM 决定应用程序控制流的系统。

| 维度 | 传统 LLM / 聊天机器人 | AI Agent |
|------|----------------------|----------|
| 交互 | 被动一问一答 | 目标导向，可多步规划 |
| 能力边界 | 文本生成 | 可调用工具操作外部系统 |
| 自主性 | 需人类给出详细步骤 | 给定目标后自主选路径 |

**安心保对应**：纯 LLM 只能凭训练知识「编」条款；Agent 可查产品库、保存方案、走理赔接口。

### 2. ToolCalling 原理（ReAct）

工具本质是本地函数；模型在云端，不能直接执行函数。协议是：

1. 请求中带上工具 schema（名称、描述、参数）
2. 模型返回 `tool_calls`（函数名 + 参数）
3. 本地执行工具，把结果以 `tool` 角色回传
4. 模型再决定继续调工具或生成最终回答

这就是 **ReAct**（Reasoning + Acting）。

### 3. LangChain 架构速览

| 组件 | 定位 | 何时用 |
|------|------|--------|
| LangChain | 快速组装 Agent | 默认首选，安心保顾问主体 |
| LangGraph | 细粒度控制流、HITL | 多步骤投保确认、复杂状态机 |
| Deep Agents | 长链路多步骤任务 | 深度调研类场景 |
| LangSmith | 观测、评估、部署 | 上线后调试与评测 |

安装：

```bash
uv add langchain langchain-deepseek langchain-mcp-adapters
```

`.env`（禁止写真实密钥）：

```bash
DEEPSEEK_API_KEY=your_deepseek_api_key
```

### 4. Models / Messages / Tools

**模型初始化**（推荐 `init_chat_model`）：

| 方式 | 适用 | 要点 |
|------|------|------|
| 默认推断 | DeepSeek / OpenAI 等官方支持 | 只传 `model`，从环境变量读 key |
| 兼容 OpenAI | 百炼 Qwen 等 | 显式 `model_provider="openai"` + `base_url` |
| 专用类 | Ollama 等 | 如 `ChatOllama` |

**消息类型**：`SystemMessage` / `HumanMessage` / `AIMessage` / `ToolMessage`。

**工具定义**三种方式：装饰器属性、文档注释（推荐）、`args_schema=BaseModel`。  
保留参数名：`config`、`runtime` 不可占用。

### 5. MCP 要点

MCP（Model Context Protocol）= AI 世界的「USB」：Server 暴露工具，Client 拉取，Host（Agent）编排。

| 传输 | 特点 | 典型场景 |
|------|------|----------|
| stdio | 本地子进程，低延迟 | Time MCP、自建 FastMCP |
| streamable_http | 远程 HTTP/SSE | 魔塔上的 12306 MCP 等 |

LangChain：`MultiServerMCPClient` → `await client.get_tools()` → 交给 `create_agent`，异步用 `ainvoke`。

### 6. 短期记忆

| | 短期记忆 | 长期记忆 |
|--|----------|----------|
| 范围 | 当前会话 / 任务 | 跨会话经验与知识 |
| 内容 | 对话历史、任务状态 | 用户偏好、领域知识 |
| 存储 | Checkpointer（内存/PG） | DB / Vector DB |

要点：`checkpointer` + 相同 `thread_id` 即可续写上下文。  
常用实现：`InMemorySaver`（学习）、`AsyncPostgresSaver`（安心保生产，见 Day06）。

超长对话策略：修剪 / 删除 / **SummarizationMiddleware**（摘要替换旧消息）。

### 7. 流式输出

| API | 用途 |
|-----|------|
| `invoke` / `ainvoke` | 一次性完整结果 |
| `stream_events(..., version="v3")` | 增量事件；`stream.messages` → `message.text` |

安心保前端用 SSE 消费这些文本增量（Day06）。

---

## 关键代码

### 手搓 ToolCalling（理解协议）

```python
import json, os
from openai import OpenAI
from dotenv import load_dotenv

load_dotenv()
client = OpenAI(api_key=os.getenv("DEEPSEEK_API_KEY"), base_url="https://api.deepseek.com")

def get_weather(location: str) -> str:
    return f"Current weather in {location} is sunny"

tools_by_name = {"get_weather": get_weather}
tools = [{
    "type": "function",
    "function": {
        "name": "get_weather",
        "description": "Get weather of a location",
        "parameters": {
            "type": "object",
            "properties": {"location": {"type": "string"}},
            "required": ["location"],
        },
    },
}]

messages = [{"role": "user", "content": "杭州天气怎么样?"}]
msg = client.chat.completions.create(
    model="deepseek-v4-flash", messages=messages, tools=tools,
    extra_body={"thinking": {"type": "disabled"}},
).choices[0].message

tc = msg.tool_calls[0]
result = tools_by_name[tc.function.name](**json.loads(tc.function.arguments))
messages += [msg, {"role": "tool", "tool_call_id": tc.id, "content": result}]
final = client.chat.completions.create(
    model="deepseek-v4-flash", messages=messages, tools=tools,
    extra_body={"thinking": {"type": "disabled"}},
).choices[0].message
print(final.content)
```

### create_agent（推荐写法）

```python
from dotenv import load_dotenv
from langchain.agents import create_agent
from langchain.tools import tool
from langchain.chat_models import init_chat_model
from langchain.messages import HumanMessage
from langgraph.checkpoint.memory import InMemorySaver

load_dotenv()

@tool
def get_weather(location: str) -> str:
    """查询指定 location 的天气"""
    return f"Current weather in {location} is sunny"

model = init_chat_model(
    "deepseek-v4-flash",
    extra_body={"thinking": {"type": "disabled"}},
)
agent = create_agent(
    model=model,
    tools=[get_weather],
    system_prompt="你是简洁的天气助手。",
    checkpointer=InMemorySaver(),
)

config = {"configurable": {"thread_id": "t1"}}
print(agent.invoke({"messages": [HumanMessage("杭州天气如何？")]}, config))
```

### 流式（v3）

```python
stream = agent.stream_events(
    {"messages": [HumanMessage("你好")]},
    config,
    version="v3",
)
for message in stream.messages:
    for text in message.text:
        print(text, end="", flush=True)
```

### MCP（stdio 要点）

```python
from langchain_mcp_adapters.client import MultiServerMCPClient

client = MultiServerMCPClient({
    "time-mcp": {
        "transport": "stdio",
        "command": "npx",
        "args": ["-y", "time-mcp"],
    }
})
tools = await client.get_tools()
agent = create_agent(model=model, tools=tools)
await agent.ainvoke({"messages": [HumanMessage("现在几点？")]})
```

---

## Mermaid 图

### Agent vs LLM

```mermaid
flowchart LR
  U[用户目标] --> L[LLM 仅文本]
  L --> A1[通用计划文本]

  U --> Ag[Agent]
  Ag --> P[规划]
  P --> T[调用工具 API]
  T --> O[观察结果]
  O --> P
  O --> A2[可执行方案]
```

### ToolCalling 循环

```mermaid
sequenceDiagram
  participant U as 用户
  participant H as Host/本地
  participant M as LLM
  participant T as Tool

  U->>H: 提问
  H->>M: messages + tools schema
  M-->>H: tool_calls
  H->>T: 执行函数
  T-->>H: 结果
  H->>M: 追加 ToolMessage
  M-->>H: 最终自然语言
  H-->>U: 回答
```

### LangChain 架构

```mermaid
flowchart TB
  subgraph Platform[LangChain 平台]
    LC[LangChain 快速 Agent]
    LG[LangGraph 可控编排]
    DA[Deep Agents]
    LS[LangSmith 观测评估]
  end
  App[安心保 agent-service] --> LC
  LC --> LG
  LC --> LS
```

---

## 要点小结

1. **LLM = 大脑；Agent = 大脑 + 工具 + 控制流**。
2. ToolCalling 是协议，不是魔法：schema 进、tool_calls 出、本地执行、结果回灌。
3. `create_agent` 抹平了 schema 组装、工具调度、消息拼接。
4. 短期记忆靠 Checkpointer + `thread_id`；流式用 `stream_events` v3。
5. MCP 解决工具复用与跨服务对接；安心保业务工具仍可自研 `@tool`。

---

## 常见坑

1. **只配了 Pydantic Settings，没 `load_dotenv()`**：`init_chat_model` 读不到环境变量里的 Key。
2. **工具 docstring / 参数描述含糊**：模型乱选工具或乱填参；安心保产品查询工具必须写清险种枚举。
3. **占用 `config` / `runtime` 参数名**：与 LangChain 保留名冲突。
4. **换 `thread_id` 却期望有记忆**：不同会话状态隔离。
5. **MCP 在 Windows Notebook**：事件循环 / stderr 问题；stdio 需本机有 `npx`/`uvx`。
6. **把真实 API Key 写进笔记或仓库**：一律用 `your_deepseek_api_key` 占位。
