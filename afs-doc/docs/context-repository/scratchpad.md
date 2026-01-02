# Scratchpad - 临时工作空间

> **父主题**: [持久化上下文仓库](../context-repository.md)

Scratchpad 是推理过程中的临时工作空间,类似于草稿纸,用于记录中间思考、假设验证和计算结果。

## 核心特征

### 临时性

- **生命周期**: 与任务/会话绑定
- **清理策略**: 任务完成后自动或手动清理
- **用途**: 避免污染长期记忆

### 可追溯性

虽然是临时的,但仍然:
- 记录完整的推理轨迹
- 携带元数据和时间戳
- 可以事后审计和调试

### 提升性

有价值的内容可以提升到 Memory:
- 验证通过的假设 → Fact Memory
- 成功的尝试 → Experiential Memory
- 有用的中间结果 → Episodic Memory

## 使用场景

### 1. Chain-of-Thought 推理

```javascript
async function solveWithCoT(problem: string, taskId: string) {
  const padPath = `/context/pad/task_${taskId}`
  
  // Step 1: 理解问题
  const understanding = await llm.generate(`Understand the problem: ${problem}`)
  await afs.write(`${padPath}/step1_understanding.md`, understanding)
  
  // Step 2: 分解子问题
  const subproblems = await llm.generate(`Break down: ${understanding}`)
  await afs.write(`${padPath}/step2_subproblems.md`, subproblems)
  
  // Step 3: 逐个解决
  const solutions = []
  for (let i = 0; i < subproblems.length; i++) {
    const solution = await llm.generate(`Solve: ${subproblems[i]}`)
    await afs.write(`${padPath}/step3_solution_${i}.md`, solution)
    solutions.push(solution)
  }
  
  // Step 4: 综合答案
  const final = await llm.generate(`Combine solutions: ${solutions.join('\n')}`)
  await afs.write(`${padPath}/step4_final.md`, final)
  
  return final
}
```

### 2. 假设验证

```javascript
async function generateAndTestHypotheses(observation: string, taskId: string) {
  const padPath = `/context/pad/task_${taskId}`
  
  // 生成多个假设
  const hypotheses = await llm.generate(`
    Generate 3 hypotheses to explain: ${observation}
  `)
  
  await afs.write(`${padPath}/hypotheses.json`, JSON.stringify(hypotheses))
  
  // 逐个验证
  const results = []
  for (const hypothesis of hypotheses) {
    const test = await verifyHypothesis(hypothesis)
    await afs.write(`${padPath}/test_${hypothesis.id}.json`, JSON.stringify(test))
    results.push(test)
  }
  
  // 选择最佳假设
  const best = selectBest(results)
  
  // 提升到 Memory
  if (best.confidence > 0.9) {
    await afs.write('/context/memory/fact/verified_hypothesis', 
      JSON.stringify(best))
  }
  
  return best
}
```

### 3. 多步骤计算

```javascript
async function complexCalculation(input: any, taskId: string) {
  const padPath = `/context/pad/task_${taskId}`
  
  // 中间结果
  const step1 = calculate1(input)
  await afs.write(`${padPath}/step1.json`, JSON.stringify(step1))
  
  const step2 = calculate2(step1)
  await afs.write(`${padPath}/step2.json`, JSON.stringify(step2))
  
  const step3 = calculate3(step2)
  await afs.write(`${padPath}/step3.json`, JSON.stringify(step3))
  
  // 最终结果
  const final = finalize(step3)
  await afs.write(`${padPath}/final.json`, JSON.stringify(final))
  
  return final
}
```

### 4. 草稿编辑

```javascript
async function iterativeWriting(prompt: string, taskId: string) {
  const padPath = `/context/pad/task_${taskId}`
  
  // 第一稿
  const draft1 = await llm.generate(prompt)
  await afs.write(`${padPath}/draft_v1.md`, draft1)
  
  // 自我批评
  const critique = await llm.generate(`Critique this draft: ${draft1}`)
  await afs.write(`${padPath}/critique_v1.md`, critique)
  
  // 修订
  const draft2 = await llm.generate(`
    Improve based on critique:
    Original: ${draft1}
    Critique: ${critique}
  `)
  await afs.write(`${padPath}/draft_v2.md`, draft2)
  
  // 如果满意,提升到最终输出
  if (isGoodEnough(draft2)) {
    await afs.write('/context/memory/documents/final_output.md', draft2)
  }
  
  return draft2
}
```

## 数据结构

### Scratchpad Entry

```typescript
interface ScratchpadEntry {
  // 路径信息
  path: string  // /context/pad/task_123/step1.md
  
  // 任务信息
  taskId: string
  step?: number | string
  
  // 内容
  content: any
  contentType: 'text' | 'json' | 'markdown'
  
  // 元数据
  metadata: {
    createdAt: string
    purpose: string  // "hypothesis", "draft", "calculation"
    status: 'in_progress' | 'completed' | 'discarded'
    
    // 提升标记
    promoted?: boolean
    promotedTo?: string  // Memory path
    promotedAt?: string
    
    // 关联
    relatedTo?: string[]  // 关联的其他 scratchpad 条目
    
    // 验证
    verified?: boolean
    verifiedBy?: 'human' | 'tool' | 'llm'
  }
}
```

