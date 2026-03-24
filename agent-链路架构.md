# Agent 链路架构深度解析

> 本文档深入分析 QA 服务中的 Agent/Agentic 系统架构、执行流程和设计模式

---

## 一、Agent 系统概述

### 1.1 什么是 Agent？

Agent 是一个**自主规划和执行**的智能系统，能够：
- **理解用户意图**：分析查询的真正目标
- **制定执行计划**：分解复杂任务为多个步骤
- **调用外部工具**：搜索、读取文档、调用 API
- **迭代优化**：根据中间结果调整策略
- **生成最终答案**：整合所有信息给出完整回答

### 1.2 Agent vs 传统 RAG

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     传统 RAG 流程                                          │
│                                                                           │
│   Query → Recall → LLM Generate → Answer                                │
│                                                                           │
│   特点：单次检索、单次生成、无法处理复杂任务                              │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                     Agent 流程                                            │
│                                                                           │
│   Query → Plan → Execute → Observe → Reflect → Plan → ... → Answer       │
│                                                                           │
│   特点：多轮规划、工具调用、迭代优化、复杂任务分解                          │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 二、Agent 核心架构

### 2.1 整体架构图

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           RAG Pipeline Entry                              │
│                    (services/ragpipeline/agentic_v0_task.go)                │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           AgenticV0Task                                    │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                         Task Interface                                 │ │
│  │   Name() string                                                        │ │
│  │   Run(ctx, ragCtx) error                                               │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│  职责：                                                                      │
│  • 初始化 Agent 上下文 (AgtContext)                                         │
│  • 创建工具集 (SearchTool, MCPTool, DocReaderTool, etc.)                    │
│  • 创建 Agent 引擎 (Engine)                                                 │
│  • 执行 Agent 循环                                                          │
│  • 处理流式输出                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           Agent Engine                                      │
│                    (services/agentic/engine.go)                             │
│                                                                              │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                      Plan-Act-Observe Loop                              │ │
│  │                                                                        │ │
│  │   for !state.Fin {                                                     │ │
│  │       // 1. Plan: LLM 决定下一步行动                                   │ │
│  │       result := agent.Plan(ctx, messages, state)                       │ │
│  │                                                                        │ │
│  │       // 2. Execute: 执行工具或生成答案                                 │ │
│  │       if result.IsToolCall {                                           │ │
│  │           output := tool.Run(ctx, input, state)                        │ │
│  │           messages = append(messages, output)                          │ │
│  │       }                                                                │ │
│  │                                                                        │ │
│  │       // 3. Observe: 更新状态                                          │ │
│  │       state.Update(result, output)                                     │ │
│  │   }                                                                    │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                    ┌─────────────────┼─────────────────┐
                    ▼                 ▼                 ▼
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│   LLPPAgent      │  │     Tools        │  │    Memory       │
│   (Planning)     │  │  (Execution)     │  │   (Context)      │
├─────────────────┤  ├─────────────────┤  ├─────────────────┤
│ • StreamInfer    │  │ • SearchTool     │  │ • MyAIMemory     │
│ • PromptBuilder  │  │ • MCPTool        │  │ • Conversation   │
│ • ToolChoice     │  │ • DocReaderTool  │  │   History        │
│ • Reasoning      │  │ • WebSearchTool  │  │                 │
└─────────────────┘  └─────────────────┘  └─────────────────┘
```

### 2.2 核心组件详解

#### 2.2.1 Agent Interface

```go
// services/agentic/agent.go
type Agent interface {
    // 核心规划方法
    Plan(ctx context.Context, messages []*llpp.Message, state *State) (*FunctionCallResult, error)
}

// LLPPAgent - 基于 LLM 的 Agent 实现
type LLPPAgent struct {
    StreamInferOption         *StreamInferOption  // 流式推理配置
    TrickyPromptBuilder                          // Prompt 构建器
    MaxAutoPlanSteps          int                 // 最大自动规划步数
    MaxAutoPlanInputTokens    int                 // 最大输入 Token 数
    EnableReasoningFormatting bool                // 启用推理格式化
    ToolChoiceNames           []string            // 可选工具名称
    ToolChoiceHandlers        []ToolChoiceHandler // 预执行工具处理器
}
```

#### 2.2.2 Tool Interface

```go
// services/agentic/tool.go
type Tool interface {
    // 执行工具
    Run(ctx *AgtContext, input *ToolInput, state *State) (*ToolOutput, error)
    // 获取工具名称
    GetName() string
}

