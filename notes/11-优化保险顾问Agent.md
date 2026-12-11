# Day11 · 优化保险顾问 Agent

用 LangGraph 按**意图**拆流：闲聊走轻量链路，保险咨询走推荐/RAG Agent；并补齐引用、人工确认等进阶能力。

## 学习目标

- 用主图做意图识别与路由
- 接入闲聊子图与保险推荐 Agent
- 处理 subgraph 的流式事件
- 了解方案人工确认与上线优化清单

---

## 核心内容

### 1. Thinking in LangGraph

业务不是单一 ReAct 循环，而是：

```mermaid
flowchart TB
  U[用户消息] --> Intent[意图识别节点]
  Intent -->|chitchat| Chat[闲聊子图]
  Intent -->|insurance| Ins[保险推荐 Agent/子图]
  Intent -->|other| Fallback[兜底说明]
  Chat --> Out[统一输出 / SSE]
  Ins --> Out
  Fallback --> Out
```

好处：闲聊不浪费检索；投保链路可加人工确认节点。

### 2. 主 Graph 结构

**State** 建议包含：`messages`、`intent`、可选 `citations` / `plan_draft`。

**意图常量**：如 `chitchat` / `insurance_consult` / `claim`（按产品定）。

意图识别：可用小工具或结构化输出（枚举），避免自由文本。

### 3. 闲聊子图

- 短系统提示、无业务工具或仅 MCP 时间等  
- 成本低、延迟低  
- 流式时注意：**subgraph 事件**要在主服务里正确转发，避免前端只收到主图静默

### 4. 接入保险推荐 Agent

- 挂载 Day06 工具 + Day09 RAG Tool  
- 作为 node 调用已 compile 的 agent，或作为 subgraph  
- 保持同一 `thread_id`，记忆不断层

### 5. 进阶优化点

| 方向 | 做法 |
|------|------|
| 引用 | 保存引用片段，SSE custom 事件推前端 |
| 人工确认 | interrupt / 等待用户确认后再写库 |
| 提示词 | 分意图 system prompt，禁止编造条款 |
| 成本 | 闲聊用小模型；检索 TopK 收敛 |
| 可观测 | LangSmith / 结构化日志 |
| 评测 | 条款问答集 + 工具调用是否正确 |

### 6. 上线检查清单

- [ ] 密钥仅环境变量  
- [ ] 删会话级联清 checkpoint  
- [ ] SSE 反代关闭缓冲  
- [ ] Milvus / PG 备份策略  
- [ ] 超时、限流、敏感词  
- [ ] 核心意图黄金用例回归

---

## 要点小结

1. 优化重点是**分流**，不是堆更多提示词。  
2. 主图管路由，子图管专业能力。  
3. 流式与 HITL 是体验与合规关键。  
4. 没有评测集的「优化」只是感觉。

---

## 常见坑

1. 意图识别不稳 → 先白名单枚举 + 少样本。  
2. subgraph 流式事件未桥接 → 前端假死。  
3. 人工确认状态未持久化 → 刷新丢失。  
4. 所有意图共用庞大 tool 列表 → 乱调工具。  
5. 只优化文案不优化检索 → 条款仍答错。
