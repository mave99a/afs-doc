# 文件系统抽象

> **父主题**: [架构设计](../architecture.md)

本文档详细介绍 AFS 文件系统抽象的设计和实现细节。

## 抽象层的职责

文件系统抽象层是 AFS 的核心,负责:

1. **提供统一接口**: 隐藏底层存储的异构性
2. **管理命名空间**: 维护全局一致的路径体系
3. **处理元数据**: 为所有资源提供结构化描述
4. **控制访问**: 实施权限和隔离策略
5. **记录操作**: 生成完整的审计日志

## 核心接口设计

### 基础操作接口

```typescript
interface FileSystem {
  // 列出目录内容
  list(path: string, options?: ListOptions): Promise<Entry[]>
  
  // 读取文件内容
  read(path: string, options?: ReadOptions): Promise<Content>
  
  // 写入文件
  write(path: string, content: string, options?: WriteOptions): Promise<void>
  
  // 搜索内容
  search(path: string, query: string, options?: SearchOptions): Promise<Entry[]>
  
  // 删除文件或目录
  delete(path: string, options?: DeleteOptions): Promise<void>
  
  // 重命名或移动
  rename(oldPath: string, newPath: string): Promise<void>
  
  // 执行可执行文件
  exec(path: string, args: any): Promise<any>
}
```

### 选项类型定义

```typescript
interface ListOptions {
  maxDepth?: number        // 递归深度
  pattern?: string         // Glob 模式
  includeMetadata?: boolean // 是否包含完整元数据
  disableGitignore?: boolean
}

interface ReadOptions {
  offset?: number          // 起始行号
  limit?: number           // 读取行数
  encoding?: string        // 字符编码
}

interface WriteOptions {
  append?: boolean         // 追加模式
  createParents?: boolean  // 自动创建父目录
  metadata?: Metadata      // 附加元数据
}

interface SearchOptions {
  caseSensitive?: boolean  // 大小写敏感
  limit?: number           // 结果数量限制
  filePattern?: string     // 文件名过滤
}

interface DeleteOptions {
  recursive?: boolean      // 递归删除目录
  force?: boolean          // 强制删除
}
```

## 统一命名空间

### 路径规范

所有路径都遵循 Unix 风格:

- **绝对路径**: 以 `/` 开头,如 `/context/memory/user`
- **路径分隔符**: 始终使用 `/`,即使在 Windows 上
- **特殊路径**: `.` 表示当前目录,`..` 表示父目录
- **大小写**: 敏感(Linux/Mac 风格)

**路径示例**:
```
/context/history/session_123/messages
/context/memory/episodic/task_456
/modules/github-mcp/search_repositories
/tools/data-processor
```

### 命名空间规划

**顶层命名空间**:
```
/
├── context/        # 上下文资源
├── modules/        # 挂载的外部模块
├── tools/          # 可执行工具
├── knowledge/      # 知识库
└── system/         # 系统配置和日志
```

**context 命名空间**:
```
/context/
├── history/        # 历史记录
│   ├── global/     # 全局历史
│   └── agent_*/    # 按 Agent 分组
├── memory/         # 记忆存储
│   ├── episodic/   # 情节记忆
│   ├── fact/       # 事实记忆
│   ├── experiential/ # 经验记忆
│   ├── procedural/ # 过程记忆
│   └── user/       # 用户记忆
└── pad/            # 临时工作区
    └── task_*/     # 按任务分组
```

**modules 命名空间**:
```
/modules/
├── github-mcp/     # GitHub MCP 服务
│   ├── search_repositories
│   ├── list_issues
│   └── create_pr
├── slack-mcp/      # Slack MCP 服务
└── custom-api/     # 自定义 API
```

### 命名约定

**文件命名**:
- 使用小写字母和下划线: `user_profile.json`
- 避免空格和特殊字符
- 使用有意义的描述性名称

