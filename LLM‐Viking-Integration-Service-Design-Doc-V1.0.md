# Question Answering 系统架构说明

## 1. 系统概述

Question Answering 是一个基于 **RAG (Retrieval-Augmented Generation)** 的企业知识库问答服务，服务于 Lark/Feishu 企业级应用。该系统采用 Kitex RPC 框架构建，通过将检索与生成相结合，为用户提供高质量的问答体验。

### 1.1 核心能力

- **多模态问答**: 支持文档、Wiki、邮件、日程、会议纪要、图片等多种知识源
- **智能查询理解**: 意图识别、查询改写、同义词扩展、查询分解
- **多模式检索**: 基础检索、ProSearch（多跳深度搜索）、Agentic 搜索
- **流式响应**: 实时推送检索和生成事件，支持流式 LLM 推理
- **跨区域召回**: 分布式多数据中心检索与结果融合
- **权限控制**: 基于用户权限的内容过滤

---

## 2. 系统架构

### 2.1 整体架构图

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              Client Layer                                    │
│                     (Lark/Feishu Frontend / API Gateway)                    │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           RPC Entry Point                                    │
│                         (handler.go: QuestionAnsweringImpl)                  │
│  ┌───────────────┐  ┌──────────────────┐  ┌───────────────────────────────┐ │
│  │   RAGAnswer   │  │ StreamRAGAnswer  │  │  GetPassages / LocalGetPassages│ │
│  │   (Unary)     │  │   (Streaming)    │  │        (Retrieval Only)        │ │
│  └───────────────┘  └──────────────────┘  └───────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         Pipeline Framework                                   │
│                    (services/ragpipeline/)                                   │
│  ┌─────────────────────────────────────────────────────────────────────────┐│
│  │                         RAGContext (共享状态)                            ││
│  │   ┌───────────┐ ┌─────────────┐ ┌───────────┐ ┌───────────────────────┐ ││
│  │   │  Request  │ │ QU Results  │ │ Passages  │ │ LLM Output / StreamCh │ ││
│  │   └───────────┘ └─────────────┘ └───────────┘ └───────────────────────┘ ││
│  └─────────────────────────────────────────────────────────────────────────┘│
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────────┐│
│  │                    Task Composition Primitives                           ││
│  │   ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐   ││
│  │   │ Sequential   │ │  Concurrent  │ │ Conditional  │ │    Noop      │   ││
│  │   │    Task      │ │     Task     │ │     Task     │ │    Task      │   ││
│  │   └──────────────┘ └──────────────┘ └──────────────┘ └──────────────┘   ││
│  └─────────────────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           Pipeline Stages                                    │
│                                                                              │
│  Stage 1          Stage 2           Stage 3         Stage 4        Stage 5  │
│  ┌────────┐      ┌──────────┐      ┌──────────┐    ┌────────┐    ┌────────┐ │
│  │Request │ ──▶ │  Query   │ ──▶ │  Mode    │ ──▶ │ Passage│ ──▶ │  LLM   │ │
│  │ Preproc│      │Understand│      │ Routing  │    │ Recall │    │Generate│ │
│  └────────┘      └──────────┘      └──────────┘    └────────┘    └────────┘ │
│       │               │                 │              │              │      │
│       ▼               ▼                 ▼              ▼              ▼      │
│  ┌─────────────────────────────────────────────────────────────────────────┐│
│  │                        Stage 6: Post-processing                          ││
│  │              (Follow-up Generation, Answer Formatting)                   ││
│  └─────────────────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                        External Services                                     │
│                                                                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────┐   │
│  │  Broker  │  │   LLPP   │  │ Frontier │  │  Viking  │  │  Embedder    │   │
│  │(Search)  │  │  (LLM)   │  │ (Push)   │  │ (Vector) │  │ (Embedding)  │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘  └──────────────┘   │
│                                                                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────┐   │
│  │  Redis   │  │   MySQL  │  │   ES     │  │RocketMQ  │  │  Permission  │   │
│  │ (Cache)  │  │   (DB)   │  │(Search)  │  │  (MQ)    │  │   Service    │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘  └──────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 2.2 目录结构

