# 架构设计

> **前置阅读**: [AFS 概览](overview.md)

本文档深入探讨 AFS 的架构设计原理,包括文件系统抽象的实现和 GenAI 系统的设计约束。

## 架构概览

AFS 的架构基于三个核心层次:

```
Application Layer (应用层)
    ↓
Pipeline Layer (管道层)
    ↓
File System Layer (文件系统层)
    ↓
Storage Backends (存储后端)
```

每一层都遵循清晰的职责边界和接口约定。

## 核心架构组件

### 1. 文件系统抽象层

提供统一的命名空间和访问接口,是整个架构的基础。

**命名空间设计**:
```
/
├── context/                 # 上下文资源
│   ├── history/            # 历史记录
│   ├── memory/             # 记忆存储
│   │   ├── episodic/       # 情节记忆
│   │   ├── fact/           # 事实记忆
│   │   └── user/           # 用户记忆
│   └── pad/                # 临时工作区
├── modules/                # 挂载的模块
│   ├── mcp/                # MCP 服务
│   ├── tools/              # 可执行工具
│   └── knowledge/          # 知识库
└── system/                 # 系统配置
```

**标准操作接口**:
- `list(path, options)`: 列出目录内容
- `read(path, offset, limit)`: 读取文件内容
- `write(path, content, append)`: 写入文件
- `search(path, query, options)`: 搜索文件内容
- `exec(path, args)`: 执行可执行文件
- `delete(path, recursive)`: 删除文件或目录
- `rename(oldPath, newPath)`: 重命名或移动

### 2. 挂载机制

AFS 通过挂载机制实现可插拔的架构:

**挂载接口**:
```typescript
interface MountableModule {
  // 挂载点路径
  mountPath: string
  
  // 标准文件系统操作
  list(path: string): Promise<Entry[]>
  read(path: string): Promise<Content>
  write(path: string, content: string): Promise<void>
  search(query: string): Promise<Entry[]>
  
  // 可选的可执行接口
  exec?(path: string, args: any): Promise<any>
}
```

**挂载示例**:
```javascript
// 挂载内存存储
afs.mount(new FSMemory({
  mountPath: '/context/memory',
  storage: { url: 'file:./memory.db' }
}))

// 挂载 MCP 服务
afs.mount(new MCPAgent({
  mountPath: '/modules/github',
  command: 'github-mcp-server'
}))

// 挂载知识图谱
afs.mount(new KnowledgeGraph({
  mountPath: '/knowledge/enterprise',
  endpoint: 'https://kg.example.com'
}))
```

### 3. 元数据系统

每个文件和目录都携带结构化元数据:

**核心元数据字段**:
```typescript
interface Metadata {
  // 基础信息
  type: 'file' | 'directory' | 'executable'
  size: number
  mode: number  // Unix 权限位
  
  // 时间戳
  createdAt: string
  updatedAt: string
  accessedAt?: string
  
  // 上下文信息
  source?: string      // 来源标识
  provenance?: {       // 溯源信息
    agent: string
    session: string
    timestamp: string
  }
  
  // 语义信息
  tags?: string[]
  confidence?: number
  relevance?: number
  
  // 访问控制
  owner?: string
  permissions?: {
    read: string[]
    write: string[]
    execute: string[]
  }
  
  // 自定义属性
  [key: string]: any
}
```

**元数据的用途**:
- **选择**: 根据 relevance、timestamp 筛选上下文
- **压缩**: 根据 confidence、size 决定保留策略
- **访问控制**: 根据 permissions 限制操作
- **追溯**: 通过 provenance 重建历史
- **评估**: 根据 confidence 触发人工审核

### 4. 事务日志

所有文件操作都记录到事务日志:

**日志格式**:
```json
{
  "id": "tx_20250102_001",
  "timestamp": "2025-01-02T10:30:45Z",
  "operation": "write",
  "path": "/context/memory/fact/user_preference",
  "agent": "agent_chatbot",
  "session": "session_abc123",
  "metadata": {
    "source": "conversation",
    "confidence": 0.95
  },
  "content_hash": "sha256:abc...def",
  "status": "success"
}
```

**日志用途**:
- **审计**: 谁在什么时间修改了什么
- **回滚**: 恢复到之前的状态
- **分析**: 统计上下文使用模式
- **调试**: 重现问题场景

## 软件工程原则的体现

### 抽象 (Abstraction)

**问题**: 不同的上下文源有不同的访问方式
- 向量数据库需要查询嵌入
- REST API 需要 HTTP 请求
- 本地文件需要 I/O 操作

**解决**: 统一的文件系统接口
```javascript
// 无论底层是什么,都用相同的方式访问
const content = await afs.read('/context/memory/user/profile')
const results = await afs.search('/knowledge', 'machine learning')
```

