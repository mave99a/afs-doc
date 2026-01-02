# History - 不可变事实来源

> **父主题**: [持久化上下文仓库](../context-repository.md)

History 层是持久化上下文仓库的基础,记录所有原始交互数据,作为系统的"不可变事实来源"(Immutable Source of Truth)。

## 核心特性

### 不可变性

一旦写入,History 记录**永不修改**:
- 所有输入输出都按时间顺序追加
- 错误或不当内容标记为"已撤回",但不删除
- 提供完整的审计轨迹

**对比**:
```javascript
// ❌ 修改历史记录
await afs.write('/context/history/message_123', correctedContent)

// ✅ 追加修正记录
await afs.write('/context/history/corrections', JSON.stringify({
  originalId: 'message_123',
  correction: correctedContent,
  reason: 'Factual error',
  timestamp: Date.now()
}), { append: true })
```

### 完整性

History 记录包含:
- **用户输入**: 原始查询、命令、反馈
- **系统输出**: AI 生成的响应
- **工具调用**: 执行的函数和参数
- **推理轨迹**: 中间思考过程(如 Chain-of-Thought)
- **元数据**: 时间戳、模型版本、参数配置

### 全局性

History 是跨 Agent、跨会话的:
- 多个 Agent 可以共享 History
- 会话结束后 History 继续保留
- 支持全局事件流分析

## 数据结构

### 消息记录格式

```typescript
interface HistoryMessage {
  // 唯一标识
  id: string
  
  // 时间信息
  timestamp: string  // ISO 8601
  
  // 角色类型
  role: 'user' | 'assistant' | 'system' | 'tool'
  
  // 内容
  content: string | object
  
  // 元数据
  metadata: {
    // 来源
    agent?: string
    session?: string
    user?: string
    
    // 模型信息
    model?: string
    modelVersion?: string
    parameters?: {
      temperature: number
      top_p: number
      max_tokens: number
    }
    
    // 性能指标
    latency?: number
    tokens?: {
      prompt: number
      completion: number
      total: number
    }
    
    // 工具使用
    toolCalls?: {
      name: string
      args: any
      result: any
    }[]
    
    // 推理轨迹
    reasoning?: string
    
    // 置信度
    confidence?: number
  }
}
```

### 存储格式

**JSONL (JSON Lines)**: 每行一个 JSON 对象

```jsonl
{"id":"msg_001","timestamp":"2025-01-02T10:00:00Z","role":"user","content":"什么是 AFS?"}
{"id":"msg_002","timestamp":"2025-01-02T10:00:01Z","role":"assistant","content":"AFS 是...","metadata":{"model":"gpt-4","tokens":{"total":150}}}
{"id":"msg_003","timestamp":"2025-01-02T10:00:05Z","role":"user","content":"如何使用?"}
```

**优势**:
- 追加高效: 直接在文件末尾写入
- 流式读取: 逐行解析,不需要加载全部
- 容错性: 单行损坏不影响其他记录
- 工具友好: 可用 `grep`、`jq` 等命令行工具处理

## 写入操作

### 实时追加

```javascript
async function appendHistory(
  path: string, 
  message: HistoryMessage
) {
  // 序列化为 JSONL
  const line = JSON.stringify(message) + '\n'
  
  // 追加写入
  await afs.write(path, line, { append: true })
  
  // 记录到事务日志
  await logTransaction({
    operation: 'append',
    path,
    timestamp: message.timestamp,
    size: line.length
  })
}
```

### 批量写入

```javascript
async function batchAppendHistory(
  path: string,
  messages: HistoryMessage[]
) {
  // 批量序列化
  const lines = messages.map(m => JSON.stringify(m) + '\n').join('')
  
  // 单次写入
  await afs.write(path, lines, { append: true })
}
```

### 带缓冲的写入

```javascript
class BufferedHistoryWriter {
  private buffer: HistoryMessage[] = []
  private flushInterval = 5000 // 5 秒
  
  constructor(private path: string) {
    setInterval(() => this.flush(), this.flushInterval)
  }
  
  append(message: HistoryMessage) {
    this.buffer.push(message)
    
    // 缓冲区满时立即刷新
    if (this.buffer.length >= 100) {
      this.flush()
    }
  }
  
  async flush() {
    if (this.buffer.length === 0) return
    
    const messages = this.buffer.splice(0)
    await batchAppendHistory(this.path, messages)
  }
}
```

