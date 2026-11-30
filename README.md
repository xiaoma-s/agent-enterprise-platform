# agent-enterprise-platform
 — 企业级 Agentic RAG 智能体平台

基于 **Java 17 + Spring Boot + AgentScope** 构建的生产级 Agentic RAG 平台，覆盖「文档入库 → 知识检索 → 智能问答 → Agent 自主推理 → 效果评测」完整链路。

一句话概括：**RAG 全链路工程 + Agent 智能体 + 效果评测体系**，专为 Java 后端转型 AI 应用开发打造的源码级工程参考项目。

---

## ✨ 核心特性

### 🧠 意图理解与问题处理

- **树形意图识别**：基于可配置的意图树（Intent Tree）进行多级意图分类与打分，一个问题可拆分为多个子意图，路由到不同知识库与处理策略
- **问题重写与拆分**：结合会话历史的指代消解重写、查询词映射（Query Term Mapping）归一化，让口语化提问也能精准检索
- **歧义澄清引导**：LLM 驱动的模糊问题检测，信息不足时主动向用户发起澄清式追问

### 🔍 多通道混合检索

- **四路并行召回**：Milvus / PgVector 向量检索、Elasticsearch 关键词检索、LightRAG + Neo4j 知识图谱检索、联网搜索，单通道失败不影响主链路
- **检索后处理流水线**：去重 → RRF 融合排序 → Rerank 精排 → 证据门控，责任链模式可插拔扩展
- **回答溯源**：引用来源标注、原文预览、Grounding 片段回传，答案可验证、可信度可评估

### 🤖 Agent 智能体（基于 AgentScope）

- **ReAct 多轮推理**：基于 AgentScope ReActAgent 的「思考 → 行动 → 观察 → 再思考」自主决策循环，查什么、查几次、何时结束由模型推理决定
- **MCP 工具调用**：标准 Model Context Protocol 工具发现与执行，远程工具 Schema 校验，内置独立 MCP Server 示例服务（天气 / 票务 / 销售 / 联网搜索）
- **Skills 技能体系**：技能手册按需加载（Masking 中间件 + SkillLoadTool），避免 Prompt 膨胀
- **上下文压缩与长期记忆**：Context Compaction 中间件按水位裁剪压缩，记忆 Learner/Judge 跨会话沉淀，控制 Token 成本
- **写操作人工确认**：下单、修改数据等危险操作执行前弹出确认，展示操作内容与原始参数，企业级安全兜底
- **执行中断与恢复**：支持 Agent 任务执行过程中的人工干预中断

### ⚡ 流式体验与生产可靠性

- **SSE 流式生成**：Token 级实时推送，深度思考（Thinking）过程可视化，分事件输出思考、正文、来源与推荐问题
- **首包探测 + 熔断降级**：流式响应可回滚重试，三态断路器（CLOSED / OPEN / HALF_OPEN）+ 模型健康度评估，多厂商多候选自动切换（DeepSeek / 百炼 / SiliconFlow / Ollama / AIHubMix）
- **跨集群停止生成**：Redis Pub/Sub 广播 + 本地缓存标记双通道取消，任意节点点「停止」都能精准掐断另一节点上的模型流，覆盖「先取消后注册 / 先取消后绑定」等全部时序竞争
- **公平排队限流**：Redis ZSET 公平排队 + Lua 原子抢占 + Pub/Sub 唤醒，突发流量不压垮模型服务

### 📥 可编排知识入库

- **Pipeline 编排引擎**：Fetcher → Parser → Chunker → Enhancer/Enricher → Indexer 节点自由编排，任务状态、节点日志、失败定位全可视
- **多格式解析**：PDF / Word / Excel / CSV / Markdown / 图片，支持 MinerU 智能解析与 Tika 兜底
- **块感知分块**：标题、表格、代码、列表、图片感知的智能切分，保留文档结构语义
- **远程文档定时刷新**：状态机约束刷新流转 + 分布式锁防重入，增量更新不重建索引
- **RocketMQ 事务消息**：保障分块执行的数据一致性

### 📊 效果评测体系

- **检索效果评测接口**：`GET /rag/eval?question=xxx` 一次调用走完「问题重写拆分 → 树形意图识别 → 多通道检索」，返回命中文档 / Chunk / 上下文 / 意图叶子节点 / 延迟明细，直接对接 Recall@K、Hit-Rate、MRR 等指标计算；Chunk 到业务文档码两跳映射，评测集 reference 可与业务编码对齐
- **Agent 回归评测 Harness**：版本化 JSON 数据集 + 确定性断言（答案内容 expectAll / forbidAny、工具调用 expectTools / forbidTools 逐轮校验），完整 Run Manifest（datasetHash 指纹、variant 对照、多轮重复执行、dry-run 预检、用量隔离归因），配套报告生成与自测脚本
- **生产零开销门控**：评测能力通过 `ragent.eval.enabled` 配置开关启停，生产环境默认关闭

### 🧭 可观测性与管理后台

- **全链路 Trace**：OpenTelemetry + Langfuse，推理、工具调用、耗时与 Token 消耗全程留痕，管理端提供趋势、详情与配置变更 Diff
- **完整控制台**：React 19 前端，用户端（Agent 执行时间线 / 写操作确认 / 深度思考 / Markdown 渲染 / 引用预览 / 点赞点踩）+ 管理端（知识库、意图树、知识图谱、入库任务、Trace 看板、数据仪表盘、用户与系统设置）

