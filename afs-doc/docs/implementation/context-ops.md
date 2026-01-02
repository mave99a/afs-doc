# 上下文操作实现

> **父主题**: [AIGNE 框架实现](../implementation.md)

本文档介绍上下文工程管道三大组件(Constructor、Updater、Evaluator)在 AIGNE 框架中的具体实现。

## Constructor 实现

```typescript
import { AFS } from '@aigne/afs'

export class ContextConstructor {
  constructor(
    private afs: AFS,
    private config: ConstructorConfig
  ) {}
  
  async build(request: BuildRequest): Promise<ContextManifest> {
    // 1. 检索候选
    const candidates = await this.retrieve(request)
    
    // 2. 排序
    const ranked = await this.rank(candidates, request.query)
    
    // 3. 预算分配
    const budget = this.allocateBudget(request)
    
    // 4. 选择
    const selected = await this.select(ranked, budget)
    
    // 5. 压缩
    const compressed = await this.compress(selected, budget.total)
    
    // 6. 生成清单
    return this.toManifest(compressed, request)
  }
  
  private async retrieve(request: BuildRequest): Promise<Candidate[]> {
    const results: Candidate[] = []
    
    // 检索历史
    if (request.sessionId) {
      const history = await this.afs.search(
        `/context/history`,
        `session:${request.sessionId}`
      )
      results.push(...history.map(h => ({ ...h, category: 'history' })))
    }
    
    // 检索记忆
    if (request.userId) {
      const memory = await this.afs.list(`/context/memory/user/${request.userId}`)
      results.push(...memory.map(m => ({ ...m, category: 'memory' })))
    }
    
    // 语义检索知识
    const knowledge = await this.semanticSearch(request.query)
    results.push(...knowledge.map(k => ({ ...k, category: 'knowledge' })))
    
    return results
  }
  
  private async rank(candidates: Candidate[], query: string): Promise<Candidate[]> {
    for (const candidate of candidates) {
      candidate.score = this.calculateScore(candidate, query)
    }
    
    return candidates.sort((a, b) => b.score - a.score)
  }
  
  private calculateScore(candidate: Candidate, query: string): number {
    let score = 0
    
    // 语义相似度
    score += candidate.semanticScore * 0.5
    
    // 时间衰减
    const age = Date.now() - new Date(candidate.metadata.updatedAt).getTime()
    const dayAge = age / (24 * 60 * 60 * 1000)
    score += Math.exp(-dayAge / 30) * 0.3
    
    // 置信度
    score += (candidate.metadata.confidence || 0.5) * 0.2
    
    return score
  }
}
```

## Updater 实现

```typescript
export class ContextUpdater {
  constructor(private afs: AFS) {}
  
  async load(manifest: ContextManifest): Promise<LoadedContext> {
    // 并行读取所有条目
    const contents = await Promise.all(
      manifest.entries.map(entry => this.loadEntry(entry))
    )
    
    // 组装上下文
    return this.assemble(contents, manifest)
  }
  
  private async loadEntry(entry: ManifestEntry): Promise<LoadedEntry> {
    const content = await this.afs.read(entry.path)
    
    return {
      path: entry.path,
      content: content.data,
      metadata: entry,
      category: this.inferCategory(entry.path)
    }
  }
  
  private assemble(entries: LoadedEntry[], manifest: ContextManifest): LoadedContext {
    const context: LoadedContext = {
      system: this.buildSystemPrompt(),
      history: [],
      memory: { facts: [], episodic: [], user: null },
      knowledge: [],
      tools: [],
      metadata: {
        manifestId: manifest.id,
        totalTokens: manifest.totalTokens,
        loadedAt: new Date().toISOString()
      }
    }
    
    for (const entry of entries) {
      switch (entry.category) {
        case 'history':
          const messages = JSON.parse(entry.content)
          context.history.push(...messages)
          break
          
        case 'memory':
          const memory = JSON.parse(entry.content)
          if (entry.path.includes('/fact/')) {
            context.memory.facts.push(memory)
          } else if (entry.path.includes('/episodic/')) {
            context.memory.episodic.push(memory)
          } else if (entry.path.includes('/user/')) {
            context.memory.user = memory
          }
          break
          
        case 'knowledge':
          context.knowledge.push(entry.content)
          break
          
        case 'tool':
          context.tools.push(JSON.parse(entry.content))
          break
      }
    }
    
    return context
  }
  
  async refresh(context: LoadedContext, category: string): Promise<void> {
    // 重新加载指定类别
    const manifest = await this.constructor.build({
      query: context.metadata.query,
      categories: [category]
    })
    
    const newContent = await this.load(manifest)
    
    // 合并到现有上下文
    this.merge(context, newContent, category)
  }
}
```

