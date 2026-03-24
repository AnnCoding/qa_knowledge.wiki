# QA 服务与 LangChain 技术对比及面试指南

> 本文从资深 AI 应用开发面试官视角，深入对比分析并设计面试考察点

---

## 第一部分：技术对比分析

### 1.1 总体定位对比

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        定位对比                                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   LangChain (Python)                        本代码仓库 (Go)                │
│   ─────────────────────                     ─────────────────────           │
│                                                                             │
│   ┌─────────────────────┐                 ┌─────────────────────┐          │
│   │  通用 LLM 应用框架   │                 │  企业级 RAG 服务     │          │
│   └─────────────────────┘                 └─────────────────────┘          │
│            │                                       │                       │
│            ▼                                       ▼                       │
│   ┌─────────────────────┐                 ┌─────────────────────┐          │
│   │ • 快速原型开发       │                 │ • 高并发生产环境     │          │
│   │ • 研究/实验         │                 │ • 企业级可靠性       │          │
│   │ • 教育/学习         │                 │ • 深度定制化         │          │
│   │ • 多场景通用        │                 │ • 内部基础设施集成   │          │
│   └─────────────────────┘                 └─────────────────────┘          │
│                                                                             │
│   目标用户:                                目标用户:                       │
│   • 独立开发者                             • 企业开发团队                   │
│   • 研究人员                               • 平台工程师                     │
│   • 初创公司                               • 大规模应用场景                  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 1.2 核心概念映射表

| LangChain 概念 | 本代码仓库实现 | 文件路径 | 说明 |
|---------------|---------------|----------|------|
| **Chain** | Pipeline/Task | `services/ragpipeline/rag_task.go` | 任务组合与执行 |
| SequentialChain | SequentialTask | `services/ragpipeline/sequential_task.go` | 顺序执行 |
| RunnableParallel | ConcurrentTask | `services/ragpipeline/concurrent_task.go` | 并发执行 |
| RunnableBranch | ConditionalTask | `services/ragpipeline/conditional_task.go` | 条件分支 |
| **Agent** | LLPPAgent + Engine | `services/agentic/agent.go`, `engine.go` | 自主规划执行 |
| AgentExecutor | Engine.Run() | `services/agentic/engine.go` | Agent 执行器 |
| create_react_agent | LLPPAgent | `services/agentic/agent.go` | ReAct 风格 Agent |
| AgentAction | FunctionCallResult | `services/agentic/types.go` | 工具调用动作 |
| **Tool** | Tool Interface | `services/agentic/tool.go` | 工具抽象 |
| @tool decorator | Tool struct | `services/tools/*.go` | 工具定义 |
| StructuredTool | Typed Tool | `services/tools/mcp_tool.go` | 结构化工具 |
| ToolExecutor | tool.Run() | `services/agentic/tool.go` | 工具执行 |
| **Memory** | Memory Interface | `services/agentic/memory.go` | 对话历史 |
| ConversationBuffer | AgenticV0Memory | `services/ragpipeline/agentic_v0_memory.go` | 简单缓冲 |
| VectorStoreMemory | MyAIMemory | `services/ragpipeline/agentic_v0_memory.go` | 向量存储 |
| **Retriever** | Recaller | `services/recall/` | 检索器 |
| VectorStoreRetriever | faqRecallerViking | `services/recall/faq_recall_viking.go` | 向量检索 |
| ContextualCompression | FilterPassageTask | `services/ragpipeline/filter_passage_task.go` | 上下文压缩 |
| MultiQueryRetriever | MultiGroupRecall | `services/ragpipeline/recall_passage_task.go` | 多路召回 |
| **Embeddings** | Embedder | `services/clients/embedder/` | 嵌入模型 |
| **LLM** | LLPP Client | `services/clients/llppreader/` | 大语言模型 |
| **VectorStore** | VikingDB | `services/clients/viking/` | 向量数据库 |
| **Callbacks** | Sender/Forwarder | `services/agentic/sender.go` | 回调/流式 |
| **OutputParser** | 内置解析 | `services/agentic/agent.go` | 输出解析 |

### 1.3 架构设计对比

#### 1.3.1 Chain vs Pipeline

```python
# LangChain (Python) - LCEL 语法
from langchain_core.runnables import RunnablePassthrough, RunnableParallel

chain = (
    {"context": retriever, "question": RunnablePassthrough()}
    | RunnableParallel({
        "context": lambda x: format_docs(x["context"]),
        "question": lambda x: x["question"]
    })
    | prompt
    | llm
    | output_parser
)

result = chain.invoke("What is the capital of France?")
```

```go
// 本代码仓库 (Go) - Pipeline 组合
func NewRAGAnswerPipeline(ctx context.Context, ragCtx *RAGContext) *Pipeline {
    pipeline := NewPipeline()

    // Stage 1: Preprocessing (Sequential)
    pipeline.AddTask(NewSequentialTask(
        NewRAGAnswerRequestTask(),
        NewLanguageDetectTask(),
        NewRejectQueryTask(),
    ))

    // Stage 2: Query Understanding (Concurrent)
    pipeline.AddTask(NewConcurrentTask(
        NewQueryIntentClassificationTask(),
        NewHistoryRewriteTask(),
        NewSynonymExpansionTask(),
    ))

    // Stage 3: Conditional Routing
    pipeline.AddTask(NewConditionalTask(
        ragCtx.IsLLMOnly,
        NewOnlyLLMAnswerTask(),  // true branch
        NewFullRAGPipeline(),    // false branch
    ))

    return pipeline
}

result := pipeline.Run(ctx, ragCtx)
```