---

## 🏗️ 架构设计

前后端分离的模块化单体架构，后端按职责分为 7 个 Maven 模块：

| 模块 | 职责 |
|:---|:---|
| `infra-ai` | Chat / Embedding / Rerank / VLM 模型客户端、模型档位、候选路由、首包探测、健康状态与熔断降级 |
| `rag` | RAG 问答、知识库、入库 Pipeline、意图树、多通道检索、评测接口、会话及管理端 API |
| `agent` | AgentScope ReAct 执行引擎，MCP 工具接入，Skills、记忆与人工确认 |
| `mcp-server` | 基于 MCP Java SDK 的独立工具示例服务 |
| `system` | 用户认证（Sa-Token）与审计日志 |
| `framework` | 统一响应与异常、幂等、分布式 ID、MQ 适配、SSE 与跨节点流式取消 |
| `bootstrap` | 启动装配层，仅含启动类与主配置 |

**v1 / v2 双链路并存**：

- **v1 Workflow 编排**：问题重写 → 意图识别 → 多路召回 → 组装生成，路径固定、可控性强，适合知识问答类需求
- **v2 Agentic 架构**：知识检索、MCP 工具、Skills 都成为模型手中的工具，ReAct 循环里边推理边决策，适合需要规划与执行操作的复杂任务

**工程化设计**：策略 / 工厂 / 模板方法 / 责任链 / 中间件 / 适配器 / 状态机 / 事件回调等设计模式均对应具体业务问题；模型、存储、检索、入库、MCP 五个维度均提供标准扩展接口，新增实现即可复用现有编排、容错与追踪能力。

---

## 🛠️ 技术栈

**后端**：Java 17 · Spring Boot · AgentScope（ReAct 引擎）· MyBatis-Plus · Sa-Token · Redisson · RocketMQ · OkHttp

**存储**：Milvus / PgVector（向量）· Elasticsearch（关键词）· Neo4j（知识图谱）· MySQL · Redis

**AI 工程**：Langfuse · OpenTelemetry · MCP（Model Context Protocol）· 多厂商模型接入

**前端**：React 19 · Vite · TailwindCSS

---

## 🚀 快速开始

### 环境要求

- JDK 17+
- Maven 3.8+
- Node.js 18+（前端）
- MySQL 8.x、Redis、RocketMQ
- Milvus（或 PostgreSQL + PgVector）、Elasticsearch、Neo4j（按需启用对应检索通道）
- 模型 API Key：DeepSeek / 阿里百炼 / SiliconFlow / Ollama 任选

### 启动后端

```bash
# 1. 初始化数据库并修改 bootstrap 模块下的 application 配置
#    （数据源、Redis、模型 Key、Milvus / ES / Neo4j 地址按实际环境填写）

# 2. 编译打包
mvn clean package -DskipTests

# 3. 启动
java -jar bootstrap/target/bootstrap.jar
```

### 启动前端

```bash
cd frontend
npm install
npm run dev
```

启动后访问控制台，即可体验 v1 知识问答与 v2 Agent 对话两条链路。各组件详细配置项请参考仓库内配置文件注释与官方文档。

---

## 🆚 和常见 RAG Demo 的区别

| 对比维度 | 常见 Demo | Ragent |
|:---|:---|:---|
| 检索 | 单路向量 TopK | 向量 / 关键词 / 图谱 / 联网四路召回，RRF 融合 + Rerank |
| 问题理解 | 原问题直接检索 | 查询词映射、重写拆分、树形意图与多知识库路由 |
| 模型调用 | 单模型直连 | 模型档位、首包探测、熔断降级、多候选切换 |
| 工具接入 | 应用内函数调用 | MCP 协议、远程工具发现、Schema 校验、写操作人工确认 |
| 智能体 | 单轮函数调用 | AgentScope ReAct 多轮推理、Skills、执行中断与恢复 |
| 流式体验 | 简单 SSE 输出 | 思考 / 正文 / 来源分事件推送，跨集群精准取消 |
| 效果评测 | 通常缺失 | 检索评测接口 + Agent 回归 Harness，可量化、可复现 |
| 运行保障 | 基础日志 | 分布式限流、幂等、事务消息、全链路 Trace 与审计 |
| 管理能力 | 无或简单页面 | 完整用户端 + 管理后台 |

---

## 🎯 适合谁

- **校招同学**：简历需要区分度，想聊 AI + 工程化而非千篇一律的 CRUD
- **1-5 年 Java 开发**：想转型 AI 应用方向，用熟悉的 Java 技术栈学习 RAG / Agent / MCP
- **跳槽 AI 团队**：快速建立 Agentic RAG 系统全局认知，面试能聊模型路由、熔断降级、评测体系这些工程深度

你能收获：RAG 全链路工程能力（解析 / 分块 / 检索 / 重排 / 流式）、Agent 实战（ReAct / MCP / Skills / 记忆 / 人工确认）、模型工程化（路由 / 探测 / 熔断）、以及可直接迁移到任何后端岗位的 Java 工程能力（分布式限流 / 线程池治理 / 全链路追踪）。

---

## 📄 License

本项目基于 [Apache-2.0](LICENSE) 协议开源。

如果这个项目对你有帮助，欢迎点个 Star ⭐ 支持，也欢迎提 Issue 与 PR 参与共建！
