# 设计约束

> **父主题**: [架构设计](../architecture.md)

本文档分析 GenAI 系统特有的架构设计约束,这些约束从模型层向上传播,深刻影响系统架构。

## 约束驱动设计

传统软件架构关注功能需求和非功能需求,而 GenAI 系统引入了**模型层约束**:

- 这些约束源于 LLM 的内在特性
- 它们不可消除,只能缓解
- 它们向上传播,影响整个架构栈

理解这些约束是设计 GenAI 系统的前提。

## 核心约束

### 1. Token Window 约束

#### 约束描述

LLM 的推理能力受限于固定的 token window:

| 模型 | Token Window | 特点 |
|------|-------------|------|
| GPT-4 Turbo | 128K | 平衡容量和成本 |
| Claude Sonnet 4.5 | 200K | 大容量 |
| Gemini 1.5 Pro | 2M | 超大容量,昂贵 |
| GPT-5 | 128K | 最新模型 |

**关键特性**:
- **硬约束**: 超过限制会导致错误或截断
- **成本相关**: 更大的 window 通常意味着更高的成本
- **性能影响**: 输入越长,推理越慢(注意力机制的 O(n²) 复杂度)

#### 架构影响

**问题**: 持久化知识通常远大于 token window
- 企业知识库: GB 级别
- 对话历史: 数万条消息
- 文档库: 数千个文件

**解决策略**:

1. **选择性加载**
```javascript
// 不是加载所有历史
const allHistory = await loadFullHistory() // ❌ 可能超过 window

// 而是选择相关部分
const relevantHistory = await afs.search('/context/history', query, {
  limit: 20,
  sortBy: 'relevance'
}) // ✅ 控制在预算内
```

2. **层次化压缩**
```javascript
// 详细 → 摘要 → 事实
const recent = await afs.read('/context/history/recent') // 最近 10 条,详细
const summary = await afs.read('/context/memory/episodic/today') // 今天的摘要
const facts = await afs.read('/context/memory/fact/user') // 关键事实
```

3. **增量流式加载**
```javascript
// 初始上下文
let context = await constructor.build({ budget: 50000 })

// 推理过程中按需加载
if (needMoreContext) {
  const additional = await constructor.buildIncremental({ budget: 10000 })
  context = merge(context, additional)
}
```

#### 设计模式

**模式 1: 预算管理器**

```javascript
class TokenBudgetManager {
  constructor(private totalBudget: number) {}
  
  allocate(categories: { [key: string]: number }): BudgetAllocation {
    // 为不同类别分配 token 预算
    return {
      systemPrompt: categories.system || 1000,
      history: categories.history || 5000,
      memory: categories.memory || 3000,
      knowledge: categories.knowledge || 2000,
      tools: categories.tools || 1000,
      working: categories.working || this.totalBudget - sum(categories)
    }
  }
  
  estimate(content: string): number {
    // 估算内容的 token 数量
    return Math.ceil(content.length / 4) // 粗略估计: 1 token ≈ 4 chars
  }
}
```

**模式 2: 分层上下文**

```
Level 0: System Prompt (固定,1K tokens)
Level 1: User Profile (持久,500 tokens)
Level 2: Recent History (动态,5K tokens)
Level 3: Relevant Memory (检索,3K tokens)
Level 4: Domain Knowledge (检索,2K tokens)
```

### 2. 无状态约束

#### 约束描述

LLM 本身不保存状态:
- 每次推理都是全新的
- 没有会话的概念
- 上下文必须显式提供

**对比**:
```javascript
// 传统有状态服务
session.set('user_preference', 'dark_mode')
// 下次请求自动可用

// LLM 无状态
// 每次都要提供完整上下文
const context = buildContext(userId)
llm.generate(context + newMessage)
```

#### 架构影响

**问题**: 如何在无状态模型上构建有状态应用?

**解决策略**:

1. **外部持久化**