**设计差异**:

| 方面 | LangChain | 本代码仓库 |
|------|-----------|------------|
| 语法风格 | 声明式 (LCEL) | 命令式 (Go) |
| 类型安全 | 动态类型 | 静态类型 |
| 错误处理 | 异常机制 | 显式 error 返回 |
| 并发模型 | asyncio | goroutine + errgroup |
| 流式支持 | 回调/async generator | channel + Frontier 推送 |

#### 1.3.2 Agent vs LLPPAgent

```python
# LangChain (Python) - ReAct Agent
from langchain.agents import create_react_agent, AgentExecutor
from langchain.prompts import PromptTemplate

prompt = PromptTemplate.from_template("""
You are a helpful assistant.

Tools available:
{tool_names}

Use the following format:
Thought: ...
Action: ...
Action Input: ...
Observation: ...
... (repeat)
Thought: I know the final answer
Final Answer: ...

Begin!

Question: {input}
Thought: {agent_scratchpad}
""")

agent = create_react_agent(llm, tools, prompt)
agent_executor = AgentExecutor(
    agent=agent,
    tools=tools,
    max_iterations=10,
    handle_parsing_errors=True,
)

result = agent_executor.invoke({"input": query})
```

```go
// 本代码仓库 (Go) - LLPPAgent
type LLPPAgent struct {
    StreamInferOption         *StreamInferOption
    MaxAutoPlanSteps          int
    MaxAutoPlanInputTokens    int
    EnableReasoningFormatting bool
    ToolChoiceNames           []string
    ToolChoiceHandlers        []ToolChoiceHandler
}

func (a *LLPPAgent) Plan(ctx context.Context, messages []*llpp.Message, state *State) (*FunctionCallResult, error) {
    // 1. 构建 Prompt (包含工具描述和历史)
    prompt := a.buildPrompt(messages, state)

    // 2. 调用 LLM 流式推理
    stream, err := a.StreamInfer(ctx, prompt)
    if err != nil {
        return nil, err
    }

    // 3. 解析 LLM 输出
    result := a.parseOutput(stream)

    return result, nil
}

// Engine 执行循环
func (e *Engine) Run(ctx context.Context, messages []*llpp.Message) (*State, error) {
    state := NewState()

    for !state.Fin {
        // Plan
        result, err := e.agent.Plan(ctx, messages, state)
        if err != nil {
            return nil, err
        }

        // Execute
        if result.IsToolCall {
            tool := e.tools[result.ToolName]
            output, err := tool.Run(ctx, result.Input, state)
            if err != nil {
                return nil, err
            }
            messages = append(messages, output.ToMessage())
        } else {
            state.Answer = result.Content
            state.Fin = true
        }
    }

    return state, nil
}
```

**设计差异**:

| 方面 | LangChain Agent | LLPPAgent + Engine |
|------|-----------------|-------------------|
| Prompt 模板 | 显式 ReAct 格式 | 可配置 (支持多种格式) |
| 工具调用 | 字符串解析 | 结构化 Function Call |
| 流式输出 | 回调机制 | Channel + 推送服务 |
| 状态管理 | AgentExecutor 内部 | 显式 State 对象 |
| 终止条件 | max_iterations | state.Fin + Token 限制 |
| 错误恢复 | handle_parsing_errors | 重试 + Fallback |

#### 1.3.3 Tool 对比

```python
# LangChain (Python) - Tool 定义
from langchain.tools import tool
from pydantic import BaseModel, Field

class SearchInput(BaseModel):
    query: str = Field(description="search query")
    top_k: int = Field(default=10, description="number of results")

@tool("search", args_schema=SearchInput)
def search_tool(query: str, top_k: int = 10) -> str:
    """Search for information in the knowledge base."""
    results = search_engine.query(query, top_k)
    return format_results(results)

# 使用
tools = [search_tool]
agent_executor = AgentExecutor(agent=agent, tools=tools)
```

```go
// 本代码仓库 (Go) - Tool 定义
type ToolInput struct {
    ToolCallID   string
    ToolName     string
    FunctionName string
    Arguments    map[string]interface{}
}

type ToolOutput struct {
    ToolCallID string
    Content    interface{}
    IsError    bool
}

type Tool interface {
    Run(ctx *AgtContext, input *ToolInput, state *State) (*ToolOutput, error)
    GetName() string
}

// SearchTool 实现
type SearchTool struct {
    recaller   *recall.Recaller
    formatter  Formatter
}

func (t *SearchTool) Run(ctx *AgtContext, input *ToolInput, state *State) (*ToolOutput, error) {
    // 1. 解析参数
    query, ok := input.Arguments["query"].(string)
    if !ok {
        return nil, errors.New("query is required")
    }

    topK := 10
    if v, ok := input.Arguments["top_k"].(float64); ok {
        topK = int(v)
    }

    // 2. 执行搜索
    passages, err := t.recaller.Recall(ctx, query, topK)
    if err != nil {
        return &ToolOutput{
            ToolCallID: input.ToolCallID,
            Content:    err.Error(),
            IsError:    true,
        }, nil
    }

    // 3. 格式化输出
    formatted := t.formatter.FormatPassages(passages)

    // 4. 推送结果到前端
    ctx.Sender.SendPassages(passages)

    return &ToolOutput{
        ToolCallID: input.ToolCallID,
        Content:    formatted,
    }, nil
}

func (t *SearchTool) GetName() string {
    return "search"
}

// 注册工具
tools := map[string]Tool{
    "search":      &SearchTool{...},
    "mcp":         &MCPTool{...},
    "doc_reader":  &DocReaderTool{...},
}
```

