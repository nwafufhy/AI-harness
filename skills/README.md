# Skills 收集

收集和管理 Claude Code Skills，每个子目录是一个独立的 skill 或插件。

## 已有 Skills

| Skill | 用途 | 类型 |
|-------|------|------|
| `andrej-karpathy-skills/` | Karpathy 编码行为指南 | Plugin |

## 安装方式

### 作为 Plugin 安装
```bash
/plugin install ./skills/<skill-name>
```

### 直接使用 Skill
将 `SKILL.md` 复制到项目的 `.claude/skills/` 目录。

## 添加新 Skill

1. 在 `skills/` 下创建子目录: `skills/<skill-name>/`
2. 创建 `SKILL.md`（含 frontmatter: name, description）
3. 可选的脚本、模板、参考文档
4. 更新本 README 的索引表格

### Skill 目录结构

```
skills/<skill-name>/
├── SKILL.md              # Skill 定义（必需）
├── scripts/              # 辅助脚本
├── templates/            # 模板文件
├── references/           # 参考文档
└── README.md             # 说明文档
```

## 参考

- 教程: `../tutorials/claude-howto/03-skills/`
- 插件教程: `../tutorials/claude-howto/07-plugins/`