### 组织结构

```
/context/pad/
├── task_456/                    # 按任务分组
│   ├── understanding.md
│   ├── plan.json
│   ├── drafts/
│   │   ├── v1.md
│   │   ├── v2.md
│   │   └── v3.md
│   ├── calculations/
│   │   ├── step1.json
│   │   └── step2.json
│   └── final.md
├── session_123/                 # 按会话分组
│   └── notes.md
└── agent_chatbot/               # 按 Agent 分组
    └── temp_state.json
```

## 操作模式

### 写入

```javascript
// 简单写入
await afs.write('/context/pad/task_123/note.md', content)

// 带元数据
await afs.write('/context/pad/task_123/hypothesis.json', 
  JSON.stringify(data),
  {
    metadata: {
      purpose: 'hypothesis_testing',
      status: 'in_progress'
    }
  }
)
```

### 读取

```javascript
// 读取单个条目
const content = await afs.read('/context/pad/task_123/step1.md')

// 读取整个 pad
const allEntries = await afs.list('/context/pad/task_123', { maxDepth: 2 })
```

### 更新

```javascript
// 追加内容
await afs.write('/context/pad/task_123/log.txt', 
  'New observation\n',
  { append: true }
)

// 覆盖内容
await afs.write('/context/pad/task_123/draft.md', newVersion)
```

### 清理

```javascript
// 删除单个条目
await afs.delete('/context/pad/task_123/temp.json')

// 删除整个 pad
await afs.delete('/context/pad/task_123', { recursive: true })
```

## 提升机制

### 选择性提升

```javascript
async function promoteToMemory(scratchpadPath: string) {
  // 1. 读取 scratchpad 内容
  const content = await afs.read(scratchpadPath)
  const metadata = content.metadata
  
  // 2. 验证是否值得保留
  if (!shouldPromote(content, metadata)) {
    return false
  }
  
  // 3. 确定 Memory 类型和路径
  const memoryPath = determineMemoryPath(scratchpadPath, content)
  
  // 4. 转换格式(如需要)
  const memoryContent = transformToMemoryFormat(content)
  
  // 5. 写入 Memory
  await afs.write(memoryPath, memoryContent, {
    metadata: {
      ...metadata,
      promotedFrom: scratchpadPath,
      promotedAt: new Date().toISOString()
    }
  })
  
  // 6. 标记 scratchpad
  await afs.setMetadata(scratchpadPath, {
    promoted: true,
    promotedTo: memoryPath
  })
  
  return true
}

function shouldPromote(content: any, metadata: any): boolean {
  // 验证通过
  if (metadata.verified === true) return true
  
  // 高置信度
  if (metadata.confidence > 0.9) return true
  
  // 明确标记为重要
  if (metadata.important === true) return true
  
  return false
}
```

### 批量提升

```javascript
async function batchPromote(taskId: string) {
  const padPath = `/context/pad/task_${taskId}`
  const entries = await afs.list(padPath, { maxDepth: 2 })
  
  const promoted = []
  
  for (const entry of entries) {
    if (entry.type === 'file') {
      const success = await promoteToMemory(entry.path)
      if (success) {
        promoted.push(entry.path)
      }
    }
  }
  
  return promoted
}
```

### 人工审核提升

```javascript
async function reviewAndPromote(taskId: string) {
  const padPath = `/context/pad/task_${taskId}`
  const entries = await afs.list(padPath)
  
  // 展示给用户
  console.log('Please review the following scratchpad entries:')
  for (const entry of entries) {
    const content = await afs.read(entry.path)
    console.log(`\n${entry.path}:\n${content}\n`)
    
    const shouldPromote = await askUser('Promote to memory? (y/n)')
    
    if (shouldPromote === 'y') {
      await promoteToMemory(entry.path)
    }
  }
}
```

## 自动清理

### 基于时间

```javascript
async function cleanupByAge(maxAge: number = 24 * 60 * 60 * 1000) {
  const pads = await afs.list('/context/pad', { maxDepth: 1 })
  const now = Date.now()
  
  for (const pad of pads) {
    const age = now - new Date(pad.metadata.createdAt).getTime()
    
    if (age > maxAge) {
      // 尝试提升有价值的内容
      await batchPromote(extractTaskId(pad.path))
      
      // 删除 pad
      await afs.delete(pad.path, { recursive: true })
    }
  }
}
```

### 基于状态

