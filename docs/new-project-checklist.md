# 新 AI 协作项目启动清单

启动一个新的 AI 协作项目时，按此清单逐项准备。

## 1. 项目基础

- [ ] 创建项目目录和 Git 仓库
- [ ] 编写项目级 `CLAUDE.md`，包含：
  - 项目概述与技术栈
  - 常用命令（构建、测试、运行）
  - 代码风格与规范
  - 架构要点
- [ ] 设置 `.gitignore`

## 2. 记忆管理

- [ ] 确定记忆范围（项目级 / 用户级）
- [ ] 在项目的 `.claude/` 或用户 `~/.claude/` 中创建 CLAUDE.md
- [ ] 在 `D:\AI\memory\` 中记录项目信息：
  - 项目目标和背景
  - 关键决策与原因
  - 技术约束

## 3. Skills 配置

- [ ] 从 `D:\AI\skills\` 中选择适用的 skills
- [ ] 安装到项目 `.claude/skills/` 或用户级 `~/.claude/skills/`
- [ ] 如需要，创建项目专用的自定义 skill

## 4. MCP 工具

- [ ] 从 `D:\AI\mcp\` 中选择适用的 MCP 配置
- [ ] 安装到项目 `.mcp.json` 或用户级 `~/.claude.json`
- [ ] 配置必需的 API Key / Token 环境变量
- [ ] 常用 MCP：
  - GitHub MCP（如涉及 PR/Issue 管理）
  - Filesystem MCP（如需要安全文件操作）
  - Database MCP（如需要数据库查询）

## 5. Hooks 自动化

- [ ] 确定需要的 hooks 类型（参考 `tutorials/claude-howto/06-hooks/`）
- [ ] 配置到 `~/.claude/settings.json`
- [ ] 常用 hooks：
  - PreToolUse: 代码格式检查
  - PostToolUse: 安全扫描

## 6. 项目初始化

- [ ] 安装依赖
- [ ] 配置开发环境
- [ ] 首次构建验证
- [ ] 运行测试确认一切正常

## 7. 版本管理

- [ ] 首次提交（推荐 conventional commits）
- [ ] 创建 GitHub 仓库
- [ ] 推送代码

---

相关模板: `../templates/ai-project/`
相关教程: `../tutorials/claude-howto/02-memory/`
