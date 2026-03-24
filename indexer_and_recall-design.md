# 索引系统与召回系统详细设计

本文档从设计模式和架构思维角度，深入分析 Question Answering 系统中的索引系统和召回系统。

---

## 第一部分：索引系统 (Indexing System)

### 1. 系统概述

索引系统负责将企业内容（文档、Wiki、邮件、日程等）转换为可搜索的结构化数据，存储到向量数据库和搜索引擎中。

### 2. 整体架构

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           Event Sources                                      │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────────────┐   │
│  │  Docs   │  │  Wiki   │  │  Mail   │  │Calendar │  │     Other       │   │
│  │ Changes │  │ Changes │  │ Events  │  │ Events  │  │    Sources      │   │
│  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘  └────────┬────────┘   │
└───────┼────────────┼────────────┼────────────┼─────────────────┼───────────┘
        │            │            │            │                 │
        ▼            ▼            ▼            ▼                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                        Message Queue Layer                                   │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    RocketMQ / Internal MQ                            │   │
│  │    (Content Change Events, Operation Events, Batch Events)          │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         MQ Router Layer                                      │
│                    (Strategy Pattern + Router Pattern)                       │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                         MQ Dispatcher                                  │ │
│  │   dispatch(msg) → { containerType, operationType, taskType }          │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                      │                                       │
│           ┌──────────────────────────┼──────────────────────────┐           │
│           ▼                          ▼                          ▼           │
│  ┌─────────────────┐      ┌─────────────────┐      ┌─────────────────┐     │
│  │ docsindexer     │      │ wikiindexer     │      │ mailindexer     │     │
│  │ Consumer        │      │ Consumer        │      │ Consumer        │     │
│  └─────────────────┘      └─────────────────┘      └─────────────────┘     │
│           │                        │                        │               │
│           ▼                        ▼                        ▼               │
│  ┌─────────────────┐      ┌─────────────────┐      ┌─────────────────┐     │
│  │ minutes_indexer │      │ imageindexer    │      │ platformindexer │     │
│  └─────────────────┘      └─────────────────┘      └─────────────────┘     │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         Task Builder Layer                                   │
│                      (Builder Pattern + Factory Pattern)                     │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │  buildTasks(ctx, container, operationType) → []Task                   │ │
│  │                                                                        │ │
│  │  Task Types:                                                           │ │
│  │  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐          │ │
│  │  │ Extractor  │ │  Writer    │ │  MetaTask  │ │ Permission │          │ │
│  │  │   Task     │ │   Task     │ │            │ │   Task     │          │ │
│  │  └────────────┘ └────────────┘ └────────────┘ └────────────┘          │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                        Processing Pipeline                                   │
│                     (Pipeline Pattern + Chain of Responsibility)             │
│                                                                              │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐              │
│  │  Content │    │  Chunk   │    │ Embedding│    │  Write   │              │
│  │  Extract │───▶│  Split   │───▶│ Generate │───▶│  to DB   │              │
│  └──────────┘    └──────────┘    └──────────┘    └──────────┘              │
│        │                                                  │                  │
│        ▼                                                  ▼                  │
│  ┌──────────┐                                      ┌──────────────────┐    │
│  │ Metadata │                                      │  Viking / Broker │    │
│  │  Collect │                                      │  Search Engine   │    │
│  └──────────┘                                      └──────────────────┘    │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 3. 设计模式详解

#### 3.1 策略模式 (Strategy Pattern)

**应用场景**: 不同内容类型的索引策略

```go
// 策略接口定义
type IndexerStrategy interface {
    // 判断是否支持该容器类型
    Supports(containerType string) bool

    // 构建索引任务
    BuildTasks(ctx context.Context, container *Container, opType OperationType) ([]Task, error)

    // 处理内容变更
    HandleChange(ctx context.Context, event ChangeEvent) error
}

// 具体策略实现
type DocsIndexerStrategy struct {
    extractor  *DocsExtractor
    chunker    *Chunker
    writer     *VikingWriter
}

type WikiIndexerStrategy struct {
    extractor  *WikiExtractor
    chunker    *Chunker
    writer     *VikingWriter
}

type MailIndexerStrategy struct {
    extractor  *MailExtractor
    chunker    *Chunker
    writer     *VikingWriter
}

// 策略上下文
type IndexerContext struct {
    strategies map[string]IndexerStrategy
}

func (c *IndexerContext) Dispatch(ctx context.Context, msg MQMessage) error {
    containerType := msg.ContainerType
    if strategy, ok := c.strategies[containerType]; ok {
        return strategy.HandleChange(ctx, msg.ToChangeEvent())
    }
    return ErrUnsupportedContainerType
}
```

**设计意图**:
- 将算法封装到独立对象中
- 运行时动态选择索引策略
- 易于扩展新的内容类型

#### 3.2 工厂模式 (Factory Pattern)

**应用场景**: 创建不同类型的索引任务