// 工具输入
type ToolInput struct {
    ToolCallID   string                 // 工具调用 ID
    ToolName     string                 // 工具名称
    FunctionName string                 // 函数名称
    Arguments    map[string]interface{} // 参数
}

// 工具输出
type ToolOutput struct {
    ToolCallID string      // 对应的调用 ID
    Content    interface{} // 输出内容
    IsError    bool        // 是否错误
}
```

#### 2.2.3 State Management

```go
// services/agentic/state.go
type State struct {
    Query      string             // 原始查询
    Answer     string             // 最终答案
    Messages   []*llpp.Message    // 累积的消息历史
    StepStates []*StepState       // 每步状态
    Fin        bool               // 完成标志

    // 格式化后的消息
    FormattedMessages []*llpp.Message
}

// 单步状态
type StepState struct {
    Iteration int      // 迭代次数
    ToolNames []string // 使用的工具
    Answer    string   // 该步的答案
}
```

#### 2.2.4 AgtContext

```go
// services/agentic/context.go
type AgtContext struct {
    context.Context
    RAGMode     string        // RAG 模式
    Sender      Sender        // 推送接口
    Formatter   Formatter     // 格式化接口
    MetricsInfo *MetricsInfo  // 指标信息
}

// Sender 接口 - 推送内容到前端
type Sender interface {
    SendText(text string)
    SendPassages(passages []*Passage)
    SendToolCall(toolName, toolCallID string, args map[string]interface{})
    SendToolResult(toolCallID string, result interface{})
    SendError(err error)
}