**设计差异**:

| 方面 | LangChain Tool | 本代码仓库 Tool |
|------|----------------|-----------------|
| 定义方式 | 装饰器 + 函数 | 接口 + 结构体 |
| 参数验证 | Pydantic | 手动类型断言 |
| 返回类型 | 字符串 | 结构化 ToolOutput |
| 上下文传递 | 隐式 | 显式 AgtContext |
| 副作用 | 不支持 | 支持 Sender 推送 |
| 错误处理 | 异常 | IsError 标志 |

### 1.4 技术栈对比

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        技术栈对比                                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   组件                  LangChain                    本代码仓库             │
│   ─────────────────────────────────────────────────────────────────────────│
│                                                                             │
│   编程语言              Python 3.8+                  Go 1.20+              │
│   类型系统              动态类型 + Pydantic          静态类型               │
│   并发模型              asyncio                      goroutine              │
│   RPC 框架              无 (HTTP/WebSocket)          Kitex                  │
│                                                                             │
│   LLM 提供商            OpenAI, Anthropic, etc.      LLPP (字节内部)        │
│   向量数据库            Pinecone, Weaviate, etc.     VikingDB (字节内部)    │
│   搜索引擎              无内置                       Broker (MyAISearch)    │
│   缓存                  无内置                       Redis/Abase            │
│   消息队列              无内置                       RocketMQ               │
│                                                                             │
│   配置管理              环境变量                     TCC + Settings         │
│   特性开关              无内置                       Feature Gate           │
│   A/B 测试              无内置                       内置支持               │
│   监控                  LangSmith                    内置 Metrics           │
│                                                                             │
│   流式输出              async generator              Channel + Frontier     │
│   权限控制              无内置                       Permission DSL         │
│   多区域部署            无内置                       Universal Recall       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 1.5 性能对比

| 指标 | LangChain (Python) | 本代码仓库 (Go) |
|------|-------------------|-----------------|
| 启动时间 | 秒级 | 毫秒级 |
| 内存占用 | 较高 (GC 开销) | 较低 |
| 并发处理 | 受 GIL 限制 | 原生并发 |
| 延迟 | 中等 | 低 |
| 吞吐量 | 中等 | 高 |
| 适合场景 | 开发效率优先 | 性能优先 |

---

## 第二部分：面试问题与参考回答

### 2.1 基础概念理解

#### Q1: 请解释 RAG (Retrieval-Augmented Generation) 的核心原理，以及为什么需要它？

**考察点**: 基础理解、问题分析能力

**期待回答**:

```
RAG 核心原理:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  传统 LLM 问题:                                                 │
│  1. 知识截止: 训练数据有截止日期，无法获取最新信息              │
│  2. 幻觉问题: 可能生成看似合理但实际错误的内容                  │
│  3. 领域知识: 对特定领域/企业内部知识缺乏了解                   │
│  4. 可解释性: 无法追溯答案来源                                  │
│                                                                 │
│  RAG 解决方案:                                                  │
│  Query → Embedding → Vector Search → Top-K Passages            │
│       → Context + Query → LLM → Answer (with citations)        │
│                                                                 │
│  核心组件:                                                      │
│  1. Indexer: 将文档分块、向量化、存储到向量数据库               │
│  2. Retriever: 根据查询向量检索相关段落                         │
│  3. Reranker: 对检索结果进行重排序，提高相关性                  │
│  4. Generator: LLM 基于检索上下文生成答案                       │
│                                                                 │
│  优势:                                                          │
│  • 实时性: 可检索最新信息                                       │
│  • 准确性: 基于实际文档生成，减少幻觉                           │
│  • 可追溯: 答案有明确的引用来源                                  │
│  • 可控性: 通过更新知识库控制 LLM 的知识范围                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

实际项目中的应用:
在飞书问答系统中，我们实现了多路召回 (Cold/Hot/Timeliness/Personal) +
RRF 融合的检索策略，结合 ProSearch 的多跳搜索，能够处理复杂的企业知识问答。
```

**评分标准**:
- 优秀: 解释原理、问题、解决方案、实际应用
- 良好: 解释原理和基本组件
- 一般: 只解释基本流程
- 较差: 概念模糊

---

#### Q2: 请比较 LangChain 的 Chain 和本代码仓库的 Pipeline 设计，各有什么优劣？

**考察点**: 架构设计、技术选型能力

**期待回答**:

```
LangChain Chain (LCEL):
┌─────────────────────────────────────────────────────────────────┐
│ 优势:                                                           │
│ • 声明式语法，代码简洁                                          │
│ • 强大的组合能力 (| 操作符)                                     │
│ • 内置流式支持                                                  │
│ • 丰富的生态集成                                                │
│                                                                 │
│ 劣势:                                                           │
│ • Python GIL 限制并发                                           │
│ • 动态类型，运行时错误多                                        │
│ • 性能开销较大                                                  │
│ • 生产环境可靠性需额外工程                                      │
└─────────────────────────────────────────────────────────────────┘

本代码仓库 Pipeline:
┌─────────────────────────────────────────────────────────────────┐
│ 优势:                                                           │
│ • 静态类型，编译时错误检查                                      │
│ • 原生并发 (goroutine)，高性能                                  │
│ • 显式错误处理，可靠性高                                        │
│ • 深度集成企业基础设施                                          │
│                                                                 │
│ 劣势:                                                           │
│ • 代码量较大，开发效率较低                                      │
│ • 学习曲线陡峭                                                  │
│ • 通用性不如 LangChain                                          │
│ • 调试相对困难                                                  │
└─────────────────────────────────────────────────────────────────┘

选择建议:
• 原型/研究/教育 → LangChain
• 企业级生产服务 → 自研 Pipeline
• 快速迭代 → LangChain
• 高性能要求 → 自研
• 多语言支持 → LangChain
• 深度定制 → 自研
```

