# Day09 · 保险顾问 RAG

把通用 RAG 落到保险条款：父子块切分、子块进 Milvus、父块进 Postgres、Retriever + RAG Tool、可选引用溯源。

## 学习目标

- 设计父子块结构与入库流水线
- 实现「子块召回 → 回表父块」检索
- 将检索封装为 Agent Tool
- 理解引用编号与溯源事件

---

## 核心内容

### 1. 为什么用父子块

| | 只切小块 | 父子块 |
|--|----------|--------|
| 检索 | 准，但上下文碎 | 子块准召回 |
| 生成 | 易缺上下文 | 父块提供完整小节 |
| 条款场景 | 易断章取义 | 更符合章节阅读 |

```mermaid
flowchart TB
  PDF[条款 PDF] --> Parse[MinerU / Loader]
  Parse --> MD[Markdown]
  MD --> P[按标题切父块]
  P --> C[父块内再切子块]
  C --> V[(Milvus 子块向量)]
  P --> DB[(Postgres 父块文本)]
  Q[用户问题] --> V
  V -->|parent_id| DB
  DB --> Tool[RAG Tool 返回父块]
  Tool --> Agent
```

### 2. 数据结构

**子块（向量库）**：`id`, `text`, `vector`, `parent_id`, 可选 `product_id`  
**父块（业务库）**：`id`, `content`, `title`, `product_id`, …

检索：向量搜子块 → 收集 `parent_id` 去重 → 查父块正文给模型。

### 3. 构建 Pipeline

1. 解析 PDF → Markdown（复杂版式用 MinerU，`MINERU_TOKEN=your_mineru_token`）  
2. 清洗页眉页脚、空白  
3. MarkdownHeaderTextSplitter 得父块  
4. RecursiveCharacterTextSplitter 得子块，写入 `parent_id`  
5. 子块 `VectorStore.add_documents`；父块 Repository 批量插入  
6. 脚本化：可重复跑的 `build_kb` 命令

### 4. Retriever 与生命周期

自定义 Retriever：`similarity_search` → 填父块内容 → 返回 Documents。  
在 FastAPI lifespan 初始化 embedding、Milvus、Retriever，挂到 `app.state`。

### 5. RAG Tool

```python
@tool
def search_policy_clauses(query: str) -> str:
    """检索保险条款相关段落，用于回答保障范围、免责、等待期等。"""
    docs = retriever.invoke(query)
    return "\n\n".join(f"[{i}] {d.page_content}" for i, d in enumerate(docs, 1))
```

注册到保险顾问 Agent；系统提示要求「依据工具结果，禁止编造条款」。

### 6. 引用溯源（了解）

- 给召回文档编号 `[1][2]`  
- 提示词要求答案标注引用  
- 用 custom event / SSE 把引用片段推给前端展示

---

## 要点小结

1. 子块负责「找得准」，父块负责「说得全」。  
2. Pipeline 可重复执行，支持按产品重建。  
3. Tool 化后与投保/理赔工具统一在一个 Agent。  
4. 溯源是合规与信任的加分项。

---

## 常见坑

1. 父块过大超上下文 → 控制标题层级或再摘要。  
2. `parent_id` 不一致导致回表失败。  
3. 未按 `product_id` 过滤 → 串险种条款。  
4. 全量重建前未清旧向量 → 重复命中。  
5. 只返回子块给模型 → 又回到断章取义。