```go
// 任务工厂
type TaskFactory interface {
    CreateExtractorTask(container *Container) Task
    CreateWriterTask(chunks []*Chunk) Task
    CreatePermissionTask(objID int64) Task
    CreateMetaTask(objID int64) Task
}

// 文档索引任务工厂
type DocsTaskFactory struct {
    config *DocsIndexerConfig
}

func (f *DocsTaskFactory) CreateExtractorTask(container *Container) Task {
    return &DocsExtractorTask{
        container:   container,
        extractType: f.config.ExtractType,
        options:     f.config.ExtractOptions,
    }
}

func (f *DocsTaskFactory) CreateWriterTask(chunks []*Chunk) Task {
    return &VikingWriterTask{
        chunks:      chunks,
        dbName:      f.config.VikingDBName,
        tableName:   f.config.VikingTableName,
    }
}

// 抽象工厂
type IndexerAbstractFactory interface {
    CreateTaskFactory(contentType string) TaskFactory
    CreateExtractor(contentType string) Extractor
    CreateWriter(contentType string) Writer
}
```

**设计意图**:
- 解耦任务创建与使用
- 统一任务创建接口
- 支持配置驱动的任务创建

#### 3.3 建造者模式 (Builder Pattern)

**应用场景**: 构建复杂的索引请求

```go
// VikingDB 写入请求构建器
type VikingWriteRequestBuilder struct {
    request *VikingWriteRequest
}

func NewVikingWriteRequestBuilder() *VikingWriteRequestBuilder {
    return &VikingWriteRequestBuilder{
        request: &VikingWriteRequest{
            Fields: make(map[string]interface{}),
        },
    }
}

func (b *VikingWriteRequestBuilder) WithPrimaryKey(id int64) *VikingWriteRequestBuilder {
    b.request.PrimaryKey = id
    return b
}

func (b *VikingWriteRequestBuilder) WithContent(content string) *VikingWriteRequestBuilder {
    b.request.Fields["content"] = content
    return b
}

func (b *VikingWriteRequestBuilder) WithEmbedding(embedding []float32) *VikingWriteRequestBuilder {
    b.request.Fields["embedding"] = embedding
    return b
}

func (b *VikingWriteRequestBuilder) WithMetadata(meta *Metadata) *VikingWriteRequestBuilder {
    b.request.Fields["title"] = meta.Title
    b.request.Fields["obj_type"] = meta.ObjType
    b.request.Fields["tenant_id"] = meta.TenantID
    b.request.Fields["updated_at"] = meta.UpdatedAt
    return b
}

func (b *VikingWriteRequestBuilder) WithPermission(perm *PermissionDSL) *VikingWriteRequestBuilder {
    b.request.Fields["permission_dsl"] = perm.String()
    return b
}

func (b *VikingWriteRequestBuilder) Build() *VikingWriteRequest {
    return b.request
}

// 使用示例
request := NewVikingWriteRequestBuilder().
    WithPrimaryKey(chunk.ID).
    WithContent(chunk.Content).
    WithEmbedding(chunk.Embedding).
    WithMetadata(chunk.Metadata).
    WithPermission(chunk.Permission).
    Build()
```

**设计意图**:
- 分步构建复杂对象
- 链式调用提高可读性
- 保证对象构建的完整性

#### 3.4 管道模式 (Pipeline Pattern)

**应用场景**: 内容处理流水线

```go
// 管道阶段接口
type PipelineStage interface {
    Name() string
    Process(ctx context.Context, input *IndexContext) (*IndexContext, error)
}

// 具体阶段实现
type ExtractionStage struct{}
type ChunkingStage struct{}
type EmbeddingStage struct{}
type WritingStage struct{}

// 管道执行器
type IndexPipeline struct {
    stages []PipelineStage
}

func (p *IndexPipeline) AddStage(stage PipelineStage) {
    p.stages = append(p.stages, stage)
}

func (p *IndexPipeline) Execute(ctx context.Context, input *IndexContext) error {
    current := input
    for _, stage := range p.stages {
        var err error
        current, err = stage.Process(ctx, current)
        if err != nil {
            return fmt.Errorf("stage %s failed: %w", stage.Name(), err)
        }
    }
    return nil
}

// 管道组装
func BuildDocsIndexPipeline() *IndexPipeline {
    pipeline := &IndexPipeline{}
    pipeline.AddStage(&ExtractionStage{})
    pipeline.AddStage(&ChunkingStage{})
    pipeline.AddStage(&EmbeddingStage{})
    pipeline.AddStage(&WritingStage{})
    return pipeline
}
```

**设计意图**:
- 将处理分解为独立阶段
- 支持阶段组合和重用
- 便于添加/移除处理步骤

#### 3.5 观察者模式 (Observer Pattern)

**应用场景**: 索引事件通知