**评分标准**:
- 优秀: 全面对比、结合场景给出选型建议
- 良好: 列出主要优劣
- 一般: 只描述差异
- 较差: 无法区分

---

### 2.2 Agent 架构深度理解

#### Q3: 请详细描述 Agent 的 Plan-Act-Observe 循环，以及如何处理循环卡死问题？

**考察点**: Agent 原理、工程实践

**期待回答**:

```
Plan-Act-Observe 循环:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│   ┌─────────┐     ┌─────────┐     ┌───────────┐               │
│   │  Plan   │────▶│   Act   │────▶│  Observe  │               │
│   │(LLM推理)│     │(工具调用)│     │ (观察结果) │               │
│   └─────────┘     └─────────┘     └───────────┘               │
│        ▲                                 │                      │
│        └─────────────────────────────────┘                      │
│                    (循环直到完成)                                │
│                                                                 │
│   1. Plan: LLM 分析当前状态，决定下一步行动                     │
│      - 继续调用工具                                              │
│      - 生成最终答案                                              │
│                                                                 │
│   2. Act: 执行工具调用                                          │
│      - 参数解析和验证                                            │
│      - 调用外部服务                                              │
│      - 获取执行结果                                              │
│                                                                 │
│   3. Observe: 将结果反馈给 LLM                                  │
│      - 更新消息历史                                              │
│      - 检查终止条件                                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

循环卡死问题及解决方案:

1. 最大迭代次数限制
   MaxAutoPlanSteps: 10  // 超过 10 次迭代强制停止

2. Token 限制
   MaxAutoPlanInputTokens: 32000  // 输入超过限制停止

3. "Important Up" 提示
   当接近限制时，注入特殊提示让 LLM 尽快给出答案

4. 工具调用失败处理
   - 重试机制 (最多 3 次)
   - Fallback 到简单搜索
   - 返回错误让 LLM 决定下一步

5. 超时控制
   GlobalTimeout: 30s  // 整体超时

代码示例:
```go
func (e *Engine) Run(ctx context.Context, messages []*llpp.Message) (*State, error) {
    state := NewState()

    for !state.Fin {
        // 检查终止条件
        if state.Iteration >= e.maxSteps {
            state.Answer = "抱歉，我需要更多的思考时间，请稍后再试。"
            break
        }

        if state.TotalTokens >= e.maxTokens {
            state.Answer = "抱歉，处理的内容过长，请简化您的问题。"
            break
        }

        // Plan
        result, err := e.agent.Plan(ctx, messages, state)
        if err != nil {
            return nil, err
        }

        // 检查是否完成
        if !result.IsToolCall {
            state.Answer = result.Content
            state.Fin = true
            break
        }

        // Act
        tool := e.tools[result.ToolName]
        output, err := tool.Run(ctx, result.Input, state)
        if err != nil {
            // 错误处理：让 LLM 知道工具调用失败
            output = &ToolOutput{
                Content: fmt.Sprintf("工具调用失败: %v", err),
                IsError: true,
            }
        }

        // Observe
        messages = append(messages, output.ToMessage())
        state.Iteration++
    }

    return state, nil
}
```
```

**评分标准**:
- 优秀: 完整描述循环、多种卡死处理方案、代码示例
- 良好: 描述循环和基本卡死处理
- 一般: 只描述循环
- 较差: 概念不清

---

#### Q4: 如何设计一个支持流式输出的 Agent 系统？请结合本代码仓库的实现说明。

**考察点**: 流式处理、系统设计

**期待回答**:

```
流式输出设计:

1. 为什么要流式输出?
   • 用户体验: 减少 perceived latency
   • 长答案: 避免用户等待过久
   • 调试: 实时看到 Agent 思考过程

2. 本代码仓库的流式架构:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│   LLM (LLPP)                                                    │
│       │                                                         │
│       │ StreamToken                                             │
│       ▼                                                         │
│   ┌─────────────────┐                                          │
│   │  AgentStreamCh  │ (buffered channel, size=100)            │
│   └─────────────────┘                                          │
│       │                                                         │
│       │ StreamEvent                                             │
│       ▼                                                         │
│   ┌─────────────────┐     ┌─────────────────┐                  │
│   │ StreamForwarder │────▶│    Frontier     │ (实时推送服务)   │
│   └─────────────────┘     └─────────────────┘                  │
│                                   │                              │
│                                   │ WebSocket                    │
│                                   ▼                              │
│                              ┌─────────┐                        │
│                              │  前端   │                        │
│                              └─────────┘                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

3. 核心组件:

a) StreamEvent 定义:
```go
type StreamEventType int

const (
    StreamEventType_Reasoning      // 思考过程
    StreamEventType_ToolCall       // 工具调用开始
    StreamEventType_ToolResult     // 工具调用结果
    StreamEventType_AnswerChunk    // 答案片段
    StreamEventType_Complete       // 完成
    StreamEventType_Error          // 错误
)