```
question_answering/
├── main.go                      # 服务入口，Kitex 服务器初始化
├── handler.go                   # RPC 处理器，实现 30+ RPC 方法
│
├── services/                    # 核心业务逻辑
│   ├── ragpipeline/             # RAG 管道核心实现
│   │   ├── rag_task.go          # Task 接口定义
│   │   ├── rag_context.go       # RAGContext 共享状态
│   │   ├── rag_pipeline.go      # 管道执行器
│   │   ├── concurrent_task.go   # 并发任务
│   │   ├── sequential_task.go   # 顺序任务
│   │   ├── conditional_task.go  # 条件路由
│   │   └── *.go                 # 各类 Task 实现
│   │
│   ├── handlers/                # 业务处理器
│   │   └── ragpipelines.go      # 管道组装逻辑
│   │
│   ├── clients/                 # 外部服务客户端
│   │   ├── broker/              # 搜索引擎客户端 (MyAISearch)
│   │   ├── llppreader/          # LLPP 读取器
│   │   ├── frontier/            # 实时推送服务
│   │   ├── viking/              # 向量搜索
│   │   ├── embedder/            # Embedding 服务
│   │   ├── db/                  # 数据库客户端
│   │   └── ...                  # 其他客户端
│   │
│   ├── recall/                  # 召回服务
│   ├── query_understanding/     # 查询理解模块
│   ├── ranker/                  # 重排序服务
│   ├── universal_recall/        # 跨区域召回
│   ├── agentic/                 # Agentic AI 能力
│   │
│   └── *indexer/                # 各类索引器
│       ├── docsindexer/         # 文档索引
│       ├── wikiindexer/         # Wiki 索引
│       ├── mailindexer/         # 邮件索引
│       ├── minutes_indexer/     # 会议纪要索引
│       ├── imageindexer/        # 图片索引
│       └── ...                  # 其他索引器
│
├── proto/                       # 协议类型定义
├── kitex_gen/                   # Kitex 生成代码
├── rpc/                         # RPC 客户端实现
│   ├── llppreader/
│   ├── llppv2/
│   ├── frontier/
│   ├── streampusher/
│   └── ...
│
├── utils/                       # 工具函数
├── defs/                        # 常量定义
├── config/                      # 配置管理
├── middleware/                  # RPC 中间件
└── conf/                        # 配置文件
```

---

## 3. 核心组件

### 3.1 Pipeline 框架

Pipeline 是系统的核心执行框架，基于 **Task 组合模式** 构建。

#### 3.1.1 Task 接口

```go
type Task interface {
    Name() string
    Run(ctx context.Context, ragCtx *RAGContext) error
}
```

#### 3.1.2 组合原语

| 原语 | 说明 | 使用场景 |
|------|------|----------|
| `SequentialTask` | 顺序执行子任务 | 有依赖关系的处理步骤 |
| `ConcurrentTask` | 并发执行子任务 | 独立任务并行处理 |
| `ConditionalTask` | 条件路由 | 根据状态选择不同分支 |
| `NoopTask` | 空操作 | 占位/跳过 |
| `StopTask` | 停止管道 | 提前终止 |

#### 3.1.3 RAGContext

**RAGContext** 是管道中传递的**单一共享可变状态**对象，包含：

```go
type RAGContext struct {
    // 请求数据
    Request      *RAGAnswerRequest
    Query        string
    UserID       int64
    TenantID     int64

    // 查询理解结果
    QueryIntent  QueryIntent      // A3 (LLM-only) vs A5 (需要搜索)
    RewriteQuery *RewriteQuery
    DecomposedQueries []string

    // 召回结果 (线程安全访问)
    passages     []Passage
    passagesMu   sync.RWMutex

    // LLM 输出
    Answer       string
    FollowUps    []string

    // 流式通道
    StreamCh     chan StreamEvent  // 缓冲大小 100

    // 错误和取消
    CancelCause  error

    // 日志和指标
    Log          *logger.Logger
    Metrics      *MetricsCollector
}
```

