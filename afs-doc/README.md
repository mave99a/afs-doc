# AFS 技术文档

**Agentic File System - 面向 GenAI 系统的上下文工程文件系统抽象**

## 欢迎

本文档全面介绍了 AFS（Agentic File System）的设计理念、架构实现和应用实践。

## 文档导航

### 核心概念
- [概览](docs/overview.md) - 了解 AFS 的核心理念和解决的问题
- [架构设计](docs/architecture.md) - 深入理解 AFS 的系统架构

### 实现细节
- [上下文仓库](docs/context-repository.md) - 上下文资源的组织与管理
- [处理流水线](docs/pipeline.md) - 上下文的获取、转换和注入流程
- [技术实现](docs/implementation.md) - 具体的实现策略和技术选型

### 实践指南
- [应用场景](docs/use-cases.md) - AFS 的典型应用场景
- [最佳实践](docs/best-practices.md) - 使用 AFS 的建议和指导原则

## 快速开始

AFS 将 Unix 哲学"一切皆文件"引入到 AI 系统架构中，为异构的上下文资源提供统一、持久化、可追溯的管理基础设施。

**核心特性**：
- 统一的文件系统抽象
- 完整的上下文追溯能力
- 灵活的处理流水线
- 标准化的工具集成

## 关于项目

AFS 是一个面向 GenAI 系统的创新性文件系统抽象，实现了 LLM-as-Operating-System 的架构范式，为下一代 AI 系统提供了坚实的基础设施支持。
