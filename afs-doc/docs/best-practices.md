# 工程实践指南

> **前置阅读**: [AIGNE 框架实现](implementation.md) • [实战案例](use-cases.md)

本文档总结使用 AFS 的最佳实践、设计模式和常见陷阱,帮助你构建高质量的 GenAI 系统。

## 架构设计原则

### 1. 模块化设计

**原则**: 将功能分解为独立的可挂载模块

**示例**:
```javascript
// ❌ 耦合的设计
class MonolithicAgent {
  async processWithMemoryAndGitHub(input) {
    // 内存、GitHub、业务逻辑混在一起
  }
}

// ✅ 模块化设计
const afs = new AFS()
  .mount(new FSMemory({ mountPath: '/context/memory' }))
  .mount(new GitHubMCP({ mountPath: '/modules/github' }))

const agent = AIAgent.from({ afs })
// Agent 通过 AFS 访问各个模块
```

### 2. 关注点分离

**原则**: 数据、业务逻辑、工具各司其职

**目录结构**:
```
/context/
├── history/    # 数据: 历史记录
├── memory/     # 数据: 结构化记忆
└── pad/        # 数据: 临时工作区

/modules/       # 工具: 外部服务
├── github-mcp/
└── slack-mcp/

/tools/         # 工具: 业务逻辑
├── analyzer.js
└── validator.js
```

### 3. 最小暴露原则

**原则**: 只暴露必要的接口和数据

```javascript
// ❌ 暴露过多
afs.mount(new SystemFS({ 
  rootPath: '/',  // 整个文件系统
  sandbox: false 
}))

// ✅ 最小暴露
afs.mount(new SystemFS({ 
  rootPath: '/workspace/project',  // 仅项目目录
  sandbox: true 
}))
```

## 性能优化

### 1. 批量操作

```javascript
// ❌ 逐个读取
const contents = []
for (const path of paths) {
  contents.push(await afs.read(path))
}

// ✅ 并行读取
const contents = await Promise.all(
  paths.map(p => afs.read(p))
)
```

### 2. 缓存策略

```javascript
import { LRUCache } from 'lru-cache'

class CachedAFS {
  private cache = new LRUCache({ max: 1000, ttl: 60000 })
  
  async read(path: string): Promise<Content> {
    // 检查缓存
    const cached = this.cache.get(path)
    if (cached) return cached
    
    // 读取并缓存
    const content = await this.afs.read(path)
    this.cache.set(path, content)
    
    return content
  }
}
```

### 3. 懒加载

```javascript
// ❌ 一次性加载所有
const allMemory = await afs.list('/context/memory', { maxDepth: 10 })

// ✅ 按需加载
const criticalMemory = await afs.list('/context/memory/user')
// 其他内容稍后或按需加载
```

### 4. Token 预算管理

```javascript
const budgetManager = new TokenBudgetManager({
  total: 100000,
  allocation: {
    system: 1000,
    history: 30000,    // 30%
    memory: 20000,     // 20%
    knowledge: 20000,  // 20%
    working: 29000     // 29%
  }
})

// 严格控制在预算内
const manifest = await constructor.build({
  query,
  budget: budgetManager.allocation
})
```

## 数据管理

### 1. 定期清理

```javascript
import cron from 'node-cron'

// 每天凌晨 2 点清理
cron.schedule('0 2 * * *', async () => {
  // 清理过期 scratchpad
  await cleanupScratchpads()
  
  // 归档旧历史
  await archiveOldHistory(90) // 90 天
  
  // 去重记忆
  await deduplicateMemory()
})
```

### 2. 版本管理

```javascript
// 为关键数据维护版本
async function updateWithVersion(path: string, content: any) {
  const existing = await afs.read(path).catch(() => null)
  const version = existing ? existing.metadata.version + 1 : 1
  
  await afs.write(path, JSON.stringify(content), {
    metadata: {
      version,
      previousVersion: existing?.metadata.version,
      updatedAt: new Date().toISOString()
    }
  })
}
```

### 3. 备份策略

```javascript
// 定期备份到多个位置
async function backupMemory() {
  const timestamp = new Date().toISOString()
  
  // 本地备份
  await afs.copy(
    '/context/memory',
    `/backups/memory_${timestamp}`
  )
  
  // 云存储备份
  await uploadToS3(
    '/context/memory',
    `s3://backups/memory_${timestamp}`
  )
}
```

## 错误处理

### 1. 优雅降级

```javascript
async function robustRead(path: string, fallback: string = ''): Promise<string> {
  try {
    const content = await afs.read(path)
    return content.data
  } catch (error) {
    console.warn(`Failed to read ${path}, using fallback`)
    return fallback
  }
}
```

### 2. 重试机制

```javascript
async function retryableOperation<T>(
  operation: () => Promise<T>,
  maxRetries: number = 3
): Promise<T> {
  let lastError: Error
  
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await operation()
    } catch (error) {
      lastError = error
      await sleep(Math.pow(2, i) * 1000) // 指数退避
    }
  }
  
  throw lastError!
}