```go
// 事件监听器接口
type IndexEventListener interface {
    OnIndexStart(event *IndexEvent)
    OnIndexComplete(event *IndexEvent)
    OnIndexError(event *IndexEvent, err error)
}

// 事件分发器
type IndexEventDispatcher struct {
    listeners []IndexEventListener
}

func (d *IndexEventDispatcher) AddListener(listener IndexEventListener) {
    d.listeners = append(d.listeners, listener)
}

func (d *IndexEventDispatcher) DispatchStart(event *IndexEvent) {
    for _, listener := range d.listeners {
        listener.OnIndexStart(event)
    }
}

// 具体监听器
type MetricsListener struct{}
type LoggingListener struct{}
type TracingListener struct{}
```

### 4. 索引器目录结构

```
services/
├── docsindexer/                 # 文档索引器
│   ├── extractor.go             # 内容提取器
│   ├── chunker.go               # 分块器
│   ├── writer.go                # 写入器
│   ├── task.go                  # 任务定义
│   ├── mq_handler.go            # MQ 消息处理
│   └── config.go                # 配置
│
├── wikiindexer/                 # Wiki 索引器
│   ├── extractor.go
│   ├── chunker.go
│   ├── writer.go
│   └── ...
│
├── mailindexer/                 # 邮件索引器
│   ├── extractor.go
│   ├── writer.go
│   └── ...
│
├── minutes_indexer/             # 会议纪要索引器
├── imageindexer/                # 图片索引器
├── lingoindexer/                # Lingo 索引器
├── platformindexer/             # 平台实体索引器
└── approvalindexer/             # 审批索引器
```

### 5. 索引流程详解

#### 5.1 内容提取阶段

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Content Extraction                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  Input: Container (Doc, Wiki, Mail, etc.)                           │
│                                                                      │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │                    Extractor Strategy                         │  │
│  │                                                               │  │
│  │   Docs: Parse docx/pdf → Extract text/images/tables          │  │
│  │   Wiki: Get wiki content → Parse markdown                     │  │
│  │   Mail: Get mail body → Extract text/attachments             │  │
│  │   Calendar: Get events → Extract event details               │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                      │
│  Output: RawContent, Metadata, StructuredData                       │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

#### 5.2 内容分块阶段

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Content Chunking                              │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  Input: RawContent                                                  │
│                                                                      │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │                    Chunking Strategy                          │  │
│  │                                                               │  │
│  │   Semantic Chunking:                                          │  │
│  │   - Split by paragraphs/sections                              │  │
│  │   - Preserve semantic boundaries                              │  │
│  │   - Handle code blocks specially                              │  │
│  │                                                               │  │
│  │   Sliding Window:                                             │  │
│  │   - Fixed window size (e.g., 512 tokens)                      │  │
│  │   - Overlap between chunks (e.g., 50 tokens)                  │  │
│  │                                                               │  │
│  │   Small-to-Big (S2B):                                         │  │
│  │   - Index small chunks                                        │  │
│  │   - Retrieve with expanded context                            │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                      │
│  Output: []*Chunk{ID, Content, SegmentIndex, Metadata}              │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

#### 5.3 向量嵌入阶段

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Embedding Generation                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  Input: []*Chunk                                                    │
│                                                                      │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │                    Embedding Service                          │  │
│  │                                                               │  │
│  │   Dense Embedding:                                            │  │
│  │   - Model: text-embedding-ada-002 / BGE / custom             │  │
│  │   - Dimension: 768 / 1536                                     │  │
│  │   - Batch processing for efficiency                           │  │
│  │                                                               │  │
│  │   Sparse Embedding (Optional):                                │  │
│  │   - SPLADE / BM25                                            │  │
│  │   - For hybrid search                                         │  │
│  │                                                               │  │
│  │   Multi-vector (Optional):                                    │  │
│  │   - ColBERT style                                             │  │
│  │   - Token-level embeddings                                    │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                      │
│  Output: []*Chunk{..., DenseEmbedding, SparseEmbedding}             │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

#### 5.4 写入存储阶段

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Storage Writing                               │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  Input: []*Chunk with embeddings                                    │
│                                                                      │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │                    Writer Strategy                            │  │
│  │                                                               │  │
│  │   VikingDB Writer:                                            │  │
│  │   - Vector index (HNSW/IVF)                                   │  │
│  │   - Primary key: chunk_id                                     │  │
│  │   - Fields: content, embedding, metadata, permission_dsl     │  │
│  │                                                               │  │
│  │   Broker Writer:                                              │  │
│  │   - Search engine index                                       │  │
│  │   - Full-text search support                                  │  │
│  │                                                               │  │
│  │   Elasticsearch Writer:                                       │  │
│  │   - Log/FAQ index                                             │  │
│  │   - KNN search support                                        │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                      │
│  Output: WriteResult{Success, FailedIDs, Errors}                    │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### 6. 权限处理

索引系统采用 **DSL (Domain Specific Language)** 方式存储权限信息：