type StreamEvent struct {
    Type      StreamEventType
    Content   string
    Metadata  map[string]interface{}
}
```

b) Sender 接口:
```go
type Sender interface {
    SendReasoning(text string)           // 推送思考过程
    SendToolCall(name, id, args string)  // 推送工具调用
    SendToolResult(id, result string)    // 推送工具结果
    SendAnswerChunk(text string)         // 推送答案片段
    SendComplete()                       // 推送完成
    SendError(err error)                 // 推送错误
}
```

c) Forwarder 实现:
```go
type AgentStreamForwarder struct {
    streamCh    chan *agentic.StreamPackage
    streamPusher *streampusher.StreamPusher
}

func (f *AgentStreamForwarder) Forward(ctx context.Context) {
    for {
        select {
        case pkg := <-f.streamCh:
            // 推送到 Frontier
            f.streamPusher.PushStreamEvent(ctx, pkg)
        case <-ctx.Done():
            return
        }
    }
}
```

4. 两种流式模式:

a) Unary RPC + Frontier:
   - RAGAnswer (Unary) 通过 Frontier 推送
   - 前端通过 WebSocket 连接 Frontier 接收
   - 适合需要强一致性的场景

b) Streaming RPC:
   - StreamRAGAnswer 直接返回 Channel
   - gRPC/Kitex Streaming
   - 适合需要直接流式访问的场景

5. 前端处理:
```javascript
// WebSocket 连接
ws.onmessage = (event) => {
    const data = JSON.parse(event.data);

    switch (data.type) {
        case 'reasoning':
            showThinking(data.content);
            break;
        case 'tool_call':
            showToolCall(data.name, data.args);
            break;
        case 'answer_chunk':
            appendAnswer(data.content);
            break;
        case 'complete':
            finishAnswer();
            break;
    }
};
```
```

**评分标准**:
- 优秀: 完整架构、多种模式、前后端实现
- 良好: 核心架构和实现
- 一般: 基本流式概念
- 较差: 不理解流式

---

### 2.3 召回与索引

#### Q5: 请解释多路召回 (Multi-path Recall) 的设计，以及 RRF 融合算法的原理？

**考察点**: 检索系统设计、算法理解

**期待回答**:

```
多路召回设计:

1. 为什么需要多路召回?
   • 单一召回源覆盖不全
   • 不同召回源有不同优势
   • 提高召回率和精确率

2. 本代码仓库的召回类型:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│   │     Cold     │  │     Hot      │  │   Timeliness │         │
│   │  (全量索引)  │  │  (实时索引)  │  │  (时效性)    │         │
│   └──────────────┘  └──────────────┘  └──────────────┘         │
│          │                 │                  │                  │
│          ▼                 ▼                  ▼                  │
│   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│   │   Personal   │  │    Prefer    │  │    Web       │         │
│   │  (个性化)    │  │  (偏好优先)  │  │  (联网搜索)  │         │
│   └──────────────┘  └──────────────┘  └──────────────┘         │
│          │                 │                  │                  │
│          └─────────────────┼──────────────────┘                  │
│                            ▼                                      │
│                   ┌──────────────┐                              │
│                   │  RRF Fusion  │                              │
│                   └──────────────┘                              │
│                            │                                      │
│                            ▼                                      │
│                   ┌──────────────┐                              │
│                   │ Final Result │                              │
│                   └──────────────┘                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

3. 各召回类型说明:
   • Cold: 全量索引，覆盖最全，适合历史数据
   • Hot: 实时索引 (IVF-HNSW)，适合最新数据
   • Timeliness: 按时间过滤，优先最近文档
   • Personal: 用户关联文档，个性化召回
   • Prefer: 用户已访问/拥有文档优先
   • Web: 联网搜索，补充外部知识

4. RRF (Reciprocal Rank Fusion) 算法:

公式: score(d) = Σ [1 / (k + rank_i(d))]

其中:
• d: 文档
• k: 平滑参数 (通常为 60)
• rank_i(d): 文档 d 在第 i 个召回源的排名

示例:
┌─────────────────────────────────────────────────────────────────┐
│ 召回源 A 排名:     [Doc1, Doc2, Doc3, Doc4, Doc5]              │
│ 召回源 B 排名:     [Doc3, Doc1, Doc5, Doc2, Doc6]              │
│ 召回源 C 排名:     [Doc1, Doc5, Doc2, Doc3, Doc7]              │
│                                                                 │
│ Doc1 的 RRF 分数:                                               │
│ = 1/(60+1) + 1/(60+2) + 1/(60+1)                               │
│ = 0.0164 + 0.0161 + 0.0164                                     │
│ = 0.0489                                                        │
│                                                                 │
│ Doc2 的 RRF 分数:                                               │
│ = 1/(60+2) + 1/(60+4) + 1/(60+3)                               │
│ = 0.0161 + 0.0156 + 0.0159                                     │
│ = 0.0476                                                        │
│                                                                 │
│ 最终排序: [Doc1, Doc2, Doc3, ...]                              │
└─────────────────────────────────────────────────────────────────┘

5. RRF 的优势:
   • 不需要分数归一化 (不同源分数范围不同)
   • 对异常值不敏感
   • 计算简单高效
   • 效果稳定

6. 带权重的 RRF:
```go
func RRFWithWeights(results [][]*Passage, weights []float64, k int) []*Passage {
    scores := make(map[int64]float64)

    for i, passages := range results {
        w := weights[i]
        for rank, p := range passages {
            scores[p.ID] += w / float64(k + rank + 1)
        }
    }

    // 按分数排序
    var merged []*Passage
    for id, score := range scores {
        merged = append(merged, &Passage{ID: id, Score: score})
    }
    sort.Slice(merged, func(i, j int) bool {
        return merged[i].Score > merged[j].Score
    })

    return merged
}
```

7. 实际应用中的调优:
   • 根据业务场景调整各路权重
   • A/B 测试验证效果
   • 监控各路召回的贡献度
```