### 3.2 Pipeline 执行阶段

完整的 RAG Answer 管道包含约 30 个 Task，分为 6 个阶段：

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ Stage 1: Request Preprocessing (请求预处理)                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│ • RAGAnswerRequestTask     - 请求验证和初始化                                │
│ • QueryImageTNSCheckTask   - 图片/Query 内容安全检查                         │
│ • RejectQueryTask          - 查询黑名单检测                                  │
│ • LanguageDetectTask       - 语言检测                                        │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ Stage 2: Query Understanding (查询理解) - 并发执行                           │
├─────────────────────────────────────────────────────────────────────────────┤
│ • QueryIntentClassification - 意图分类 (A3 vs A5)                            │
│ • HistoryRewriteTask        - 历史对话改写                                   │
│ • SynonymExpansionTask      - 同义词扩展                                     │
│ • QueryDecompositionTask    - 查询分解                                       │
│ • PersonalizedRewriteTask   - 个性化改写                                     │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                    ┌───────────────┴───────────────┐
                    │  A3 Intent (LLM-only)?        │
                    └───────────────┬───────────────┘
                          Yes │           │ No
                              ▼           ▼
              ┌──────────────────┐   ┌──────────────────────────────────────┐
              │ OnlyLLMAnswerTask│   │ Stage 3-6 (完整 RAG 流程)             │
              │ (跳过 Stage 3-6) │   └──────────────────────────────────────┘
              └──────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ Stage 3: Mode Routing (模式路由) - 并发执行                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│ • SwitchGroupTask          - RAG 模式切换                                    │
│   - Basic        基础模式                                                    │
│   - ProSearch    多跳深度搜索                                                │
│   - AgenticV0    Agent 模式                                                  │
│   - DeepResearch 深度研究                                                    │
│   - Chat/Creation/Doc/DocEdit/Writing/CustomAgent                           │
│ • MGRouterTask             - 跨区域路由                                      │
│ • QU Post Task             - 组装改写结果                                    │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ Stage 4: Passage Recall (段落召回) - 并发执行                                │
├─────────────────────────────────────────────────────────────────────────────┤
│ • RecallPassageTask        - 多组召回 (Broker/Viking)                       │
│ • AddUserMetaTask          - 用户元数据补充                                  │
│ • AutoThinkingTask         - 自动思考模式选择                                │
│ • WebSearchTask            - 联网搜索                                        │
│ • UniversalRecallTask      - 跨区域召回                                      │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ Stage 4.5: Recall Post-processing (召回后处理)                               │
├─────────────────────────────────────────────────────────────────────────────┤
│ • ProSearchLLMRerankTask   - ProSearch LLM 重排                              │
│ • FilterPassageTask        - 过滤/去重/分数过滤                              │
│ • PassageTNSCheckTask      - 内容安全检查                                    │
│ • GroupPassageByArticleTask- 按文章分组                                      │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ Stage 5: LLM Generation (LLM 生成)                                          │
├─────────────────────────────────────────────────────────────────────────────┤
│ • StreamLLMInferTaskV2     - 流式 LLM 推理                                   │
│ • CitationSFTTask          - 引用/引文处理                                   │
│ • PlaceholderConverterTask - 占位符转换                                      │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ Stage 6: Post-processing (后处理)                                           │
├─────────────────────────────────────────────────────────────────────────────┤
│ • FollowUpTask             - 追问问题生成                                    │
│ • LLMAanswerPostProcessTask- 答案后处理                                      │
│ • PushStreamHintTask       - 流式事件推送                                    │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 3.3 RPC 接口