```go
// 权限 DSL 构建器
type PermissionDSLBuilder struct {
    conditions []DSLCondition
}

func (b *PermissionDSLBuilder) WithOwner(userID int64) *PermissionDSLBuilder {
    b.conditions = append(b.conditions, DSLCondition{
        Field:    "owner_id",
        Operator: "==",
        Value:    userID,
    })
    return b
}

func (b *PermissionDSLBuilder) WithDepartment(deptID int64) *PermissionDSLBuilder {
    b.conditions = append(b.conditions, DSLCondition{
        Field:    "department_id",
        Operator: "in",
        Value:    []int64{deptID},
    })
    return b
}

func (b *PermissionDSLBuilder) WithToken(token string) *PermissionDSLBuilder {
    b.conditions = append(b.conditions, DSLCondition{
        Field:    "tokens",
        Operator: "contains",
        Value:    token,
    })
    return b
}

func (b *PermissionDSLBuilder) Build() string {
    // 生成 DSL 字符串
    // 例如: "owner_id == 123 || department_id in [456] || tokens contains 'abc'"
    return serializeDSL(b.conditions)
}
```

---

## 第二部分：召回系统 (Recall System)

### 1. 系统概述

召回系统负责从索引中检索相关内容，支持多路召回、结果融合和智能排序。

### 2. 整体架构

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              Recall Entry Point                              │
│                    (services/ragpipeline/recall_passage_task.go)             │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                          Recall Orchestrator                                 │
│                      (Template Method + Facade Pattern)                      │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                    RecallPassageTask                                   │ │
│  │                                                                        │ │
│  │   1. prepareRecall()     - 准备召回上下文                              │ │
│  │   2. buildRecallGroups() - 构建召回组                                  │ │
│  │   3. executeRecall()     - 并发执行召回                                │ │
│  │   4. mergeResults()      - RRF 融合结果                                │ │
│  │   5. postProcess()       - 后处理（去重、截断）                        │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                    ┌─────────────────┼─────────────────┐
                    ▼                 ▼                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         Recall Groups (Concurrent)                           │
│                                                                              │
│  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐  ┌─────────────┐  │
│  │ RawQueryGroup │  │ SynonymGroup  │  │ DecomposeGroup│  │PersonalGroup│  │
│  │               │  │               │  │               │  │             │  │
│  │ query: "..."  │  │ query: "syn1" │  │ query: "sub1" │  │ query: "..."│  │
│  │               │  │       "syn2"  │  │       "sub2"  │  │             │  │
│  └───────┬───────┘  └───────┬───────┘  └───────┬───────┘  └──────┬──────┘  │
│          │                  │                  │                  │         │
└──────────┼──────────────────┼──────────────────┼──────────────────┼─────────┘
           │                  │                  │                  │
           └──────────────────┴──────────────────┴──────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         Recaller Factory                                     │
│                         (Factory Pattern)                                    │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │  GetRecallers(recallerType, config) → []FaqRecaller                   │ │
│  │                                                                        │ │
│  │  Recaller Types:                                                       │ │
│  │  ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐          │ │
│  │  │ RecallerTypeCold│ │ RecallerTypeHot │ │RecallerTypePrefer│          │ │
│  │  │ (静态全量索引)   │ │ (实时索引IVF)   │ │ (偏好优先召回)   │          │ │
│  │  └─────────────────┘ └─────────────────┘ └─────────────────┘          │ │
│  │  ┌─────────────────┐ ┌─────────────────┐                              │ │
│  │  │RecallerTypeTime │ │RecallerTypePers │                              │ │
│  │  │ (时效性召回)     │ │ (个性化召回)    │                              │ │
│  │  └─────────────────┘ └─────────────────┘                              │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                    ┌─────────────────┼─────────────────┐
                    ▼                 ▼                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                      Recaller Implementations                                │
│                        (Strategy Pattern)                                    │
│                                                                              │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐              │
│  │ faqRecallerViking│ │faqRecallerVikingDB│ │faqRecallerElastic│             │
│  │                 │  │                 │  │                 │              │
│  │ Viking Service  │  │ VikingDB Client │  │ ES Client       │              │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘              │
│                                                                              │
│  ┌─────────────────┐  ┌─────────────────┐                                   │
│  │faqRecallerHelpdesk│ │  BrokerRecaller │                                   │
│  │                 │  │                 │                                   │
│  │ Helpdesk ES     │  │ MyAISearch      │                                   │
│  └─────────────────┘  └─────────────────┘                                   │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         External Services                                    │
│                                                                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌──────────────────┐   │
│  │   Viking    │  │  VikingDB   │  │   Broker    │  │ Elasticsearch    │   │
│  │ (向量搜索)  │  │ (向量数据库)│  │(搜索引擎)   │  │ (全文搜索)       │   │
│  └─────────────┘  └─────────────┘  └─────────────┘  └──────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         Result Fusion (RRF)                                  │
│                    (services/recall/recall_handler.go)                       │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                    RRF (Reciprocal Rank Fusion)                       │ │
│  │                                                                        │ │
│  │   score(d) = Σ 1/(k + rank_i(d))                                      │ │
│  │                                                                        │ │
│  │   Steps:                                                               │ │
│  │   1. Group results by source type                                      │ │
│  │   2. Normalize scores within each group                                │ │
│  │   3. Calculate RRF score for each passage                              │ │
│  │   4. Sort by RRF score                                                 │ │
│  │   5. Deduplicate by passage ID                                         │ │
│  │   6. Truncate to topK                                                  │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 3. 设计模式详解