**评分标准**:
- 优秀: 多路设计、RRF 原理、权重调优、代码实现
- 良好: 多路设计和 RRF 原理
- 一般: 基本概念
- 较差: 不理解

---

#### Q6: 请说明索引系统中的分块 (Chunking) 策略，以及不同策略的适用场景？

**考察点**: 索引设计、工程实践

**期待回答**:

```
分块策略对比:

1. 语义分块 (Semantic Chunking)
┌─────────────────────────────────────────────────────────────────┐
│ 原理: 按 PDF 章节、Markdown 标题、段落等语义边界分割           │
│                                                                 │
│ 示例:                                                           │
│ # Chapter 1          → Chunk 1                                 │
│ Content of chapter 1                                           │
│ ## Section 1.1       → Chunk 2                                 │
│ Content of section 1.1                                         │
│ # Chapter 2          → Chunk 3                                 │
│ Content of chapter 2                                           │
│                                                                 │
│ 优点:                                                           │
│ • 保持语义完整性                                                │
│ • 检索质量高                                                    │
│ • 上下文连贯                                                    │
│                                                                 │
│ 缺点:                                                           │
│ • 块大小不均匀                                                  │
│ • 可能过长或过短                                                │
│ • 实现复杂                                                      │
│                                                                 │
│ 适用: 文档、Wiki、长文本                                        │
└─────────────────────────────────────────────────────────────────┘

2. 滑动窗口 (Sliding Window)
┌─────────────────────────────────────────────────────────────────┐
│ 原理: 固定窗口大小 + 重叠                                       │
│                                                                 │
│ 示例 (window=10, overlap=3):                                   │
│ [1 2 3 4 5 6 7 8 9 10]                                         │
│          [8 9 10 11 12 13 14 15 16 17]                         │
│                   [15 16 17 18 19 20 21 22 23 24]              │
│                                                                 │
│ 优点:                                                           │
│ • 块大小均匀                                                    │
│ • 实现简单                                                      │
│ • 控制精确                                                      │
│                                                                 │
│ 缺点:                                                           │
│ • 可能切断语义边界                                              │
│ • 检索质量较低                                                  │
│ • 存储冗余                                                      │
│                                                                 │
│ 适用: 日志、短消息、结构化文本                                  │
└─────────────────────────────────────────────────────────────────┘

3. Small-to-Big (S2B)
┌─────────────────────────────────────────────────────────────────┐
│ 原理: 索引小块，检索时返回扩展上下文                            │
│                                                                 │
│ 索引时:                                                         │
│ Doc → [Sentence1] [Sentence2] [Sentence3] ...                  │
│                                                                 │
│ 检索时:                                                         │
│ Query → 匹配 Sentence2 → 返回 [Sentence1, Sentence2, Sentence3]│
│                                                                 │
│ 优点:                                                           │
│ • 精确匹配                                                      │
│ • 上下文丰富                                                    │
│ • 兼顾精确性和完整性                                            │
│                                                                 │
│ 缺点:                                                           │
│ • 实现复杂                                                      │
│ • 索引存储大                                                    │
│ • 需要维护映射关系                                              │
│                                                                 │
│ 适用: 精确问答、法律文档、技术规范                              │
└─────────────────────────────────────────────────────────────────┘

4. 本代码仓库的实现:

```go
type ChunkingConfig struct {
    Strategy           ChunkingStrategy
    MaxChunkSize       int  // 最大分块大小 (tokens)
    MinChunkSize       int  // 最小分块大小
    OverlapSize        int  // 重叠大小
    PreserveCodeBlocks bool // 保留代码块完整性
    PreserveTables     bool // 保留表格完整性
}

func (c *Chunker) Chunk(content string) []*Chunk {
    switch c.config.Strategy {
    case ChunkingStrategySemantic:
        return c.semanticChunk(content)
    case ChunkingStrategySlidingWindow:
        return c.slidingWindowChunk(content)
    case ChunkingStrategySmallToBig:
        return c.smallToBigChunk(content)
    }
}

// 语义分块实现
func (c *Chunker) semanticChunk(content string) []*Chunk {
    var chunks []*Chunk

    // 1. 解析文档结构
    sections := c.parseSections(content)

    // 2. 按章节分块
    for _, section := range sections {
        if len(section.Content) <= c.config.MaxChunkSize {
            chunks = append(chunks, &Chunk{
                Content:      section.Content,
                Title:        section.Title,
                Level:        section.Level,
            })
        } else {
            // 超长章节，进一步分割
            subChunks := c.splitLongSection(section)
            chunks = append(chunks, subChunks...)
        }
    }

    return chunks
}
```

5. 调优建议:
   • 监控检索质量和答案质量
   • A/B 测试不同策略
   • 根据内容类型选择策略
   • 考虑 Embedding 模型的限制
```

**评分标准**:
- 优秀: 多种策略对比、优缺点、实现代码、调优建议
- 良好: 主要策略和优缺点
- 一般: 基本概念
- 较差: 不理解

---

### 2.4 系统设计

#### Q7: 如果让你设计一个支持百万级 QPS 的 RAG 系统，你会如何考虑架构？

