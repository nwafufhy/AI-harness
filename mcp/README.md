# MCP 服务器配置收集

收集常用的 MCP (Model Context Protocol) 服务器配置，用于扩展 Claude Code 的能力。

## 已有配置

| 配置 | 用途 | 来源 |
|------|------|------|
| （待添加） | | |

## MCP 配置参考

参考教程: `../tutorials/claude-howto/05-mcp/`

### 配置文件位置

- 项目级: `.mcp.json`（仅当前项目可用）
- 用户级: `~/.claude.json`（所有项目可用）

### 添加新 MCP 配置

1. 将配置文件放入本目录
2. 更新本 README 的索引表格
3. 记录配置所需的 API Key / Token 要求

## 常见 MCP 服务器

- **GitHub MCP** — 管理 Issues、PR、仓库
- **Filesystem MCP** — 安全的文件系统操作
- **Database MCP** — 数据库查询
- **Slack MCP** — 团队沟通集成
