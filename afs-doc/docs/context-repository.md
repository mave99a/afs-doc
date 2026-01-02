# 持久化上下文仓库

> **前置阅读**: [架构设计](architecture.md)

持久化上下文仓库是 AFS 的核心组件,负责管理上下文资源的完整生命周期。它解决了 LLM 无状态特性带来的挑战,为 GenAI 系统提供持久化、可追溯的记忆基础设施。

## 核心概念

### 为什么需要持久化仓库?

LLM 本身是无状态的,一旦会话结束,所有上下文信息都会丢失。要构建能够:
- 记住用户偏好
- 从过往经验中学习
- 维护长期知识
- 跨会话保持一致性

的 AI 系统,必须有外部的持久化机制。

### 三层架构

持久化上下文仓库采用三层架构:

```
┌─────────────────────────────────────┐
│        Short-term Context           │
│       (Token Window, 临时)          │
└─────────────────────────────────────┘
              ↑ 选择性加载
┌─────────────────────────────────────┐
│         Scratchpad Layer            │
│      (推理过程中的临时数据)          │
│      • 草稿、假设、中间结果          │
│      • 任务结束后可能转为 Memory     │
└─────────────────────────────────────┘
              ↑ 验证后提升
┌─────────────────────────────────────┐
│          Memory Layer               │
│      (结构化、索引化的记忆)          │
│      • Episodic Memory              │
│      • Fact Memory                  │
│      • Experiential Memory          │
└─────────────────────────────────────┘
              ↑ 从原始记录提炼
┌─────────────────────────────────────┐
│          History Layer              │
│      (不可变的完整记录)              │
│      • 所有输入输出                  │
│      • 完整对话历史                  │
│      • 推理轨迹                      │
└─────────────────────────────────────┘
```

## 生命周期流程

```
1. 用户输入 → History (原始记录)
                ↓
2. 提取关键信息 → Memory (结构化)
                ↓
3. 推理过程 → Scratchpad (临时)
                ↓
4. 验证输出 → Memory (持久化)
                ↓
5. 构建上下文 → Token Window (活跃)
```

### 流程示例

**场景**: 用户对话"我喜欢深色主题"

```javascript
// 1. 记录到 History
await afs.write('/context/history/session_123/messages', JSON.stringify({
  timestamp: '2025-01-02T10:00:00Z',
  role: 'user',
  content: '我喜欢深色主题'
}), { append: true })

// 2. 提取并存入 Memory
await afs.write('/context/memory/user/preferences', JSON.stringify({
  category: 'ui',
  key: 'theme',
  value: 'dark',
  confidence: 0.95,
  source: 'session_123',
  extractedAt: '2025-01-02T10:00:05Z'
}))

// 3. 推理过程使用 Scratchpad
await afs.write('/context/pad/task_456/analysis', `
用户偏好分析:
- 主题偏好: 深色
- 建议操作: 更新 UI 设置
- 需要确认: 否
`)

// 4. 验证后更新 Memory
const analysis = await afs.read('/context/pad/task_456/analysis')
if (validate(analysis)) {
  await afs.write('/context/memory/fact/ui_settings', ...)
}

// 5. 构建未来上下文时使用
const userPrefs = await afs.read('/context/memory/user/preferences')
const context = buildContext(userPrefs, newMessage)
```

## 数据流向

### 写入路径

```
User Input → History (实时)
              ↓
          Extraction (异步)
              ↓
          Memory (结构化)
              ↓
          Index (可检索)
```

### 读取路径

```
Query → Memory Search (语义/关键词)
           ↓
      Ranking (相关性排序)
           ↓
      Selection (预算内选择)
           ↓
      Token Window (加载)
```

## 命名空间组织

### /context/history

不可变的历史记录:

```
/context/history/
├── global/                    # 全局历史
│   └── events.jsonl          # 所有事件
├── agent_chatbot/            # 按 Agent 分组
│   ├── sessions/
│   │   ├── session_001/
│   │   │   └── messages.jsonl
│   │   └── session_002/
│   └── inference.jsonl       # 推理日志
└── user_123/                 # 按用户分组
    └── interactions.jsonl
```

### /context/memory

结构化的记忆:

```
/context/memory/
├── episodic/                 # 情节记忆
│   ├── task_456_summary.md
│   └── session_123_recap.md
├── fact/                     # 事实记忆
│   ├── user_preferences.json
│   ├── domain_knowledge.json
│   └── api_docs.json
├── experiential/             # 经验记忆
│   ├── successful_patterns.json
│   └── failed_attempts.json
├── procedural/               # 过程记忆
│   └── workflows.json
└── user/                     # 用户记忆
    ├── profile.json
    └── history_summary.md
```

### /context/pad

临时工作区:

```
/context/pad/
├── task_456/                 # 按任务分组
│   ├── draft.md
│   ├── analysis.json
│   └── hypotheses.md
└── session_123/              # 按会话分组
    └── temp_notes.md
```

## 治理策略

### 数据保留

**History**:
- 策略: 永久保留或长期归档
- 理由: 审计和溯源需求
- 实现: 定期压缩老旧记录

**Memory**:
- 策略: 版本化,支持更新和删除
- 理由: 信息会过时或错误
- 实现: 时间戳 + 版本号

