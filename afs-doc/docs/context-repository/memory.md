# Memory - 结构化视图

> **父主题**: [持久化上下文仓库](../context-repository.md)

Memory 层提供经过结构化、索引化和优化的知识视图,是 GenAI 系统高效检索和推理的基础。

## Memory 的价值

### History vs Memory

| 维度 | History | Memory |
|------|---------|--------|
| **形式** | 原始记录 | 结构化知识 |
| **可变性** | 不可变 | 可更新 |
| **检索** | 顺序扫描 | 索引查询 |
| **用途** | 审计、溯源 | 推理、决策 |
| **大小** | 持续增长 | 相对稳定 |

**示例对比**:

History 记录:
```json
{"role":"user","content":"我住在北京","timestamp":"2025-01-01T10:00:00Z"}
{"role":"user","content":"我喜欢中餐","timestamp":"2025-01-01T11:00:00Z"}
{"role":"user","content":"我的生日是3月15日","timestamp":"2025-01-02T09:00:00Z"}
```

提炼为 Memory:
```json
{
  "userId": "user_123",
  "profile": {
    "location": "北京",
    "food_preference": "中餐",
    "birthday": "03-15"
  },
  "confidence": 0.95,
  "lastUpdated": "2025-01-02T09:00:00Z"
}
```

## Memory 类型分类

### 按时间维度

#### 短期记忆 (Short-term)

- **Scratchpad**: 任务级别,推理过程的临时数据
- **生命周期**: 任务结束后清理
- **用途**: 中间假设、草稿、计算结果

#### 中期记忆 (Medium-term)

- **Episodic Memory**: 会话级别,完整对话的摘要
- **生命周期**: 会话结束后保留,定期归档
- **用途**: 恢复会话上下文,学习交互模式

#### 长期记忆 (Long-term)

- **Fact Memory**: 持久化的原子事实
- **User Memory**: 用户画像和偏好
- **Procedural Memory**: 可复用的流程和技能
- **生命周期**: 永久保留,支持更新
- **用途**: 核心知识库,跨会话复用

### 按结构维度

#### 原子级 (Atomic)

- **Fact Memory**: 单个陈述或三元组
- **示例**: `("用户_123", "偏好主题", "深色")`

#### 聚合级 (Aggregated)

- **User Profile**: 多个事实的聚合
- **示例**: 用户的所有偏好、属性、历史

#### 摘要级 (Summarized)

- **Episodic Summary**: 长对话的压缩表示
- **示例**: "用户询问了 AFS 的架构,讨论了..."

### 按表示维度

#### 文本表示

```
自然语言描述:
"用户喜欢深色主题,使用中文界面,关注性能优化"
```

#### 结构化表示

```json
{
  "theme": "dark",
  "language": "zh",
  "interests": ["performance", "optimization"]
}
```

#### 向量表示

```python
embedding = [0.123, -0.456, 0.789, ...]  # 768 维向量
```

#### 图表示

```
(用户_123)-[:PREFERS]->(深色主题)
(用户_123)-[:SPEAKS]->(中文)
(用户_123)-[:INTERESTED_IN]->(性能优化)
```

## 详细类型介绍

### 1. Episodic Memory (情节记忆)

**定义**: 特定会话或任务的结构化摘要

**数据结构**:
```typescript
interface EpisodicMemory {
  id: string
  type: 'episodic'
  
  // 范围
  sessionId: string
  taskId?: string
  
  // 时间
  startTime: string
  endTime: string
  duration: number  // 秒
  
  // 内容
  summary: string
  keyPoints: string[]
  outcome: 'success' | 'failure' | 'partial'
  
  // 参与者
  participants: {
    user?: string
    agents: string[]
  }
  
  // 统计
  messageCount: number
  toolCallsCount: number
  
  // 元数据
  tags: string[]
  confidence: number
}
```

**示例**:
```json
{
  "id": "episodic_session_123",
  "type": "episodic",
  "sessionId": "session_123",
  "startTime": "2025-01-02T10:00:00Z",
  "endTime": "2025-01-02T10:15:00Z",
  "duration": 900,
  "summary": "用户询问了 AFS 的架构设计,讨论了文件系统抽象、设计约束和实现方式,最后了解了如何在 AIGNE 框架中使用 AFS",
  "keyPoints": [
    "文件系统抽象统一异构资源",
    "Token Window 是主要设计约束",
    "通过挂载机制集成外部服务"
  ],
  "outcome": "success",
  "participants": {
    "user": "user_123",
    "agents": ["chatbot"]
  },
  "messageCount": 12,
  "toolCallsCount": 3,
  "tags": ["architecture", "tutorial"],
  "confidence": 0.92
}
```

