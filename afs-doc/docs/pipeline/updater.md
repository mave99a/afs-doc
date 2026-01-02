# Context Updater

> **父主题**: [上下文工程管道](../pipeline.md)

Context Updater 负责将构建的上下文加载到 LLM 的 Token Window,并在推理过程中动态刷新和同步。

## 核心职责

1. **加载(Load)**: 将 Context Manifest 转化为实际内容
2. **注入(Inject)**: 将内容注入到 Token Window
3. **流式传输(Stream)**: 增量式加载大型上下文
4. **刷新(Refresh)**: 运行时更新部分上下文
5. **监控(Monitor)**: 跟踪 Token 使用和窗口状态

## 加载模式

### 1. 批量加载

一次性加载所有上下文:

```javascript
class BatchUpdater {
  async load(manifest: ContextManifest): Promise<LoadedContext> {
    // 并行读取所有文件
    const contents = await Promise.all(
      manifest.entries.map(entry => 
        this.afs.read(entry.path)
      )
    )
    
    // 组装成结构化上下文
    return {
      system: this.buildSystemPrompt(),
      history: this.extractHistory(contents),
      memory: this.extractMemory(contents),
      knowledge: this.extractKnowledge(contents),
      tools: this.extractTools(contents)
    }
  }
}
```

### 2. 流式加载

逐步加载,适合大型上下文:

```javascript
class StreamUpdater {
  async *loadStream(manifest: ContextManifest): AsyncGenerator<ContextChunk> {
    // 按优先级排序
    const sorted = manifest.entries.sort((a, b) => b.priority - a.priority)
    
    for (const entry of sorted) {
      const content = await this.afs.read(entry.path)
      
      yield {
        type: this.determineType(entry.path),
        content: content.data,
        metadata: entry
      }
    }
  }
  
  async load(manifest: ContextManifest): Promise<LoadedContext> {
    const context = this.initializeContext()
    
    for await (const chunk of this.loadStream(manifest)) {
      this.mergeChunk(context, chunk)
    }
    
    return context
  }
}
```

### 3. 懒加载

按需加载,延迟非关键内容:

```javascript
class LazyUpdater {
  async load(manifest: ContextManifest): Promise<LoadedContext> {
    // 立即加载关键部分
    const critical = manifest.entries.filter(e => e.priority >= 8)
    const criticalContext = await this.loadEntries(critical)
    
    // 创建延迟加载器
    const lazyLoader = this.createLazyLoader(
      manifest.entries.filter(e => e.priority < 8)
    )
    
    return {
      ...criticalContext,
      _lazyLoader: lazyLoader,
      async loadMore(category: string) {
        return lazyLoader.load(category)
      }
    }
  }
}
```

## 上下文结构

### LoadedContext 数据结构

```typescript
interface LoadedContext {
  // 系统提示
  system: string
  
  // 对话历史
  history: Message[]
  
  // 结构化记忆
  memory: {
    facts: Fact[]
    episodic: EpisodicMemory[]
    user: UserProfile
  }
  
  // 外部知识
  knowledge: string[]
  
  // 工具定义
  tools: Tool[]
  
  // 元数据
  metadata: {
    totalTokens: number
    loadedAt: string
    manifestId: string
  }
}

interface ContextChunk {
  type: 'system' | 'history' | 'memory' | 'knowledge' | 'tool'
  content: any
  metadata: ManifestEntry
}
```

### 组装策略

```javascript
class ContextAssembler {
  assemble(chunks: ContextChunk[]): LoadedContext {
    const context = this.initializeContext()
    
    // 按类型分组
    const grouped = this.groupByType(chunks)
    
    // 系统提示
    context.system = this.buildSystem(grouped.system)
    
    // 历史记录
    context.history = this.buildHistory(grouped.history)
    
    // 记忆
    context.memory = this.buildMemory(grouped.memory)
    
    // 知识
    context.knowledge = this.buildKnowledge(grouped.knowledge)
    
    // 工具
    context.tools = this.buildTools(grouped.tool)
    
    return context
  }
  
  private buildHistory(chunks: ContextChunk[]): Message[] {
    // 解析并排序历史消息
    const messages = chunks.flatMap(chunk => 
      JSON.parse(chunk.content)
    )
    
    return messages.sort((a, b) => 
      a.timestamp.localeCompare(b.timestamp)
    )
  }
  
  private buildMemory(chunks: ContextChunk[]): Memory {
    const facts: Fact[] = []
    const episodic: EpisodicMemory[] = []
    let user: UserProfile | null = null
    
    for (const chunk of chunks) {
      if (chunk.metadata.path.includes('/fact/')) {
        facts.push(JSON.parse(chunk.content))
      } else if (chunk.metadata.path.includes('/episodic/')) {
        episodic.push(JSON.parse(chunk.content))
      } else if (chunk.metadata.path.includes('/user/')) {
        user = JSON.parse(chunk.content)
      }
    }
    
    return { facts, episodic, user: user! }
  }
}
```