```javascript
// 每次对话后保存状态
async function handleMessage(userId: string, message: string) {
  // 1. 加载历史状态
  const history = await afs.read(`/context/history/${userId}`)
  
  // 2. 构建上下文
  const context = buildContext(history, message)
  
  // 3. 生成响应
  const response = await llm.generate(context)
  
  // 4. 保存新状态
  await afs.write(`/context/history/${userId}`, 
    JSON.stringify({ message, response }), 
    { append: true }
  )
  
  return response
}
```

2. **会话管理**

```javascript
class SessionManager {
  private sessions = new Map<string, Session>()
  
  async getSession(id: string): Promise<Session> {
    if (!this.sessions.has(id)) {
      // 从持久化存储恢复
      const history = await afs.read(`/context/history/session_${id}`)
      const memory = await afs.read(`/context/memory/session_${id}`)
      this.sessions.set(id, new Session({ history, memory }))
    }
    return this.sessions.get(id)!
  }
  
  async saveSession(id: string) {
    const session = this.sessions.get(id)
    if (session) {
      await afs.write(`/context/history/session_${id}`, session.history)
      await afs.write(`/context/memory/session_${id}`, session.memory)
    }
  }
}
```

3. **增量状态同步**

```javascript
// 不是每次都保存完整状态
await afs.write(`/context/history/${userId}`, fullHistory) // ❌ 低效

// 而是增量追加
await afs.write(`/context/history/${userId}/messages`, 
  JSON.stringify(newMessage) + '\n', 
  { append: true }
) // ✅ 高效
```

#### 设计模式

**模式 3: 状态快照与恢复**

```javascript
class StatefulAgent {
  async snapshot(): Promise<StateSnapshot> {
    return {
      history: await afs.read('/context/history/agent'),
      memory: await afs.read('/context/memory/agent'),
      scratchpad: await afs.read('/context/pad/agent'),
      timestamp: Date.now()
    }
  }
  
  async restore(snapshot: StateSnapshot) {
    await afs.write('/context/history/agent', snapshot.history)
    await afs.write('/context/memory/agent', snapshot.memory)
    await afs.write('/context/pad/agent', snapshot.scratchpad)
  }
}
```

### 3. 非确定性约束

#### 约束描述

LLM 的输出是概率性的:
- 相同输入可能产生不同输出
- 受采样参数影响(temperature, top_p)
- 无法保证精确重现

**示例**:
```javascript
// 相同的输入
const prompt = "Summarize this article: ..."

// 可能得到不同的输出
const response1 = await llm.generate(prompt, { temperature: 0.7 })
const response2 = await llm.generate(prompt, { temperature: 0.7 })
// response1 !== response2
```

#### 架构影响

**问题**: 如何确保系统的可测试性和可追溯性?

**解决策略**:

1. **记录完整输入输出**

```javascript
interface InferenceLog {
  id: string
  timestamp: string
  model: string
  parameters: {
    temperature: number
    top_p: number
    max_tokens: number
  }
  input: {
    prompt: string
    context: string[]
    metadata: any
  }
  output: {
    text: string
    tokens: number
    finish_reason: string
  }
  provenance: {
    agent: string
    session: string
    task: string
  }
}

async function logInference(log: InferenceLog) {
  await afs.write('/system/logs/inference.jsonl', 
    JSON.stringify(log) + '\n', 
    { append: true }
  )
}
```

2. **确定性模式**

```javascript
// 用于测试和调试
const response = await llm.generate(prompt, {
  temperature: 0,    // 关闭随机性
  seed: 42           // 固定随机种子
})
```

3. **多样本一致性检查**

```javascript
async function robustGenerate(prompt: string, n: number = 3): Promise<string> {
  const responses = await Promise.all(
    Array(n).fill(null).map(() => llm.generate(prompt))
  )
  
  // 选择最一致的响应或投票
  return selectConsistent(responses)
}
```

4. **溯源和回放**

```javascript
async function replay(inferenceId: string): Promise<string> {
  // 读取历史记录
  const log = await afs.read(`/system/logs/inference/${inferenceId}`)
  const { input, parameters } = JSON.parse(log)
  
  // 使用相同的参数重新执行
  const response = await llm.generate(input.prompt, parameters)
  
  // 对比差异
  const diff = compare(response, log.output.text)
  
  return { response, diff }
}
```