#### 3.1 策略模式 (Strategy Pattern)

**应用场景**: 不同召回源的具体实现

```go
// 召回器接口 (Strategy Interface)
type FaqRecaller interface {
    // 准备召回（构建请求、获取 embedding）
    PrepareRecall(ctx context.Context) error

    // 执行召回
    SetRecallResult(ctx context.Context) error

    // 获取召回结果
    GetFaqItems() []*FaqItem

    // 获取召回器类型
    GetRecallerType() RecallerType
}

// 基础召回器 (包含公共逻辑)
type baseRecaller struct {
    query          string
    tenantID       int64
    topK           int
    faqItems       []*FaqItem
    embedding      []float32
    sparseVector   map[string]float32
    recallerType   RecallerType
}

// Viking 召回器 (Concrete Strategy)
type faqRecallerViking struct {
    baseRecaller
    vikingService  *viking.Service
    vikingCluster  string
    corpus         string
}

func (r *faqRecallerViking) PrepareRecall(ctx context.Context) error {
    // 1. 获取 embedding
    embedding, err := r.getEmbedding(ctx, r.query)
    if err != nil {
        return err
    }
    r.embedding = embedding

    // 2. 构建 Viking 请求
    r.request = r.vikingService.BuildRequest(r.corpus, r.embedding)
    return nil
}

func (r *faqRecallerViking) SetRecallResult(ctx context.Context) error {
    // 调用 Viking 服务
    results, err := r.vikingService.Recall(ctx, r.request)
    if err != nil {
        return err
    }
    r.faqItems = r.convertToFaqItems(results)
    return nil
}

// VikingDB 召回器 (Concrete Strategy)
type faqRecallerVikingDB struct {
    baseRecaller
    vikingDBClient *viking.DBClient
    dbName         string
    tableName      string
    dslBuilder     *DSLBuilder
}

func (r *faqRecallerVikingDB) PrepareRecall(ctx context.Context) error {
    // 1. 获取 embedding
    if err := r.setEmbedding(ctx); err != nil {
        return err
    }

    // 2. 构建权限 DSL
    r.dslStr = r.buildPermissionDSL(ctx)

    return nil
}

func (r *faqRecallerVikingDB) SetRecallResult(ctx context.Context) error {
    // 调用 VikingDB 进行向量检索
    results, err := r.vikingDBClient.VectorSearch(ctx, &viking.DBSearchRequest{
        DBName:      r.dbName,
        TableName:   r.tableName,
        Vector:      r.embedding,
        TopK:        r.topK,
        DSLFilter:   r.dslStr,
    })
    if err != nil {
        return err
    }
    r.faqItems = r.convertToFaqItems(results)
    return nil
}

// Elasticsearch 召回器 (Concrete Strategy)
type faqRecallerElastic struct {
    baseRecaller
    esClient       *elasticsearch.Client
    indexName      string
}

func (r *faqRecallerElastic) SetRecallResult(ctx context.Context) error {
    // 构建 ES 查询
    query := r.buildESQuery()

    // 执行 ES 搜索
    results, err := r.esClient.Search(ctx, r.indexName, query)
    if err != nil {
        return err
    }
    r.faqItems = r.convertToFaqItems(results)
    return nil
}
```

**设计意图**:
- 定义统一的召回接口
- 不同召回源独立实现
- 运行时动态选择召回策略

#### 3.2 工厂模式 (Factory Pattern)

**应用场景**: 创建不同类型的召回器

```go
// 召回器工厂
type RecallerFactory struct {
    vikingService   *viking.Service
    vikingDBClient  *viking.DBClient
    esClient        *elasticsearch.Client
    helpdeskClient  *helpdesk.Client
}

// 创建 Viking 召回器
func (f *RecallerFactory) NewRecallerViking(
    ctx context.Context,
    queryContext *QueryContext,
    config *VikingRecallerConfig,
) (FaqRecaller, error) {
    return &faqRecallerViking{
        baseRecaller: baseRecaller{
            query:        queryContext.Query,
            tenantID:     queryContext.TenantID,
            topK:         config.TopK,
            recallerType: RecallerTypeCold,
        },
        vikingService: f.vikingService,
        vikingCluster: config.Cluster,
        corpus:        config.Corpus,
    }, nil
}

// 创建 VikingDB 召回器
func (f *RecallerFactory) NewRecallerVikingDB(
    ctx context.Context,
    queryContext *QueryContext,
    config *VikingDBRecallerConfig,
) (FaqRecaller, error) {
    return &faqRecallerVikingDB{
        baseRecaller: baseRecaller{
            query:        queryContext.Query,
            tenantID:     queryContext.TenantID,
            topK:         config.TopK,
            recallerType: config.RecallerType,
        },
        vikingDBClient: f.vikingDBClient,
        dbName:         config.DBName,
        tableName:      config.TableName,
    }, nil
}

// 根据类型批量创建召回器
func (f *RecallerFactory) GetRecallers(
    ctx context.Context,
    queryContext *QueryContext,
    recallerTypes []RecallerType,
    config *RecallConfig,
) ([]FaqRecaller, error) {
    var recallers []FaqRecaller

    for _, rType := range recallerTypes {
        switch rType {
        case RecallerTypeCold:
            recallers = append(recallers, f.NewRecallerViking(ctx, queryContext, config.VikingConfig))
        case RecallerTypeHot:
            recallers = append(recallers, f.NewRecallerVikingDB(ctx, queryContext, config.VikingDBHotConfig))
        case RecallerTypeCOLDPrefer:
            recallers = append(recallers, f.NewRecallerVikingDBPrefer(ctx, queryContext, config))
        case RecallerTypeTimeliness:
            recallers = append(recallers, f.NewRecallerTimeliness(ctx, queryContext, config))
        case RecallerTypePersonal:
            recallers = append(recallers, f.NewRecallerPersonal(ctx, queryContext, config))
        }
    }

    return recallers, nil
}
```

