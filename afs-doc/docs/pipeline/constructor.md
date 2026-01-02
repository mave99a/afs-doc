# Context Constructor

> **父主题**: [上下文工程管道](../pipeline.md)

Context Constructor 负责从持久化仓库中选择、排序和压缩上下文,构建适合 LLM 推理的输入。

## 核心职责

1. **检索(Retrieval)**: 从仓库中查找候选上下文
2. **排序(Ranking)**: 按相关性和重要性排序
3. **预算管理(Budgeting)**: 在 Token 预算内选择
4. **压缩(Compression)**: 优化内容以减少 Token 消耗
5. **组装(Assembly)**: 构建最终的上下文清单

## 检索策略

### 1. 关键词检索

```javascript
async function keywordRetrieval(query: string): Promise<Entry[]> {
  // 提取关键词
  const keywords = extractKeywords(query)
  
  // 在 AFS 中搜索
  const results = await afs.search('/context', keywords.join(' OR '))
  
  return results
}
```

### 2. 语义检索

```javascript
async function semanticRetrieval(query: string): Promise<Entry[]> {
  // 生成查询嵌入
  const queryEmbedding = await embedModel.encode(query)
  
  // 在向量数据库中检索
  const results = await vectorDB.search(queryEmbedding, { topK: 20 })
  
  // 转换为 AFS 路径
  return results.map(r => ({ path: r.metadata.afsPath, score: r.score }))
}
```

### 3. 混合检索

```javascript
async function hybridRetrieval(query: string): Promise<Entry[]> {
  // 并行执行多种检索
  const [keyword, semantic, recent] = await Promise.all([
    keywordRetrieval(query),
    semanticRetrieval(query),
    recentRetrieval(query)
  ])
  
  // 合并和去重
  return mergeAndDeduplicate([keyword, semantic, recent])
}
```

### 4. 时间感知检索

```javascript
async function timeAwareRetrieval(query: string): Promise<Entry[]> {
  const results = await semanticRetrieval(query)
  
  // 根据时间衰减调整分数
  const now = Date.now()
  return results.map(r => ({
    ...r,
    score: r.score * timeDecayFactor(now - r.metadata.createdAt)
  }))
}

function timeDecayFactor(ageMs: number): number {
  const days = ageMs / (24 * 60 * 60 * 1000)
  return Math.exp(-days / 30)  // 30 天半衰期
}
```

## 排序算法

### 1. 相关性排序

```javascript
function relevanceRanking(
  candidates: Entry[],
  query: string
): Entry[] {
  return candidates.sort((a, b) => {
    const scoreA = calculateRelevance(a, query)
    const scoreB = calculateRelevance(b, query)
    return scoreB - scoreA
  })
}

function calculateRelevance(entry: Entry, query: string): number {
  let score = 0
  
  // 语义相似度
  score += entry.semanticScore * 0.5
  
  // 关键词匹配
  score += keywordMatchScore(entry.content, query) * 0.3
  
  // 元数据信号
  score += entry.metadata.confidence * 0.1
  score += entry.metadata.accessCount * 0.05
  score += timeDecayFactor(Date.now() - entry.metadata.updatedAt) * 0.05
  
  return score
}
```

### 2. 多目标排序

```javascript
function multiObjectiveRanking(
  candidates: Entry[],
  weights: { relevance: number, recency: number, diversity: number }
): Entry[] {
  return candidates.sort((a, b) => {
    const scoreA = 
      a.relevance * weights.relevance +
      a.recency * weights.recency +
      a.diversity * weights.diversity
    
    const scoreB = 
      b.relevance * weights.relevance +
      b.recency * weights.recency +
      b.diversity * weights.diversity
    
    return scoreB - scoreA
  })
}
```

### 3. 学习排序 (Learning to Rank)

```javascript
class LearnedRanker {
  private model: RankingModel
  
  async train(trainingData: { query: string, relevantDocs: string[] }[]) {
    // 训练排序模型
    this.model = await trainModel(trainingData)
  }
  
  rank(candidates: Entry[], query: string): Entry[] {
    // 使用模型预测相关性
    const scored = candidates.map(c => ({
      ...c,
      score: this.model.predict(extractFeatures(c, query))
    }))
    
    return scored.sort((a, b) => b.score - a.score)
  }
}
```

## 预算管理

### Token 预算分配

