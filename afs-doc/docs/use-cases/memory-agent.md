# 案例 1: 带记忆的对话 Agent

> **父主题**: [实战案例](../use-cases.md)

本案例展示如何使用 AFS 构建一个具有持久化记忆能力的对话 Agent,能够跨会话记住用户偏好和历史对话。

## 场景描述

构建一个个人助手 Agent,具备以下能力:
- 记住用户的偏好和属性
- 保存完整的对话历史
- 跨会话保持上下文连续性
- 自动提取和存储关键信息

## 完整代码

```javascript
import { AIAgent } from '@aigne/core'
import { AFS } from '@aigne/afs'
import { AFSHistory, UserProfileMemory } from '@aigne/afs-memory'

// 1. 配置存储
const storage = { url: 'file:./data/memory.db' }

// 2. 初始化 AFS
const afs = new AFS()
  // 挂载对话历史
  .mount(new AFSHistory({
    mountPath: '/context/history',
    storage,
    maxMessages: 1000,      // 最多保留 1000 条消息
    autoSummarize: true     // 自动摘要旧消息
  }))
  // 挂载用户画像
  .mount(new UserProfileMemory({
    mountPath: '/context/memory/user',
    storage
  }))

// 3. 创建 Agent
const agent = AIAgent.from({
  name: 'personal-assistant',
  instructions: `
    你是一个友好的个人助手,具有以下能力:
    
    ## 记忆能力
    - 你可以记住用户告诉你的任何信息
    - 使用 afs_write 保存重要信息到 /context/memory/user/
    - 使用 afs_read 读取已保存的用户信息
    
    ## 对话历史
    - 你可以访问之前的对话记录
    - 使用 afs_search 搜索历史对话
    
    ## 交互原则
    - 主动记住用户的偏好、兴趣和重要信息
    - 在后续对话中自然地使用这些信息
    - 如果用户询问之前提到的内容,从记忆中检索
  `,
  model: 'gpt-4-turbo',
  temperature: 0.7,
  afs
})

// 4. 会话管理
class ConversationSession {
  constructor(private agent: AIAgent, private userId: string) {}
  
  async chat(message: string): Promise<string> {
    const response = await this.agent.execute({
      message,
      userId: this.userId  // 传递用户 ID
    })
    
    return response.text
  }
  
  async getMemory(): Promise<any> {
    // 读取用户记忆
    try {
      const memory = await afs.read(`/context/memory/user/${this.userId}.json`)
      return JSON.parse(memory.data)
    } catch {
      return null
    }
  }
  
  async getHistory(limit: number = 10): Promise<any[]> {
    // 读取对话历史
    const history = await afs.search(
      '/context/history',
      `user:${this.userId}`
    )
    return history.slice(-limit)
  }
}

// 5. 使用示例
async function main() {
  const session = new ConversationSession(agent, 'user_alice')
  
  // 第一次对话
  console.log('User: 我叫 Alice,喜欢深色主题和极简设计')
  let reply = await session.chat('我叫 Alice,喜欢深色主题和极简设计')
  console.log('Agent:', reply)
  // Agent 会自动调用 afs_write 保存这些信息
  
  // 第二次对话
  console.log('\nUser: 我喜欢什么设计风格?')
  reply = await session.chat('我喜欢什么设计风格?')
  console.log('Agent:', reply)
  // Agent 会从记忆中读取并回答: "你喜欢极简设计"
  
  // 查看记忆
  console.log('\n=== 用户记忆 ===')
  const memory = await session.getMemory()
  console.log(JSON.stringify(memory, null, 2))
  
  // 查看历史
  console.log('\n=== 对话历史 ===')
  const history = await session.getHistory()
  history.forEach(h => {
    console.log(`[${h.role}]: ${h.content}`)
  })
}

main().catch(console.error)
```

## 技术要点

### 1. 自动记忆提取

Agent 会自动识别和保存关键信息:

```
User: 我叫 Alice,喜欢深色主题
Agent 内部操作:
  1. 识别: 用户名=Alice, 偏好={theme: dark}
  2. 调用: afs_write('/context/memory/user/user_alice.json', {...})
  3. 响应: "好的 Alice,我记住了你喜欢深色主题"
```

