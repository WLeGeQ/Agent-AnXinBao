# Day07 · RAG

模型会幻觉；保险条款必须可追溯。RAG（检索增强生成）= 先查知识库再生成。

## 学习目标

- 理解幻觉、切分、Embedding、向量库在 RAG 中的角色
- 会用 Loader / TextSplitter / Embeddings / VectorStore
- 区分 2-Step RAG 与 Agentic RAG
- 为 Day08 Milvus、Day09 父子块打基础

---

## 核心内容

### 1. 为什么需要 RAG

| 问题 | RAG 解法 |
|------|----------|
| 知识过时 / 未训练 | 外挂最新文档 |
| 幻觉 | 答案 grounded 在检索片段 |
| 私有条款 | 企业知识不进模型权重 |

```mermaid
flowchart LR
  D[文档] --> Split[切分]
  Split --> Emb[Embedding]
  Emb --> VS[(向量库)]
  Q[问题] --> EmbQ[Embedding]
  EmbQ --> VS
  VS --> Ctx[TopK 片段]
  Ctx --> LLM
  Q --> LLM
  LLM --> A[回答]
```

### 2. 知识切分原则

- 块太大：检索噪声多  
- 块太小：缺上下文  
- **推荐**：`RecursiveCharacterTextSplitter`（按段落/句子递归）  
- 结构文档：按 Markdown 标题切（Day09 父块）

### 3. LangChain 组件

| 组件 | 作用 | 示例 |
|------|------|------|
| Document Loader | 载入文件 | PyPDFLoader、目录 Loader |
| Text Splitter | 切块 | RecursiveCharacterTextSplitter |
| Embeddings | 文本→向量 | DashScope / Ollama |
| VectorStore | 存与搜 | InMemory（练手）、Milvus（生产） |

MinerU 等 OCR/PDF 工具适合复杂版式；Token 用环境变量 `MINERU_TOKEN=your_mineru_token`。

### 4. 检索方式

- 相似度 TopK  
- 带 score 过滤低相关  
- （进阶）稀疏+稠密混合、重排 —— Day08

### 5. 2-Step RAG vs Agentic RAG

| | 2-Step | Agentic |
|--|--------|---------|
| 流程 | 固定：检索→拼 prompt→生成 | Agent 决定是否/如何检索 |
| 优点 | 简单可控 | 多跳、可换工具 |
| 安心保 | 入门演示 | 主路径：RAG Tool + Agent |

Agentic：把「检索」封成 `@tool`，由模型在需要时调用（Day09）。

---

## 关键代码

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_community.vectorstores import InMemoryVectorStore
# Embeddings：按课程选用 DashScopeEmbeddings 等
# emb = DashScopeEmbeddings(model="text-embedding-v3")

splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=80)
docs = splitter.create_documents([raw_text])
# store = InMemoryVectorStore.from_documents(docs, emb)
# hits = store.similarity_search(query, k=4)
```

2-Step 拼装：

```python
ctx = "\n\n".join(d.page_content for d in hits)
prompt = f"基于下列资料回答，不知则说不知。\n\n{ctx}\n\n问题：{query}"
```

---

## 要点小结

1. RAG = 检索 + 生成；检索质量决定上限。
2. 切分与 Embedding 模型要匹配业务语言（中文条款）。
3. 内存库只适合 demo；生产用 Milvus。
4. 保险场景优先 Agentic RAG，便于引用与多工具协作。

---

## 常见坑

1. `chunk_overlap=0` 导致跨段句子被切断。
2. 未清洗页眉页脚 → 向量库充满噪声。
3. TopK 过大撑爆上下文窗口。
4. 把真实 `DASHSCOPE_API_KEY` 写进仓库。
5. 评测只看「能答」，不看「是否胡编条款」。