### 模块化 (Modularity)

**问题**: 上下文管理功能耦合在 Agent 代码中

**解决**: 独立的可组合模块
- `FSMemory`: 内存管理
- `AFSHistory`: 历史记录
- `MCPAgent`: MCP 集成
- `KnowledgeGraph`: 知识图谱

每个模块都是独立开发、测试和部署的。

### 封装 (Encapsulation)

**问题**: 内部实现细节暴露给使用者

**解决**: 清晰的接口边界
```javascript
// 使用者不需要知道 FSMemory 如何存储数据
const memory = new FSMemory({ storage })
afs.mount(memory)

// 只需要通过标准接口操作
await afs.write('/context/memory/fact/item', data)
```

### 关注点分离 (Separation of Concerns)

**分离的关注点**:
- **数据文件**: 不可执行,纯粹的信息存储
- **可执行工具**: 有明确的输入输出 schema
- **访问控制**: 独立的权限管理层
- **日志审计**: 独立的事务日志系统

**体现**:
```
/context/memory/fact/data.json      # 数据
/tools/analyzer.py                  # 工具
/system/acl.yaml                    # 访问控制
/system/logs/transactions.jsonl     # 日志
```

### 可组合性 (Composability)

**问题**: 功能无法灵活组合

**解决**: 通过挂载实现自由组合
```javascript
// 场景 1: 简单聊天机器人
const afs1 = new AFS()
  .mount(new AFSHistory({ storage }))

// 场景 2: 企业知识助手
const afs2 = new AFS()
  .mount(new AFSHistory({ storage }))
  .mount(new UserProfileMemory({ storage }))
  .mount(new KnowledgeGraph({ endpoint }))

// 场景 3: 开发工具集成
const afs3 = new AFS()
  .mount(new AFSHistory({ storage }))
  .mount(new MCPAgent({ command: 'github-mcp' }))
  .mount(new MCPAgent({ command: 'slack-mcp' }))
```

### 可演化性 (Evolvability)

**问题**: 系统难以扩展新功能

**解决**: 插件架构支持无缝扩展
- 新的存储后端: 实现 MountableModule 接口
- 新的工具: 添加到 /tools 目录
- 新的记忆类型: 扩展 /context/memory 命名空间

**扩展示例**:
```javascript
// 自定义插件
class CustomKnowledgeBase implements MountableModule {
  mountPath = '/knowledge/custom'
  
  async list(path) { /* 实现 */ }
  async read(path) { /* 实现 */ }
  async search(query) { /* 实现 */ }
}

afs.mount(new CustomKnowledgeBase())
```

## 架构决策记录

### ADR-001: 为什么选择文件系统抽象?

**背景**: 需要一个统一的接口管理异构上下文资源。

**决策**: 采用文件系统抽象。

**理由**:
1. **熟悉的心智模型**: 开发者都理解文件系统
2. **成熟的实践**: Unix 文件系统经过 50 年验证
3. **自然的层次结构**: 支持嵌套和组织
4. **权限模型**: 内置的访问控制机制
5. **可执行性**: 区分数据和工具的天然方式

**替代方案**:
- 数据库表: 缺乏层次结构,难以表达可执行性
- 对象存储: 扁平化,缺乏组织能力
- 自定义 API: 学习成本高,难以标准化

### ADR-002: 为什么使用挂载而非继承?

**背景**: 需要集成多种上下文源。

**决策**: 使用组合和挂载,而非继承。

**理由**:
1. **灵活性**: 运行时动态添加/移除模块
2. **解耦**: 模块之间无依赖关系
3. **可测试性**: 每个模块可独立测试
4. **可替换性**: 轻松切换实现

**实现**:
```javascript
// 组合优于继承
afs.mount(moduleA)
afs.mount(moduleB)
// 而非 class AFS extends ModuleA, ModuleB
```

### ADR-003: 为什么不直接使用操作系统文件系统?

**背景**: 是否使用真实的文件系统?

**决策**: 实现虚拟文件系统。

**理由**:
1. **抽象远程资源**: 数据库、API 无法直接映射
2. **统一元数据**: 需要自定义的元数据字段
3. **访问控制**: 需要细粒度的权限管理
4. **事务日志**: 需要操作审计能力
5. **跨平台**: 避免依赖特定操作系统

**实现**: SystemFS 模块提供虚拟文件系统实现。

## 子主题

- **[文件系统抽象](architecture/abstraction.md)**: 详细的抽象层设计
- **[设计约束](architecture/constraints.md)**: GenAI 系统的架构约束分析

## 下一步

- **[持久化上下文仓库](context-repository.md)**: 了解上下文的生命周期管理
- **[上下文工程管道](pipeline.md)**: 学习上下文的构建和使用流程