## 注入机制

### 1. 格式化为提示

```javascript
class PromptFormatter {
  format(context: LoadedContext): string {
    const parts: string[] = []
    
    // 系统提示
    parts.push(`# System\n${context.system}\n`)
    
    // 工具定义
    if (context.tools.length > 0) {
      parts.push(`# Available Tools\n${this.formatTools(context.tools)}\n`)
    }
    
    // 用户信息
    if (context.memory.user) {
      parts.push(`# User Profile\n${JSON.stringify(context.memory.user, null, 2)}\n`)
    }
    
    // 相关知识
    if (context.knowledge.length > 0) {
      parts.push(`# Relevant Knowledge\n${context.knowledge.join('\n\n')}\n`)
    }
    
    // 对话历史
    parts.push(`# Conversation History\n${this.formatHistory(context.history)}\n`)
    
    return parts.join('\n---\n\n')
  }
  
  private formatTools(tools: Tool[]): string {
    return tools.map(t => 
      `- ${t.name}: ${t.description}\n  Parameters: ${JSON.stringify(t.parameters)}`
    ).join('\n')
  }
  
  private formatHistory(history: Message[]): string {
    return history.map(m => 
      `[${m.role}]: ${m.content}`
    ).join('\n')
  }
}
```

### 2. 结构化注入

```javascript
// 使用结构化输入(如 OpenAI 的 messages API)
function injectStructured(context: LoadedContext): ChatCompletionMessage[] {
  const messages: ChatCompletionMessage[] = []
  
  // 系统消息
  messages.push({
    role: 'system',
    content: context.system
  })
  
  // 工具定义
  if (context.tools.length > 0) {
    messages.push({
      role: 'system',
      content: `Available tools:\n${JSON.stringify(context.tools)}`
    })
  }
  
  // 历史消息
  messages.push(...context.history)
  
  return messages
}
```

## 动态刷新

### 1. 部分更新

```javascript
class DynamicUpdater {
  private currentContext: LoadedContext
  
  async refresh(category: string, newQuery?: string): Promise<void> {
    // 重新构建该类别的上下文
    const constructor = new ContextConstructor(this.afs, this.budget)
    const newManifest = await constructor.build({
      query: newQuery || this.currentContext.metadata.query,
      categories: [category]
    })
    
    // 加载新内容
    const newContent = await this.load(newManifest)
    
    // 更新当前上下文
    this.merge(this.currentContext, newContent, category)
  }
  
  private merge(current: LoadedContext, new: LoadedContext, category: string) {
    switch (category) {
      case 'history':
        current.history = new.history
        break
      case 'memory':
        current.memory = new.memory
        break
      case 'knowledge':
        current.knowledge = new.knowledge
        break
    }
    
    // 更新元数据
    current.metadata.totalTokens = this.calculateTokens(current)
    current.metadata.lastRefreshed = new Date().toISOString()
  }
}
```

### 2. 增量更新

```javascript
async function incrementalUpdate(
  context: LoadedContext,
  newMessage: Message
): Promise<LoadedContext> {
  // 添加新消息到历史
  context.history.push(newMessage)
  
  // 如果超出窗口,移除最早的消息
  const maxHistory = 50
  if (context.history.length > maxHistory) {
    context.history = context.history.slice(-maxHistory)
  }
  
  // 更新 token 计数
  context.metadata.totalTokens += estimateTokens(newMessage.content)
  
  return context
}
```

### 3. 自适应刷新

```javascript
class AdaptiveUpdater {
  async monitor(context: LoadedContext, threshold: number = 0.9): Promise<void> {
    setInterval(async () => {
      const utilization = context.metadata.totalTokens / this.budget.total
      
      if (utilization > threshold) {
        // Token 使用率过高,压缩历史
        await this.compressHistory(context)
      }
      
      // 检查内容新鲜度
      const staleness = this.checkStaleness(context)
      if (staleness.some(s => s.score < 0.5)) {
        // 有过时内容,刷新
        await this.refresh('knowledge')
      }
    }, 60000) // 每分钟检查
  }
  
  private async compressHistory(context: LoadedContext): Promise<void> {
    // 摘要旧消息
    const oldMessages = context.history.slice(0, -10)
    const summary = await llm.generate(`Summarize: ${JSON.stringify(oldMessages)}`)
    
    // 替换为摘要
    context.history = [
      { role: 'system', content: `Previous conversation summary: ${summary}` },
      ...context.history.slice(-10)
    ]
    
    context.metadata.totalTokens = this.calculateTokens(context)
  }
}
```

## Token 监控

### 实时跟踪

```javascript
class TokenMonitor {
  private usage: TokenUsage = {
    system: 0,
    history: 0,
    memory: 0,
    knowledge: 0,
    tools: 0,
    total: 0
  }
  
