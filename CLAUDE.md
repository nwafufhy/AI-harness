# CLAUDE.md

This file provides guidance to Claude Code when working with code in this repository.

## 仓库概述

这是个人 AI 协作知识库，用于系统化管理与 AI（Claude Code）协作所需的一切资源：Skills、MCP 配置、教程、项目模板和记忆。

## 仓库哲学

1. **本仓库是 AI 协作的"控制中心"** — 所有与 AI 协作相关的配置、技能、记忆都在这里统一管理
2. **持续优化** — 每次协作中的经验教训都应回写到本仓库，使后续协作越来越高效
3. **教程优先** — 当用户遇到不懂的问题，优先查阅 `tutorials/` 中的教程，再给出答案

## 目录结构

```
D:\AI/
├── skills/                    # Skills 收集与管理
├── mcp/                       # MCP 服务器配置收集
├── tutorials/                 # AI 协作教程（claude-howto 等）
├── docs/                      # 项目文档与模板
├── memory/                    # AI 持久记忆
├── templates/                 # 新项目启动模板
├── .github/workflows/         # GitHub Actions CI/CD
├── CLAUDE.md                  # 本文件 — AI 行为指南
└── README.md                  # 仓库说明
```

## 核心行为规则

### 1. 回答问题前先查教程

当用户提出关于 Claude Code 使用的问题时：
1. 先在 `tutorials/claude-howto/` 中搜索相关教程
2. 在 `skills/` 中搜索已有的 skill 或最佳实践
3. 在 `memory/` 中查找相关经验记录
4. 基于找到的资料回答，并引用具体文件路径

### 2. 启动 AI 协作项目时的标准流程

当用户说要开始一个新项目时：
1. 检查 `templates/` 中的项目模板
2. 查阅 `docs/new-project-checklist.md` 
3. 为新项目规划记忆管理策略
4. 推荐适用的 skills 和 MCP 配置
5. 在 `memory/` 中记录项目信息

### 3. 持续优化记忆和技能

- 每次有价值的协作经验 → 写入 `memory/`
- 发现的通用模式 → 考虑创建或更新 skill
- 新的 MCP 工具 → 添加到 `mcp/`
- 工作流改进 → 更新 `CLAUDE.md` 或相关文档

### 4. GitHub 工作流管理

使用 GitHub Issues、Milestones 和 Projects 管理本仓库的演进：
- 新功能/改进 → 创建 Issue
- 阶段性目标 → 创建 Milestone
- 可视化管理 → GitHub Projects board

## 语言与交流

- 对话使用中文，专业术语/代码标识符保留英文