```javascript
class TokenBudgetAllocator {
  constructor(private totalBudget: number) {}
  
  allocate(categories: string[]): Map<string, number> {
    const allocation = new Map<string, number>()
    
    // 固定分配
    allocation.set('system', 1000)
    allocation.set('tools', 2000)
    
    // 动态分配
    const remaining = this.totalBudget - 3000
    allocation.set('history', Math.floor(remaining * 0.4))
    allocation.set('memory', Math.floor(remaining * 0.3))
    allocation.set('knowledge', Math.floor(remaining * 0.3))
    
    return allocation
  }
  
  async selectWithinBudget(
    candidates: Entry[],
    budget: number
  ): Promise<Entry[]> {
    const selected: Entry[] = []
    let usedTokens = 0
    
    for (const candidate of candidates) {
      const tokens = await this.estimateTokens(candidate)
      
      if (usedTokens + tokens <= budget) {
        selected.push(candidate)
        usedTokens += tokens
      } else {
        break
      }
    }
    
    return selected
  }
  
  async estimateTokens(entry: Entry): Promise<number> {
    // 缓存的估计值
    if (entry.metadata.estimatedTokens) {
      return entry.metadata.estimatedTokens
    }
    
    // 粗略估计: 1 token ≈ 4 chars
    const charCount = entry.metadata.size || (await afs.read(entry.path)).data.length
    return Math.ceil(charCount / 4)
  }
}
```

### 背包问题求解

```javascript
function knapsackSelection(
  candidates: Entry[],
  budget: number
): Entry[] {
  // 动态规划解决 0-1 背包问题
  const n = candidates.length
  const dp: number[][] = Array(n + 1).fill(null).map(() => Array(budget + 1).fill(0))
  
  for (let i = 1; i <= n; i++) {
    const item = candidates[i - 1]
    const tokens = item.metadata.estimatedTokens || 100
    const value = item.score
    
    for (let w = 0; w <= budget; w++) {
      if (tokens <= w) {
        dp[i][w] = Math.max(
          dp[i - 1][w],
          dp[i - 1][w - tokens] + value
        )
      } else {
        dp[i][w] = dp[i - 1][w]
      }
    }
  }
  
  // 回溯找到选中的项
  const selected: Entry[] = []
  let w = budget
  for (let i = n; i > 0; i--) {
    if (dp[i][w] !== dp[i - 1][w]) {
      selected.push(candidates[i - 1])
      w -= candidates[i - 1].metadata.estimatedTokens || 100
    }
  }
  
  return selected.reverse()
}
```

## 压缩策略

### 1. 摘要压缩

```javascript
async function summarizeCompress(content: string, ratio: number): Promise<string> {
  const targetLength = Math.floor(content.length * ratio)
  
  const summary = await llm.generate(`
    Summarize the following content to approximately ${targetLength} characters:
    
    ${content}
  `)
  
  return summary
}
```

### 2. 提取式压缩

```javascript
function extractiveCompress(content: string, ratio: number): string {
  const sentences = content.split(/[.!?]+/)
  const scored = sentences.map(s => ({
    text: s,
    score: calculateImportance(s, content)
  }))
  
  scored.sort((a, b) => b.score - a.score)
  
  const targetCount = Math.floor(sentences.length * ratio)
  const selected = scored.slice(0, targetCount)
  
  // 恢复原始顺序
  selected.sort((a, b) => 
    content.indexOf(a.text) - content.indexOf(b.text)
  )
  
  return selected.map(s => s.text).join('. ')
}
```

### 3. 分层压缩

```javascript
async function hierarchicalCompress(
  entries: Entry[],
  budget: number
): Promise<Entry[]> {
  let compressed = [...entries]
  let totalTokens = sumTokens(compressed)
  
  while (totalTokens > budget) {
    // 找到最长的条目
    const longest = maxBy(compressed, e => e.metadata.estimatedTokens)
    
    // 压缩它
    const content = await afs.read(longest.path)
    const summarized = await summarizeCompress(content.data, 0.5)
    
    // 更新条目
    longest.content = summarized
    longest.metadata.estimatedTokens = Math.ceil(longest.metadata.estimatedTokens * 0.5)
    longest.metadata.compressed = true
    
    totalTokens = sumTokens(compressed)
  }
  
  return compressed
}
```

## 构建流程

### 完整实现

