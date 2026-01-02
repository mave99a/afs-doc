# AIGNE 框架实现

> **前置阅读**: [架构设计](architecture.md) • [上下文工程管道](pipeline.md)

本文档介绍 AFS 在 AIGNE 框架中的具体实现,包括核心模块、API 设计和集成方式。

## AIGNE 简介

**AIGNE** (AI Generation Engine) 是一个功能化的 GenAI 开发框架,旨在简化和加速 AI Agent 的构建。

**核心特性**:
- 函数式编程范式
- 多 LLM 原生支持 (OpenAI, Claude, Gemini, DeepSeek, Ollama)
- 内置 MCP (Model Context Protocol) 集成
- 模块化架构
- TypeScript/JavaScript 生态

**GitHub**: https://github.com/AIGNE-io/aigne-framework

## 核心模块

### 1. AFS 模块

`@aigne/afs` 提供虚拟文件系统抽象:

```javascript
import { AFS } from '@aigne/afs'

const afs = new AFS()

// 标准文件操作
await afs.list('/context/memory')
await afs.read('/context/history/session_123')
await afs.write('/context/memory/fact/item', data)
await afs.search('/knowledge', 'architecture')
await afs.exec('/tools/analyzer', { input: data })
```

### 2. SystemFS 模块

`SystemFS` 实现虚拟文件系统:

```typescript
import { SystemFS } from '@aigne/afs'

const systemFS = new SystemFS({
  rootPath: '/workspace',  // 根目录
  sandbox: true,           // 沙箱模式
  enableSearch: true       // 启用 ripgrep 搜索
})

// 挂载到 AFS
afs.mount(systemFS)
```

**特性**:
- 沙箱隔离: 限制访问范围
- 递归列表: 支持嵌套目录遍历
- 全文搜索: 集成 ripgrep
- 元数据支持: 时间戳、大小、权限
- 流式读取: 大文件分批读取

### 3. 内存管理模块

#### FSMemory

通用内存存储:

```javascript
import { FSMemory } from '@aigne/afs-memory'

const memory = new FSMemory({
  mountPath: '/context/memory',
  storage: {
    url: 'file:./memory.sqlite3'  // SQLite 存储
    // 或 'redis://localhost:6379'
    // 或 'postgresql://...'
  }
})

afs.mount(memory)
```

#### AFSHistory

对话历史管理:

```javascript
import { AFSHistory } from '@aigne/afs-history'

const history = new AFSHistory({
  mountPath: '/context/history',
  storage: { url: 'file:./history.db' },
  maxMessages: 1000,  // 最大消息数
  autoSummarize: true // 自动摘要旧消息
})

afs.mount(history)
```

#### UserProfileMemory

用户画像管理:

```javascript
import { UserProfileMemory } from '@aigne/afs-user-profile-memory'

const userMemory = new UserProfileMemory({
  mountPath: '/context/memory/user',
  storage: { url: 'file:./users.db' }
})

afs.mount(userMemory)

// 自动追踪用户属性
await userMemory.track('user_123', {
  preference: { theme: 'dark' },
  interest: 'AI architecture'
})
```

### 4. MCP 集成

通过 `MCPAgent` 挂载 MCP 服务器:

```javascript
import { MCPAgent } from '@aigne/core'

const githubMCP = await MCPAgent.from({
  command: 'docker',
  args: [
    'run', '-i', '--rm',
    '-e', `GITHUB_PERSONAL_ACCESS_TOKEN=${process.env.TOKEN}`,
    'ghcr.io/github/github-mcp'
  ]
})

afs.mount(githubMCP)
// 自动挂载到 /modules/github-mcp/
```

**支持的 MCP 服务器**:
- GitHub MCP
- Slack MCP
- Filesystem MCP
- PostgreSQL MCP
- 自定义 MCP 服务器

## Agent 集成

### 创建带 AFS 的 Agent

