# Day08 · Milvus

`InMemoryVectorStore` 只适合实验。安心保生产侧用 **Milvus** 存稠密（+可选稀疏）向量，支撑条款检索。

## 学习目标

- 掌握 Collection / Field / Entity / Schema / Index
- 能创建 Collection、写入、相似度与混合检索
- 了解重排（Rerank）
- 会接到 LangChain VectorStore

---

## 核心内容

### 1. 概念对照

| Milvus | 近似 MySQL | 含义 |
|--------|------------|------|
| Collection | Table | 同类实体集合 |
| Field | Column | 标量或向量字段 |
| Entity | Row | 一条记录 |
| Schema | 表结构 | 字段与类型约束 |
| Index | 索引 | 加速向量搜索 |

```mermaid
flowchart TB
  C[Collection] --> S[Schema 定义 Fields]
  S --> I[Index 稠密/稀疏]
  C --> E[Entities]
  Q[查询向量] --> Search[Search / Hybrid]
  Search --> E
  Search --> R[TopK + 可选 Rerank]
```

### 2. 部署形态

| 模式 | 场景 |
|------|------|
| Lite | Notebook 原型 |
| Standalone | 课程/中小项目（Docker 单机） |
| Distributed | 大规模 K8s |

课程环境一般已起 **Standalone**，连对应 URI 即可。

### 3. Schema 与索引要点

- 主键字段（Int / VarChar）  
- 稠密向量字段：`dim` 必须与 Embedding 模型一致  
- 标量字段：产品 id、父块 id、标题等便于过滤  
- 稠密索引常见：HNSW / IVF_FLAT 等；度量 `IP` / `L2` / `COSINE` 与模型匹配  

稀疏向量用于关键词类信号，可与稠密做 **Hybrid Search**。

### 4. 写入与检索

1. 建连接 → 有则用、无则建 Collection  
2. Embedding 批量 encode  
3. `insert` + `flush`  
4. `search` / `hybrid_search`，取 TopK  
5. 可选调用 Rerank 模型重排

### 5. 与 LangChain

`Milvus` VectorStore 封装了 collection 名、embedding 函数、连接参数；Day09 子块入库存这里，父块元数据另存 Postgres。

---

## 关键代码（示意）

```python
from pymilvus import MilvusClient

client = MilvusClient(uri="http://localhost:19530")
# client.create_collection(collection_name="clauses", dimension=1024)
# client.insert(collection_name="clauses", data=[...])
# client.search(collection_name="clauses", data=[query_vec], limit=5,
#               output_fields=["text", "parent_id"])
```

度量、维度、字段名以实际 Embedding 与 Schema 为准。

---

## 要点小结

1. Schema 先设计：维度、主键、过滤字段一次定好，改成本高。  
2. 索引与度量必须匹配 Embedding。  
3. Hybrid + Rerank 提升条款检索精度。  
4. 业务标量（parent_id）是父子块 RAG 的胶水。

---

## 常见坑

1. `dim` 与模型输出不一致 → insert 失败。  
2. 未 `flush` / 未 load collection → 搜不到。  
3. 度量用错（IP vs L2）→ 排序怪异。  
4. 连接地址写成容器名但在宿主机跑（或相反）。  
5. 删除重建 Collection 忘记同步 Postgres 父块表。