| 方法 | 类型 | 说明 |
|------|------|------|
| `RAGAnswer` | Unary | 主 RAG 问答接口，通过 Frontier 推送流式事件 |
| `StreamRAGAnswer` | Streaming | 服务端流式 RPC，直接返回事件通道 |
| `GetPassages` | Unary | 独立段落召回（无 LLM 生成） |
| `LocalGetPassagesV2` | Unary | 跨区域段落召回 |
| `GetAnswerV2` | Unary | V2 版本问答 |
| `GetBotAnswer` | Unary | Bot 问答 |
| `DocsSearchV2` | Unary | 文档搜索 |
| `EmbeddingQA` | Unary | Embedding 问答 |
| `RankQA` | Unary | 排序问答 |
| `SearchSuiteDataset` | Unary | 数据集搜索 |
| `GetSmartReplyTrigger` | Unary | 智能回复触发 |
| `TriggerBuildTenantKnowledge` | Unary | 触发租户知识库构建 |
| ... | ... | 其他 20+ RPC 方法 |

---

## 4. 外部服务依赖

### 4.1 核心服务

| 服务 | 客户端路径 | 说明 |
|------|------------|------|
| **Broker** | `services/clients/broker/` | 搜索引擎 (MyAISearch)，向量/混合检索 |
| **LLPP** | `services/clients/llppreader/`, `rpc/llppv2/` | LLM 平台 (lark.ai.llpp)，同步/流式推理 |
| **Frontier** | `services/clients/frontier/`, `rpc/frontier/` | 实时推送服务，流式事件推送至前端 |
| **Viking** | `services/clients/viking/` | 向量搜索服务 |
| **Embedder** | `services/clients/embedder/` | Embedding 生成服务 |

### 4.2 基础设施

| 服务 | 说明 |
|------|------|
| **Redis** | 缓存、会话状态 |
| **MySQL** | 持久化存储 |
| **Elasticsearch** | 日志/全文搜索 |
| **RocketMQ** | 消息队列、异步日志 |

### 4.3 业务服务

| 服务 | 说明 |
|------|------|
| **Permission** | 权限服务，内容访问控制 |
| **Settings** | 特性开关、配置管理 |
| **Metrics** | 指标收集 |
| **Translation** | 翻译服务 |
| **Tokenizer** | 分词服务 |

---

## 5. 数据模型

### 5.1 核心枚举

#### RAGMode (RAG 模式)

```go
type RAGMode int

const (
    RAGMode_Basic         RAGMode = iota  // 基础模式
    RAGMode_ProSearch                      // 多跳深度搜索
    RAGMode_AgenticV0                      // Agent 模式
    RAGMode_DeepResearch                   // 深度研究
    RAGMode_Chat                           // 聊天模式
    RAGMode_Scan                           // 扫描模式
    RAGMode_Creation                       // 创作模式
    RAGMode_Doc                            // 文档模式
    RAGMode_DocEdit                        // 文档编辑模式
    RAGMode_Writing                        // 写作模式
    RAGMode_CustomAgent                    // 自定义 Agent
)
```

#### QueryIntent (查询意图)

```go
type QueryIntent int

const (
    QueryIntent_A3_LLMOnly  QueryIntent = iota  // 纯 LLM (问候/闲聊)
    QueryIntent_A5_NeedsSearch                   // 需要搜索
)
```

#### StreamEventType (流式事件类型)

```go
type StreamEventType int

const (
    StreamEventType_StartRecall     // 开始召回
    StreamEventType_RecallProgress  // 召回进度
    StreamEventType_StartGenerate   // 开始生成
    StreamEventType_GenerateChunk   // 生成内容块
    StreamEventType_Complete        // 完成
    StreamEventType_Error           // 错误
)
```

### 5.2 Passage (段落)

```go
type Passage struct {
    ID              int64
    ObjID           int64
    ObjType         ObjType          // docs, wiki, mail, calendar, etc.
    Score           float64          // 相关性分数
    Title           string
    Content         string
    RawContent      string
    StructuredContent string
    Segment         string
    SegmentIndex    int
    ArticleID       int64
    Lang            string
    FileSource      string           // 来源类型
    SourceType      string           // broker, viking, helpdesk, etc.
    Summary         string
    OriginalQuery   string
    RewriteQuery    string
}
```