**考察点**: 系统设计、性能优化

**期待回答**:

```
百万级 QPS RAG 系统架构:

┌─────────────────────────────────────────────────────────────────────────────┐
│                              架构分层                                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Layer 1: 接入层 (10M+ QPS)                                                 │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  [LB] → [API Gateway] → [Rate Limiter] → [Auth] → [Router]         │   │
│  │                                                                     │   │
│  │  • 全局限流 (Token Bucket)                                          │   │
│  │  • 租户隔离 (Per-tenant QPS)                                        │   │
│  │  • 请求路由 (Region/Type)                                           │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  Layer 2: 缓存层 (Hit Rate 80%+)                                            │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  [Local Cache] → [Redis Cluster] → [CDN Cache]                     │   │
│  │                                                                     │   │
│  │  • 热点查询缓存 (Query → Answer)                                    │   │
│  │  • Embedding 缓存 (Query → Vector)                                  │   │
│  │  • 段落缓存 (PassageID → Content)                                   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  Layer 3: 计算层 (Stateless)                                                │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  [Query Understanding] → [Recall] → [Rerank] → [Generate]          │   │
│  │                                                                     │   │
│  │  • 水平扩展 (K8s HPA)                                               │   │
│  │  • 无状态设计                                                       │   │
│  │  • 异步处理 (MQ)                                                    │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  Layer 4: 存储层 (Sharding)                                                 │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  [Vector DB Cluster] [ES Cluster] [MySQL Cluster]                  │   │
│  │                                                                     │   │
│  │  • 向量库分片 (Tenant/Time)                                         │   │
│  │  • 读写分离                                                         │   │
│  │  • 冷热分离                                                         │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

关键设计决策:

1. 缓存策略
```go
// 多级缓存
type CacheStrategy struct {
    // L1: 本地缓存 (热点数据)
    localCache *freecache.Cache  // 100MB, 1ms latency

    // L2: 分布式缓存 (通用数据)
    redis *redis.Cluster         // 10ms latency

    // L3: CDN 缓存 (静态内容)
    cdn *CDNClient               // 50ms latency
}

// 缓存 Key 设计
func BuildCacheKey(query string, tenantID int64, options *Options) string {
    // 规范化查询
    normalized := normalizeQuery(query)
    // 包含租户和选项
    return fmt.Sprintf("qa:%d:%s:%s", tenantID, normalized, options.Hash())
}
```

2. 向量库分片
```
分片策略:
• 按租户分片: 大租户独占，小租户共享
• 按时间分片: 热数据/冷数据分离
• 按类型分片: Docs/Wiki/Mail 分开

查询路由:
• 路由表记录租户 → 分片映射
• 跨分片查询并发执行
• 结果在计算层合并
```

3. 降级策略
```go
type DegradationStrategy struct {
    levels []DegradationLevel
}

// 降级级别
const (
    LevelNormal = iota    // 正常服务
    LevelWarmCache       // 只使用缓存
    LevelSimpleRecall    // 简化召回 (只用 Cold)
    LevelDirectAnswer    // 直接 LLM 回答 (不召回)
    LevelReject          // 拒绝服务
)

// 自动降级
func (s *DegradationStrategy) CheckAndDegrade(metrics *Metrics) int {
    if metrics.ErrorRate > 0.1 {
        return LevelSimpleRecall
    }
    if metrics.LatencyP99 > 5000 {
        return LevelWarmCache
    }
    if metrics.QPS > s.maxQPS {
        return LevelReject
    }
    return LevelNormal
}
```

4. 异步处理
```
索引流程:
Content Change → MQ → Indexer Consumer → VikingDB
                  ↓
              Aggregation Window (10min)
                  ↓
              Batch Processing

召回流程:
Query → Embedding (cached) → Vector Search → Rerank → LLM
                                    ↓
                            Parallel Multi-shard
```

5. 监控告警
```
关键指标:
• QPS / 错误率 / 延迟分布
• 缓存命中率
• 各阶段耗时 (QU/Recall/Rerank/LLM)
• 向量库 QPS/延迟
• LLM Token 消耗

告警规则:
• 错误率 > 1%: P1 告警
• P99 延迟 > 3s: P2 告警
• 缓存命中率 < 70%: P3 告警
```

6. 成本优化
```
• 模型选择: 简单问题用小模型
• 批处理: Embedding/索引批量处理
• 冷热分离: 冷数据用低成本存储
• Spot Instance: 非关键任务用竞价实例
```
```

**评分标准**:
- 优秀: 完整分层架构、缓存/分片/降级/监控全覆盖
- 良好: 主要分层和关键优化
- 一般: 基本架构概念
- 较差: 无法系统设计

---

### 2.5 综合能力

#### Q8: 请分析 LangChain 和本代码仓库在 Tool Calling 实现上的差异，以及各自的设计权衡？

**考察点**: 深度理解、设计权衡分析

**期待回答**:

```
Tool Calling 实现对比:

1. LangChain Tool Calling
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  定义方式:                                                      │
│  ```python                                                      │
│  @tool                                                          │
│  def search(query: str, top_k: int = 10) -> str:               │
│      """Search for information."""                              │
│      return results                                             │
│  ```                                                            │
│                                                                 │
│  特点:                                                          │
│  • 装饰器语法，简洁                                             │
│  • Pydantic 自动验证参数                                        │
│  • 返回类型灵活 (str, list, dict)                               │
│  • 支持 async                                                   │
│                                                                 │
│  调用流程:                                                      │
│  LLM Output → String Parser → Tool Execution → String Result   │
│                                                                 │
│  问题:                                                          │
│  • 字符串解析不可靠                                             │
│  • 错误处理依赖异常                                             │
│  • 无内置副作用支持                                             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

2. 本代码仓库 Tool Calling
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  定义方式:                                                      │
│  ```go                                                          │
│  type Tool interface {                                          │
│      Run(ctx *AgtContext, input *ToolInput, state *State)      │
│          (*ToolOutput, error)                                   │
│      GetName() string                                           │
│  }                                                              │
│  ```                                                            │
│                                                                 │
│  特点:                                                          │
│  • 接口强制规范                                                 │
│  • 显式类型和错误处理                                           │
│  • 支持副作用 (通过 AgtContext.Sender)                         │
│  • 状态传递 (State)                                             │
│                                                                 │
│  调用流程:                                                      │
│  LLM Output → JSON Unmarshal → Tool.Run() → ToolOutput         │
│                                                                 │
│  优势:                                                          │
│  • 结构化输入输出                                               │
│  • 类型安全                                                     │
│  • 支持推送中间结果                                             │
│  • 显式错误标志                                                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

3. 设计权衡分析:

| 方面 | LangChain | 本代码仓库 | 权衡考量 |
|------|-----------|------------|----------|
| 定义简洁性 | 高 (装饰器) | 中 (接口) | 开发效率 vs 规范性 |
| 类型安全 | 中 (Pydantic) | 高 (静态类型) | 运行时 vs 编译时 |
| 错误处理 | 异常 | 显式 error | 灵活性 vs 可靠性 |
| 副作用 | 不支持 | 支持 Sender | 简单性 vs 功能性 |
| 状态管理 | 无 | State 参数 | 无状态 vs 有状态 |
| 流式输出 | 回调 | Channel | 模式差异 |

4. 场景选择:

选择 LangChain 风格:
• 快速原型开发
• 简单工具链
• Python 技术栈
• 研究和实验

选择本代码仓库风格:
• 企业级生产
• 复杂工具链
• Go 技术栈
• 需要流式推送

5. 改进建议:

对于 LangChain:
• 增加结构化输出支持
• 改进错误恢复机制
• 支持工具执行中间状态推送

对于本代码仓库:
• 增加参数自动验证
• 支持工具元数据描述
• 简化工具定义模板
```

**评分标准**:
- 优秀: 完整对比、权衡分析、场景选择、改进建议
- 良好: 对比和主要权衡
- 一般: 基本差异描述
- 较差: 无法分析

---

## 第三部分：面试评分表

### 3.1 评分维度

| 维度 | 权重 | 考察点 |
|------|------|--------|
| **基础理解** | 20% | RAG、Agent、Tool 等核心概念 |
| **架构设计** | 30% | 系统设计、模块划分、扩展性 |
| **工程实践** | 25% | 性能优化、错误处理、可观测性 |
| **深度思考** | 15% | 设计权衡、技术选型、改进建议 |
| **沟通表达** | 10% | 清晰度、结构化、举例说明 |

### 3.2 评分标准

| 分数 | 描述 |
|------|------|
| 90-100 | 优秀：深入理解，有实战经验，能给出改进建议 |
| 75-89 | 良好：理解核心概念，有一定实践经验 |
| 60-74 | 一般：了解基本概念，缺乏实践经验 |
| 0-59 | 较差：概念模糊，无法系统回答 |

### 3.3 面试结论模板

```
候选人: ___________
日期: ___________
面试官: ___________

总分: _____ / 100

各维度得分:
• 基础理解: _____ / 20
• 架构设计: _____ / 30
• 工程实践: _____ / 25
• 深度思考: _____ / 15
• 沟通表达: _____ / 10

优势:
1. _________________________________
2. _________________________________
3. _________________________________

待提升:
1. _________________________________
2. _________________________________
3. _________________________________

推荐级别:
□ 强烈推荐 (P7+)
□ 推荐 (P6-P7)
□ 待定 (需进一步考察)
□ 不推荐

备注:
_________________________________
_________________________________
```

---

## 附录：快速参考卡片

### A. 核心概念速查

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           核心概念对照表                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  LangChain              本代码仓库              核心作用                    │
│  ─────────────────────────────────────────────────────────────────────────  │
│  Chain                  Pipeline/Task           任务编排                    │
│  Agent                  LLPPAgent + Engine       自主规划执行                │
│  Tool                   Tool Interface          工具抽象                    │
│  Memory                 Memory Interface        对话历史                    │
│  Retriever              Recaller                检索器                      │
│  Embeddings             Embedder                向量化                      │
│  LLM                    LLPP Client             语言模型                    │
│  VectorStore            VikingDB                向量存储                    │
│  Callbacks              Sender/Forwarder        回调/流式                   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### B. 关键公式

```
RRF 融合:
score(d) = Σ [1 / (k + rank_i(d))]  where k = 60

Score 归一化:
normalized_score = (score - min) / (max - min)

Cosine 相似度:
similarity = dot(a, b) / (||a|| * ||b||)
```

### C. 关键配置参数

```
召回:
• TopK: 50-100
• Threshold: 0.65-0.8
• Timeout: 2000ms
• RRF K: 60

索引:
• ChunkSize: 256-512 tokens
• Overlap: 50 tokens
• EmbeddingDim: 768-1536

Agent:
• MaxIterations: 10
• MaxTokens: 32000
• Timeout: 30s
```

---

*文档版本: 1.0*
*更新时间: 2025-03-21*