## 读取操作

### 分页读取

```javascript
async function readHistoryPage(
  path: string,
  offset: number = 0,
  limit: number = 100
): Promise<HistoryMessage[]> {
  const content = await afs.read(path, { offset, limit })
  
  return content.data
    .split('\n')
    .filter(line => line.trim())
    .map(line => JSON.parse(line))
}
```

### 流式读取

```javascript
async function* streamHistory(
  path: string
): AsyncGenerator<HistoryMessage> {
  let offset = 0
  const batchSize = 1000
  
  while (true) {
    const batch = await readHistoryPage(path, offset, batchSize)
    
    if (batch.length === 0) break
    
    for (const message of batch) {
      yield message
    }
    
    offset += batchSize
  }
}

// 使用
for await (const message of streamHistory('/context/history/session_123')) {
  console.log(message)
}
```

### 时间范围查询

```javascript
async function readHistoryRange(
  path: string,
  startTime: string,
  endTime: string
): Promise<HistoryMessage[]> {
  const results: HistoryMessage[] = []
  
  for await (const message of streamHistory(path)) {
    if (message.timestamp >= startTime && message.timestamp <= endTime) {
      results.push(message)
    }
    
    // 假设按时间顺序,超出范围后可以提前退出
    if (message.timestamp > endTime) {
      break
    }
  }
  
  return results
}
```

### 全文搜索

```javascript
async function searchHistory(
  path: string,
  query: string
): Promise<HistoryMessage[]> {
  // 使用 AFS 的搜索功能
  const results = await afs.search(path, query)
  
  return results.map(entry => JSON.parse(entry.content))
}

// 示例
const matches = await searchHistory(
  '/context/history',
  'token window constraint'
)
```

## 索引优化

### 时间索引

```javascript
// 创建时间索引文件
async function buildTimeIndex(historyPath: string) {
  const index: { [date: string]: { offset: number, count: number } } = {}
  
  let offset = 0
  let currentDate = ''
  let count = 0
  
  for await (const message of streamHistory(historyPath)) {
    const date = message.timestamp.split('T')[0]
    
    if (date !== currentDate) {
      if (currentDate) {
        index[currentDate] = { offset: offset - count, count }
      }
      currentDate = date
      count = 0
    }
    
    count++
    offset++
  }
  
  // 保存索引
  await afs.write(`${historyPath}.index.json`, JSON.stringify(index))
  
  return index
}

// 使用索引快速定位
async function readHistoryByDate(
  historyPath: string,
  date: string
): Promise<HistoryMessage[]> {
  const index = JSON.parse(await afs.read(`${historyPath}.index.json`))
  const { offset, count } = index[date]
  
  return readHistoryPage(historyPath, offset, count)
}
```

### 用户/会话索引

```javascript
// 按用户或会话组织
async function organizeBySession(globalHistoryPath: string) {
  for await (const message of streamHistory(globalHistoryPath)) {
    const sessionId = message.metadata.session
    
    if (sessionId) {
      await afs.write(
        `/context/history/sessions/${sessionId}/messages.jsonl`,
        JSON.stringify(message) + '\n',
        { append: true }
      )
    }
  }
}
```

## 归档策略

### 冷热分离

```javascript
async function archiveOldHistory(
  historyPath: string,
  ageThreshold: number = 90 * 24 * 60 * 60 * 1000 // 90 天
) {
  const now = Date.now()
  const archivePath = historyPath.replace('/history/', '/history/archived/')
  
  let hotBuffer: HistoryMessage[] = []
  let coldBuffer: HistoryMessage[] = []
  
  for await (const message of streamHistory(historyPath)) {
    const age = now - new Date(message.timestamp).getTime()
    
    if (age > ageThreshold) {
      coldBuffer.push(message)
    } else {
      hotBuffer.push(message)
    }
  }
  
  // 写入归档
  await batchAppendHistory(archivePath, coldBuffer)
  
  // 重写热数据
  await afs.delete(historyPath)
  await batchAppendHistory(historyPath, hotBuffer)
}
```

### 压缩归档