---

## 6. 索引系统

系统支持多种内容类型的索引：

| 索引器 | 路径 | 说明 |
|--------|------|------|
| **docsindexer** | `services/docsindexer/` | 文档索引 (Docx, PDF, etc.) |
| **wikiindexer** | `services/wikiindexer/` | Wiki 页面索引 |
| **mailindexer** | `services/mailindexer/` | 邮件索引 |
| **minutes_indexer** | `services/minutes_indexer/` | 会议纪要索引 |
| **imageindexer** | `services/imageindexer/` | 图片索引 |
| **lingoindexer** | `services/lingoindexer/` | Lingo 内容索引 |
| **platformindexer** | `services/platformindexer/` | 平台实体索引 |
| **approvalindexer** | `services/approvalindexer/` | 审批文档索引 |

---

## 7. 特色功能

### 7.1 ProSearch (多跳深度搜索)

ProSearch 实现了迭代式深度搜索：
1. 分析查询，规划搜索策略
2. 迭代执行多轮检索
3. LLM 重排序结果
4. 生成最终答案

```
Query → Query Planning → Multi-hop Retrieval → LLM Rerank → Answer
```

### 7.2 Agentic AI

Agentic 模式支持：
- 工具调用 (MCP 协议)
- 自主规划和执行
- 多步骤推理
- 外部 API 集成

### 7.3 跨区域召回 (Universal Recall)

支持跨多个数据中心的分布式检索：
- 并发向多个区域发起召回请求
- RRF (Reciprocal Rank Fusion) 结果融合
- 统一排序返回

### 7.4 流式响应

两种流式推送方式：

1. **Unary RPC + Frontier**: `RAGAnswer` 通过 Frontier 服务推送事件
2. **Streaming RPC**: `StreamRAGAnswer` 直接返回 `<-chan StreamEvent`

```go
// 流式通道
StreamCh := make(chan StreamEvent, 100)

// 事件类型
type StreamEvent struct {
    Type    StreamEventType
    Content string
    Passages []Passage
    Error   error
}
```

---

## 8. 配置与特性开关

### 8.1 配置管理

- **配置文件**: `conf/` 目录
- **配置加载**: `config/config.go`
- **环境变量**: 支持多环境部署

### 8.2 特性开关

通过 `settings` 服务管理特性开关：
- A/B 测试
- 灰度发布
- 动态配置

---

## 9. 监控与可观测性

### 9.1 日志

- 结构化日志
- RocketMQ 异步日志
- 请求级 TraceID

### 9.2 指标

- 延迟分布
- QPS 统计
- 错误率
- 召回质量指标

### 9.3 链路追踪

- Workflow Trace (`services/ragpipeline/workflow_trace.go`)
- 各阶段耗时记录

---

## 10. 构建与部署

### 10.1 构建

```bash
# 编译
go build -o question_answering main.go handler.go

# 运行
./question_answering

# 测试
go test ./...

# 静态检查
go vet ./...
go fmt ./...
```

### 10.2 依赖管理

使用 Go Modules 管理依赖：
- `go.mod` / `go.sum`

---

## 11. 扩展点

### 11.1 添加新 Task

1. 实现 `Task` 接口
2. 在 `ragpipelines.go` 中注册到管道
3. 配置条件路由（如需要）

### 11.2 添加新知识源

1. 创建新的 indexer 模块
2. 实现 Writer/Extractor
3. 注册到 Broker 搜索引擎

### 11.3 添加新 RAGMode

1. 在 `defs/` 中定义新模式
2. 在 `SwitchGroupTask` 中添加路由逻辑
3. 实现对应的 Task 处理

---

## 12. 关键文件索引