```javascript
import { AIAgent } from '@aigne/core'
import { AFS } from '@aigne/afs'
import { AFSHistory, UserProfileMemory } from '@aigne/afs-memory'

// 1. 初始化 AFS
const afs = new AFS()
  .mount(new AFSHistory({ storage: { url: 'file:./memory.db' } }))
  .mount(new UserProfileMemory({ storage: { url: 'file:./memory.db' } }))

// 2. 创建 Agent
const agent = AIAgent.from({
  name: 'my-agent',
  instructions: `
    You are a helpful assistant with access to persistent memory.
    Use afs_read to access context and afs_write to save information.
  `,
  model: 'gpt-4',
  afs,  // 注入 AFS
  inputKey: 'message'
})

// 3. 执行对话
const response = await agent.execute({
  message: "记住我喜欢深色主题"
})

console.log(response)
// Agent 自动调用 afs_write 保存偏好
```

### Agent 的 AFS 工具

当 Agent 配置了 AFS 时,自动获得以下工具:

```typescript
interface AFSTools {
  afs_list(path: string, options?: ListOptions): Promise<Entry[]>
  afs_read(path: string, options?: ReadOptions): Promise<Content>
  afs_write(path: string, content: string, options?: WriteOptions): Promise<void>
  afs_search(path: string, query: string, options?: SearchOptions): Promise<Entry[]>
  afs_exec(path: string, args: any): Promise<any>
  afs_delete(path: string, options?: DeleteOptions): Promise<void>
  afs_rename(oldPath: string, newPath: string): Promise<void>
}
```

Agent 可以自主决定何时使用这些工具。

## Context Engineering Pipeline 实现

### Constructor 实现

```javascript
import { ContextConstructor } from '@aigne/context-engineering'

const constructor = new ContextConstructor({
  afs,
  tokenBudget: {
    total: 100000,
    allocation: {
      system: 1000,
      tools: 2000,
      history: 30000,
      memory: 20000,
      knowledge: 20000,
      working: 27000
    }
  },
  retrievalStrategy: 'hybrid',
  rankingStrategy: 'multi-objective'
})

// 构建上下文
const manifest = await constructor.build({
  query: "如何使用 AFS?",
  sessionId: "session_123",
  userId: "user_456"
})
```

### Updater 实现

```javascript
import { ContextUpdater } from '@aigne/context-engineering'

const updater = new ContextUpdater({ afs })

// 加载上下文
const loadedContext = await updater.load(manifest)

// 注入到 Agent
agent.setContext(loadedContext)
```

### Evaluator 实现

```javascript
import { ContextEvaluator } from '@aigne/context-engineering'

const evaluator = new ContextEvaluator({
  afs,
  validators: ['factual', 'relevance', 'completeness'],
  extractors: ['facts', 'intent', 'sentiment']
})

// 评估输出
const result = await evaluator.process({
  input: query,
  output: response,
  context: loadedContext,
  sessionId: "session_123"
})

if (!result.validated) {
  console.warn('Validation failed:', result.errors)
}
```

## 完整示例: 记忆 Agent

```javascript
import { AIAgent, MCPAgent } from '@aigne/core'
import { AFS } from '@aigne/afs'
import { AFSHistory, UserProfileMemory } from '@aigne/afs-memory'
import { 
  ContextConstructor, 
  ContextUpdater, 
  ContextEvaluator 
} from '@aigne/context-engineering'

// 1. 设置 AFS
const storage = { url: 'file:./data/memory.db' }

const afs = new AFS()
  .mount(new AFSHistory({ storage }))
  .mount(new UserProfileMemory({ storage, context: aigne.newContext() }))

// 2. 设置管道
const constructor = new ContextConstructor({
  afs,
  tokenBudget: { total: 100000 }
})

const updater = new ContextUpdater({ afs })

const evaluator = new ContextEvaluator({ afs })

// 3. 创建 Agent
const agent = AIAgent.from({
  name: 'memory-agent',
  instructions: `
    You are a helpful assistant with persistent memory.
    You can remember user preferences and past conversations.
  `,
  model: 'gpt-4-turbo',
  afs
})

// 4. 处理对话
async function handleMessage(userId: string, message: string) {
  const sessionId = `session_${Date.now()}`
  
  // 构建上下文
  const manifest = await constructor.build({
    query: message,
    sessionId,
    userId
  })
  
  // 加载上下文
  const context = await updater.load(manifest)
  
  // 执行推理
  const response = await agent.execute({
    message,
    context
  })
  
  // 评估和更新
  await evaluator.process({
    input: message,
    output: response.text,
    context,
    sessionId
  })
  
  return response.text
}

// 使用
const response1 = await handleMessage('user_123', '我喜欢深色主题')
// → "好的,我记住了您喜欢深色主题。"

const response2 = await handleMessage('user_123', '我喜欢什么主题?')
// → "根据我的记录,您喜欢深色主题。"
```