// 使用
const content = await retryableOperation(() => 
  afs.read('/context/memory/critical')
)
```

### 3. 日志和监控

```javascript
import { createLogger } from 'winston'

const logger = createLogger({
  level: 'info',
  format: winston.format.json(),
  transports: [
    new winston.transports.File({ filename: 'error.log', level: 'error' }),
    new winston.transports.File({ filename: 'combined.log' })
  ]
})

// 包装 AFS 操作
async function monitoredRead(path: string): Promise<Content> {
  const startTime = Date.now()
  
  try {
    const content = await afs.read(path)
    
    logger.info('AFS read success', {
      path,
      duration: Date.now() - startTime,
      size: content.data.length
    })
    
    return content
  } catch (error) {
    logger.error('AFS read failed', {
      path,
      duration: Date.now() - startTime,
      error: error.message
    })
    
    throw error
  }
}
```

## 安全实践

### 1. 路径验证

```javascript
function validatePath(path: string): boolean {
  // 禁止路径遍历
  if (path.includes('..')) return false
  
  // 必须是绝对路径
  if (!path.startsWith('/')) return false
  
  // 禁止访问系统目录
  const forbidden = ['/system/secrets', '/admin']
  if (forbidden.some(f => path.startsWith(f))) return false
  
  return true
}

// 使用
async function safeRead(path: string) {
  if (!validatePath(path)) {
    throw new Error('Invalid path')
  }
  
  return afs.read(path)
}
```

### 2. 权限控制

```javascript
class AccessControlledAFS {
  async read(path: string, user: User): Promise<Content> {
    if (!this.hasPermission(user, path, 'read')) {
      throw new Error('Permission denied')
    }
    
    return this.afs.read(path)
  }
  
  private hasPermission(user: User, path: string, operation: string): boolean {
    // 检查用户权限
    const acl = this.getACL(path)
    return acl[operation]?.includes(user.id) || user.isAdmin
  }
}
```

### 3. 数据加密

```javascript
import crypto from 'crypto'

class EncryptedStorage {
  private key = Buffer.from(process.env.ENCRYPTION_KEY!, 'hex')
  
  async write(path: string, content: string): Promise<void> {
    const encrypted = this.encrypt(content)
    await this.afs.write(path, encrypted)
  }
  
  async read(path: string): Promise<string> {
    const encrypted = await this.afs.read(path)
    return this.decrypt(encrypted.data)
  }
  
  private encrypt(text: string): string {
    const iv = crypto.randomBytes(16)
    const cipher = crypto.createCipheriv('aes-256-cbc', this.key, iv)
    const encrypted = Buffer.concat([cipher.update(text, 'utf8'), cipher.final()])
    return iv.toString('hex') + ':' + encrypted.toString('hex')
  }
  
  private decrypt(text: string): string {
    const [ivHex, encryptedHex] = text.split(':')
    const iv = Buffer.from(ivHex, 'hex')
    const encrypted = Buffer.from(encryptedHex, 'hex')
    const decipher = crypto.createDecipheriv('aes-256-cbc', this.key, iv)
    return Buffer.concat([decipher.update(encrypted), decipher.final()]).toString('utf8')
  }
}
```

## 测试策略

### 1. 单元测试

```javascript
describe('AFS Operations', () => {
  let afs: AFS
  
  beforeEach(() => {
    afs = new AFS()
    afs.mount(new FSMemory({ storage: { url: 'file::memory:' } }))
  })
  
  it('should write and read', async () => {
    await afs.write('/test/item', 'content')
    const result = await afs.read('/test/item')
    expect(result.data).toBe('content')
  })
  
  it('should search', async () => {
    await afs.write('/test/doc1', 'hello world')
    await afs.write('/test/doc2', 'goodbye world')
    
    const results = await afs.search('/test', 'hello')
    expect(results).toHaveLength(1)
    expect(results[0].path).toBe('/test/doc1')
  })
})
```

### 2. 集成测试

```javascript
describe('Memory Agent Integration', () => {
  let agent: AIAgent
  
  beforeEach(async () => {
    const afs = new AFS()
      .mount(new AFSHistory({ storage: { url: 'file::memory:' } }))
      .mount(new UserProfileMemory({ storage: { url: 'file::memory:' } }))
    
    agent = AIAgent.from({ afs })
  })
  
  it('should remember user preferences', async () => {
    await agent.execute({ message: '我喜欢蓝色' })
    const response = await agent.execute({ message: '我喜欢什么颜色?' })
    
    expect(response.text).toContain('蓝色')
  })
})
```

### 3. 端到端测试

```javascript
describe('Complete Workflow', () => {
  it('should handle full context engineering pipeline', async () => {
    // 1. 构建上下文
    const manifest = await constructor.build({ query: 'test' })
    expect(manifest.entries.length).toBeGreaterThan(0)
    
    // 2. 加载上下文
    const context = await updater.load(manifest)
    expect(context.history).toBeDefined()
    
    // 3. 执行推理
    const response = await agent.execute({ context, message: 'test' })
    expect(response.text).toBeTruthy()
    
    // 4. 评估输出
    const evaluation = await evaluator.process({
      input: 'test',
      output: response.text,
      context
    })
    expect(evaluation.validated).toBe(true)
  })
})
```

## 部署建议

### 1. 环境配置

```javascript
// config/production.js
export default {
  afs: {
    storage: {
      url: process.env.DATABASE_URL,
      options: {
        poolSize: 20,
        ssl: true
      }
    }
  },
  agent: {
    model: 'gpt-4-turbo',
    temperature: 0.7,
    maxRetries: 3
  },
  performance: {
    cacheSize: 5000,
    cacheTTL: 300000, // 5 分钟
    maxConcurrency: 10
  }
}
```

### 2. 健康检查

```javascript
import express from 'express'