**设计意图**:
- 封装召回器创建逻辑
- 支持配置驱动的召回器选择
- 易于扩展新的召回器类型

#### 3.3 模板方法模式 (Template Method Pattern)

**应用场景**: 召回执行流程

```go
// 召回处理器 (模板方法)
type RecallHandler struct {
    recallers []FaqRecaller
    merger    *ResultMerger
}

// 执行召回 (模板方法)
func (h *RecallHandler) DoRecall(ctx context.Context) ([]*FaqItem, error) {
    // Step 1: 准备阶段 (所有召回器并发准备)
    if err := h.prepareAll(ctx); err != nil {
        return nil, err
    }

    // Step 2: 执行阶段 (并发执行召回)
    if err := h.executeAll(ctx); err != nil {
        return nil, err
    }

    // Step 3: 合并阶段 (RRF 融合)
    merged := h.mergeResults(ctx)

    // Step 4: 后处理阶段 (排序、去重、截断)
    final := h.postProcess(ctx, merged)

    return final, nil
}

// 准备阶段 (可被子类重写)
func (h *RecallHandler) prepareAll(ctx context.Context) error {
    g, ctx := errgroup.WithContext(ctx)

    for _, recaller := range h.recallers {
        recaller := recaller
        g.Go(func() error {
            return recaller.PrepareRecall(ctx)
        })
    }

    return g.Wait()
}

// 执行阶段 (可被子类重写)
func (h *RecallHandler) executeAll(ctx context.Context) error {
    g, ctx := errgroup.WithContext(ctx)

    for _, recaller := range h.recallers {
        recaller := recaller
        g.Go(func() error {
            return recaller.SetRecallResult(ctx)
        })
    }

    return g.Wait()
}

// 合并阶段 (RRF 融合)
func (h *RecallHandler) mergeResults(ctx context.Context) []*FaqItem {
    return h.merger.MergeByRRF(h.getAllResults())
}

// 后处理阶段
func (h *RecallHandler) postProcess(ctx context.Context, items []*FaqItem) []*FaqItem {
    // 1. 按分数排序
    sort.Slice(items, func(i, j int) bool {
        return items[i].Score > items[j].Score
    })

    // 2. 去重
    items = h.deduplicate(items)

    // 3. 截断
    if len(items) > h.topK {
        items = items[:h.topK]
    }

    return items
}
```

**设计意图**:
- 定义召回流程骨架
- 子类可重写特定步骤
- 保证执行顺序的一致性

#### 3.4 组合模式 (Composite Pattern)

**应用场景**: 召回组的组织

```go
// 召回组接口
type RecallGroup interface {
    GetName() string
    GetRecallers() []FaqRecaller
    GetMergeFunc() MergeFunc
    Execute(ctx context.Context) ([]*FaqItem, error)
}

// 单一召回组
type SimpleRecallGroup struct {
    name       string
    recallers  []FaqRecaller
    mergeFunc  MergeFunc
}

func (g *SimpleRecallGroup) Execute(ctx context.Context) ([]*FaqItem, error) {
    var allResults []*FaqItem
    for _, r := range g.recallers {
        items := r.GetFaqItems()
        allResults = append(allResults, items...)
    }
    return g.mergeFunc(allResults), nil
}

// 组合召回组
type CompositeRecallGroup struct {
    name       string
    groups     []RecallGroup
    mergeFunc  MergeFunc
}

func (g *CompositeRecallGroup) Execute(ctx context.Context) ([]*FaqItem, error) {
    var allResults []*FaqItem
    for _, group := range g.groups {
        items, err := group.Execute(ctx)
        if err != nil {
            continue
        }
        allResults = append(allResults, items...)
    }
    return g.mergeFunc(allResults), nil
}

// 召回组类型
const (
    RawQueryGroup              = "raw_query"
    SynonymRewriteGroup        = "synonym_rewrite"
    QueryDecompositionGroup    = "query_decomposition"
    PersonalizedRewriteGroup   = "personalized_rewrite"
    SpecifiedDocWikiGroup      = "specified_doc_wiki"
    QueryLinkRewriteGroup      = "query_link_rewrite"
    IgnoreTimeFilterGroup      = "ignore_time_filter"
)
```

