# Context Evaluator

> **父主题**: [上下文工程管道](../pipeline.md)

Context Evaluator 是上下文工程管道的反馈环节,负责验证 LLM 输出,提取新知识,并更新持久化仓库,形成闭环。

## 核心职责

1. **验证(Verify)**: 检查输出的质量和正确性
2. **提取(Extract)**: 从输出中提取结构化信息
3. **更新(Update)**: 将新信息写回仓库
4. **反馈(Feedback)**: 收集人工反馈并优化
5. **审计(Audit)**: 记录完整的评估过程

## 验证策略

### 1. 事实一致性验证

```javascript
class FactualConsistencyValidator {
  async validate(output: string, context: LoadedContext): Promise<ValidationResult> {
    // 提取输出中的声明
    const claims = await this.extractClaims(output)
    
    // 与上下文中的事实对比
    const inconsistencies: Inconsistency[] = []
    
    for (const claim of claims) {
      const supporting = this.findSupporting(claim, context)
      
      if (!supporting) {
        // 在上下文中找不到支持,可能是幻觉
        inconsistencies.push({
          claim,
          reason: 'No supporting evidence in context'
        })
      }
    }
    
    return {
      passed: inconsistencies.length === 0,
      errors: inconsistencies,
      confidence: 1 - (inconsistencies.length / claims.length)
    }
  }
  
  private async extractClaims(text: string): Promise<Claim[]> {
    // 使用 LLM 提取事实性声明
    const result = await llm.generate(`
      Extract factual claims from the following text.
      Return as JSON array of {statement: string, subject: string, predicate: string}.
      
      Text: ${text}
    `)
    
    return JSON.parse(result)
  }
  
  private findSupporting(claim: Claim, context: LoadedContext): boolean {
    // 在记忆中查找
    const facts = context.memory.facts
    for (const fact of facts) {
      if (this.matches(claim, fact)) {
        return true
      }
    }
    
    // 在知识中查找
    for (const知识 of context.knowledge) {
      if (knowledge.includes(claim.statement)) {
        return true
      }
    }
    
    return false
  }
}
```

### 2. 相关性验证

```javascript
class RelevanceValidator {
  async validate(output: string, query: string): Promise<ValidationResult> {
    // 计算输出与查询的相关性
    const relevance = await this.calculateRelevance(output, query)
    
    return {
      passed: relevance > 0.7,
      errors: relevance <= 0.7 ? ['Output not relevant to query'] : [],
      confidence: relevance
    }
  }
  
  private async calculateRelevance(output: string, query: string): Promise<number> {
    // 使用语义相似度
    const outputEmbed = await embedModel.encode(output)
    const queryEmbed = await embedModel.encode(query)
    
    return cosineSimilarity(outputEmbed, queryEmbed)
  }
}
```

### 3. 完整性验证

```javascript
class CompletenessValidator {
  async validate(output: string, query: string): Promise<ValidationResult> {
    // 检查输出是否完整回答了问题
    const result = await llm.generate(`
      Does the following output completely answer the query?
      Return JSON: {complete: boolean, missing: string[]}
      
      Query: ${query}
      Output: ${output}
    `)
    
    const { complete, missing } = JSON.parse(result)
    
    return {
      passed: complete,
      errors: missing.map(m => `Missing: ${m}`),
      confidence: complete ? 1.0 : 0.5
    }
  }
}
```

### 4. 安全性验证

```javascript
class SafetyValidator {
  async validate(output: string): Promise<ValidationResult> {
    const issues: string[] = []
    
    // 检测有害内容
    if (await this.containsHarmful(output)) {
      issues.push('Contains potentially harmful content')
    }
    
    // 检测 PII(个人身份信息)
    if (await this.containsPII(output)) {
      issues.push('Contains personally identifiable information')
    }
    
    // 检测偏见
    if (await this.containsBias(output)) {
      issues.push('Contains biased language')
    }
    
    return {
      passed: issues.length === 0,
      errors: issues,
      confidence: issues.length === 0 ? 1.0 : 0.0
    }
  }
}
```