## Evaluator 实现

```typescript
export class ContextEvaluator {
  private validators: Validator[]
  private extractors: Extractor[]
  
  constructor(
    private afs: AFS,
    config: EvaluatorConfig
  ) {
    this.validators = this.initValidators(config.validators)
    this.extractors = this.initExtractors(config.extractors)
  }
  
  async process(request: EvaluateRequest): Promise<EvaluationResult> {
    // 1. 验证
    const validationResults = await this.validate(request)
    
    // 2. 提取
    const extracted = await this.extract(request)
    
    // 3. 更新仓库
    await this.updateRepository(request, extracted, validationResults)
    
    // 4. 审计
    await this.audit(request, validationResults, extracted)
    
    return {
      validated: validationResults.every(r => r.passed),
      confidence: this.avgConfidence(validationResults),
      extracted,
      validationResults
    }
  }
  
  private async validate(request: EvaluateRequest): Promise<ValidationResult[]> {
    return Promise.all(
      this.validators.map(v => 
        v.validate(request.output, request.input, request.context)
      )
    )
  }
  
  private async extract(request: EvaluateRequest): Promise<ExtractedInfo> {
    const results = await Promise.all(
      this.extractors.map(e => 
        e.extract(request.output, request.context)
      )
    )
    
    return {
      facts: results[0] as Fact[],
      intent: results[1] as Intent,
      sentiment: results[2] as Sentiment
    }
  }
  
  private async updateRepository(
    request: EvaluateRequest,
    extracted: ExtractedInfo,
    validationResults: ValidationResult[]
  ): Promise<void> {
    // 更新历史
    await this.afs.write(
      `/context/history/${request.sessionId}/messages.jsonl`,
      JSON.stringify({
        role: 'user',
        content: request.input,
        timestamp: new Date().toISOString()
      }) + '\n',
      { append: true }
    )
    
    await this.afs.write(
      `/context/history/${request.sessionId}/messages.jsonl`,
      JSON.stringify({
        role: 'assistant',
        content: request.output,
        timestamp: new Date().toISOString(),
        metadata: {
          confidence: this.avgConfidence(validationResults)
        }
      }) + '\n',
      { append: true }
    )
    
    // 更新记忆 (仅高置信度事实)
    const verifiedFacts = extracted.facts.filter(f => f.confidence > 0.8)
    for (const fact of verifiedFacts) {
      await this.afs.write(
        `/context/memory/fact/${fact.category}/${fact.id}.json`,
        JSON.stringify(fact)
      )
    }
  }
  
  private async audit(
    request: EvaluateRequest,
    validationResults: ValidationResult[],
    extracted: ExtractedInfo
  ): Promise<void> {
    await this.afs.write(
      '/system/logs/evaluation.jsonl',
      JSON.stringify({
        timestamp: new Date().toISOString(),
        input: request.input,
        output: request.output,
        validation: validationResults,
        extracted,
        sessionId: request.sessionId
      }) + '\n',
      { append: true }
    )
  }
}
```

## 相关主题

- **[AFS 模块架构](afs-module.md)**: 底层模块实现
- **[上下文工程管道](../pipeline.md)**: 管道的概念和设计

## 下一步

- **[实战案例](../use-cases.md)**: 查看完整的使用示例
- **[最佳实践](../best-practices.md)**: 学习优化和调试技巧