```typescript
class ContextConstructor {
  constructor(
    private afs: AFS,
    private budget: TokenBudget,
    private options: ConstructorOptions = {}
  ) {}
  
  async build(request: ConstructRequest): Promise<ContextManifest> {
    // 1. 检索候选
    const candidates = await this.retrieve(request.query)
    console.log(`Retrieved ${candidates.length} candidates`)
    
    // 2. 排序
    const ranked = await this.rank(candidates, request.query)
    console.log(`Ranked candidates`)
    
    // 3. 预算分配
    const allocation = this.allocateBudget(request)
    console.log(`Budget allocation:`, allocation)
    
    // 4. 按类别选择
    const selected = await this.selectByCategory(ranked, allocation)
    console.log(`Selected ${selected.length} entries`)
    
    // 5. 压缩(如需要)
    const compressed = await this.compress(selected, this.budget.total)
    console.log(`Compressed to ${sumTokens(compressed)} tokens`)
    
    // 6. 构建清单
    const manifest = this.buildManifest(compressed, request)
    
    // 7. 记录追踪信息
    if (this.options.trace) {
      manifest.trace = {
        retrieved: candidates.length,
        ranked: ranked.length,
        selected: selected.length,
        compressed: compressed.length,
        finalTokens: sumTokens(compressed)
      }
    }
    
    return manifest
  }
  
  private async retrieve(query: string): Promise<Entry[]> {
    switch (this.options.retrievalStrategy) {
      case 'keyword':
        return keywordRetrieval(query)
      case 'semantic':
        return semanticRetrieval(query)
      case 'hybrid':
      default:
        return hybridRetrieval(query)
    }
  }
  
  private async rank(candidates: Entry[], query: string): Promise<Entry[]> {
    switch (this.options.rankingStrategy) {
      case 'relevance':
        return relevanceRanking(candidates, query)
      case 'multi-objective':
        return multiObjectiveRanking(candidates, this.options.rankingWeights!)
      case 'learned':
        return this.learnedRanker!.rank(candidates, query)
      default:
        return relevanceRanking(candidates, query)
    }
  }
  
  private allocateBudget(request: ConstructRequest): Map<string, number> {
    const allocator = new TokenBudgetAllocator(this.budget.total)
    return allocator.allocate(request.categories || ['history', 'memory', 'knowledge'])
  }
  
  private async selectByCategory(
    ranked: Entry[],
    allocation: Map<string, number>
  ): Promise<Entry[]> {
    const selected: Entry[] = []
    
    for (const [category, budget] of allocation) {
      const categoryEntries = ranked.filter(e => 
        e.path.includes(`/${category}/`)
      )
      
      const categorySelected = await new TokenBudgetAllocator(budget)
        .selectWithinBudget(categoryEntries, budget)
      
      selected.push(...categorySelected)
    }
    
    return selected
  }
  
  private async compress(
    entries: Entry[],
    budget: number
  ): Promise<Entry[]> {
    const totalTokens = sumTokens(entries)
    
    if (totalTokens <= budget) {
      return entries
    }
    
    return hierarchicalCompress(entries, budget)
  }
  
  private buildManifest(
    entries: Entry[],
    request: ConstructRequest
  ): ContextManifest {
    return {
      id: generateId(),
      query: request.query,
      sessionId: request.sessionId,
      entries: entries.map((e, i) => ({
        path: e.path,
        priority: entries.length - i,
        estimatedTokens: e.metadata.estimatedTokens!,
        compressed: e.metadata.compressed || false
      })),
      totalTokens: sumTokens(entries),
      budget: this.budget.total,
      utilization: sumTokens(entries) / this.budget.total,
      timestamp: new Date().toISOString()
    }
  }
}
```

### 使用示例

```javascript
const constructor = new ContextConstructor(afs, {
  total: 100000,
  allocation: {
    system: 1000,
    tools: 2000,
    history: 30000,
    memory: 20000,
    knowledge: 20000,
    working: 27000
  }
}, {
  retrievalStrategy: 'hybrid',
  rankingStrategy: 'multi-objective',
  rankingWeights: {
    relevance: 0.5,
    recency: 0.3,
    diversity: 0.2
  },
  trace: true
})

const manifest = await constructor.build({
  query: "如何使用 AFS 的内存管理?",
  sessionId: "session_123",
  userId: "user_456",
  categories: ['history', 'memory', 'knowledge']
})

console.log(manifest)
```

## 优化技巧

### 1. 缓存检索结果

```javascript
class CachedConstructor extends ContextConstructor {
  private cache = new LRUCache<string, Entry[]>({ max: 1000 })
  
  protected async retrieve(query: string): Promise<Entry[]> {
    const cached = this.cache.get(query)
    if (cached) return cached
    
    const results = await super.retrieve(query)
    this.cache.set(query, results)
    return results
  }
}
```

### 2. 并行处理

```javascript
async function parallelBuild(
  constructor: ContextConstructor,
  requests: ConstructRequest[]
): Promise<ContextManifest[]> {
  return Promise.all(requests.map(r => constructor.build(r)))
}
```

### 3. 增量构建

```javascript
async function incrementalBuild(
  constructor: ContextConstructor,
  baseManifest: ContextManifest,
  additionalQuery: string,
  additionalBudget: number
): Promise<ContextManifest> {
  // 基于已有的 manifest 增量添加
  const additional = await constructor.build({
    query: additionalQuery,
    budget: additionalBudget,
    exclude: baseManifest.entries.map(e => e.path)
  })
  
  return mergeManifests(baseManifest, additional)
}
```

## 相关主题

- **[Context Updater](updater.md)**: 加载构建的上下文
- **[设计约束](../architecture/constraints.md)**: 理解 Token Window 约束

## 下一步

- **[Context Updater](updater.md)**: 学习如何加载构建的上下文
- **[Context Evaluator](evaluator.md)**: 了解如何根据反馈优化构建策略