**设计意图**:
- 树形结构组织召回组
- 统一处理单一和组合组
- 支持嵌套召回策略

### 4. 召回类型详解

```go
// 召回器类型枚举
type RecallerType string

const (
    // 全量索引召回 (静态/历史数据)
    RecallerTypeCold RecallerType = "cold"

    // 实时索引召回 (IVF-based HNSW)
    RecallerTypeHot RecallerType = "hot"

    // 偏好优先召回 (用户已访问/拥有的文档)
    RecallerTypeCOLDPrefer RecallerType = "cold_prefer"

    // 时效性召回 (按时间过滤最近文档)
    RecallerTypeTimeliness RecallerType = "timeliness"

    // 个性化召回 (用户关联的文档)
    RecallerTypePersonal RecallerType = "personal"
)
```

### 5. RRF (Reciprocal Rank Fusion) 融合算法

```go
// RRF 融合器
type RRFMerger struct {
    k int64 // RRF 参数，通常为 60
}

// RRF 公式: score(d) = Σ 1/(k + rank_i(d))
func (m *RRFMerger) Merge(results [][]*FaqItem) []*FaqItem {
    // 1. 为每个文档计算 RRF 分数
    scores := make(map[int64]float64)

    for _, list := range results {
        for rank, item := range list {
            // RRF 分数累加
            scores[item.ID] += 1.0 / float64(m.k + int64(rank) + 1)
        }
    }

    // 2. 按分数排序
    var merged []*FaqItem
    for id, score := range scores {
        merged = append(merged, &FaqItem{
            ID:    id,
            Score: score,
        })
    }

    sort.Slice(merged, func(i, j int) bool {
        return merged[i].Score > merged[j].Score
    })

    return merged
}

// 带权重的 RRF
func (m *RRFMerger) MergeWithWeights(results [][]*FaqItem, weights []float64) []*FaqItem {
    scores := make(map[int64]float64)

    for i, list := range results {
        weight := weights[i]
        for rank, item := range list {
            scores[item.ID] += weight / float64(m.k + int64(rank) + 1)
        }
    }

    // ... 排序和返回
}
```

### 6. 跨区域召回 (Universal Recall)

```go
// 跨区域召回服务
type UniversalRecallService struct {
    regionClients map[string]*RegionClient
    router        *MGRouter
    merger        *RRFMerger
}

// 执行跨区域召回
func (s *UniversalRecallService) Recall(ctx context.Context, req *RecallRequest) ([]*FaqItem, error) {
    // 1. 路由决策：确定需要召回的区域
    regions := s.router.Route(req.TenantID, req.Query)

    // 2. 并发向多个区域发起召回
    type regionResult struct {
        region  string
        items   []*FaqItem
        err     error
    }

    resultCh := make(chan *regionResult, len(regions))
    g, ctx := errgroup.WithContext(ctx)

    for _, region := range regions {
        region := region
        g.Go(func() error {
            client := s.regionClients[region]

            // 带超时的召回
            ctx, cancel := context.WithTimeout(ctx, 2*time.Second)
            defer cancel()

            items, err := client.Recall(ctx, req)
            resultCh <- &regionResult{region: region, items: items, err: err}
            return nil
        })
    }

    // 3. 收集结果
    go func() {
        g.Wait()
        close(resultCh)
    }()

    var allResults [][]*FaqItem
    for result := range resultCh {
        if result.err == nil && len(result.items) > 0 {
            allResults = append(allResults, result.items)
        }
    }

    // 4. RRF 融合
    return s.merger.Merge(allResults), nil
}

// 多区域路由器
type MGRouter struct {
    tenantRegionMap map[int64][]string
    defaultRegions  []string
}

func (r *MGRouter) Route(tenantID int64, query string) []string {
    if regions, ok := r.tenantRegionMap[tenantID]; ok {
        return regions
    }
    return r.defaultRegions
}
```

### 7. 召回目录结构