```javascript
async function cleanupByStatus() {
  const entries = await afs.list('/context/pad', { maxDepth: 3 })
  
  for (const entry of entries) {
    if (entry.type === 'file') {
      const metadata = entry.metadata
      
      // 已完成且未提升的
      if (metadata.status === 'completed' && !metadata.promoted) {
        // 检查是否值得保留
        if (!shouldPromote(await afs.read(entry.path), metadata)) {
          await afs.delete(entry.path)
        }
      }
      
      // 明确丢弃的
      if (metadata.status === 'discarded') {
        await afs.delete(entry.path)
      }
    }
  }
}
```

### 基于容量

```javascript
async function cleanupBySize(maxSize: number = 100 * 1024 * 1024) {
  // 计算总大小
  const entries = await afs.list('/context/pad', { maxDepth: 3 })
  const totalSize = entries.reduce((sum, e) => sum + (e.metadata.size || 0), 0)
  
  if (totalSize > maxSize) {
    // 按访问时间排序,删除最旧的
    const sorted = entries.sort((a, b) => 
      (a.metadata.accessedAt || a.metadata.createdAt)
        .localeCompare(b.metadata.accessedAt || b.metadata.createdAt)
    )
    
    let freed = 0
    for (const entry of sorted) {
      await afs.delete(entry.path)
      freed += entry.metadata.size || 0
      
      if (totalSize - freed <= maxSize * 0.8) {
        break
      }
    }
  }
}
```

## 定时任务

```javascript
import cron from 'node-cron'

// 每小时清理过期 scratchpad
cron.schedule('0 * * * *', async () => {
  await cleanupByAge(24 * 60 * 60 * 1000)
})

// 每天清理已完成的
cron.schedule('0 2 * * *', async () => {
  await cleanupByStatus()
})

// 每周检查容量
cron.schedule('0 0 * * 0', async () => {
  await cleanupBySize(100 * 1024 * 1024)
})
```

## 最佳实践

### 1. 明确命名

使用描述性的路径和文件名:
```javascript
// ❌ 不清晰
/context/pad/123/data.json

// ✅ 清晰
/context/pad/task_code_review/step1_understanding.md
/context/pad/task_code_review/step2_issues_found.json
/context/pad/task_code_review/step3_recommendations.md
```

### 2. 记录元数据

始终添加有用的元数据:
```javascript
await afs.write(path, content, {
  metadata: {
    purpose: 'hypothesis_testing',
    status: 'in_progress',
    confidence: 0.75,
    relatedTo: ['/context/pad/task_123/step1.md']
  }
})
```

### 3. 及时清理

任务完成后立即清理:
```javascript
async function completeTask(taskId: string) {
  // 1. 提升有价值的内容
  await batchPromote(taskId)
  
  // 2. 清理 scratchpad
  await afs.delete(`/context/pad/task_${taskId}`, { recursive: true })
}
```

### 4. 版本化草稿

保留编辑历史:
```javascript
async function saveDraft(taskId: string, content: string) {
  // 读取现有版本
  const versions = await afs.list(`/context/pad/task_${taskId}/drafts`)
  const nextVersion = versions.length + 1
  
  // 保存新版本
  await afs.write(
    `/context/pad/task_${taskId}/drafts/v${nextVersion}.md`,
    content
  )
}
```

## 调试和审计

### 重现推理过程

```javascript
async function replayReasoning(taskId: string) {
  const padPath = `/context/pad/task_${taskId}`
  const entries = await afs.list(padPath, { maxDepth: 2 })
  
  // 按创建时间排序
  const sorted = entries.sort((a, b) => 
    a.metadata.createdAt.localeCompare(b.metadata.createdAt)
  )
  
  console.log(`\n=== Reasoning Trace for Task ${taskId} ===\n`)
  
  for (const entry of sorted) {
    if (entry.type === 'file') {
      const content = await afs.read(entry.path)
      console.log(`\n[${entry.metadata.createdAt}] ${entry.path}:`)
      console.log(content.data)
    }
  }
}
```

### 统计分析

```javascript
async function analyzeScratchpadUsage() {
  const pads = await afs.list('/context/pad', { maxDepth: 1 })
  
  const stats = {
    totalPads: pads.length,
    byStatus: {} as Record<string, number>,
    avgEntriesPerPad: 0,
    totalSize: 0
  }
  
  for (const pad of pads) {
    const entries = await afs.list(pad.path, { maxDepth: 2 })
    stats.avgEntriesPerPad += entries.length
    
    for (const entry of entries) {
      stats.totalSize += entry.metadata.size || 0
      
      const status = entry.metadata.status || 'unknown'
      stats.byStatus[status] = (stats.byStatus[status] || 0) + 1
    }
  }
  
  stats.avgEntriesPerPad /= pads.length
  
  return stats
}
```

## 相关主题

- **[Memory - 结构化视图](memory.md)**: Scratchpad 内容的提升目标
- **[Context Evaluator](../pipeline/evaluator.md)**: 验证 Scratchpad 内容

## 下一步

- **[上下文工程管道](../pipeline.md)**: 了解 Scratchpad 在整个流程中的角色
- **[实战案例](../use-cases.md)**: 查看 Scratchpad 的实际应用