// Formatter 接口 - 格式化段落
type Formatter interface {
    FormatPassages(passages []*Passage) string
}
```

---

## 三、Agent 执行流程

### 3.1 完整执行流程

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        Agent Execution Flow                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   1. 初始化阶段                                                             │
│   ┌───────────────────────────────────────────────────────────────────────┐ │
│   │ • 创建 AgtContext (RAGMode, Sender, Formatter)                        │ │
│   │ • 从 Memory 加载历史消息                                               │ │
│   │ • 初始化工具集 (SearchTool, MCPTool, etc.)                             │ │
│   │ • 创建 LLPPAgent (Prompt, ToolChoice)                                  │ │
│   │ • 创建 Engine (Agent, Tools, StreamOption)                             │ │
│   └───────────────────────────────────────────────────────────────────────┘ │
│                                    │                                        │
│                                    ▼                                        │
│   2. Plan-Act-Observe 循环                                                  │
│   ┌───────────────────────────────────────────────────────────────────────┐ │
│   │                                                                        │ │
│   │   ┌─────────────┐     ┌─────────────┐     ┌─────────────┐            │ │
│   │   │    Plan     │────▶│    Act      │────▶│   Observe   │            │ │
│   │   │  (LLM规划)  │     │  (工具执行)  │     │  (状态更新) │            │ │
│   │   └─────────────┘     └─────────────┘     └─────────────┘            │ │
│   │        │                    │                    │                    │ │
│   │        │                    │                    │                    │ │
│   │        ▼                    ▼                    ▼                    │ │
│   │   ┌─────────────────────────────────────────────────────────────┐   │ │
│   │   │                    Loop until Fin=true                        │   │ │
│   │   │                                                              │   │ │
│   │   │   while !state.Fin {                                         │   │ │
│   │   │       // Plan: LLM 决定下一步                                 │   │ │
│   │   │       result := agent.Plan(ctx, messages, state)             │   │ │
│   │   │                                                              │   │ │
│   │   │       if result.IsAnswer {                                   │   │ │
│   │   │           state.Answer = result.Content                      │   │ │
│   │   │           state.Fin = true                                   │   │ │
│   │   │           break                                              │   │ │
│   │   │       }                                                      │   │ │
│   │   │                                                              │   │ │
│   │   │       // Act: 执行工具调用                                    │   │ │
│   │   │       tool := tools[result.ToolName]                         │   │ │
│   │   │       output := tool.Run(ctx, input, state)                  │   │ │
│   │   │                                                              │   │ │
│   │   │       // Observe: 更新状态和消息                              │   │ │
│   │   │       messages = append(messages, result.Message, output)   │   │ │
│   │   │       state.StepStates = append(state.StepStates, step)     │   │ │
│   │   │   }                                                          │   │ │
│   │   └─────────────────────────────────────────────────────────────┘   │ │
│   └───────────────────────────────────────────────────────────────────────┘ │
│                                    │                                        │
│                                    ▼                                        │
│   3. 输出阶段                                                               │
│   ┌───────────────────────────────────────────────────────────────────────┐ │
│   │ • 格式化最终答案                                                        │ │
│   │ • 通过 Sender 推送到前端                                                │ │
│   │ • 记录指标 (步数、工具调用次数、延迟)                                    │ │
│   └───────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Plan 阶段详解

```go
// services/agentic/agent.go
func (a *LLPPAgent) Plan(ctx context.Context, messages []*llpp.Message, state *State) (*FunctionCallResult, error) {
    // 1. 构建 Prompt
    prompt := a.BuildPrompt(messages, state)

    // 2. 调用 LLM 进行流式推理
    streamCh, err := a.StreamInfer(ctx, prompt)
    if err != nil {
        return nil, err
    }

    // 3. 解析 LLM 输出
    var content strings.Builder
    var toolCalls []ToolCall

    for chunk := range streamCh {
        // 累积内容
        content.WriteString(chunk.Content)

        // 解析工具调用
        if chunk.ToolCall != nil {
            toolCalls = append(toolCalls, chunk.ToolCall)
        }
    }

    // 4. 返回结果
    if len(toolCalls) > 0 {
        // 需要执行工具
        return &FunctionCallResult{
            IsToolCall: true,
            ToolCalls:  toolCalls,
            Message:    buildAssistantMessage(content.String(), toolCalls),
        }, nil
    }

    // 5. 生成最终答案
    return &FunctionCallResult{
        IsAnswer: true,
        Content:  content.String(),
        Message:  buildAssistantMessage(content.String(), nil),
    }, nil
}
```

### 3.3 Act 阶段详解

```go
// services/agentic/engine.go
func (e *Engine) executeTools(ctx *AgtContext, result *FunctionCallResult, state *State) error {
    for _, toolCall := range result.ToolCalls {
        // 1. 查找工具
        tool, ok := e.tools[toolCall.Function.Name]
        if !ok {
            return fmt.Errorf("tool not found: %s", toolCall.Function.Name)
        }

        // 2. 构建输入
        input := &ToolInput{
            ToolCallID:   toolCall.ID,
            ToolName:     tool.GetName(),
            FunctionName: toolCall.Function.Name,
            Arguments:    toolCall.Function.Arguments,
        }

        // 3. 推送工具调用事件到前端
        ctx.Sender.SendToolCall(tool.GetName(), toolCall.ID, input.Arguments)

        // 4. 执行工具
        output, err := tool.Run(ctx, input, state)
        if err != nil {
            output = &ToolOutput{
                ToolCallID: toolCall.ID,
                Content:    err.Error(),
                IsError:    true,
            }
        }

        // 5. 推送工具结果到前端
        ctx.Sender.SendToolResult(toolCall.ID, output.Content)

        // 6. 将结果添加到消息历史
        state.Messages = append(state.Messages, buildToolMessage(toolCall.ID, output))
    }

    return nil
}
```

---

## 四、工具系统

### 4.1 工具类型

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           Tool System Architecture                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐           │
│   │   SearchTool    │  │   MCPTool       │  │  DocReaderTool  │           │
│   │                 │  │                 │  │                 │           │
│   │ • 向量搜索      │  │ • MCP 协议调用  │  │ • 文档内容读取  │           │
│   │ • 关键词搜索    │  │ • 外部 API      │  │ • 多格式支持    │           │
│   │ • 混合检索      │  │ • 工具编排      │  │ • 分块读取      │           │
│   └─────────────────┘  └─────────────────┘  └─────────────────┘           │
│                                                                             │
│   ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐           │
│   │  WebSearchTool  │  │  BitableTool    │  │  CalendarTool   │           │
│   │                 │  │                 │  │                 │           │
│   │ • 互联网搜索    │  │ • 多维表格操作  │  │ • 日程管理      │           │
│   │ • 实时信息      │  │ • 数据查询      │  │ • 会议查询      │           │
│   │ • 新闻获取      │  │ • 记录筛选      │  │ • 提醒创建      │           │
│   └─────────────────┘  └─────────────────┘  └─────────────────┘           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 4.2 SearchTool 实现

```go
// services/ragpipeline/agentic_v0_search_tool.go
type SearchTool struct {
    recallHandler  *recall.RecallHandler
    ranker         *ranker.Ranker
    formatter      Formatter
}