| 功能 | 文件路径 |
|------|----------|
| 服务入口 | `main.go` |
| RPC 处理器 | `handler.go` |
| 管道组装 | `services/handlers/ragpipelines.go` |
| Task 接口 | `services/ragpipeline/rag_task.go` |
| RAGContext | `services/ragpipeline/rag_context.go` |
| 管道执行器 | `services/ragpipeline/rag_pipeline.go` |
| 查询理解 | `services/ragpipeline/query_understanding_task.go` |
| 段落召回 | `services/ragpipeline/recall_passage_task.go` |
| LLM 推理 | `services/ragpipeline/stream_llm_infer_task_v2.go` |
| ProSearch | `services/ragpipeline/pro_search.go` |
| 模式切换 | `services/ragpipeline/switch_group_task.go` |
| 引用处理 | `services/ragpipeline/citation_sft.go` |

---

## 附录: 系统流程图

### A.1 RAGAnswer 完整流程

```
┌─────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│ Request │────▶│  Validate   │────▶│    TNS      │────▶│  Language   │
│         │     │             │     │   Check     │     │   Detect    │
└─────────┘     └─────────────┘     └─────────────┘     └─────────────┘
                                                              │
                                                              ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                     Query Understanding (Concurrent)                     │
│  ┌───────────────┐ ┌───────────────┐ ┌───────────────┐ ┌─────────────┐  │
│  │    Intent     │ │    History    │ │    Synonym    │ │    Query    │  │
│  │Classification │ │    Rewrite    │ │   Expansion   │ │Decomposition│  │
│  └───────────────┘ └───────────────┘ └───────────────┘ └─────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                    ┌───────────────┴───────────────┐
                    │      Intent = A3?             │
                    └───────────────┬───────────────┘
                           Yes │          │ No
                               ▼          ▼
                    ┌──────────────┐  ┌───────────────────────────────────┐
                    │ OnlyLLMAnswer│  │         Mode Routing              │
                    │    Task      │  │  (Basic/ProSearch/Agentic/...)    │
                    └──────────────┘  └───────────────────────────────────┘
                                                              │
                                                              ▼
                    ┌───────────────────────────────────────────────────────┐
                    │              Passage Recall (Concurrent)              │
                    │  ┌─────────────┐ ┌─────────────┐ ┌─────────────────┐  │
                    │  │   Broker    │ │   Viking    │ │   Web Search    │  │
                    │  │   Recall    │ │   Recall    │ │   (Optional)    │  │
                    │  └─────────────┘ └─────────────┘ └─────────────────┘  │
                    └───────────────────────────────────────────────────────┘
                                              │
                                              ▼
                    ┌───────────────────────────────────────────────────────┐
                    │              Recall Post-processing                   │
                    │  ┌─────────────┐ ┌─────────────┐ ┌─────────────────┐  │
                    │  │   Filter    │ │    TNS      │ │   Group by      │  │
                    │  │   & Dedup   │ │   Check     │ │    Article      │  │
                    │  └─────────────┘ └─────────────┘ └─────────────────┘  │
                    └───────────────────────────────────────────────────────┘
                                              │
                                              ▼
                    ┌───────────────────────────────────────────────────────┐
                    │              LLM Generation (Streaming)               │
                    │  ┌─────────────────────────────────────────────────┐  │
                    │  │  StreamLLMInferV2 → Citation → Placeholder      │  │
                    │  └─────────────────────────────────────────────────┘  │
                    └───────────────────────────────────────────────────────┘
                                              │
                                              ▼
                    ┌───────────────────────────────────────────────────────┐
                    │                    Post-processing                    │
                    │  ┌─────────────┐ ┌─────────────┐ ┌─────────────────┐  │
                    │  │  Follow-up  │ │   Answer    │ │   Stream Push   │  │
                    │  │ Generation  │ │Post-process │ │     Events      │  │
                    │  └─────────────┘ └─────────────┘ └─────────────────┘  │
                    └───────────────────────────────────────────────────────┘
                                              │
                                              ▼
                                        ┌──────────┐
                                        │ Response │
                                        └──────────┘
```

---

*文档生成时间: 2025-03-21*