**目录命名**:
- 使用单数形式: `memory` 而非 `memories`
- 保持简洁: 最多 2-3 个单词
- 反映内容类型: `episodic` 而非 `type1`

## Entry 和 Content 数据结构

### Entry: 文件/目录条目

```typescript
interface Entry {
  // 路径信息
  id: string              // 唯一标识符
  path: string            // 完整路径
  name: string            // 文件名
  
  // 基本属性
  type: 'file' | 'directory' | 'executable'
  size: number            // 字节数
  
  // 时间戳
  createdAt: string       // ISO 8601 格式
  updatedAt: string
  accessedAt?: string
  
  // 元数据
  metadata: Metadata
  
  // 子条目(仅目录)
  children?: Entry[]
}
```

### Content: 文件内容

```typescript
interface Content {
  // 路径信息
  path: string
  
  // 内容数据
  data: string | Buffer   // 文本或二进制
  encoding?: string       // 编码方式
  
  // 分页信息
  offset: number          // 起始行号
  limit: number           // 返回行数
  totalLines: number      // 总行数
  truncated: boolean      // 是否被截断
  
  // 元数据
  metadata: Metadata
}
```

## 挂载机制详解

### MountableModule 接口

```typescript
interface MountableModule {
  // 挂载配置
  mountPath: string       // 挂载点
  name: string            // 模块名称
  version?: string        // 版本号
  
  // 必须实现的方法
  list(path: string, options?: ListOptions): Promise<Entry[]>
  read(path: string, options?: ReadOptions): Promise<Content>
  
  // 可选实现的方法
  write?(path: string, content: string, options?: WriteOptions): Promise<void>
  search?(path: string, query: string, options?: SearchOptions): Promise<Entry[]>
  delete?(path: string, options?: DeleteOptions): Promise<void>
  rename?(oldPath: string, newPath: string): Promise<void>
  exec?(path: string, args: any): Promise<any>
  
  // 生命周期钩子
  onMount?(): Promise<void>
  onUnmount?(): Promise<void>
}
```

### 挂载流程

```javascript
class AFS {
  private modules: Map<string, MountableModule> = new Map()
  
  mount(module: MountableModule): this {
    // 1. 验证挂载路径
    if (!module.mountPath.startsWith('/')) {
      throw new Error('Mount path must be absolute')
    }
    
    // 2. 检查路径冲突
    for (const [path, _] of this.modules) {
      if (path === module.mountPath || path.startsWith(module.mountPath + '/')) {
        throw new Error(`Mount path ${module.mountPath} conflicts with ${path}`)
      }
    }
    
    // 3. 注册模块
    this.modules.set(module.mountPath, module)
    
    // 4. 调用生命周期钩子
    module.onMount?.()
    
    return this
  }
  
  unmount(mountPath: string): this {
    const module = this.modules.get(mountPath)
    if (module) {
      module.onUnmount?.()
      this.modules.delete(mountPath)
    }
    return this
  }
}
```

### 路径解析和路由

```javascript
class AFS {
  private resolveModule(path: string): [MountableModule, string] {
    // 查找最长匹配的挂载点
    let bestMatch: [MountableModule, string] | null = null
    let maxLength = 0
    
    for (const [mountPath, module] of this.modules) {
      if (path.startsWith(mountPath) && mountPath.length > maxLength) {
        const relativePath = path.slice(mountPath.length) || '/'
        bestMatch = [module, relativePath]
        maxLength = mountPath.length
      }
    }
    
    if (!bestMatch) {
      throw new Error(`No module mounted at path: ${path}`)
    }
    
    return bestMatch
  }
  
  async read(path: string, options?: ReadOptions): Promise<Content> {
    const [module, relativePath] = this.resolveModule(path)
    return module.read(relativePath, options)
  }
}
```

## Schema 驱动的自动投影

### 概念

通过声明式 schema 自动将外部资源投影到文件系统:

- **REST API**: 使用 OpenAPI/Swagger schema
- **GraphQL**: 使用 GraphQL type definitions
- **MCP**: 使用 MCP tool schemas
- **数据库**: 使用表结构定义

### OpenAPI 示例

```yaml
# GitHub API schema
paths:
  /repos/{owner}/{repo}/issues:
    get:
      operationId: list_issues
      parameters:
        - name: owner
        - name: repo
```

**自动投影为**:
```
/modules/github-mcp/
└── repos/
    └── {owner}/
        └── {repo}/
            └── issues         # 可执行文件
```

**调用方式**:
```javascript
const issues = await afs.exec('/modules/github-mcp/repos/user/repo/issues', {
  owner: 'aigne-io',
  repo: 'aigne-framework'
})
```

### MCP Schema 示例

```json
{
  "name": "search_repositories",
  "description": "Search GitHub repositories",
  "inputSchema": {
    "type": "object",
    "properties": {
      "query": { "type": "string" }
    }
  }
}
```

**自动投影为**:
```
/modules/github-mcp/
└── search_repositories    # 可执行文件
```

## 沙箱和安全

### 路径沙箱

限制访问范围,防止路径遍历攻击:

```javascript
function sanitizePath(basePath: string, userPath: string): string {
  // 解析为绝对路径
  const resolved = path.resolve(basePath, userPath)
  
  // 确保不会逃逸到 basePath 之外
  if (!resolved.startsWith(basePath)) {
    throw new Error('Path traversal detected')
  }
  
  return resolved
}
```

### 权限检查

在每个操作前检查权限:

```javascript
async function checkPermission(
  path: string, 
  operation: 'read' | 'write' | 'execute',
  user: string
): Promise<boolean> {
  const metadata = await afs.getMetadata(path)
  const permissions = metadata.permissions?.[operation] || []
  
  return permissions.includes(user) || permissions.includes('*')
}
```

### 操作审计

记录所有操作到审计日志:

```javascript
async function auditOperation(
  operation: string,
  path: string,
  user: string,
  result: 'success' | 'failure',
  details?: any
) {
  const log = {
    timestamp: new Date().toISOString(),
    operation,
    path,
    user,
    result,
    details
  }
  
  await afs.write('/system/logs/audit.jsonl', JSON.stringify(log) + '\n', { 
    append: true 
  })
}
```

## 性能优化

### 缓存策略

```javascript
class CachedFS implements FileSystem {
  private cache = new LRUCache<string, Content>({ max: 1000 })
  
  async read(path: string, options?: ReadOptions): Promise<Content> {
    const cacheKey = `${path}:${JSON.stringify(options)}`
    
    // 检查缓存
    const cached = this.cache.get(cacheKey)
    if (cached) {
      return cached
    }
    
    // 读取并缓存
    const content = await this.backend.read(path, options)
    this.cache.set(cacheKey, content)
    
    return content
  }
}
```

### 批量操作

```javascript
async function batchRead(paths: string[]): Promise<Map<string, Content>> {
  // 并行读取
  const results = await Promise.all(
    paths.map(path => afs.read(path))
  )
  
  return new Map(paths.map((path, i) => [path, results[i]]))
}
```

### 流式传输

对于大文件使用流式传输:

```javascript
async function* streamRead(path: string): AsyncGenerator<string> {
  const totalLines = await afs.getMetadata(path).then(m => m.size)
  const batchSize = 1000
  
  for (let offset = 0; offset < totalLines; offset += batchSize) {
    const content = await afs.read(path, { offset, limit: batchSize })
    yield content.data
  }
}
```

## 相关主题

- **[设计约束](constraints.md)**: GenAI 系统的架构约束
- **[持久化上下文仓库](../context-repository.md)**: 上下文资源的存储实现

## 下一步

- **[设计约束](constraints.md)**: 了解 GenAI 系统特有的架构约束
- **[Context Constructor](../pipeline/constructor.md)**: 学习如何基于 AFS 构建上下文
