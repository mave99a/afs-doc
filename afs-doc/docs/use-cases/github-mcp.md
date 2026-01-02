# 案例 2: GitHub MCP 集成

> **父主题**: [实战案例](../use-cases.md)

本案例展示如何通过 AFS 挂载 GitHub MCP 服务器,让 AI Agent 能够直接操作 GitHub 仓库。

## 场景描述

构建一个 GitHub 助手 Agent,具备以下能力:
- 搜索和浏览 GitHub 仓库
- 读取文件内容和提交历史
- 创建 Issue 和 Pull Request
- 分析代码和生成报告

## 完整代码

```javascript
import { AIAgent, MCPAgent } from '@aigne/core'
import { AFS } from '@aigne/afs'

// 1. 初始化 GitHub MCP 服务器
const githubMCP = await MCPAgent.from({
  command: 'docker',
  args: [
    'run', '-i', '--rm',
    '-e', `GITHUB_PERSONAL_ACCESS_TOKEN=${process.env.GITHUB_TOKEN}`,
    'ghcr.io/github/github-mcp'
  ]
})

// 2. 挂载到 AFS
const afs = new AFS()
afs.mount(githubMCP)
// 自动挂载到 /modules/github-mcp/

// 3. 创建 Agent
const agent = AIAgent.from({
  name: 'github-assistant',
  instructions: `
    你是一个 GitHub 助手,可以帮助用户操作 GitHub 仓库。
    
    ## 可用的工具
    通过 afs_exec 调用以下工具 (位于 /modules/github-mcp/):
    
    - search_repositories: 搜索仓库
    - get_repository: 获取仓库信息
    - list_issues: 列出 Issue
    - create_issue: 创建 Issue
    - get_file_contents: 读取文件
    - create_pull_request: 创建 PR
    
    ## 工作流程
    1. 使用 afs_list('/modules/github-mcp/') 查看所有可用工具
    2. 使用 afs_read() 查看工具的详细信息 (参数 schema)
    3. 使用 afs_exec() 调用工具执行操作
    
    ## 示例
    用户: "搜索 aigne 相关的仓库"
    你: 
      1. afs_exec('/modules/github-mcp/search_repositories', {query: 'aigne'})
      2. 分析结果并展示给用户
  `,
  model: 'gpt-4-turbo',
  afs
})

// 4. 辅助函数
class GitHubHelper {
  constructor(private agent: AIAgent) {}
  
  async searchRepos(query: string) {
    const response = await this.agent.execute({
      message: `搜索 GitHub 仓库: ${query}`
    })
    return response
  }
  
  async analyzeRepo(owner: string, repo: string) {
    const response = await this.agent.execute({
      message: `分析仓库 ${owner}/${repo} 的结构和主要文件`
    })
    return response
  }
  
  async createIssue(owner: string, repo: string, title: string, body: string) {
    const response = await this.agent.execute({
      message: `在 ${owner}/${repo} 创建 Issue: ${title}\n内容: ${body}`
    })
    return response
  }
  
  async readFile(owner: string, repo: string, path: string) {
    const response = await this.agent.execute({
      message: `读取 ${owner}/${repo} 的文件 ${path}`
    })
    return response
  }
}

// 5. 使用示例
async function main() {
  const helper = new GitHubHelper(agent)
  
  // 搜索仓库
  console.log('=== 搜索仓库 ===')
  let result = await helper.searchRepos('aigne framework')
  console.log(result.text)
  
  // 分析仓库
  console.log('\n=== 分析仓库 ===')
  result = await helper.analyzeRepo('AIGNE-io', 'aigne-framework')
  console.log(result.text)
  
  // 读取文件
  console.log('\n=== 读取 README ===')
  result = await helper.readFile('AIGNE-io', 'aigne-framework', 'README.md')
  console.log(result.text)
  
  // 创建 Issue (需要写权限)
  console.log('\n=== 创建 Issue ===')
  result = await helper.createIssue(
    'AIGNE-io',
    'aigne-framework',
    '文档建议',
    '建议增加更多使用示例'
  )
  console.log(result.text)
}

main().catch(console.error)
```

## 技术要点

### 1. MCP 自动发现

Agent 自动发现可用的 GitHub 工具:

```
User: "你能做什么?"
Agent 内部操作:
  1. afs_list('/modules/github-mcp/')
  2. 发现工具: search_repositories, get_repository, ...
  3. 响应: "我可以搜索仓库、读取文件、创建 Issue..."
```

### 2. Schema 驱动调用

Agent 读取工具的 schema 来理解参数:

```
User: "搜索 aigne 仓库"
Agent 内部操作:
  1. afs_read('/modules/github-mcp/search_repositories')
     → schema: {query: string, sort: string, ...}
  2. afs_exec('/modules/github-mcp/search_repositories', {
       query: 'aigne'
     })
  3. 返回搜索结果
```

### 3. 复杂工作流

Agent 可以组合多个工具完成复杂任务:

```
User: "分析 aigne-framework 的代码质量"
Agent 内部操作:
  1. get_repository → 获取仓库信息
  2. list_issues → 检查未解决的 Issue
  3. get_file_contents('README.md') → 读取文档
  4. get_file_contents('package.json') → 读取依赖
  5. 综合分析并生成报告
```

## 进阶功能

