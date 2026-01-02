# AFS 概览

## 什么是 AFS

**Agentic File System (AFS)** 是一个面向 GenAI 系统的文件系统抽象层,用于解决上下文工程(Context Engineering)中的核心挑战。它将 Unix 哲学"一切皆文件"引入到 AI 系统架构中,为异构的上下文资源提供统一、持久化、可追溯的管理基础设施。

## 核心理念

### Everything is Context

在 GenAI 系统中,上下文不仅仅是提示词(Prompt),而是一个动态演化的知识生态系统,包括:

- **外部知识**: 文档、API、数据库
- **长期记忆**: 对话历史、事实库、经验记录
- **工具定义**: 可执行函数、外部服务
- **人类输入**: 标注、反馈、领域知识

AFS 将所有这些异构资源统一抽象为"文件",通过标准的文件系统操作进行管理。

### LLM-as-Operating-System

AFS 实现了 **LLM-as-OS** 的架构范式:

- **LLM 是推理内核**: 类似 CPU,执行推理任务
- **Token Window 是工作内存**: 类似 RAM,容量有限但访问快速
- **持久化仓库是外存**: 类似硬盘,无限容量但需要选择性加载
- **Agent 是进程**: 执行具体任务,操作文件系统资源

这种架构将软件工程的成熟实践引入 AI 系统设计。

## 解决的核心问题

### 1. 上下文碎片化

**问题**: 现有 AI 框架中,上下文管理分散在各个组件中:
- LangChain 的 Memory 模块
- 自定义的 RAG 检索
- 临时的提示词拼接

**解决**: AFS 提供统一的文件系统接口,所有上下文资源都以文件形式挂载和访问。

### 2. 不可追溯

**问题**: 上下文的生成和使用过程不透明:
- 哪些信息被选择了?
- 为什么选择这些信息?
- 如何验证上下文的正确性?

**解决**: AFS 通过元数据和事务日志记录所有上下文操作,实现完整的溯源能力。

### 3. Token Window 约束

**问题**: LLM 的 token window 限制(如 128K、200K)要求精确的上下文选择和压缩。

**解决**: AFS 提供上下文工程管道(Context Engineering Pipeline),自动完成选择、优先级排序和压缩。

### 4. 上下文腐化(Context Rot)

**问题**: 长期运行的 AI 系统中,上下文会逐渐失效:
- 信息过时
- 语义漂移
- 冗余积累

**解决**: AFS 通过版本管理、生命周期策略和评估反馈机制维护上下文质量。

## 架构全景

AFS 的架构分为三个层次:

```
┌─────────────────────────────────────────────────┐
│           GenAI Agent / Application             │
│         (使用统一的文件系统接口)                 │
└─────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────┐
│        Context Engineering Pipeline             │
│  ┌──────────┐  ┌──────────┐  ┌──────────────┐  │
│  │Constructor│→ │  Updater │→ │  Evaluator   │  │
│  └──────────┘  └──────────┘  └──────────────┘  │
│   (选择/压缩)    (加载/刷新)     (验证/反馈)     │
└─────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────┐
│          Agentic File System (AFS)              │
│  ┌──────────────────────────────────────────┐   │
│  │  Persistent Context Repository           │   │
│  │  • /context/history/  (不可变记录)       │   │
│  │  • /context/memory/   (结构化记忆)       │   │
│  │  • /context/pad/      (临时工作区)       │   │
│  └──────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────┐   │
│  │  Mounted Resources                       │   │
│  │  • /modules/mcp/      (外部服务)         │   │
│  │  • /tools/            (可执行工具)       │   │
│  │  • /knowledge/        (知识库)           │   │
│  └──────────────────────────────────────────┘   │
└─────────────────────────────────────────────────┘
```

### 文件系统层

提供统一的命名空间和访问接口:
- `list`: 列出目录内容
- `read`: 读取文件内容
- `write`: 写入或更新文件
- `search`: 全文搜索
- `exec`: 执行可执行文件(工具)

### 持久化仓库层

管理上下文的生命周期:
- **History**: 所有交互的不可变记录
- **Memory**: 多类型的结构化记忆(事实、情节、经验等)
- **Scratchpad**: 推理过程中的临时数据

### 管道层

实现上下文的工程化流程:
- **Constructor**: 从仓库中选择和压缩相关上下文
- **Updater**: 将构建的上下文加载到 token window
- **Evaluator**: 验证输出并更新持久化仓库

## 关键特性

### 1. 统一抽象

所有上下文资源都通过文件系统接口访问,无论底层是:
- 向量数据库
- 关系数据库
- REST API
- MCP 服务
- 本地文件