func (t *SearchTool) Run(ctx *AgtContext, input *ToolInput, state *State) (*ToolOutput, error) {
    // 1. 解析参数
    query := input.Arguments["query"].(string)
    topK := input.Arguments["top_k"].(float64) // 默认 10

    // 2. 执行召回
    passages, err := t.recallHandler.Recall(ctx, &recall.RecallRequest{
        Query:    query,
        TopK:     int(topK),
        TenantID: ctx.TenantID,
    })
    if err != nil {
        return nil, err
    }

    // 3. 执行排序
    ranked := t.ranker.Rank(ctx, passages)

    // 4. 格式化输出
    formatted := t.formatter.FormatPassages(ranked)

    return &ToolOutput{
        ToolCallID: input.ToolCallID,
        Content:    formatted,
    }, nil
}

func (t *SearchTool) GetName() string {
    return "search"
}
```

### 4.3 MCPTool 实现

```go
// services/tools/mcp_tool.go
type MCPTool struct {
    mcpClient *mcp.Client
    tools     map[string]mcp.ToolDefinition
}

func (t *MCPTool) Run(ctx *AgtContext, input *ToolInput, state *State) (*ToolOutput, error) {
    // 1. 获取 MCP 工具定义
    toolDef, ok := t.tools[input.FunctionName]
    if !ok {
        return nil, fmt.Errorf("MCP tool not found: %s", input.FunctionName)
    }

    // 2. 验证参数
    if err := validateArguments(toolDef.Parameters, input.Arguments); err != nil {
        return nil, err
    }

    // 3. 调用 MCP 服务
    result, err := t.mcpClient.CallTool(ctx, &mcp.CallToolRequest{
        Name:      input.FunctionName,
        Arguments: input.Arguments,
    })
    if err != nil {
        return nil, err
    }

    return &ToolOutput{
        ToolCallID: input.ToolCallID,
        Content:    result.Content,
    }, nil
}

func (t *MCPTool) GetName() string {
    return "mcp"
}
```

### 4.4 DocReaderTool 实现

```go
// services/tools/doc_reader_tool.go
type DocReaderTool struct {
    docsClient *docs.Client
    extractor  *Extractor
}

func (t *DocReaderTool) Run(ctx *AgtContext, input *ToolInput, state *State) (*ToolOutput, error) {
    // 1. 解析参数
    docID := input.Arguments["doc_id"].(string)
    pageStart := input.Arguments["page_start"].(float64)
    pageEnd := input.Arguments["page_end"].(float64)

    // 2. 获取文档内容
    content, err := t.docsClient.GetContent(ctx, docID, int(pageStart), int(pageEnd))
    if err != nil {
        return nil, err
    }

    // 3. 提取文本
    text := t.extractor.ExtractText(content)

    return &ToolOutput{
        ToolCallID: input.ToolCallID,
        Content:    text,
    }, nil
}

func (t *DocReaderTool) GetName() string {
    return "doc_reader"
}
```

---

## 五、Memory 系统

### 5.1 Memory 接口

```go
// services/agentic/memory.go
type Memory interface {
    // 加载历史消息
    LoadMessages(ctx context.Context) ([]*llpp.Message, error)

    // 保存消息
    SaveMessage(ctx context.Context, message *llpp.Message) error
}
```

### 5.2 MyAIMemory 实现

```go
// services/ragpipeline/agentic_v0_memory.go
type AgenticV0Memory struct {
    ctx             context.Context
    memory          *db.MyAIMemory          // 数据库客户端
    requestType     RequestType            // 请求类型
    removeCanvasTag bool                   // 是否移除 Canvas 标签
}