  track(context: LoadedContext) {
    this.usage.system = estimateTokens(context.system)
    this.usage.history = estimateTokens(JSON.stringify(context.history))
    this.usage.memory = estimateTokens(JSON.stringify(context.memory))
    this.usage.knowledge = estimateTokens(context.knowledge.join('\n'))
    this.usage.tools = estimateTokens(JSON.stringify(context.tools))
    this.usage.total = Object.values(this.usage).reduce((sum, v) => sum + v, 0)
    
    return this.usage
  }
  
  alert(threshold: number = 0.9) {
    const utilization = this.usage.total / this.budget.total
    
    if (utilization > threshold) {
      console.warn(`Token usage: ${this.usage.total}/${this.budget.total} (${(utilization * 100).toFixed(1)}%)`)
      return true
    }
    
    return false
  }
}
```

### 可视化

```javascript
function visualizeTokenUsage(usage: TokenUsage, budget: number) {
  console.log('\n=== Token Usage ===')
  
  const categories = ['system', 'history', 'memory', 'knowledge', 'tools']
  for (const cat of categories) {
    const tokens = usage[cat]
    const percent = (tokens / budget * 100).toFixed(1)
    const bar = '█'.repeat(Math.floor(tokens / budget * 50))
    console.log(`${cat.padEnd(10)}: ${bar} ${tokens} (${percent}%)`)
  }
  
  console.log('─'.repeat(60))
  const totalPercent = (usage.total / budget * 100).toFixed(1)
  console.log(`Total: ${usage.total}/${budget} (${totalPercent}%)`)
}
```

## 多会话管理

### 会话隔离

```javascript
class SessionManager {
  private sessions = new Map<string, LoadedContext>()
  
  async getOrCreate(sessionId: string): Promise<LoadedContext> {
    if (!this.sessions.has(sessionId)) {
      const context = await this.loadSession(sessionId)
      this.sessions.set(sessionId, context)
    }
    
    return this.sessions.get(sessionId)!
  }
  
  async update(sessionId: string, message: Message): Promise<void> {
    const context = await this.getOrCreate(sessionId)
    await incrementalUpdate(context, message)
  }
  
  async save(sessionId: string): Promise<void> {
    const context = this.sessions.get(sessionId)
    if (context) {
      await this.persistSession(sessionId, context)
    }
  }
  
  dispose(sessionId: string): void {
    this.sessions.delete(sessionId)
  }
}
```

### 跨会话共享

```javascript
async function shareContext(
  fromSessionId: string,
  toSessionId: string,
  category: string
): Promise<void> {
  const fromContext = await sessionManager.getOrCreate(fromSessionId)
  const toContext = await sessionManager.getOrCreate(toSessionId)
  
  // 复制指定类别的上下文
  switch (category) {
    case 'memory':
      toContext.memory = { ...fromContext.memory }
      break
    case 'knowledge':
      toContext.knowledge = [...fromContext.knowledge]
      break
  }
}
```

## 性能优化

### 1. 批量操作

```javascript
// ❌ 逐个读取
for (const entry of manifest.entries) {
  const content = await afs.read(entry.path)
  process(content)
}

// ✅ 批量读取
const contents = await Promise.all(
  manifest.entries.map(e => afs.read(e.path))
)
contents.forEach(process)
```

### 2. 缓存复用

```javascript
class CachedUpdater {
  private cache = new LRUCache<string, any>({ max: 500 })
  
  async load(manifest: ContextManifest): Promise<LoadedContext> {
    const cached: any[] = []
    const toLoad: ManifestEntry[] = []
    
    // 检查缓存
    for (const entry of manifest.entries) {
      const hit = this.cache.get(entry.path)
      if (hit) {
        cached.push(hit)
      } else {
        toLoad.push(entry)
      }
    }
    
    // 只加载未缓存的
    const loaded = await Promise.all(
      toLoad.map(e => this.loadAndCache(e))
    )
    
    return this.assemble([...cached, ...loaded])
  }
  
  private async loadAndCache(entry: ManifestEntry): Promise<any> {
    const content = await this.afs.read(entry.path)
    this.cache.set(entry.path, content)
    return content
  }
}
```

### 3. 预热

```javascript
async function preheatContext(sessionId: string): Promise<void> {
  // 后台预加载可能需要的上下文
  const constructor = new ContextConstructor(afs, budget)
  const manifest = await constructor.build({
    sessionId,
    query: '', // 通用上下文
    categories: ['memory', 'knowledge']
  })
  
  // 加载到缓存
  const updater = new CachedUpdater(afs)
  await updater.load(manifest)
}
```

## 相关主题

- **[Context Constructor](constructor.md)**: 构建 Context Manifest
- **[Context Evaluator](evaluator.md)**: 处理更新后的输出

## 下一步

- **[Context Evaluator](evaluator.md)**: 学习如何验证和反馈
- **[AIGNE 实现](../implementation.md)**: 查看 Updater 的具体实现
