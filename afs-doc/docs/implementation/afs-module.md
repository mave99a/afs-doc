# AFS 模块架构

> **父主题**: [AIGNE 框架实现](../implementation.md)

本文档详细介绍 AIGNE 框架中 AFS 模块的内部架构和实现细节。

## 模块设计

### 核心接口

```typescript
// 可挂载模块接口
interface MountableModule {
  mountPath: string
  name: string
  version?: string
  
  // 必须实现
  list(path: string, options?: ListOptions): Promise<Entry[]>
  read(path: string, options?: ReadOptions): Promise<Content>
  
  // 可选实现
  write?(path: string, content: string, options?: WriteOptions): Promise<void>
  search?(path: string, query: string, options?: SearchOptions): Promise<Entry[]>
  delete?(path: string, options?: DeleteOptions): Promise<void>
  rename?(oldPath: string, newPath: string): Promise<void>
  exec?(path: string, args: any): Promise<any>
  
  // 生命周期
  onMount?(): Promise<void>
  onUnmount?(): Promise<void>
}
```

### AFS 类实现

```typescript
class AFS {
  private modules: Map<string, MountableModule> = new Map()
  
  mount(module: MountableModule): this {
    // 验证和注册模块
    this.validateModule(module)
    this.modules.set(module.mountPath, module)
    module.onMount?.()
    return this
  }
  
  async list(path: string, options?: ListOptions): Promise<Entry[]> {
    const [module, relativePath] = this.resolve(path)
    return module.list(relativePath, options)
  }
  
  async read(path: string, options?: ReadOptions): Promise<Content> {
    const [module, relativePath] = this.resolve(path)
    return module.read(relativePath, options)
  }
  
  private resolve(path: string): [MountableModule, string] {
    // 找到最长匹配的挂载点
    let bestMatch: [MountableModule, string] | null = null
    let maxLength = 0
    
    for (const [mountPath, module] of this.modules) {
      if (path.startsWith(mountPath) && mountPath.length > maxLength) {
        bestMatch = [module, path.slice(mountPath.length) || '/']
        maxLength = mountPath.length
      }
    }
    
    if (!bestMatch) {
      throw new Error(`No module mounted for path: ${path}`)
    }
    
    return bestMatch
  }
}
```

## SystemFS 实现

### 基础实现

```typescript
import * as fs from 'fs/promises'
import * as path from 'path'
import { exec } from 'child_process'
import { promisify } from 'util'

const execAsync = promisify(exec)

class SystemFS implements MountableModule {
  mountPath = '/system'
  name = 'SystemFS'
  
  constructor(private config: SystemFSConfig) {
    this.validateConfig()
  }
  
  async list(dirPath: string, options?: ListOptions): Promise<Entry[]> {
    const fullPath = this.resolveFullPath(dirPath)
    const entries: Entry[] = []
    
    const items = await fs.readdir(fullPath, { withFileTypes: true })
    
    for (const item of items) {
      const itemPath = path.join(fullPath, item.name)
      const stats = await fs.stat(itemPath)
      
      entries.push({
        id: itemPath,
        path: path.join(dirPath, item.name),
        name: item.name,
        type: item.isDirectory() ? 'directory' : 'file',
        size: stats.size,
        createdAt: stats.birthtime.toISOString(),
        updatedAt: stats.mtime.toISOString(),
        metadata: this.extractMetadata(stats)
      })
      
      // 递归列表
      if (item.isDirectory() && options?.maxDepth && options.maxDepth > 1) {
        const children = await this.list(
          path.join(dirPath, item.name),
          { ...options, maxDepth: options.maxDepth - 1 }
        )
        entries.push(...children)
      }
    }
    
    return entries
  }
  
  async read(filePath: string, options?: ReadOptions): Promise<Content> {
    const fullPath = this.resolveFullPath(filePath)
    const content = await fs.readFile(fullPath, 'utf-8')
    const lines = content.split('\n')
    
    const offset = options?.offset || 0
    const limit = options?.limit || lines.length
    const selectedLines = lines.slice(offset, offset + limit)
    
    return {
      path: filePath,
      data: selectedLines.join('\n'),
      encoding: 'utf-8',
      offset,
      limit,
      totalLines: lines.length,
      truncated: offset + limit < lines.length,
      metadata: await this.getMetadata(fullPath)
    }
  }
  
  async write(filePath: string, content: string, options?: WriteOptions): Promise<void> {
    const fullPath = this.resolveFullPath(filePath)
    
    if (options?.append) {
      await fs.appendFile(fullPath, content, 'utf-8')
    } else {
      await fs.writeFile(fullPath, content, 'utf-8')
    }
  }
  
  async search(dirPath: string, query: string, options?: SearchOptions): Promise<Entry[]> {
    const fullPath = this.resolveFullPath(dirPath)
    
    // 使用 ripgrep 进行搜索
    const cmd = `rg "${query}" "${fullPath}" --json ${options?.caseSensitive ? '' : '-i'}`
    
    try {
      const { stdout } = await execAsync(cmd)
      return this.parseRipgrepOutput(stdout, dirPath)
    } catch (error) {
      // ripgrep 找不到匹配时会返回非 0 退出码
      return []
    }
  }
  
  private resolveFullPath(relativePath: string): string {
    const resolved = path.resolve(this.config.rootPath, '.' + relativePath)
    
    // 沙箱检查
    if (this.config.sandbox && !resolved.startsWith(this.config.rootPath)) {
      throw new Error('Path traversal detected')
    }
    
    return resolved
  }
}
```

## FSMemory 实现

### SQLite 存储