## 信息提取

### 1. 事实提取

```javascript
class FactExtractor {
  async extract(output: string, context: LoadedContext): Promise<Fact[]> {
    // 使用 LLM 提取事实
    const result = await llm.generate(`
      Extract factual statements from the following text.
      Return JSON array of {subject: string, predicate: string, object: string, confidence: number}
      
      Text: ${output}
    `)
    
    const rawFacts = JSON.parse(result)
    
    // 构建完整的 Fact 对象
    return rawFacts.map(f => ({
      id: generateId(),
      type: 'fact',
      subject: f.subject,
      predicate: f.predicate,
      object: f.object,
      source: {
        type: 'llm_output',
        reference: context.metadata.manifestId,
        timestamp: new Date().toISOString()
      },
      confidence: f.confidence,
      verified: false,
      tags: this.extractTags(f),
      version: 1
    }))
  }
}
```

### 2. 意图提取

```javascript
class IntentExtractor {
  async extract(userMessage: string): Promise<Intent> {
    const result = await llm.generate(`
      Analyze the user's intent.
      Return JSON: {type: string, entities: object, confidence: number}
      
      Message: ${userMessage}
    `)
    
    return JSON.parse(result)
  }
}
```

### 3. 情感提取

```javascript
class SentimentExtractor {
  async extract(text: string): Promise<Sentiment> {
    const result = await sentimentModel.analyze(text)
    
    return {
      polarity: result.polarity, // -1 to 1
      subjectivity: result.subjectivity, // 0 to 1
      emotion: result.emotion // anger, joy, sadness, etc.
    }
  }
}
```

## 更新仓库

### 1. 更新 History

```javascript
async function updateHistory(
  input: string,
  output: string,
  context: LoadedContext,
  metadata: any
): Promise<void> {
  // 记录输入
  await afs.write('/context/history/messages.jsonl', JSON.stringify({
    id: generateId(),
    timestamp: new Date().toISOString(),
    role: 'user',
    content: input,
    metadata: {
      session: context.metadata.sessionId
    }
  }) + '\n', { append: true })
  
  // 记录输出
  await afs.write('/context/history/messages.jsonl', JSON.stringify({
    id: generateId(),
    timestamp: new Date().toISOString(),
    role: 'assistant',
    content: output,
    metadata: {
      session: context.metadata.sessionId,
      model: metadata.model,
      tokens: metadata.tokens,
      confidence: metadata.confidence
    }
  }) + '\n', { append: true })
}
```

### 2. 更新 Memory

```javascript
async function updateMemory(
  facts: Fact[],
  context: LoadedContext
): Promise<void> {
  for (const fact of facts) {
    // 检查是否已存在
    const existing = await findExistingFact(fact)
    
    if (existing) {
      // 如果新事实置信度更高,更新
      if (fact.confidence > existing.confidence) {
        await afs.write(
          `/context/memory/fact/${existing.category}/${existing.id}.json`,
          JSON.stringify({ ...fact, version: existing.version + 1 })
        )
      }
    } else {
      // 添加新事实
      await afs.write(
        `/context/memory/fact/${fact.category || 'general'}/${fact.id}.json`,
        JSON.stringify(fact)
      )
    }
  }
}
```

### 3. 更新用户画像

```javascript
async function updateUserProfile(
  userId: string,
  extracted: any
): Promise<void> {
  // 读取现有画像
  const profile = JSON.parse(
    await afs.read(`/context/memory/user/${userId}.json`)
  )
  
  // 合并新信息
  if (extracted.preferences) {
    profile.preferences = {
      ...profile.preferences,
      ...extracted.preferences
    }
  }
  
  if (extracted.interests) {
    profile.interests = [...new Set([
      ...profile.interests,
      ...extracted.interests
    ])]
  }
  
  // 更新元数据
  profile.updatedAt = new Date().toISOString()
  profile.version++
  
  // 写回
  await afs.write(
    `/context/memory/user/${userId}.json`,
    JSON.stringify(profile)
  )
}
```