### 2. 上下文检索

Agent 可以主动搜索历史:

```
User: 我之前说过喜欢什么?
Agent 内部操作:
  1. 调用: afs_search('/context/history', 'user_alice 喜欢')
  2. 找到: "我喜欢深色主题和极简设计"
  3. 响应: "你之前说过喜欢深色主题和极简设计"
```

### 3. 记忆持久化

所有数据保存在 SQLite 数据库:

```
memory.db
├── history 表
│   ├── session_001
│   ├── session_002
│   └── ...
└── user_memory 表
    ├── user_alice
    ├── user_bob
    └── ...
```

## 进阶功能

### 添加事实记忆

```javascript
import { FSMemory } from '@aigne/afs-memory'

// 挂载事实记忆
afs.mount(new FSMemory({
  mountPath: '/context/memory/fact',
  storage
}))

// Agent 可以保存事实
// "Python 是一门编程语言" → /context/memory/fact/python.json
```

### 添加情节记忆

```javascript
// Agent 可以保存完整任务的摘要
await agent.execute({
  message: "帮我总结今天的对话",
  // Agent 会生成摘要并保存到 /context/memory/episodic/
})
```

### 多用户支持

```javascript
// 为不同用户创建独立的会话
const aliceSession = new ConversationSession(agent, 'user_alice')
const bobSession = new ConversationSession(agent, 'user_bob')

// 记忆完全隔离
await aliceSession.chat('我喜欢蓝色')
await bobSession.chat('我喜欢红色')
```

## 测试

```javascript
describe('Memory Agent', () => {
  it('should remember user preferences', async () => {
    const session = new ConversationSession(agent, 'test_user')
    
    await session.chat('我喜欢咖啡')
    const reply = await session.chat('我喜欢什么饮料?')
    
    expect(reply).toContain('咖啡')
  })
  
  it('should persist across sessions', async () => {
    const session1 = new ConversationSession(agent, 'test_user_2')
    await session1.chat('我住在北京')
    
    // 创建新会话
    const session2 = new ConversationSession(agent, 'test_user_2')
    const reply = await session2.chat('我住在哪里?')
    
    expect(reply).toContain('北京')
  })
})
```

## 性能优化

### 1. 限制历史长度

```javascript
new AFSHistory({
  maxMessages: 100,  // 只保留最近 100 条
  autoSummarize: true // 自动摘要旧消息
})
```

### 2. 缓存用户画像

```javascript
class CachedSession extends ConversationSession {
  private memoryCache: Map<string, any> = new Map()
  
  async getMemory() {
    if (this.memoryCache.has(this.userId)) {
      return this.memoryCache.get(this.userId)
    }
    
    const memory = await super.getMemory()
    this.memoryCache.set(this.userId, memory)
    return memory
  }
}
```

### 3. 批量更新

```javascript
// 累积多个更新,一次性写入
const updates = []
updates.push({ key: 'name', value: 'Alice' })
updates.push({ key: 'theme', value: 'dark' })

await afs.write(
  `/context/memory/user/${userId}.json`,
  JSON.stringify(updates)
)
```

## 常见问题

**Q: 如何清除用户记忆?**

```javascript
await afs.delete(`/context/memory/user/${userId}.json`)
await afs.delete(`/context/history/user_${userId}`, { recursive: true })
```

**Q: 如何导出用户数据?**

```javascript
const memory = await session.getMemory()
const history = await session.getHistory(9999)

const export = { memory, history }
fs.writeFileSync('user_data.json', JSON.stringify(export, null, 2))
```

**Q: 如何处理敏感信息?**

```javascript
// 配置加密存储
const storage = {
  url: 'file:./memory.db',
  options: {
    encryption: true,
    encryptionKey: process.env.ENCRYPTION_KEY
  }
}
```

## 相关主题

- **[案例 2: GitHub MCP 集成](github-mcp.md)**: 学习外部服务集成
- **[Memory 详解](../context-repository/memory.md)**: 深入理解记忆类型

## 下一步

- **[GitHub MCP 集成](github-mcp.md)**: 学习第二个案例
- **[最佳实践](../best-practices.md)**: 优化和部署指南