**Scratchpad**:
- 策略: 任务结束后清理
- 理由: 临时数据,不需要长期保留
- 实现: 定期清理或手动清理

### 访问控制

```javascript
// 设置权限
await afs.setMetadata('/context/memory/user/sensitive_data', {
  permissions: {
    read: ['agent_admin', 'user_123'],
    write: ['agent_admin'],
    delete: []  // 不允许删除
  }
})

// 权限检查在每次操作时自动执行
const data = await afs.read('/context/memory/user/sensitive_data')
// 如果当前用户没有权限,会抛出异常
```

### 版本管理

```javascript
// 写入新版本
await afs.write('/context/memory/fact/api_schema', content, {
  metadata: {
    version: '2.0',
    previousVersion: '1.0',
    changelog: 'Added new endpoints'
  }
})

// 读取特定版本
const v1 = await afs.read('/context/memory/fact/api_schema', {
  metadata: { version: '1.0' }
})
```

## 容量管理

### 问题

持久化仓库会无限增长:
- History 累积大量记录
- Memory 出现冗余和重复
- Scratchpad 未及时清理

### 解决策略

#### 1. 去重和合并

```javascript
async function deduplicateMemory(path: string) {
  const entries = await afs.list(path)
  const grouped = groupBySemantic(entries)
  
  for (const group of grouped) {
    const merged = mergeEntries(group)
    await afs.write(merged.path, merged.content, {
      metadata: {
        mergedFrom: group.map(e => e.path),
        mergedAt: new Date().toISOString()
      }
    })
    
    // 删除原始条目
    for (const entry of group) {
      await afs.delete(entry.path)
    }
  }
}
```

#### 2. 摘要和压缩

```javascript
async function summarizeHistory(sessionId: string) {
  // 读取完整历史
  const history = await afs.read(`/context/history/session_${sessionId}/messages`)
  
  // 使用 LLM 生成摘要
  const summary = await llm.generate(`Summarize this conversation: ${history}`)
  
  // 保存摘要到 Memory
  await afs.write(`/context/memory/episodic/session_${sessionId}_summary`, summary)
  
  // (可选) 归档原始历史
  await afs.rename(
    `/context/history/session_${sessionId}`,
    `/context/history/archived/session_${sessionId}`
  )
}
```

#### 3. 定期清理

```javascript
async function cleanupScratchpads() {
  const pads = await afs.list('/context/pad')
  const now = Date.now()
  
  for (const pad of pads) {
    const age = now - new Date(pad.metadata.createdAt).getTime()
    const maxAge = 24 * 60 * 60 * 1000 // 24 小时
    
    if (age > maxAge) {
      await afs.delete(pad.path, { recursive: true })
    }
  }
}

// 定期执行
setInterval(cleanupScratchpads, 60 * 60 * 1000) // 每小时
```

#### 4. 分层存储

```javascript
// 热数据: 高速存储
const hotStorage = new FSMemory({ 
  storage: { url: 'redis://localhost' }
})

// 温数据: 标准存储
const warmStorage = new FSMemory({ 
  storage: { url: 'file:./memory.db' }
})

// 冷数据: 归档存储
const coldStorage = new FSMemory({ 
  storage: { url: 's3://bucket/archive' }
})

// 根据访问频率自动迁移
async function migrate(entry: Entry) {
  const accessCount = entry.metadata.accessCount || 0
  
  if (accessCount > 100) {
    // 迁移到热存储
    await hotStorage.write(entry.path, entry.content)
  } else if (accessCount > 10) {
    // 保留在温存储
  } else {
    // 迁移到冷存储
    await coldStorage.write(entry.path, entry.content)
    await warmStorage.delete(entry.path)
  }
}
```

## 一致性保证

### 写入一致性

```javascript
class TransactionalFS {
  async transaction(operations: Operation[]) {
    const txId = generateId()
    
    try {
      // 记录事务开始
      await this.logTransaction(txId, 'begin', operations)
      
      // 执行所有操作
      for (const op of operations) {
        await this.execute(op)
      }
      
      // 提交事务
      await this.logTransaction(txId, 'commit')
    } catch (error) {
      // 回滚事务
      await this.logTransaction(txId, 'rollback')
      await this.rollback(txId)
      throw error
    }
  }
}
```

### 读取一致性

```javascript
// 快照读取
const snapshot = await afs.snapshot('/context/memory')

// 在快照上进行一致性读取
const data1 = await snapshot.read('/context/memory/fact/a')
const data2 = await snapshot.read('/context/memory/fact/b')
// data1 和 data2 来自同一时刻
```

## 子主题

- **[History - 不可变事实来源](context-repository/history.md)**: 详细的历史记录管理
- **[Memory - 结构化视图](context-repository/memory.md)**: 多类型记忆的实现
- **[Scratchpad - 临时工作空间](context-repository/scratchpad.md)**: 推理过程的数据管理

## 下一步

- **[History 详解](context-repository/history.md)**: 深入了解历史记录的存储和查询
- **[Memory 类型](context-repository/memory.md)**: 学习不同类型记忆的使用场景
- **[上下文工程管道](pipeline.md)**: 了解如何从仓库构建上下文
