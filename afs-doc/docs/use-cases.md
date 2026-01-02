# 实战案例

> **前置阅读**: [AIGNE 框架实现](implementation.md)

本文档通过两个完整的实战案例,展示 AFS 在实际应用中的使用方法和最佳实践。

## 案例概览

1. **带记忆的对话 Agent**: 展示如何使用 AFS 实现持久化记忆
2. **GitHub MCP 集成**: 展示如何通过 AFS 挂载外部服务

## 案例特点

每个案例都包含:
- 完整的可运行代码
- 详细的实现说明
- 技术要点解析
- 扩展建议

## 子案例

- **[案例 1: 带记忆的对话 Agent](use-cases/memory-agent.md)**
- **[案例 2: GitHub MCP 集成](use-cases/github-mcp.md)**

## 快速开始

### 环境准备

```bash
# 安装依赖
npm install @aigne/core @aigne/afs @aigne/afs-memory

# 设置环境变量
export OPENAI_API_KEY="your-api-key"
```

### 最小示例

```javascript
import { AIAgent } from '@aigne/core'
import { AFS } from '@aigne/afs'
import { AFSHistory } from '@aigne/afs-memory'

// 初始化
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

## 学习路径

1. **初学者**: 从案例 1 开始,理解基础的内存管理
2. **进阶**: 学习案例 2,掌握外部服务集成
3. **高级**: 结合两个案例,构建复杂的 AI 应用

## 下一步

- **[案例 1: 带记忆的对话 Agent](use-cases/memory-agent.md)**: 开始第一个案例
- **[最佳实践](best-practices.md)**: 学习工程实践和优化技巧
