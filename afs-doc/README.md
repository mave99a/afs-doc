# AFS 技术文档

> Agentic File System - 面向 GenAI 系统的上下文工程文件系统抽象

## 📚 文档概览

这是一套完整的 AFS 技术文档,从学术论文扩展而来,专门面向软件工程师和技术人员。

### 文档特点

- ✅ **技术化而非学术化**: 具体的代码示例和实现细节
- ✅ **面向实战**: 2 个完整的可运行案例
- ✅ **系统化组织**: 从概览到实现层层深入
- ✅ **中文撰写**: 全中文,技术术语准确
- ✅ **20 个文档**: 共 8,700+ 行,100+ 代码示例

## 📖 快速开始

### 推荐阅读路径

**初学者**:
1. [AFS 概览](docs/overview.md) - 理解 AFS 是什么
2. [案例1: 带记忆的对话 Agent](docs/use-cases/memory-agent.md) - 通过案例快速上手
3. [架构设计](docs/architecture.md) - 深入理解设计
4. [工程实践指南](docs/best-practices.md) - 学习最佳实践

**进阶路径**:
1. [架构设计](docs/architecture.md) - 深入架构原理
2. [持久化上下文仓库](docs/context-repository.md) - 理解数据管理
3. [上下文工程管道](docs/pipeline.md) - 掌握核心流程
4. [AIGNE 框架实现](docs/implementation.md) - 学习具体实现

## 📂 文档结构

```
docs/
├── overview.md                     # AFS 概览
├── architecture.md                 # 架构设计
│   ├── abstraction.md             # 文件系统抽象
│   └── constraints.md             # 设计约束
├── context-repository.md          # 持久化上下文仓库
│   ├── history.md                 # History 管理
│   ├── memory.md                  # Memory 类型
│   └── scratchpad.md              # Scratchpad 使用
├── pipeline.md                    # 上下文工程管道
│   ├── constructor.md             # Context Constructor
│   ├── updater.md                 # Context Updater
│   └── evaluator.md               # Context Evaluator
├── implementation.md              # AIGNE 框架实现
│   ├── afs-module.md              # AFS 模块架构
│   └── context-ops.md             # 上下文操作实现
├── use-cases.md                   # 实战案例
│   ├── memory-agent.md            # 案例1: 带记忆的 Agent
│   └── github-mcp.md              # 案例2: GitHub MCP 集成
└── best-practices.md              # 工程实践指南
```

## 🎯 核心内容

### 1. 架构设计

- **文件系统抽象**: 统一接口管理异构上下文资源
- **挂载机制**: 可插拔的模块架构
- **元数据系统**: 完整的追溯和治理能力
- **设计约束**: Token Window、无状态、非确定性

### 2. 上下文仓库

- **History**: 不可变的历史记录
- **Memory**: 多类型结构化记忆 (事实、情节、经验、用户等)
- **Scratchpad**: 推理过程的临时工作空间
- **生命周期管理**: 从原始记录到结构化知识

### 3. 上下文工程管道

- **Constructor**: 检索、排序、压缩、预算管理
- **Updater**: 批量/流式/懒加载,动态刷新
- **Evaluator**: 验证、提取、更新、人工反馈

### 4. AIGNE 实现

- **SystemFS**: 虚拟文件系统实现
- **FSMemory**: 内存管理模块
- **MCP 集成**: Model Context Protocol 支持
- **完整 API**: 详细的接口文档

### 5. 实战案例

#### 案例 1: 带记忆的对话 Agent
完整代码展示如何构建能够:
- 记住用户偏好
- 保存对话历史
- 跨会话保持上下文

#### 案例 2: GitHub MCP 集成
完整代码展示如何通过 AFS:
- 搜索和浏览 GitHub 仓库
- 读取文件和创建 Issue
- 组合多个工具完成复杂任务

### 6. 最佳实践

- 架构设计原则
- 性能优化技巧
- 数据管理策略
- 错误处理模式
- 安全实践
- 测试策略
- 部署建议

## 🚀 快速体验

### 环境准备

```bash
npm install @aigne/core @aigne/afs @aigne/afs-memory
export OPENAI_API_KEY="your-api-key"
```

### 最小示例

```javascript
import { AIAgent } from '@aigne/core'
import { AFS } from '@aigne/afs'
import { AFSHistory } from '@aigne/afs-memory'

// 初始化 AFS
const afs = new AFS()
  .mount(new AFSHistory({ 
    storage: { url: 'file:./memory.db' } 
  }))

// 创建 Agent
const agent = AIAgent.from({
  instructions: "You are a helpful assistant with memory.",
  model: 'gpt-4',
  afs
})

// 使用
const response = await agent.execute({
  message: "记住我喜欢深色主题"
})

console.log(response.text)
```

## 📊 文档统计

- **总文档数**: 20 个
- **总代码行数**: 8,700+ 行
- **代码示例**: 100+ 个
- **完整案例**: 2 个
- **架构图**: 多个

## 🔗 相关资源

- **AIGNE 框架**: https://github.com/AIGNE-io/aigne-framework
- **原始论文**: afs.tex (本目录)
- **配置文件**: config.yaml
- **文档结构**: planning/document-structure.yaml

## 📝 文档生成信息

- **生成时间**: 2025-01-02
- **语言**: 简体中文 (zh)
- **源文件**: afs.tex (LaTeX 学术论文)
- **工具**: DocSmith
- **版本**: 1.0

## 💡 使用建议

1. **在线阅读**: 可以部署到 GitHub Pages、GitBook 等平台
2. **本地阅读**: 使用 Markdown 阅读器或 IDE 直接打开
3. **生成 PDF**: 使用 Pandoc 或其他工具转换
4. **集成到项目**: 作为项目文档的一部分

## 🙏 致谢

本文档基于 AFS 学术论文扩展而来,感谢原作者:
- Xiwei Xu (CSIRO's Data61, UNSW)
- Xuewu Gu (ArcBlock, Inc)
- Robert Mao (ArcBlock, Inc)
- Yechao Li (ArcBlock, Inc)
- Quan Bai (University of Tasmania)
- Liming Zhu (CSIRO's Data61, UNSW)

## 📄 许可证

文档遵循原论文的许可证条款。

---

**开始阅读**: [AFS 概览](docs/overview.md)