const app = express()

app.get('/health', async (req, res) => {
  try {
    // 检查 AFS 连接
    await afs.list('/context/memory', { maxDepth: 1 })
    
    // 检查 Agent 可用性
    await agent.execute({ message: 'ping', timeout: 5000 })
    
    res.json({ status: 'healthy' })
  } catch (error) {
    res.status(503).json({ status: 'unhealthy', error: error.message })
  }
})

app.listen(3000)
```

### 3. 监控指标

```javascript
import { Counter, Histogram, register } from 'prom-client'

// 定义指标
const afsOperations = new Counter({
  name: 'afs_operations_total',
  help: 'Total number of AFS operations',
  labelNames: ['operation', 'status']
})

const afsLatency = new Histogram({
  name: 'afs_operation_duration_seconds',
  help: 'AFS operation duration',
  labelNames: ['operation']
})

// 包装操作
async function instrumentedRead(path: string): Promise<Content> {
  const timer = afsLatency.startTimer({ operation: 'read' })
  
  try {
    const result = await afs.read(path)
    afsOperations.inc({ operation: 'read', status: 'success' })
    return result
  } catch (error) {
    afsOperations.inc({ operation: 'read', status: 'error' })
    throw error
  } finally {
    timer()
  }
}

// 暴露指标
app.get('/metrics', (req, res) => {
  res.set('Content-Type', register.contentType)
  res.end(register.metrics())
})
```

## 常见陷阱

### 1. ❌ 过度使用 LLM

```javascript
// ❌ 每次都调用 LLM
for (const item of items) {
  const analysis = await llm.generate(`Analyze: ${item}`)
}

// ✅ 批量处理或使用规则
const simpleItems = items.filter(i => canUseRules(i))
const complexItems = items.filter(i => !canUseRules(i))

simpleItems.forEach(i => analyzeWithRules(i))
const batchAnalysis = await llm.generate(`Analyze: ${complexItems.join('\n')}`)
```

### 2. ❌ 忽略 Token 限制

```javascript
// ❌ 无限制加载
const allHistory = await loadFullHistory()  // 可能超过 128K tokens

// ✅ 控制大小
const recentHistory = await loadRecentHistory({ maxTokens: 30000 })
```

### 3. ❌ 不处理失败

```javascript
// ❌ 假设一切顺利
const content = await afs.read(path)

// ✅ 处理错误
try {
  const content = await afs.read(path)
} catch (error) {
  logger.error('Read failed', { path, error })
  // 使用默认值或重试
}
```

## 调试技巧

### 1. 启用详细日志

```javascript
import { setLogLevel } from '@aigne/core'

setLogLevel('debug')

// 所有操作都会输出日志
await afs.read('/context/memory/user')
// → [DEBUG] AFS: resolving path /context/memory/user
// → [DEBUG] AFS: found module FSMemory
// → [DEBUG] FSMemory: reading from SQLite
// → [DEBUG] AFS: read complete, size=256
```

### 2. 追踪上下文流

```javascript
// 为每个请求生成唯一 ID
const requestId = generateId()

// 在所有操作中传递
const manifest = await constructor.build({ query, requestId })
const context = await updater.load(manifest, { requestId })
const response = await agent.execute({ context, requestId })

// 通过 requestId 追踪整个流程
```

### 3. 可视化 AFS

```javascript
import { AFSExplorer } from '@aigne/dev-tools'

// 启动 Web 界面
const explorer = new AFSExplorer(afs)
explorer.start(3000)

// 访问 http://localhost:3000
// 可视化浏览 AFS 内容,查看元数据,执行操作
```

## 资源

- **GitHub**: https://github.com/AIGNE-io/aigne-framework
- **文档**: https://docs.aigne.io
- **社区**: https://discord.gg/aigne
- **示例**: https://github.com/AIGNE-io/examples

## 总结

AFS 的核心价值在于:
1. **统一抽象**: 简化异构资源的管理
2. **可追溯性**: 完整的审计和溯源能力
3. **可扩展性**: 灵活的插件架构
4. **工程化**: 将 AI 系统纳入软件工程体系

遵循本文档的最佳实践,你可以构建出可维护、可扩展、生产就绪的 GenAI 系统。

## 相关主题

- **[架构设计](architecture.md)**: 理解设计原理
- **[实战案例](use-cases.md)**: 学习实际应用
- **[AIGNE 实现](implementation.md)**: 深入技术细节