func (m *AgenticV0Memory) LoadMessages() ([]*llpp.Message, error) {
    // 1. 从数据库加载历史
    items, err := m.memory.LoadMemory(m.ctx, db.StrategyHistoryAgenticAnswer)
    if err != nil {
        return nil, err
    }

    // 2. 转换为 LLPP 消息格式
    var messages []*llpp.Message
    for _, item := range items {
        message := convertMessageItemToMessage(item, m.removeCanvasTag)
        messages = append(messages, message)
    }

    return messages, nil
}
```

---

## 六、流式输出系统

### 6.1 Forwarder 实现

```go
// services/ragpipeline/agentic_v0_forwarder.go
type AgentStreamForwarder struct {
    streamPkg    *agentic.StreamPackage    // 流式包
    isReasoning  bool                       // 是否在推理中
}

func (f *AgentStreamForwarder) OnContent(content string) {
    // 处理文本内容
    pkg := &agentic.StreamPackage{
        Type:    agentic.StreamContentType,
        Content: content,
    }
    f.streamPkg = pkg
}

func (f *AgentStreamForwarder) OnToolCall(toolName, toolCallID string, args map[string]interface{}) {
    // 处理工具调用
    pkg := &agentic.StreamPackage{
        Type:        agentic.StreamTypeToolCall,
        ToolName:    toolName,
        ToolCallID:  toolCallID,
        Arguments:   args,
    }
    f.streamPkg = pkg
}

func (f *AgentStreamForwarder) OnToolResult(toolCallID string, result interface{}) {
    // 处理工具结果
    pkg := &agentic.StreamPackage{
        Type:        agentic.StreamTypeToolResult,
        ToolCallID:  toolCallID,
        Content:     result,
    }
    f.streamPkg = pkg
}

func (f *AgentStreamForwarder) OnReasoningStart() {
    f.isReasoning = true
}

func (f *AgentStreamForwarder) OnReasoningEnd() {
    f.isReasoning = false
}
```

### 6.2 StreamPackage 类型

```go
// 流式包类型
const (
    StreamTypeContent     StreamType = "content"      // 文本内容
    StreamTypeToolCall    StreamType = "tool_call"    // 工具调用
    StreamTypeToolResult  StreamType = "tool_result"  // 工具结果
    StreamTypeReasoning   StreamType = "reasoning"    // 推理过程
    StreamTypePassages    StreamType = "passages"     // 召回段落
    StreamTypeError       StreamType = "error"        // 错误
    StreamTypeComplete    StreamType = "complete"     // 完成
)

type StreamPackage struct {
    Type        StreamType                // 包类型
    Content     interface{}              // 内容
    ToolName    string                   // 工具名称
    ToolCallID  string                   // 工具调用 ID
    Arguments   map[string]interface{}   // 工具参数
    Passages    []*Passage               // 召回段落
    Error       error                    // 错误信息
}
```

---

## 七、设计模式分析

### 7.1 策略模式 (Strategy Pattern)

**应用场景**: 不同工具的执行策略

```go
// 工具策略接口
type Tool interface {
    Run(ctx *AgtContext, input *ToolInput, state *State) (*ToolOutput, error)
    GetName() string
}

// 工具注册表
type ToolRegistry struct {
    tools map[string]Tool
}

func (r *ToolRegistry) Register(tool Tool) {
    r.tools[tool.GetName()] = tool
}

func (r *ToolRegistry) Get(name string) (Tool, bool) {
    tool, ok := r.tools[name]
    return tool, ok
}
```

### 7.2 观察者模式 (Observer Pattern)

**应用场景**: 流式事件推送

```go
// 观察者接口
type StreamObserver interface {
    OnContent(content string)
    OnToolCall(toolName, toolCallID string, args map[string]interface{})
    OnToolResult(toolCallID string, result interface{})
    OnReasoningStart()
    OnReasoningEnd()
    OnError(err error)
    OnComplete()
}

// 被观察者
type Engine struct {
    observers []StreamObserver
}

func (e *Engine) NotifyContent(content string) {
    for _, o := range e.observers {
        o.OnContent(content)
    }
}
```

### 7.3 责任链模式 (Chain of Responsibility)

**应用场景**: 消息处理管道

```go
// 消息处理器
type MessageHandler interface {
    Handle(ctx context.Context, message *llpp.Message) (*llpp.Message, error)
    SetNext(handler MessageHandler)
}

// 处理器链
type MessagePipeline struct {
    handlers []MessageHandler
}

