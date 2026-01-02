# 上下文工程管道

> **前置阅读**: [架构设计](architecture.md) • [持久化上下文仓库](context-repository.md)

上下文工程管道(Context Engineering Pipeline)是 AFS 的操作层,负责将持久化仓库中的上下文资源转化为 LLM 可用的推理输入,并将输出反馈回仓库。

## 管道概览

```
┌──────────────────────────────────────────────────────┐
│            Persistent Context Repository             │
│   • History (原始记录)                                │
│   • Memory (结构化知识)                               │
│   • Tools (可执行工具)                                │
│   • Knowledge (外部知识库)                            │
└──────────────────────────────────────────────────────┘
                        ↓
            ┌───────────────────────┐
            │  Context Constructor  │
            │  • Select (选择)      │
            │  • Prioritize (排序)  │
            │  • Compress (压缩)    │
            └───────────────────────┘
                        ↓
              [Context Manifest]
              (上下文清单)
                        ↓
            ┌───────────────────────┐
            │   Context Updater     │
            │  • Load (加载)        │
            │  • Stream (流式)      │
            │  • Refresh (刷新)     │
            └───────────────────────┘
                        ↓
           ┌──────────────────────────┐
           │      Token Window        │
           │   (LLM 推理上下文)        │
           └──────────────────────────┘
                        ↓
               [LLM Inference]
                        ↓
                  [Output]
                        ↓
            ┌───────────────────────┐
            │  Context Evaluator    │
            │  • Verify (验证)      │
            │  • Extract (提取)     │
            │  • Update (更新)      │
            └───────────────────────┘
                        ↓
┌──────────────────────────────────────────────────────┐
│          Persistent Context Repository               │
│          (更新后的状态)                               │
└──────────────────────────────────────────────────────┘
```

## 三大组件

### 1. Context Constructor

**职责**: 从仓库中选择和构建上下文

**输入**:
- 用户查询
- 会话状态
- Token 预算
- 任务类型

**输出**:
- Context Manifest (上下文清单)
- 包含选中的文件路径和优先级

**核心流程**:
```
Query → Retrieval → Ranking → Budgeting → Compression → Manifest
```

### 2. Context Updater

**职责**: 将构建的上下文加载到 Token Window

**输入**:
- Context Manifest
- 当前 Window 状态
- 流式/批量模式

**输出**:
- 已加载的上下文
- Token 使用统计

**核心流程**:
```
Manifest → Load → Validate → Inject → Monitor
```

### 3. Context Evaluator

**职责**: 验证输出并更新仓库

**输入**:
- LLM 输出
- 原始上下文
- 验证规则

**输出**:
- 验证结果
- 更新的 Memory
- 审计日志

**核心流程**:
```
Output → Verify → Extract → Transform → Persist → Feedback
```

## 数据流动

### 完整流程示例

```javascript
// 1. 构建上下文
const constructor = new ContextConstructor({ afs, tokenBudget: 100000 })
const manifest = await constructor.build({
  query: "如何使用 AFS?",
  sessionId: "session_123",
  userId: "user_456"
})

console.log(manifest)
/* 
{
  entries: [
    { path: '/context/history/session_123', priority: 10, tokens: 5000 },
    { path: '/context/memory/user/user_456', priority: 9, tokens: 2000 },
    { path: '/knowledge/afs/quick_start.md', priority: 8, tokens: 3000 }
  ],
  totalTokens: 10000,
  budget: 100000,
  utilization: 0.10
}
*/

// 2. 加载上下文
const updater = new ContextUpdater({ afs })
const loadedContext = await updater.load(manifest)

console.log(loadedContext)
/*
{
  system: "You are a helpful assistant...",
  history: [...],
  memory: {...},
  knowledge: "...",
  tools: [...]
}
*/

// 3. LLM 推理
const response = await llm.generate({
  context: loadedContext,
  query: "如何使用 AFS?"
})

// 4. 评估和更新
const evaluator = new ContextEvaluator({ afs })
await evaluator.process({
  input: "如何使用 AFS?",
  output: response,
  context: loadedContext,
  sessionId: "session_123"
})

/*
Evaluator 自动:
- 验证响应质量
- 提取新的事实
- 更新 History
- 更新 Memory
- 记录审计日志
*/
```

## 设计原则

### 1. 预算感知

所有操作都必须考虑 Token 预算:

```javascript
class BudgetAwareConstructor {
  constructor(private budget: TokenBudget) {}
  
  async build(query: string): Promise<Manifest> {
    const candidates = await this.retrieveCandidates(query)
    
    // 按预算分配
    const allocated = this.allocateBudget(candidates)
    
    // 确保不超支
    assert(allocated.totalTokens <= this.budget.total)
    
    return allocated
  }
}
```

### 2. 增量式

支持增量加载和更新:

```javascript
// 初始上下文
const initialContext = await updater.load(manifest)

// 推理过程中按需加载
if (needMoreContext) {
  const additional = await constructor.buildIncremental({
    existing: initialContext,
    need: "more examples",
    budget: 5000
  })
  
  await updater.append(additional)
}
```

### 3. 可追溯

记录所有决策和操作:

```javascript
const manifest = await constructor.build(query, {
  trace: true  // 启用追踪
})

console.log(manifest.trace)
/*
{
  retrievalResults: 50,
  afterFiltering: 20,
  afterRanking: 10,
  afterBudgeting: 5,
  decisions: [
    { step: 'ranking', item: '/path/a', score: 0.95, action: 'selected' },
    { step: 'budgeting', item: '/path/b', tokens: 10000, action: 'excluded' }
  ]
}
*/
```

### 4. 人机协作

支持人工干预和反馈:

```javascript
// 自动评估
const autoResult = await evaluator.autoVerify(output)

if (autoResult.confidence < 0.8) {
  // 触发人工审核
  const humanFeedback = await evaluator.requestHumanReview({
    output,
    context,
    autoResult
  })
  
  // 根据人工反馈更新
  await evaluator.updateBasedOnFeedback(humanFeedback)
}
```

## 元数据驱动

管道的每个阶段都依赖和生成元数据:

### Constructor 使用的元数据

- `relevance`: 与查询的相关性
- `recency`: 时间新近度
- `confidence`: 信息置信度
- `size`: 内容大小(tokens)
- `access_count`: 访问频率
- `last_accessed`: 最后访问时间

### Updater 生成的元数据

- `loaded_at`: 加载时间
- `token_usage`: Token 使用量
- `position`: 在上下文中的位置
- `stream_chunk`: 流式块编号

### Evaluator 生成的元数据

- `verified`: 是否验证通过
- `verified_by`: 验证方式(auto/human)
- `confidence`: 输出置信度
- `extracted_facts`: 提取的事实数量
- `feedback`: 人工反馈

## 约束处理

管道必须处理多重约束:

### Token Window 约束

```javascript
class TokenBudgetManager {
  constructor(
    private total: number,
    private allocation: BudgetAllocation
  ) {}
  
  allocate(): AllocatedBudget {
    return {
      system: this.allocation.system || 1000,
      history: this.allocation.history || Math.floor(this.total * 0.3),
      memory: this.allocation.memory || Math.floor(this.total * 0.2),
      knowledge: this.allocation.knowledge || Math.floor(this.total * 0.2),
      tools: this.allocation.tools || 2000,
      working: this.total - this.sum(above)
    }
  }
}
```

### 延迟约束

```javascript
// 设置超时
const context = await constructor.build(query, {
  timeout: 5000  // 5 秒内完成
})

// 使用缓存
const cached = await constructor.buildWithCache(query)
```

### 成本约束

```javascript
// 成本感知的构建
const manifest = await constructor.build(query, {
  budget: { tokens: 100000, cost: 0.50 },
  preferCheaper: true  // 优先使用更便宜的资源
})
```

## 质量保证

### 验证策略

```javascript
const evaluator = new ContextEvaluator({
  validators: [
    new FactualConsistencyValidator(),
    new RelevanceValidator(),
    new CompletenessValidator(),
    new SafetyValidator()
  ]
})

const result = await evaluator.verify(output, context)

if (!result.passed) {
  console.log('Validation failed:', result.errors)
  // 触发重试或人工审核
}
```

### 反馈循环

```javascript
// 收集反馈
await evaluator.collectFeedback({
  output,
  context,
  userRating: 'positive',
  userComment: '很有帮助'
})

// 更新排序模型
await constructor.updateRankingModel(feedback)

// 调整未来的选择
const improved = await constructor.build(similarQuery)
// 应该产生更好的结果
```

## 监控和调试

### 性能指标

```javascript
const metrics = {
  constructor: {
    retrievalTime: 120,  // ms
    rankingTime: 50,
    compressionTime: 30,
    totalTime: 200,
    candidatesRetrieved: 100,
    candidatesSelected: 10
  },
  updater: {
    loadTime: 80,
    streamChunks: 5,
    totalTokens: 12000
  },
  evaluator: {
    verificationTime: 150,
    extractionTime: 100,
    updateTime: 50,
    factsExtracted: 5
  }
}
```

### 调试工具

```javascript
// 可视化上下文构建过程
const debugInfo = await constructor.buildWithDebug(query)

console.log(debugInfo.steps)
/*
[
  { stage: 'retrieval', input: '...', output: [...], time: 120 },
  { stage: 'ranking', input: [...], output: [...], time: 50 },
  { stage: 'budgeting', input: [...], output: [...], time: 30 }
]
*/

// 比较不同策略
const strategyA = await constructor.build(query, { strategy: 'recency' })
const strategyB = await constructor.build(query, { strategy: 'relevance' })

console.log('Strategy A tokens:', strategyA.totalTokens)
console.log('Strategy B tokens:', strategyB.totalTokens)
```

## 子主题

- **[Context Constructor](pipeline/constructor.md)**: 深入了解上下文选择和构建
- **[Context Updater](pipeline/updater.md)**: 学习上下文加载和刷新
- **[Context Evaluator](pipeline/evaluator.md)**: 探索输出验证和反馈机制

## 下一步

- **[Constructor 详解](pipeline/constructor.md)**: 学习如何高效选择和压缩上下文
- **[Updater 详解](pipeline/updater.md)**: 了解上下文的动态加载机制
- **[Evaluator 详解](pipeline/evaluator.md)**: 掌握输出验证和质量保证
- **[AIGNE 实现](implementation.md)**: 查看管道在 AIGNE 框架中的具体实现
