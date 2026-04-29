# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 仓库用途

这是个人 AI 技能库，用于收集和管理 Claude Code 的 skills、plugins、hooks、MCP servers 等定制内容。每个子目录下是一个独立的技能或插件项目。

## 目录结构

```
skills/
├── andrej-karpathy-skills/    # Claude Code 插件：Karpathy 编码行为指南
│   ├── skills/                # Claude Code skill 定义
│   ├── .claude-plugin/        # 插件元数据 (marketplace.json, plugin.json)
│   ├── .cursor/rules/         # Cursor 兼容的项目规则
│   ├── CLAUDE.md              # 独立的 CLAUDE.md（该技能的核心内容）
│   └── CURSOR.md              # Cursor 使用说明
│   ...                         # 未来会添加更多 skills/mcp/hooks
```

## 添加新技能/插件的方式

添加一个新技能或插件时，在根目录下创建独立子目录，结构参照 `andrej-karpathy-skills/`：

- `skills/<skill-name>/SKILL.md` — skill 定义文件（含 frontmatter: name, description）
- `.claude-plugin/plugin.json` — 插件注册信息（如需要安装为插件）
- `.claude-plugin/marketplace.json` — 插件市场注册（如需要发布到市场）
- 可选 `CLAUDE.md` / `README.md` — 说明文档

## 常用操作

**安装本地插件进行测试：**
```
/plugin install ./<plugin-directory>
```

**验证 skill 是否正常加载：**
```
/plugin list
```

**在 Claude Code 中使用已安装的 skill：**
直接提及 skill 名或相关关键词，系统会自动匹配。

## 四原则回顾 (Karpathy Guidelines)

此仓库的核心方法论，在新增或修改任何技能时都应遵循：

1. **Think Before Coding** — 先明确假设，不隐藏困惑，呈现权衡
2. **Simplicity First** — 最少代码解决问题，不做推测性功能
3. **Surgical Changes** — 只修改必须修改的，匹配现有风格
4. **Goal-Driven Execution** — 定义可验证的成功标准，循环直到通过