func (p *MessagePipeline) Process(ctx context.Context, message *llpp.Message) (*llpp.Message, error) {
    var err error
    current := message

    for _, handler := range p.handlers {
        current, err = handler.Handle(ctx, current)
        if err != nil {
            return nil, err
        }
    }

    return current, nil
}
```

### 7.4 状态模式 (State Pattern)

**应用场景**: Agent 执行状态管理

```go
// 状态接口
type ExecutionState interface {
    Execute(ctx context.Context, engine *Engine) error
}

// 具体状态
type PlanningState struct{}
type ActingState struct{}
type ObservingState struct{}
type CompletedState struct{}

func (s *PlanningState) Execute(ctx context.Context, engine *Engine) error {
    result := engine.agent.Plan(ctx, engine.state.Messages, engine.state)
    if result.IsToolCall {
        engine.SetState(&ActingState{})
    } else {
        engine.SetState(&CompletedState{})
    }
    return nil
}

func (s *ActingState) Execute(ctx context.Context, engine *Engine) error {
    engine.executeTools(ctx, engine.lastResult, engine.state)
    engine.SetState(&ObservingState{})
    return nil
}
```

### 7.5 模板方法模式 (Template Method Pattern)

**应用场景**: Agent 执行流程

```go
// 抽象引擎
type BaseEngine struct {
    agent  Agent
    tools  map[string]Tool
    state  *State
}

// 模板方法
func (e *BaseEngine) Run(ctx context.Context) error {
    // 1. 初始化
    if err := e.initialize(ctx); err != nil {
        return err
    }

    // 2. 执行循环
    for !e.state.Fin {
        if err := e.planAndAct(ctx); err != nil {
            return err
        }
    }

    // 3. 清理
    return e.finalize(ctx)
}

// 子类可重写的方法
func (e *BaseEngine) initialize(ctx context.Context) error {
    // 默认实现
    return nil
}