```typescript
import sqlite3 from 'sqlite3'
import { open } from 'sqlite'

class FSMemory implements MountableModule {
  mountPath = '/context/memory'
  name = 'FSMemory'
  private db: any
  
  async onMount() {
    // 初始化数据库
    this.db = await open({
      filename: this.config.storage.url.replace('file:', ''),
      driver: sqlite3.Database
    })
    
    // 创建表
    await this.db.exec(`
      CREATE TABLE IF NOT EXISTS memory (
        path TEXT PRIMARY KEY,
        content TEXT NOT NULL,
        metadata TEXT,
        created_at TEXT NOT NULL,
        updated_at TEXT NOT NULL
      );
      
      CREATE INDEX IF NOT EXISTS idx_created_at ON memory(created_at);
      CREATE INDEX IF NOT EXISTS idx_updated_at ON memory(updated_at);
    `)
  }
  
  async list(dirPath: string, options?: ListOptions): Promise<Entry[]> {
    const pattern = dirPath + '%'
    const rows = await this.db.all(
      'SELECT path, metadata, created_at, updated_at FROM memory WHERE path LIKE ?',
      pattern
    )
    
    return rows.map(row => ({
      id: row.path,
      path: row.path,
      name: path.basename(row.path),
      type: 'file',
      size: row.content?.length || 0,
      createdAt: row.created_at,
      updatedAt: row.updated_at,
      metadata: JSON.parse(row.metadata || '{}')
    }))
  }
  
  async read(filePath: string): Promise<Content> {
    const row = await this.db.get(
      'SELECT content, metadata FROM memory WHERE path = ?',
      filePath
    )
    
    if (!row) {
      throw new Error(`File not found: ${filePath}`)
    }
    
    return {
      path: filePath,
      data: row.content,
      metadata: JSON.parse(row.metadata || '{}')
    }
  }
  
  async write(filePath: string, content: string, options?: WriteOptions): Promise<void> {
    const now = new Date().toISOString()
    const metadata = JSON.stringify(options?.metadata || {})
    
    await this.db.run(`
      INSERT INTO memory (path, content, metadata, created_at, updated_at)
      VALUES (?, ?, ?, ?, ?)
      ON CONFLICT(path) DO UPDATE SET
        content = excluded.content,
        metadata = excluded.metadata,
        updated_at = excluded.updated_at
    `, filePath, content, metadata, now, now)
  }
  
  async search(dirPath: string, query: string): Promise<Entry[]> {
    const pattern = dirPath + '%'
    const rows = await this.db.all(`
      SELECT path, metadata, created_at, updated_at
      FROM memory
      WHERE path LIKE ? AND content LIKE ?
    `, pattern, `%${query}%`)
    
    return rows.map(row => ({
      id: row.path,
      path: row.path,
      name: path.basename(row.path),
      type: 'file',
      createdAt: row.created_at,
      updatedAt: row.updated_at,
      metadata: JSON.parse(row.metadata || '{}')
    }))
  }
}
```

## MCPAgent 实现

### MCP 协议集成

```typescript
class MCPAgent implements MountableModule {
  mountPath: string
  name = 'MCPAgent'
  private process: ChildProcess
  private tools: Map<string, MCPTool> = new Map()
  
  static async from(config: MCPConfig): Promise<MCPAgent> {
    const agent = new MCPAgent(config)
    await agent.initialize()
    return agent
  }
  
  private async initialize() {
    // 启动 MCP 服务器进程
    this.process = spawn(this.config.command, this.config.args)
    
    // 解析工具定义
    const tools = await this.listTools()
    for (const tool of tools) {
      this.tools.set(tool.name, tool)
    }
    
    // 生成挂载路径
    this.mountPath = `/modules/${this.config.name || 'mcp'}`
  }
  
  async list(dirPath: string): Promise<Entry[]> {
    // 列出所有工具作为可执行文件
    return Array.from(this.tools.values()).map(tool => ({
      id: `${this.mountPath}/${tool.name}`,
      path: `${this.mountPath}/${tool.name}`,
      name: tool.name,
      type: 'executable',
      metadata: {
        description: tool.description,
        inputSchema: tool.inputSchema,
        outputSchema: tool.outputSchema
      }
    }))
  }
  
  async read(filePath: string): Promise<Content> {
    const toolName = path.basename(filePath)
    const tool = this.tools.get(toolName)
    
    if (!tool) {
      throw new Error(`Tool not found: ${toolName}`)
    }
    
    return {
      path: filePath,
      data: JSON.stringify(tool, null, 2),
      metadata: tool
    }
  }
  
  async exec(filePath: string, args: any): Promise<any> {
    const toolName = path.basename(filePath)
    
    // 调用 MCP 工具
    const request = {
      method: 'tools/call',
      params: {
        name: toolName,
        arguments: args
      }
    }
    
    // 通过 stdio 发送请求
    this.process.stdin!.write(JSON.stringify(request) + '\n')
    
    // 读取响应
    return new Promise((resolve, reject) => {
      const handler = (data: Buffer) => {
        const response = JSON.parse(data.toString())
        this.process.stdout!.off('data', handler)
        
        if (response.error) {
          reject(new Error(response.error.message))
        } else {
          resolve(response.result)
        }
      }
      
      this.process.stdout!.on('data', handler)
    })
  }
  
  async onUnmount() {
    // 终止 MCP 服务器进程
    this.process.kill()
  }
}
```

## 相关主题

- **[上下文操作实现](context-ops.md)**: 管道组件的实现
- **[AIGNE 框架实现](../implementation.md)**: 整体实现概览

## 下一步

- **[实战案例](../use-cases.md)**: 查看模块的实际应用
- **[最佳实践](../best-practices.md)**: 学习模块开发的最佳实践
