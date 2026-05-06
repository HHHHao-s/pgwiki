我们用一个 **Mermaid 架构图** 把全套流程串起来，并列出必须的插件和技术栈。你的目标是一台普通电脑/云主机上，**只开一个 PostgreSQL 进程**，靠它自带的扩展和几个无状态小旁路脚本，就撑起 REST / GraphQL / MCP 三种 API，并且自动完成向量化和全文检索。

---

### 1. 整体架构与数据流

```
┌─────────────────────────────────────────────────┐
│                   客户端层                       │
│  REST客户端    GraphQL客户端    MCP客户端        │
└──────┬──────────────┬──────────────┬────────────┘
       │              │              │
       ▼              ▼              ▼
┌─────────────────────────────────────────────────┐
│              API 网关 (无状态)                    │
│  PostgREST       Hasura        MCP Server       │
└──────┬──────────────┬──────────────┬────────────┘
       │              │              │
       │    SQL调用    │    SQL调用    │
       ▼              ▼              ▼
┌─────────────────────────────────────────────────┐
│          单 PostgreSQL 实例 (核心)               │
│                                                 │
│  ┌────────────────────────────┐                 │
│  │   knowledge_entries       │                 │
│  │   - title                 │                 │
│  │   - content               │                 │
│  │   - content_plain         │─────────────────┼─── GIN 索引 (zhparser/pg_jieba)  全文搜索
│  │   - embedding (vector)    │─────────────────┼─── IVFFlat 索引 (pgvector)       向量搜索
│  │   - tsv (tsvector)        │                 │
│  └───────────┬───────────────┘                 │
│              │ INSERT 触发                     │
│              ▼                                 │
│       trg_enqueue_task (触发器)                │
│              │                                 │
│              ├─ INSERT 任务 ──► task_queue     │
│              └─ NOTIFY task_channel            │
│                                                 │
│  封装函数: search_knowledge() 混合检索          │
│  pg_cron: 定时重建索引 / 归档过期知识           │
└──────────────────────┬──────────────────────────┘
                       │
                       │  LISTEN / SKIP LOCKED
                       ▼
┌─────────────────────────────────────────────────┐
│              离线工作者 (Python 常驻)            │
│                                                 │
│  脚本监听 task_channel                          │
│       │                                         │
│       └─ 取任务 ──► 调用 all-MiniLM-L6-v2 (CPU) │
│                                          │      │
│                                          └──────┼── UPDATE embedding 写回主表
└─────────────────────────────────────────────────┘
```

---

### 2. 流程说明（按图中编号走一遍）

#### 入库与离线向量化
1. 用户通过 **REST / GraphQL / MCP** 任意一种接口将文档写入 `knowledge_entries` 表（标题 + 内容）。
2. 表上的 **INSERT 触发器** 自动做两件事：
   - 把“生成向量”任务插入 `task_queue` 表（状态 `pending`）。
   - 执行 `NOTIFY task_channel` 唤醒正在等待的离线工作者。
3. **Python 脚本** 常驻运行，通过 `LISTEN task_channel` 收到通知（或定期轮询），用 `SELECT ... FOR UPDATE SKIP LOCKED` 安全地取出任务。
4. 脚本调用本地轻量模型 **all-MiniLM-L6-v2**（无需 GPU，约 80MB）将文档的纯文本转成 384 维向量，写回知识条目的 `embedding` 字段。
5. 向量写入后，`pgvector` 的 **IVFFlat 索引** 会在后台自动更新（或由 `pg_cron` 定时重建）。

#### 查询（倒排索引 + 向量搜索）
6. 当客户端需要搜索时，API 层调用数据库里已封装好的 **`search_knowledge` 函数**。
7. 该函数内部可以灵活组合：
   - **倒排索引搜索**：利用 `tsvector` 列 + 中文分词扩展，对 `content_plain` 做 `@@ to_tsquery('关键词')`，返回 BM25 相关性分数。
   - **向量语义搜索**：用 `embedding <=> query_vector` 计算余弦距离，返回最相似的条目。
   - **混合排序**：加权合并两种分数，一次性返回结果。
8. 整个检索过程完全在 PostgreSQL 内部完成，API 层只是透传 SQL 调用结果。