**生成方式**:
```javascript
async function generateEpisodicMemory(sessionId: string): Promise<EpisodicMemory> {
  // 1. 读取会话历史
  const history = await reconstructSession(sessionId)
  
  // 2. 使用 LLM 生成摘要
  const summary = await llm.generate(`
    Summarize this conversation in 2-3 sentences:
    ${JSON.stringify(history)}
  `)
  
  // 3. 提取关键点
  const keyPoints = await llm.generate(`
    Extract 3-5 key points from this conversation:
    ${JSON.stringify(history)}
  `)
  
  // 4. 构建结构化记忆
  return {
    id: `episodic_${sessionId}`,
    type: 'episodic',
    sessionId,
    startTime: history[0].timestamp,
    endTime: history[history.length - 1].timestamp,
    duration: calculateDuration(history),
    summary: summary.trim(),
    keyPoints: parseKeyPoints(keyPoints),
    outcome: determineOutcome(history),
    participants: extractParticipants(history),
    messageCount: history.length,
    toolCallsCount: countToolCalls(history),
    tags: extractTags(summary),
    confidence: 0.85
  }
}
```

### 2. Fact Memory (事实记忆)

**定义**: 原子化的、可验证的知识单元

**数据结构**:
```typescript
interface FactMemory {
  id: string
  type: 'fact'
  
  // 三元组表示
  subject: string
  predicate: string
  object: string | number | boolean
  
  // 或键值对表示
  category: string
  key: string
  value: any
  
  // 溯源
  source: {
    type: 'user_input' | 'extraction' | 'inference'
    reference: string  // history ID 或 session ID
    timestamp: string
  }
  
  // 置信度
  confidence: number
  
  // 验证
  verified: boolean
  verifiedBy?: 'human' | 'tool'
  verifiedAt?: string
  
  // 过期
  expiresAt?: string
  
  // 元数据
  tags: string[]
  version: number
}
```

**示例**:
```json
{
  "id": "fact_user123_theme",
  "type": "fact",
  "subject": "user_123",
  "predicate": "prefers_theme",
  "object": "dark",
  "category": "user_preference",
  "key": "theme",
  "value": "dark",
  "source": {
    "type": "user_input",
    "reference": "msg_456",
    "timestamp": "2025-01-02T10:00:00Z"
  },
  "confidence": 0.95,
  "verified": true,
  "verifiedBy": "user",
  "tags": ["ui", "preference"],
  "version": 1
}
```

**操作**:

```javascript
// 添加事实
async function addFact(fact: FactMemory) {
  const path = `/context/memory/fact/${fact.category}/${fact.id}.json`
  await afs.write(path, JSON.stringify(fact))
}

// 查询事实
async function getFact(subject: string, predicate: string): Promise<FactMemory | null> {
  const results = await afs.search('/context/memory/fact', 
    `subject:${subject} AND predicate:${predicate}`)
  
  return results.length > 0 ? JSON.parse(results[0].content) : null
}

// 更新事实
async function updateFact(factId: string, newValue: any) {
  const path = `/context/memory/fact/*/${factId}.json`
  const fact = JSON.parse(await afs.read(path))
  
  fact.value = newValue
  fact.version++
  fact.source.timestamp = new Date().toISOString()
  
  await afs.write(path, JSON.stringify(fact))
}

// 删除过期事实
async function cleanupExpiredFacts() {
  const now = Date.now()
  const facts = await afs.list('/context/memory/fact', { maxDepth: 3 })
  
  for (const factFile of facts) {
    const fact: FactMemory = JSON.parse(await afs.read(factFile.path))
    
    if (fact.expiresAt && new Date(fact.expiresAt).getTime() < now) {
      await afs.delete(factFile.path)
    }
  }
}
```

### 3. Experiential Memory (经验记忆)

**定义**: 完整的行动轨迹,包括成功和失败的尝试

**数据结构**:
```typescript
interface ExperientialMemory {
  id: string
  type: 'experiential'
  
  // 任务信息
  task: string
  goal: string
  
  // 轨迹
  trajectory: {
    step: number
    observation: string
    action: {
      type: string
      parameters: any
    }
    result: {
      success: boolean
      output: any
      error?: string
    }
  }[]
  
  // 结果
  outcome: 'success' | 'failure'
  finalState: string
  
  // 学习
  lessons: string[]
  improvements: string[]
  
  // 元数据
  timestamp: string
  duration: number
  tags: string[]
}
```

**用途**: 强化学习、失败分析、模式识别

### 4. Procedural Memory (过程记忆)

**定义**: 可复用的工作流程和技能

**数据结构**:
```typescript
interface ProceduralMemory {
  id: string
  type: 'procedural'
  
  // 过程信息
  name: string
  description: string
  
  // 步骤
  steps: {
    order: number
    action: string
    parameters?: any
    condition?: string
  }[]
  
  // 前置条件
  preconditions: string[]
  
  // 预期结果
  postconditions: string[]
  
  // 使用统计
  usageCount: number
  successRate: number
  avgDuration: number
  
  // 元数据
  createdAt: string
  lastUsed: string
  tags: string[]
}
```

**示例**: "如何处理文件上传请求"

### 5. User Memory (用户记忆)

**定义**: 个人化的用户画像和偏好

**数据结构**:
```typescript
interface UserMemory {
  userId: string
  type: 'user'
  
  // 基本信息
  profile: {
    name?: string
    location?: string
    language: string
    timezone: string
  }
  
  // 偏好
  preferences: {
    [category: string]: {
      [key: string]: any
    }
  }
  
  // 历史摘要
  interactionSummary: {
    firstSeen: string
    lastSeen: string
    totalSessions: number
    totalMessages: number
    commonTopics: string[]
  }
  
  // 长期兴趣
  interests: string[]
  
  // 元数据
  updatedAt: string
  version: number
}
```

## Memory 操作模式

### 写入模式

#### 1. 直接写入

```javascript
await afs.write('/context/memory/fact/user_pref', JSON.stringify(fact))
```

#### 2. 从 History 提取

```javascript
async function extractMemoryFromHistory(sessionId: string) {
  const history = await reconstructSession(sessionId)
  
  // 生成情节记忆
  const episodic = await generateEpisodicMemory(sessionId)
  await afs.write(`/context/memory/episodic/${sessionId}.json`, 
    JSON.stringify(episodic))
  
  // 提取事实
  const facts = await extractFacts(history)
  for (const fact of facts) {
    await addFact(fact)
  }
}
```

#### 3. 合并更新

```javascript
async function mergeFact(newFact: FactMemory) {
  const existing = await getFact(newFact.subject, newFact.predicate)
  
  if (existing) {
    // 根据置信度决定是否更新
    if (newFact.confidence > existing.confidence) {
      await updateFact(existing.id, newFact.value)
    }
  } else {
    await addFact(newFact)
  }
}
```

### 读取模式

#### 1. 精确查询

```javascript
const theme = await afs.read('/context/memory/fact/user_pref/theme.json')
```

#### 2. 语义搜索

```javascript
const relevant = await afs.search('/context/memory', 
  'user interface preferences', 
  { limit: 10 }
)
```

#### 3. 聚合查询

```javascript
async function getUserProfile(userId: string): Promise<UserMemory> {
  // 聚合所有用户相关的事实
  const facts = await afs.search('/context/memory/fact', `user:${userId}`)
  
  // 构建用户画像
  return aggregateFacts(facts, userId)
}
```

## 维护策略

### 去重

```javascript
async function deduplicateFacts() {
  const facts = await loadAllFacts()
  const grouped = groupBy(facts, f => `${f.subject}:${f.predicate}`)
  
  for (const [key, group] of Object.entries(grouped)) {
    if (group.length > 1) {
      // 保留置信度最高的
      const best = maxBy(group, f => f.confidence)
      
      for (const fact of group) {
        if (fact.id !== best.id) {
          await afs.delete(`/context/memory/fact/*/${fact.id}.json`)
        }
      }
    }
  }
}
```

### 刷新

```javascript
async function refreshMemory() {
  const facts = await loadAllFacts()
  
  for (const fact of facts) {
    // 检查是否过期
    if (shouldRefresh(fact)) {
      // 从最新 History 重新提取
      const updated = await reextractFact(fact)
      await updateFact(fact.id, updated.value)
    }
  }
}
```

## 相关主题

- **[History - 不可变事实来源](history.md)**: Memory 的数据来源
- **[Scratchpad - 临时工作空间](scratchpad.md)**: Memory 的候选池

## 下一步

- **[Context Constructor](../pipeline/constructor.md)**: 学习如何从 Memory 构建上下文
- **[实战案例: 带记忆的Agent](../use-cases/memory-agent.md)**: 查看 Memory 的实际应用