```
services/
├── recall/                      # 召回核心服务
│   ├── recaller.go              # 召回器接口定义
│   ├── recaller_factory.go      # 召回器工厂
│   ├── recall_handler.go        # 召回处理器 (模板方法)
│   ├── utils.go                 # 工具函数 (排序、去重、截断)
│   ├── defs.go                  # 常量定义
│   │
│   ├── faq_recall_viking.go     # Viking 召回实现
│   ├── faq_recall_vikingDB.go   # VikingDB 召回实现
│   ├── faq_recall_es.go         # Elasticsearch 召回实现
│   └── faq_recall_helpdesk_es.go # Helpdesk ES 召回实现
│
├── universal_recall/            # 跨区域召回
│   ├── universal_recall.go      # 跨区域召回服务
│   ├── mg.go                    # 多区域路由
│   └── utils.go                 # 工具函数
│
├── clients/                     # 外部服务客户端
│   ├── viking/                  # Viking 客户端
│   │   ├── db_recall.go         # VikingDB 召回
│   │   ├── simple_recall.go     # 简单召回
│   │   ├── dsl_helper.go        # DSL 构建
│   │   └── writer.go            # 写入器
│   │
│   ├── broker/                  # Broker 客户端
│   │   └── broker.go            # 搜索引擎客户端
│   │
│   └── helpdesk_es/             # Helpdesk ES 客户端
│       └── helpdesk_es_recall.go
│
└── ragpipeline/                 # Pipeline 任务
    ├── recall_passage_task.go   # 召回任务
    ├── generic_retrieve.go      # 通用检索
    ├── generic_search.go        # 通用搜索
    ├── pro_search.go            # ProSearch 多跳搜索
    └── pro_search_v2.go         # ProSearch V2
```

---

## 第三部分：架构模式总结

### 1. 设计模式应用对照表

| 模式 | 索引系统 | 召回系统 |
|------|----------|----------|
| **策略模式** | IndexerStrategy - 不同内容索引策略 | FaqRecaller - 不同召回源实现 |
| **工厂模式** | TaskFactory - 创建索引任务 | RecallerFactory - 创建召回器 |
| **建造者模式** | VikingWriteRequestBuilder | RecallRequestBuilder |
| **模板方法** | IndexPipeline.Execute() | RecallHandler.DoRecall() |
| **管道模式** | Extraction→Chunking→Embedding→Writing | Prepare→Execute→Merge→PostProcess |
| **组合模式** | TaskGroup | RecallGroup |
| **观察者模式** | IndexEventListener | RecallEventListener |
| **外观模式** | IndexerFacade | RecallOrchestrator |
| **适配器模式** | VikingAdapter, BrokerAdapter | VikingRecaller, ESRecaller |

### 2. 架构原则

#### 2.1 单一职责原则 (SRP)
- 每个 Indexer 只负责一种内容类型
- 每个 Recaller 只负责一个召回源

#### 2.2 开闭原则 (OCP)
- 新增内容类型：添加新的 IndexerStrategy
- 新增召回源：实现新的 FaqRecaller

#### 2.3 依赖倒置原则 (DIP)
- 高层模块依赖抽象接口 (FaqRecaller, IndexerStrategy)
- 具体实现注入到高层模块

#### 2.4 接口隔离原则 (ISP)
- 细粒度接口设计
- 客户端只依赖需要的接口

### 3. 扩展指南

#### 3.1 添加新的内容索引器

```go
// 1. 实现索引策略接口
type NewContentIndexerStrategy struct {}

func (s *NewContentIndexerStrategy) Supports(containerType string) bool {
    return containerType == "new_content"
}

func (s *NewContentIndexerStrategy) BuildTasks(ctx context.Context, container *Container, opType OperationType) ([]Task, error) {
    // 构建索引任务
}

// 2. 注册到策略上下文
indexerContext.Register("new_content", &NewContentIndexerStrategy{})
```

#### 3.2 添加新的召回源

```go
// 1. 实现召回器接口
type faqRecallerNewSource struct {
    baseRecaller
    // 特定字段
}

func (r *faqRecallerNewSource) PrepareRecall(ctx context.Context) error {
    // 准备逻辑
}

func (r *faqRecallerNewSource) SetRecallResult(ctx context.Context) error {
    // 召回逻辑
}

// 2. 在工厂中添加创建方法
func (f *RecallerFactory) NewRecallerNewSource(...) FaqRecaller {
    return &faqRecallerNewSource{...}
}
```

---

## 附录

### A. 关键文件索引

#### 索引系统

| 文件 | 职责 |
|------|------|
| `services/docsindexer/` | 文档索引实现 |
| `services/wikiindexer/` | Wiki 索引实现 |
| `services/mailindexer/` | 邮件索引实现 |
| `services/clients/viking/writer.go` | Viking 写入器 |

#### 召回系统

| 文件 | 职责 |
|------|------|
| `services/recall/recaller.go` | 召回器接口 |
| `services/recall/recaller_factory.go` | 召回器工厂 |
| `services/recall/recall_handler.go` | 召回处理器 |
| `services/recall/utils.go` | RRF 融合工具 |
| `services/universal_recall/universal_recall.go` | 跨区域召回 |
| `services/ragpipeline/recall_passage_task.go` | 召回 Pipeline 任务 |

### B. 配置示例

```yaml
# 召回配置
recall:
  top_k: 50
  timeout: 2s

  recaller_types:
    - cold
    - hot
    - timeliness

  weights:
    cold: 1.0
    hot: 0.8
    timeliness: 0.6

  rrf:
    k: 60

# 索引配置
indexer:
  batch_size: 100
  embedding:
    model: "bge-large-zh"
    dimension: 1024

  chunking:
    strategy: "semantic"
    max_chunk_size: 512
    overlap: 50
```

---

*文档版本: 1.0*
*更新时间: 2025-03-21*