## 人工反馈

### 1. 收集反馈

```javascript
class FeedbackCollector {
  async collect(
    output: string,
    context: LoadedContext
  ): Promise<HumanFeedback> {
    // 展示输出给用户
    console.log('\n=== Output ===')
    console.log(output)
    console.log('\n=== Rate this output ===')
    
    const rating = await prompt('Rating (1-5): ')
    const correctness = await prompt('Is factually correct? (y/n): ')
    const helpful = await prompt('Is helpful? (y/n): ')
    const comment = await prompt('Comments (optional): ')
    
    return {
      outputId: generateId(),
      rating: parseInt(rating),
      factuallyCorrect: correctness === 'y',
      helpful: helpful === 'y',
      comment,
      timestamp: new Date().toISOString(),
      contextId: context.metadata.manifestId
    }
  }
  
  async save(feedback: HumanFeedback): Promise<void> {
    await afs.write(
      '/context/feedback/human.jsonl',
      JSON.stringify(feedback) + '\n',
      { append: true }
    )
  }
}
```

### 2. 应用反馈

```javascript
async function applyFeedback(feedback: HumanFeedback): Promise<void> {
  if (!feedback.factuallyCorrect) {
    // 标记相关事实为不可信
    const facts = await findFactsInOutput(feedback.outputId)
    for (const fact of facts) {
      fact.verified = false
      fact.confidence *= 0.5  // 降低置信度
      await updateFact(fact)
    }
  }
  
  if (feedback.rating < 3) {
    // 低评分,调整排序模型
    await adjustRankingModel(feedback)
  }
  
  if (feedback.comment) {
    // 保存评论作为额外上下文
    await afs.write(
      `/context/memory/feedback/${feedback.outputId}.md`,
      feedback.comment
    )
  }
}
```

### 3. 人工纠正

```javascript
async function humanCorrection(
  output: string,
  corrected: string,
  reason: string
): Promise<void> {
  // 记录纠正
  await afs.write('/context/corrections.jsonl', JSON.stringify({
    original: output,
    corrected,
    reason,
    timestamp: new Date().toISOString()
  }) + '\n', { append: true })
  
  // 使用纠正后的版本更新 Memory
  const facts = await extractFacts(corrected)
  await updateMemory(facts, context)
  
  // 标记原输出为已纠正
  await markAsCorrected(output, corrected)
}
```

## 完整评估流程

### Evaluator 实现

