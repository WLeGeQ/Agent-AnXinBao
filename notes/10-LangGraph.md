# Day10 · LangGraph

当 `create_agent` 的隐式循环不够用（多分支、人工确认、子图）时，用 LangGraph 显式编排状态机。Day11 会把保险顾问拆成意图路由 + 子工作流。

## 学习目标

- 掌握 State / Node / Edge / 条件边
- 会写最小 StateGraph 并编译调用
- 理解消息状态、Checkpointer、`thread_id`
- 能手写「LLM + 工具」图，理解与 `create_agent` 的关系

---

## 核心内容

### 1. 为什么需要 LangGraph

| 阶段 | 形态 |
|------|------|
| 链式 LLM | 固定 prompt 管道 |
| Agent | 模型决定工具循环 |
| LangGraph | **你**定义图：分支、循环、人机回环 |

适合：投保确认、意图分流、多 Agent 协作。

```mermaid
flowchart LR
  S[START] --> N1[节点]
  N1 --> C{条件边}
  C -->|A| N2
  C -->|B| N3
  N2 --> E[END]
  N3 --> E
```

### 2. 三要素

| 概念 | 作用 |
|------|------|
| State | 图上流动的共享数据（TypedDict / dataclass） |
| Node | 函数：读 State → 返回要更新的字段 |
| Edge | 固定边或条件路由 |

Reducer：列表类字段常用 `operator.add` 做追加，避免覆盖。

### 3. 最小示例

```python
from typing import TypedDict
from langgraph.graph import StateGraph, START, END

class S(TypedDict):
    text: str

def greet(state: S) -> S:
    return {"text": f"Hello, {state['text']}"}

g = StateGraph(S)
g.add_node("greet", greet)
g.add_edge(START, "greet")
g.add_edge("greet", END)
app = g.compile()
print(app.invoke({"text": "AnXinBao"}))
```

### 4. 条件边

- `add_conditional_edges(node, route_fn, { "a": node_a, "b": node_b })`  
- 或节点返回 `Command` / `Literal` 路由（视版本 API）

路由函数只返回**下一节点名**，保持纯净。

### 5. 消息与记忆

- 状态里放 `messages` 列表，节点调用模型并追加  
- `compile(checkpointer=...)` + `config={"configurable":{"thread_id":"..."}}` 与 Day05/06 同一套记忆模型

### 6. 与 create_agent

`create_agent` 底层也是 LangGraph。先学显式图，再回头看封装，调试分支更清晰。Day11 主图：意图识别 → 闲聊子图 / 保险推荐 Agent 子图。

---

## 要点小结

1. Graph = 显式控制流；State 是唯一真相。  
2. 条件边表达业务分支；Checkpointer 表达会话。  
3. 节点保持「短、纯、可测」。  
4. 子图（subgraph）便于模块化 Day11 多意图。

---

## 常见坑

1. 更新 State 时覆盖了本该 append 的 messages。  
2. 条件路由漏边 → 运行卡死或 KeyError。  
3. 忘记 compile。  
4. 线程 id 不一致导致「图有了、记忆没了」。  
5. 在节点里做重 IO 不超时处理 → 拖垮整图。