func (e *BaseEngine) finalize(ctx context.Context) error {
    // 默认实现
    return nil
}
```

---

## 八、完整执行示例

### 8.1 示例查询

**用户查询**: "帮我找出过去一周销售最好的 5 个产品，并分析它们的共同特点"

### 8.2 执行流程

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ Iteration 1: 规划阶段                                                        │
├─────────────────────────────────────────────────────────────────────────────┤
│ LLM 分析:                                                                    │
│ - 需要查询销售数据                                                           │
│ - 需要分析产品特点                                                           │
│                                                                             │
│ 决策: 调用 bitable_tool 查询销售数据                                         │
│                                                                             │
│ Tool Call:                                                                  │
│ {                                                                           │
│   "name": "bitable_query",                                                  │
│   "arguments": {                                                            │
│     "table_id": "sales_records",                                            │
│     "filter": "date >= now() - 7d",                                         │
│     "sort_by": "amount",                                                    │
│     "limit": 5                                                              │
│   }                                                                         │
│ }                                                                           │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ Iteration 1: 执行阶段                                                        │
├─────────────────────────────────────────────────────────────────────────────┤
│ BitableTool 执行:                                                           │
│ - 查询多维表格                                                               │
│ - 返回销售前 5 的产品数据                                                    │
│                                                                             │
│ Tool Result:                                                                │
│ [                                                                           │
│   {"product": "产品A", "amount": 10000, "category": "电子"},                 │
│   {"product": "产品B", "amount": 8500, "category": "电子"},                  │
│   {"product": "产品C", "amount": 7200, "category": "服装"},                  │
│   {"product": "产品D", "amount": 6800, "category": "电子"},                  │
│   {"product": "产品E", "amount": 5500, "category": "家居"}                   │
│ ]                                                                           │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ Iteration 2: 规划阶段                                                        │
├─────────────────────────────────────────────────────────────────────────────┤
│ LLM 分析:                                                                    │
│ - 已获取销售数据                                                             │
│ - 需要搜索产品详细信息                                                       │
│ - 需要分析共同特点                                                           │
│                                                                             │
│ 决策: 调用 search_tool 搜索产品信息                                          │
│                                                                             │
│ Tool Call:                                                                  │
│ {                                                                           │
│   "name": "search",                                                         │
│   "arguments": {                                                            │
│     "query": "产品A 产品B 产品D 特点",                                        │
│     "top_k": 10                                                             │
│   }                                                                         │
│ }                                                                           │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ Iteration 2: 执行阶段                                                        │
├─────────────────────────────────────────────────────────────────────────────┤
│ SearchTool 执行:                                                            │
│ - 执行向量搜索                                                               │
│ - 返回相关段落                                                               │
│                                                                             │
│ Tool Result:                                                                │
│ [                                                                           │
│   {"title": "产品A介绍", "content": "产品A是一款智能电子设备..."},            │
│   {"title": "产品B介绍", "content": "产品B具有创新的设计..."},                │
│   ...                                                                       │
│ ]                                                                           │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ Iteration 3: 生成答案                                                        │
├─────────────────────────────────────────────────────────────────────────────┤
│ LLM 分析:                                                                    │
│ - 已获取销售数据和产品信息                                                   │
│ - 可以生成最终答案                                                           │
│                                                                             │
│ 生成答案:                                                                    │
│ "根据过去一周的销售数据分析，销售最好的 5 个产品分别是：                      │
│                                                                             │
│ 1. 产品A (销售额: 10,000) - 智能电子设备                                     │
│ 2. 产品B (销售额: 8,500) - 创新电子产品                                      │
│ 3. 产品C (销售额: 7,200) - 时尚服装                                         │
│ 4. 产品D (销售额: 6,800) - 电子产品                                         │
│ 5. 产品E (销售额: 5,500) - 家居用品                                         │
│                                                                             │
│ 共同特点分析：                                                               │
│ - 3/5 的产品属于电子类别 (60%)                                               │
│ - 都具有创新/智能特点                                                        │
│ - 价格定位中高端                                                            │
│ - 用户评价普遍较高"                                                          │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 九、关键文件索引

| 文件 | 职责 |
|------|------|
| `services/agentic/engine.go` | 核心引擎，Plan-Act-Observe 循环 |
| `services/agentic/agent.go` | Agent 接口和 LLPPAgent 实现 |
| `services/agentic/tool.go` | Tool 接口和工具注册 |
| `services/agentic/state.go` | 状态管理 |
| `services/agentic/context.go` | Agent 上下文定义 |
| `services/agentic/stream_infer.go` | 流式推理封装 |
| `services/agentic/memory.go` | Memory 接口 |
| `services/ragpipeline/agentic_v0_task.go` | Pipeline Task 集成 |
| `services/ragpipeline/agentic_v0_search_tool.go` | 搜索工具实现 |
| `services/ragpipeline/agentic_v0_forwarder.go` | 流式转发实现 |
| `services/ragpipeline/agentic_v0_memory.go` | Memory 实现 |
| `services/ragpipeline/agentic_v0_sender.go` | Frontier 推送实现 |
| `services/tools/mcp_tool.go` | MCP 工具 |
| `services/tools/doc_reader_tool.go` | 文档读取工具 |
| `services/mcp/run.go` | MCP 集成 |

---

## 十、扩展指南

### 10.1 添加新工具

```go
// 1. 实现 Tool 接口
type MyNewTool struct {
    // 依赖的服务客户端
    client *MyServiceClient
}

func (t *MyNewTool) Run(ctx *AgtContext, input *ToolInput, state *State) (*ToolOutput, error) {
    // 解析参数
    arg1 := input.Arguments["arg1"].(string)

    // 执行业务逻辑
    result, err := t.client.DoSomething(ctx, arg1)
    if err != nil {
        return nil, err
    }

    // 返回结果
    return &ToolOutput{
        ToolCallID: input.ToolCallID,
        Content:    result,
    }, nil
}

func (t *MyNewTool) GetName() string {
    return "my_new_tool"
}

// 2. 注册工具
func NewAgenticV0Task() *AgenticV0Task {
    tools := map[string]agentic.Tool{
        "search":       &SearchTool{...},
        "mcp":          &MCPTool{...},
        "my_new_tool":  &MyNewTool{...},  // 添加新工具
    }
    // ...
}
```

### 10.2 自定义 Agent 行为

```go
// 1. 实现 Agent 接口
type MyCustomAgent struct {
    // 自定义配置
    config *MyAgentConfig
}

func (a *MyCustomAgent) Plan(ctx context.Context, messages []*llpp.Message, state *State) (*FunctionCallResult, error) {
    // 自定义规划逻辑
    // ...
}

// 2. 使用自定义 Agent
func NewEngine(agent Agent, tools map[string]Tool) *Engine {
    return &Engine{
        agent: agent,  // 使用自定义 Agent
        tools: tools,
    }
}
```

---

*文档版本: 1.0*
*更新时间: 2025-03-21*