### 2. 可插拔架构

通过"挂载(Mount)"机制集成新资源:
```javascript
const afs = new AFS()
  .mount(new FSMemory({ storage }))
  .mount(new MCPAgent({ command: "mcp-server" }))
  .mount(new KnowledgeGraph({ url }))
```

### 3. 元数据驱动

每个文件都携带丰富的元数据:
- 时间戳、来源、版本
- 访问权限、所有者
- 语义标签、置信度
- 自定义属性

### 4. 可追溯性

所有操作都记录完整的溯源信息:
- 谁在什么时间做了什么
- 为什么选择了这些上下文
- 输出如何影响了后续状态

### 5. 人机协作

人类可以直接参与上下文管理:
- 标注和修正信息
- 提供领域知识
- 验证和覆盖 AI 输出

## 应用场景

### 场景 1: 长期记忆 Agent

构建能够跨会话保持上下文的对话 Agent:
```javascript
const afs = new AFS()
  .mount(new AFSHistory({ storage: "file:./memory.db" }))
  .mount(new UserProfileMemory({ storage: "file:./memory.db" }))

const agent = AIAgent.from({
  instructions: "你是一个记得用户偏好的助手",
  afs
})
```

### 场景 2: 工具集成

通过 MCP 协议挂载外部服务:
```javascript
const mcpAgent = await MCPAgent.from({
  command: "github-mcp-server"
})

const afs = new AFS().mount(mcpAgent)
// Agent 现在可以通过 afs_exec 调用 GitHub API
```

### 场景 3: 知识管理

维护企业知识库并自动更新:
- 从文档中提取事实存入 Memory
- 跟踪信息的时效性和版本
- 通过 Evaluator 检测过时信息

### 场景 4: 多 Agent 协作

多个 Agent 共享上下文资源:
- 共享的 History 记录全局事件
- 独立的 Memory 维护 Agent 状态
- 访问控制确保数据隔离

## 技术栈

### AIGNE 框架

AFS 在 [AIGNE 框架](https://github.com/AIGNE-io/aigne-framework) 中实现,提供:

- **SystemFS**: 虚拟文件系统实现
- **FSMemory**: 内存管理模块
- **MCP 集成**: Model Context Protocol 支持
- **多 LLM 支持**: OpenAI、Claude、Gemini、DeepSeek 等

### 核心依赖

- **Node.js**: 运行时环境
- **SQLite**: 默认的持久化存储
- **ripgrep**: 高性能文本搜索
- **Docker**: MCP 服务隔离

## 设计原则

AFS 遵循经典的软件工程原则:

1. **抽象(Abstraction)**: 统一接口隐藏底层复杂性
2. **模块化(Modularity)**: 独立的可组合组件
3. **封装(Encapsulation)**: 清晰的边界和职责分离
4. **关注点分离**: 数据、工具、治理各司其职
5. **可组合性**: 资源可以自由组合和重用
6. **可演化性**: 通过插件架构支持扩展

## 与现有方案对比

| 特性 | AFS | LangChain Memory | MemGPT | RAG 系统 |
|------|-----|------------------|---------|----------|
| 统一抽象 | ✅ 文件系统 | ❌ 分散模块 | ⚠️ 内存层次 | ❌ 检索专用 |
| 可追溯性 | ✅ 完整日志 | ❌ 无 | ⚠️ 部分 | ❌ 无 |
| 访问控制 | ✅ 文件级 | ❌ 无 | ❌ 无 | ❌ 无 |
| 人机协作 | ✅ 原生支持 | ❌ 需自建 | ❌ 需自建 | ❌ 无 |
| 工具集成 | ✅ 挂载机制 | ⚠️ 需适配 | ❌ 有限 | ❌ 无关 |
| 生命周期管理 | ✅ 完整流程 | ⚠️ 基础 | ⚠️ 基础 | ❌ 无 |

## 下一步

- **[架构设计](architecture.md)**: 深入理解 AFS 的架构原理和设计约束
- **[持久化上下文仓库](context-repository.md)**: 了解 History、Memory 和 Scratchpad 的管理
- **[上下文工程管道](pipeline.md)**: 学习上下文的构建、更新和评估流程
- **[实战案例](use-cases.md)**: 通过代码示例快速上手

## 相关资源

- **GitHub 仓库**: https://github.com/AIGNE-io/aigne-framework
- **AIGNE 文档**: https://www.arcblock.io/en/home
- **论文原文**: AFS 学术论文提供了理论基础和评估结果