```javascript
import { gzip } from 'zlib'
import { promisify } from 'util'

const gzipAsync = promisify(gzip)

async function compressArchive(archivePath: string) {
  // 读取归档数据
  const content = await afs.read(archivePath)
  
  // 压缩
  const compressed = await gzipAsync(content.data)
  
  // 写入压缩文件
  await afs.write(`${archivePath}.gz`, compressed)
  
  // 删除原文件
  await afs.delete(archivePath)
}
```

## 隐私和合规

### 敏感信息过滤

```javascript
async function sanitizeHistory(message: HistoryMessage): Promise<HistoryMessage> {
  // 检测并移除敏感信息
  const patterns = [
    /\b\d{4}[-\s]?\d{4}[-\s]?\d{4}[-\s]?\d{4}\b/g, // 信用卡
    /\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b/g, // 邮箱
    /\b\d{3}-\d{2}-\d{4}\b/g, // SSN
  ]
  
  let content = message.content as string
  
  for (const pattern of patterns) {
    content = content.replace(pattern, '[REDACTED]')
  }
  
  return { ...message, content }
}
```

### GDPR 删除请求

```javascript
async function eraseUserData(userId: string) {
  // 查找用户的所有记录
  const userHistory = await searchHistory('/context/history', `user:${userId}`)
  
  // 创建删除记录
  for (const message of userHistory) {
    await afs.write('/context/history/erasures.jsonl', JSON.stringify({
      id: message.id,
      userId,
      erasedAt: new Date().toISOString(),
      reason: 'GDPR deletion request'
    }) + '\n', { append: true })
  }
  
  // 注意: 不删除原始记录(用于审计),而是标记为已删除
  // 应用层在读取时过滤已删除记录
}
```

## 分析和洞察

### 统计分析

```javascript
async function analyzeHistory(historyPath: string) {
  const stats = {
    totalMessages: 0,
    byRole: {} as Record<string, number>,
    byDate: {} as Record<string, number>,
    avgTokens: 0,
    totalTokens: 0
  }
  
  for await (const message of streamHistory(historyPath)) {
    stats.totalMessages++
    
    // 按角色统计
    stats.byRole[message.role] = (stats.byRole[message.role] || 0) + 1
    
    // 按日期统计
    const date = message.timestamp.split('T')[0]
    stats.byDate[date] = (stats.byDate[date] || 0) + 1
    
    // Token 统计
    const tokens = message.metadata.tokens?.total || 0
    stats.totalTokens += tokens
  }
  
  stats.avgTokens = stats.totalTokens / stats.totalMessages
  
  return stats
}
```

### 会话重建

```javascript
async function reconstructSession(sessionId: string): Promise<HistoryMessage[]> {
  const messages: HistoryMessage[] = []
  
  for await (const message of streamHistory('/context/history')) {
    if (message.metadata.session === sessionId) {
      messages.push(message)
    }
  }
  
  // 按时间排序
  return messages.sort((a, b) => 
    a.timestamp.localeCompare(b.timestamp)
  )
}
```

## 最佳实践

### 1. 结构化元数据

始终记录完整的元数据,便于后续分析:
```javascript
const message: HistoryMessage = {
  id: generateId(),
  timestamp: new Date().toISOString(),
  role: 'assistant',
  content: response,
  metadata: {
    agent: 'chatbot',
    session: sessionId,
    model: 'gpt-4',
    modelVersion: '2024-01',
    tokens: { prompt: 100, completion: 50, total: 150 },
    latency: 1200,
    confidence: 0.95
  }
}
```

### 2. 使用批量写入

避免频繁的小写入:
```javascript
// ❌ 每条消息单独写入
for (const message of messages) {
  await appendHistory(path, message)
}

// ✅ 批量写入
await batchAppendHistory(path, messages)
```

### 3. 定期维护

定期清理、归档和索引:
```javascript
// 每天执行
cron.schedule('0 2 * * *', async () => {
  await archiveOldHistory('/context/history/messages')
  await buildTimeIndex('/context/history/messages')
  await compressArchive('/context/history/archived/*')
})
```

## 相关主题

- **[Memory - 结构化视图](memory.md)**: 从 History 提炼 Memory
- **[Scratchpad - 临时工作空间](scratchpad.md)**: 推理过程的临时数据

## 下一步

- **[Memory 详解](memory.md)**: 学习如何从 History 构建结构化记忆
- **[Context Constructor](../pipeline/constructor.md)**: 了解如何从 History 选择上下文