#### 设计模式

**模式 4: 验证和纠错**

```javascript
class ValidatedGenerator {
  async generate(prompt: string, validator: (text: string) => boolean) {
    let attempts = 0
    const maxAttempts = 3
    
    while (attempts < maxAttempts) {
      const response = await llm.generate(prompt)
      
      if (validator(response)) {
        return response
      }
      
      attempts++
      prompt = prompt + "\n[Previous attempt was invalid, try again]"
    }
    
    throw new Error('Failed to generate valid response')
  }
}
```

## 次级约束

### 4. 成本约束

**影响**:
- Token 消耗直接关联成本
- 大量调用可能导致高额账单

**策略**:
- 实施 token 预算管理
- 缓存常用响应
- 使用更便宜的模型处理简单任务

### 5. 延迟约束

**影响**:
- 推理时间随 token 数量增加
- 用户体验要求快速响应

**策略**:
- 异步处理长任务
- 流式输出提升感知速度
- 预热常用上下文

### 6. 幻觉约束

**影响**:
- LLM 可能生成不存在的信息
- 影响系统可靠性

**策略**:
- 基于事实的上下文(RAG)
- 输出验证机制
- 人工审核关键决策

## 约束间的相互作用

### Token Window ↔ 状态管理

```
更大的 window → 可以保留更多历史 → 减少外部状态管理复杂度
更小的 window → 必须更频繁地加载/卸载状态 → 增加管理开销
```

### 非确定性 ↔ 成本

```
提高确定性(temperature=0) → 降低创造性 → 可能需要更多迭代 → 增加成本
接受非确定性 → 需要验证和纠错 → 增加验证成本
```

### Token Window ↔ 延迟

```
更大的输入 → 更长的推理时间 → 更高的延迟
压缩上下文 → 减少 token 数量 → 降低延迟但可能损失信息
```

## AFS 如何缓解约束

| 约束 | AFS 解决方案 |
|------|-------------|
| Token Window | Context Constructor 实现选择和压缩 |
| 无状态 | Persistent Context Repository 提供外部状态 |
| 非确定性 | 事务日志记录完整的输入输出 |
| 成本 | 预算管理和缓存机制 |
| 延迟 | 增量加载和流式传输 |
| 幻觉 | Evaluator 实施验证和人工审核 |

## 约束感知的架构决策

### 决策 1: 上下文预算分配

```javascript
const budget = new TokenBudgetManager(100000)

const allocation = budget.allocate({
  system: 1000,     // 固定系统提示
  history: 20000,   // 最近对话
  memory: 10000,    // 相关记忆
  knowledge: 15000, // 检索到的知识
  tools: 5000,      // 工具定义
  working: 49000    // 留给输出
})
```

### 决策 2: 状态持久化策略

```javascript
// 高频操作 → 追加日志
await afs.write('/context/history/messages', message, { append: true })

// 低频操作 → 完整保存
await afs.write('/context/memory/summary', summary)

// 定期操作 → 批量同步
await batchSync('/context/pad/', '/context/memory/')
```

### 决策 3: 确定性级别选择

```javascript
// 创意任务 → 高随机性
const story = await llm.generate(prompt, { temperature: 0.9 })

// 事实任务 → 低随机性
const answer = await llm.generate(prompt, { temperature: 0.1 })

// 测试 → 完全确定
const test = await llm.generate(prompt, { temperature: 0, seed: 42 })
```

## 相关主题

- **[文件系统抽象](abstraction.md)**: 统一接口如何支持约束感知设计
- **[Context Constructor](../pipeline/constructor.md)**: 如何实现 token 预算管理

## 下一步

- **[持久化上下文仓库](../context-repository.md)**: 了解状态管理的具体实现
- **[上下文工程管道](../pipeline.md)**: 学习如何在约束下构建上下文