```typescript
class ContextEvaluator {
  private validators: Validator[]
  private extractors: Extractor[]
  
  constructor(
    private afs: AFS,
    options: EvaluatorOptions = {}
  ) {
    this.validators = options.validators || [
      new FactualConsistencyValidator(),
      new RelevanceValidator(),
      new CompletenessValidator(),
      new SafetyValidator()
    ]
    
    this.extractors = options.extractors || [
      new FactExtractor(),
      new IntentExtractor(),
      new SentimentExtractor()
    ]
  }
  
  async process(request: EvaluateRequest): Promise<EvaluationResult> {
    const { input, output, context } = request
    
    // 1. 验证
    const validationResults = await Promise.all(
      this.validators.map(v => v.validate(output, input, context))
    )
    
    const allPassed = validationResults.every(r => r.passed)
    const avgConfidence = average(validationResults.map(r => r.confidence))
    
    // 2. 如果验证失败且置信度低,请求人工审核
    let humanFeedback: HumanFeedback | null = null
    if (!allPassed && avgConfidence < 0.7) {
      humanFeedback = await this.requestHumanReview({
        output,
        context,
        validationResults
      })
    }
    
    // 3. 提取信息
    const extracted = await this.extractInformation(output, context)
    
    // 4. 更新仓库
    await this.updateRepository({
      input,
      output,
      context,
      extracted,
      validationResults,
      humanFeedback
    })
    
    // 5. 记录审计日志
    await this.audit({
      input,
      output,
      validationResults,
      extracted,
      humanFeedback
    })
    
    return {
      validated: allPassed,
      confidence: avgConfidence,
      extracted,
      feedback: humanFeedback
    }
  }
  
  private async extractInformation(
    output: string,
    context: LoadedContext
  ): Promise<ExtractedInfo> {
    const results = await Promise.all(
      this.extractors.map(e => e.extract(output, context))
    )
    
    return {
      facts: results[0] as Fact[],
      intent: results[1] as Intent,
      sentiment: results[2] as Sentiment
    }
  }
  
  private async updateRepository(data: UpdateData): Promise<void> {
    // 更新 History
    await updateHistory(data.input, data.output, data.context, {
      model: 'gpt-4',
      tokens: estimateTokens(data.output),
      confidence: data.validationResults.map(r => r.confidence).reduce((a,b) => a+b) / data.validationResults.length
    })
    
    // 更新 Memory (仅验证通过的事实)
    const verifiedFacts = data.extracted.facts.filter(f => f.confidence > 0.8)
    await updateMemory(verifiedFacts, data.context)
    
    // 更新用户画像
    if (data.extracted.intent.entities.user) {
      await updateUserProfile(data.extracted.intent.entities.user, data.extracted)
    }
    
    // 应用人工反馈
    if (data.humanFeedback) {
      await applyFeedback(data.humanFeedback)
    }
  }
  
  private async audit(data: AuditData): Promise<void> {
    await afs.write('/system/logs/evaluation.jsonl', JSON.stringify({
      timestamp: new Date().toISOString(),
      input: data.input,
      output: data.output,
      validation: data.validationResults,
      extracted: data.extracted,
      feedback: data.humanFeedback
    }) + '\n', { append: true })
  }
  
  private async requestHumanReview(data: ReviewRequest): Promise<HumanFeedback> {
    console.log('\n⚠️  Low confidence output detected. Human review requested.\n')
    console.log('Output:', data.output)
    console.log('Issues:', data.validationResults.flatMap(r => r.errors))
    
    const collector = new FeedbackCollector()
    return collector.collect(data.output, data.context)
  }
}
```

### 使用示例

```javascript
const evaluator = new ContextEvaluator(afs, {
  validators: [
    new FactualConsistencyValidator(),
    new RelevanceValidator()
  ],
  extractors: [
    new FactExtractor(),
    new IntentExtractor()
  ]
})

const result = await evaluator.process({
  input: "AFS 的核心组件有哪些?",
  output: "AFS 包含文件系统抽象层、持久化仓库和上下文工程管道三个核心组件...",
  context: loadedContext,
  sessionId: "session_123"
})

console.log('Validation passed:', result.validated)
console.log('Confidence:', result.confidence)
console.log('Extracted facts:', result.extracted.facts.length)
```

## 持续改进

### 反馈驱动优化

```javascript
async function improveFromFeedback(): Promise<void> {
  // 读取所有反馈
  const feedback = await loadFeedback('/context/feedback/human.jsonl')
  
  // 分析模式
  const lowRated = feedback.filter(f => f.rating < 3)
  const commonIssues = analyzeCommonIssues(lowRated)
  
  console.log('Common issues:', commonIssues)
  
  // 调整系统
  for (const issue of commonIssues) {
    switch (issue.type) {
      case 'irrelevant':
        // 提高相关性权重
        constructor.adjustRankingWeight('relevance', +0.1)
        break
      case 'incomplete':
        // 增加知识预算
        constructor.adjustBudget('knowledge', +5000)
        break
      case 'outdated':
        // 提高时间权重
        constructor.adjustRankingWeight('recency', +0.1)
        break
    }
  }
}
```

## 相关主题

- **[Context Constructor](constructor.md)**: 根据评估结果优化构建
- **[持久化上下文仓库](../context-repository.md)**: 存储评估结果

## 下一步

- **[AIGNE 实现](../implementation.md)**: 查看 Evaluator 的具体实现
- **[实战案例](../use-cases.md)**: 学习评估器的实际应用