### 挂载多个 MCP 服务

```javascript
const githubMCP = await MCPAgent.from({ command: 'github-mcp' })
const slackMCP = await MCPAgent.from({ command: 'slack-mcp' })
const jiraMCP = await MCPAgent.from({ command: 'jira-mcp' })

afs
  .mount(githubMCP)  // /modules/github-mcp/
  .mount(slackMCP)   // /modules/slack-mcp/
  .mount(jiraMCP)    // /modules/jira-mcp/

// Agent 现在可以跨平台操作
// 例如: GitHub Issue → Slack 通知 → Jira 任务
```

### 自定义 MCP 服务器

```javascript
// 实现自定义 MCP 服务器
class CustomMCPServer {
  async listTools() {
    return [
      {
        name: 'analyze_code',
        description: '分析代码质量',
        inputSchema: {
          type: 'object',
          properties: {
            code: { type: 'string' }
          }
        }
      }
    ]
  }
  
  async callTool(name: string, args: any) {
    if (name === 'analyze_code') {
      return this.analyzeCode(args.code)
    }
  }
  
  private analyzeCode(code: string) {
    // 实现代码分析逻辑
    return {
      complexity: 5,
      issues: [],
      suggestions: ['Add comments']
    }
  }
}

// 包装为 MCP Agent
const customMCP = await MCPAgent.fromServer(new CustomMCPServer())
afs.mount(customMCP)
```

### 批量操作

```javascript
// 批量处理多个仓库
async function batchAnalyze(repos: string[]) {
  const results = []
  
  for (const repo of repos) {
    const [owner, name] = repo.split('/')
    const result = await helper.analyzeRepo(owner, name)
    results.push({ repo, analysis: result.text })
  }
  
  return results
}

const repos = ['AIGNE-io/aigne-framework', 'openai/gpt-4', ...]
const analysis = await batchAnalyze(repos)
```

## 实际应用

### 1. 代码审查助手

```javascript
async function reviewPR(owner: string, repo: string, prNumber: number) {
  return agent.execute({
    message: `
      审查 ${owner}/${repo} 的 PR #${prNumber}:
      1. 读取 PR 描述和文件变更
      2. 检查代码风格和最佳实践
      3. 提出改进建议
      4. 如果发现严重问题,创建 Review Comment
    `
  })
}
```

### 2. Issue 分类器

```javascript
async function classifyIssues(owner: string, repo: string) {
  return agent.execute({
    message: `
      分类 ${owner}/${repo} 的所有开放 Issue:
      1. 列出所有 Issue
      2. 分析标题和内容
      3. 为每个 Issue 添加合适的标签 (bug/feature/docs)
      4. 评估优先级 (high/medium/low)
    `
  })
}
```

### 3. 文档生成器

```javascript
async function generateDocs(owner: string, repo: string) {
  return agent.execute({
    message: `
      为 ${owner}/${repo} 生成文档:
      1. 读取所有源代码文件
      2. 分析 API 和函数签名
      3. 生成 API 参考文档
      4. 创建 PR 提交文档
    `
  })
}
```

## 安全考虑

### 1. Token 权限

```javascript
// 使用有限权限的 Token
// 只授予必要的权限: repo, issues, pull_requests
const githubMCP = await MCPAgent.from({
  command: 'docker',
  args: [
    'run', '-i', '--rm',
    '-e', `GITHUB_PERSONAL_ACCESS_TOKEN=${process.env.READONLY_TOKEN}`,
    'ghcr.io/github/github-mcp'
  ]
})
```

### 2. 操作确认

```javascript
// 敏感操作需要人工确认
async function safeCreatePR(owner: string, repo: string, title: string) {
  console.log(`\n⚠️  即将创建 PR: ${title}`)
  console.log(`仓库: ${owner}/${repo}`)
  
  const confirmed = await prompt('确认创建? (y/n): ')
  
  if (confirmed === 'y') {
    return helper.createPR(owner, repo, title)
  } else {
    console.log('操作已取消')
  }
}
```

### 3. 审计日志

```javascript
// 记录所有操作
import { createLogger } from 'winston'

const logger = createLogger({
  transports: [
    new winston.transports.File({ filename: 'github-ops.log' })
  ]
})

async function loggedExec(path: string, args: any) {
  logger.info('GitHub operation', {
    tool: path,
    args,
    user: process.env.USER,
    timestamp: new Date().toISOString()
  })
  
  return afs.exec(path, args)
}
```

## 测试

```javascript
describe('GitHub MCP Integration', () => {
  it('should search repositories', async () => {
    const result = await agent.execute({
      message: '搜索 typescript 仓库'
    })
    
    expect(result.text).toContain('typescript')
  })
  
  it('should read file contents', async () => {
    const result = await agent.execute({
      message: '读取 microsoft/TypeScript 的 README.md'
    })
    
    expect(result.text).toContain('TypeScript')
  })
})
```

## 相关主题

- **[案例 1: 带记忆的 Agent](memory-agent.md)**: 学习内存管理
- **[MCP 集成](../implementation/afs-module.md#mcpagent-实现)**: MCP 的技术实现

## 下一步

- **[最佳实践](../best-practices.md)**: 学习优化和部署
- **[架构设计](../architecture.md)**: 深入理解 AFS 架构
