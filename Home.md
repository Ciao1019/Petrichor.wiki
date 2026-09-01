# Petrichor Wiki

Petrichor 是一个面向人和 AI Agent 的自托管知识平台：用 Markdown 写作，把文章编译成可维护的
产品内 Wiki，并通过 Agentic RAG 生成可追溯答案。

- 项目主页：[github.com/Ciao1019/Petrichor](https://github.com/Ciao1019/Petrichor)
- 在线 Demo：[wl.do](https://wl.do)
- 问题与建议：[GitHub Issues](https://github.com/Ciao1019/Petrichor/issues)

> 这里是 GitHub 上的项目文档 Wiki。“产品内 Wiki”是 Petrichor 从用户文章编译出的知识层，
> 二者不是同一个系统。

## 从这里开始

| 目标 | 文档 |
| --- | --- |
| 了解项目、安装与常用命令 | [项目 README](https://github.com/Ciao1019/Petrichor#readme) |
| 看懂完整 RAG 流程 | [[Agentic RAG|Agentic-RAG]] |
| 浏览全部技术文档 | [文档中心](https://github.com/Ciao1019/Petrichor/blob/master/docs/README.md) |
| 配置 Chat / Embedding 模型 | [AI 模型配置](https://github.com/Ciao1019/Petrichor/blob/master/docs/ai-model-setup.md) |
| 部署与维护 | [运维手册](https://github.com/Ciao1019/Petrichor/blob/master/docs/operations.md) |
| 接入 Claude Code / Codex / Cursor | [外部客户端接入](https://github.com/Ciao1019/Petrichor/blob/master/docs/agent/clients.md) |
| 导出 OKF / Obsidian / Skill 包 | [知识可移植性](https://github.com/Ciao1019/Petrichor/blob/master/docs/knowledge-portability.md) |

## 核心亮点

### 1. 结构感知切片

Petrichor 不使用无差别的固定 token 窗口。切片器识别 `h1–h6` 标题路径，不跨一级主题合并，
保护代码围栏，并只在超长小节之间加入重叠。每个结果都保留“文章 › 章节 › 子章节”定位。

### 2. 原文与用户问法双索引

每个原文分片额外生成 3 个可能问题。原文和问题分别进入 BM25 与 Vector 召回，但问题命中后
仍映射回原始 `chunkId`，模型生成的问法不会冒充事实证据。

### 3. 把文章编译成语义 Wiki

系统从整篇文档抽取实体、概念与关系，复用稳定页面 key，并把多篇文章对同一对象的贡献聚合到
一页。页面之间形成知识图谱，同时保留来源引用、正文指纹和构建版本。

### 4. 多路混合召回

```text
原文 Vector / BM25 ───────┐
问题 Vector / BM25 ───────┼─ RRF → 文章级平衡 → 本地重排 → 多样性过滤
Wiki 页面词面检索 ────────┘
结构问题 → PageIndex Outline → 精确章节
```

向量不可用时，BM25、Wiki、文章标题和目录路径仍可降级工作。

### 5. Search / Outline / Read

Agent 不会把 Top-K 全文一次性灌进上下文：

1. `knowledge.search` 找候选；
2. `knowledge.outline` 处理章节和顺序问题；
3. `knowledge.read` / `read_many` 深读被选中的原文或 Wiki；
4. 读取结果进入 Evidence 和 Trace 后才参与最终答案。

### 6. Agent 与知识可移植性

Petrichor 提供 REST、Streamable HTTP MCP、API Key scope 和调用审计；知识库还能导出为 OKF、
Obsidian vault 或可安装到 Claude Code / Codex 的知识 Skill 包。

## 一条文章如何进入问答

```text
创建 / 导入 Markdown
  → 单篇“构建知识”：切片、推荐问题、实体/概念 Wiki
  → “更新 Wiki”：补齐 source 页和 PageIndex 目录
  → “生成向量”：先原文分片，后推荐问题
  → 结构检查：处理陈旧页面和断链
  → 在站内助手、REST 或 MCP 中检索和深读
```

完整参数、边界、降级策略和代码入口都在 [[Agentic RAG|Agentic-RAG]]。

## 部署边界

生产环境使用根目录 `compose.yaml`：

- Caddy 提供 Vite 静态资源、HTTPS 和 API 反代；
- Go API 处理认证、数据、Agent Runtime 和进程内知识构建；
- 独立 Go Worker 处理可恢复的视觉文档导入；
- PostgreSQL 保存业务数据、Wiki、索引和视觉任务事实；
- Redis 只承担热点缓存；
- 上传可使用 S3 兼容存储或共享本地卷。

安装命令、配置项和生产注意事项以
[README](https://github.com/Ciao1019/Petrichor#readme) 与
[运维手册](https://github.com/Ciao1019/Petrichor/blob/master/docs/operations.md) 为准。