## 配置选项

### AFS 配置

```typescript
interface AFSConfig {
  rootPath?: string        // 根目录
  sandbox?: boolean        // 沙箱模式
  enableSearch?: boolean   // 启用全文搜索
  searchEngine?: string    // 搜索引擎 (ripgrep/native)
  metadata?: object        // 默认元数据
}
```

### 存储配置

```typescript
interface StorageConfig {
  url: string              // 存储 URL
  // file:./data.db
  // redis://localhost:6379
  // postgresql://user:pass@host/db
  // s3://bucket/key
  
  options?: {
    encryption?: boolean   // 加密存储
    compression?: boolean  // 压缩存储
    ttl?: number          // 数据过期时间(秒)
  }
}
```

### Agent 配置

```typescript
interface AgentConfig {
  name: string
  instructions: string
  model: string            // 模型标识
  temperature?: number     // 0-1
  maxTokens?: number       // 最大输出 token
  afs?: AFS               // AFS 实例
  tools?: Tool[]          // 额外工具
  memory?: boolean        // 启用内存 (简化配置)
}
```

## 部署选项

### 本地开发

```bash
npm install @aigne/core @aigne/afs @aigne/afs-memory
```

```javascript
// app.js
import { AIAgent } from '@aigne/core'
import { AFS } from '@aigne/afs'

const afs = new AFS()
// ... 配置

const agent = AIAgent.from({ afs, ... })

// 运行
node app.js
```

### Docker 部署

```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

# 挂载数据目录
VOLUME ["/app/data"]

CMD ["node", "app.js"]
```

```bash
docker build -t my-agent .
docker run -v ./data:/app/data my-agent
```

### 云部署

支持部署到:
- AWS Lambda (serverless)
- Azure Functions
- Google Cloud Run
- Kubernetes

**注意**: 需要配置持久化存储(如 S3、PostgreSQL)

## 性能优化

### 1. 连接池

```javascript
const storage = {
  url: 'postgresql://...',
  options: {
    poolSize: 10,
    maxWaitTime: 5000
  }
}
```

### 2. 缓存

```javascript
import { CachedAFS } from '@aigne/afs'

const cachedAFS = new CachedAFS({
  backend: afs,
  cacheSize: 1000,  // LRU 缓存大小
  ttl: 60000        // 缓存过期时间 (ms)
})
```

### 3. 批量操作

```javascript
// ❌ 逐个操作
for (const path of paths) {
  await afs.read(path)
}

// ✅ 批量操作
const contents = await Promise.all(
  paths.map(p => afs.read(p))
)
```

## 调试工具

### AFS Explorer

可视化 AFS 内容:

```javascript
import { AFSExplorer } from '@aigne/dev-tools'

const explorer = new AFSExplorer(afs)
explorer.start(3000)
// 访问 http://localhost:3000 查看 AFS 内容
```

### 日志

启用详细日志:

```javascript
import { setLogLevel } from '@aigne/core'

setLogLevel('debug')

// 所有 AFS 操作都会输出日志
await afs.read('/context/memory/fact/item')
// → [DEBUG] AFS read: /context/memory/fact/item
// → [DEBUG] Module: FSMemory
// → [DEBUG] Result: {...}
```

## 子主题

- **[AFS 模块架构](implementation/afs-module.md)**: 深入了解模块实现
- **[上下文操作实现](implementation/context-ops.md)**: 管道组件的代码实现

## 下一步

- **[实战案例](use-cases.md)**: 通过实际例子学习使用
- **[最佳实践](best-practices.md)**: 了解工程实践和设计模式