#### 系统维护
9. `pg_cron` 定时作业处理：
   - 清理过期知识（状态改 `archived`）。
   - 重建退化向量索引。
   - 刷新物化视图（如果有热门统计）。
   - 清理已完成的任务记录。

---

### 3. 所需 PostgreSQL 扩展与用途

| 扩展 | 作用 | 备注 |
|------|------|------|
| **pgvector** | 存储和检索 embedding 向量，支持 IVFFlat/HNSW 索引 | 核心，必须安装 |
| **zhparser** 或 **pg_jieba** | 中文分词，让 `tsvector` 能识别中文词组 | 任选一个，做倒排索引 |
| **pg_cron** | 数据库内定时任务调度（如定时重建索引、归档） | 强烈推荐，保持系统自我维护 |
| **uuid-ossp** | 生成 UUID 主键 | 可选，直接用 `gen_random_uuid()` 也行 |

> 这些扩展全部运行在 PG 进程内，无需额外服务。

---

### 4. 外部组件（都是无状态旁路程）

| 组件 | 用途 | 资源占用 |
|------|------|----------|
| **PostgREST** | 自动将表和函数转为 RESTful API | 一个二进制文件，几 MB 内存 |
| **Hasura** | 自动生成 GraphQL API | 轻量容器，~100MB 内存 |
| **MCP Server**（如 `@anthropic/postgres-mcp`） | 将 PG 函数暴露为 MCP 工具 | Node 进程，几十 MB 内存 |
| **Python 嵌入脚本** | 监听队列，调用模型生成向量 | 加载模型后 ~500MB 内存，纯 CPU |
| **sentence-transformers** 库 | 运行嵌入模型 `all-MiniLM-L6-v2` | 首次下载 80MB，之后仅计算 |

**关键点**：所有外部组件都可放在同一台机器，没有消息队列、没有 Redis，异步全靠 PG 自己的 `LISTEN/NOTIFY` + 表队列。

---

### 5. 核心表与索引设计简图

```sql
-- 知识主表
knowledge_entries (
  id uuid PRIMARY KEY,
  title text,
  content text,               -- 原始 Markdown
  content_plain text,         -- 纯文本（触发器自动生成）
  embedding vector(384),      -- pgvector 存储
  tsv tsvector,               -- 全文索引列（自动生成）
  status text,
  ...
)

-- 任务队列
task_queue (
  id serial PRIMARY KEY,
  entry_id uuid,
  status text,                -- pending / processing / done / failed
  created_at timestamptz,
  ...
)

-- 核心索引
CREATE INDEX idx_fts ON knowledge_entries USING GIN(tsv);
CREATE INDEX idx_vector ON knowledge_entries USING ivfflat(embedding vector_cosine_ops);
```

---

### 6. 操作串联：从插入到可被搜索

- **插入** → REST/GraphQL/MCP 任意调用 `INSERT INTO knowledge_entries ...`
- **自动触发** → 触发器生成 `content_plain` 和 `tsv`，同时插入任务队列并 `NOTIFY`
- **离线处理** → Python 监听到通知，取出任务，计算向量，`UPDATE embedding`
- **即时搜索** → `tsv` 列已实时可用（倒排索引），插入后立即能被关键词搜到
- **语义搜索** → 向量更新后（可能延迟几秒），可进行语义相似度查询
- **混合搜索** → 封装函数 `search_knowledge(query, top_n)`，内部融合两种分数，统一返回

---

### 7. 开发路径建议

1. **初始化 PG 实例**，安装上述 4 个扩展。
2. **创建核心表** 和触发器，实现自动清洗纯文本、生成 tsvector。
3. **部署 API 三件套**：PostgREST、Hasura、MCP Server，均直连 PG。
4. **编写搜索函数** 完成倒排索引搜索，并封装成可调用函数。
5. **加入向量能力**：建 `embedding` 列和索引，写任务队列表及触发器。
6. **编写 Python 脚本**，跑通“监听 → 取任务 → 生成向量 → 写回”的完整离线链。
7. **用 pg_cron 添加** 索引重建、过期归档等维护任务。
8. **测试全链路**：插入一篇文档 → 稍等片刻 → 通过 REST/GraphQL/MCP 都能搜到。

这个架构做到了 **只依赖一个 PostgreSQL 数据库**，所有现代后端能力都由它和几个轻量旁路组件实现，是学习 PG 后端开发的绝佳范本。