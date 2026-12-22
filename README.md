# agent-skills

通用 AI 智能体技能（Skill）仓库，供本机所有工作区及多项目复用。

## 目录结构

```text
agent-skills/
├── README.md
└── skills/
    └── architect-six-dim-audit/
        └── SKILL.md          # 架构师六维全链路审计（旧项目重构与模块梳理）
```

## 新增技能规范

1. 在 `skills/` 下新建独立子目录：`skills/<skill-name>/SKILL.md`（名称小写连字符）。
2. `SKILL.md` 开头必须包含标准 YAML frontmatter（`name` 与清晰的 `description` 触发条件）。
3. 可按需在技能目录内附带 `scripts/`、`references/`、`examples/`。

## 本机全局接入方式（Antigravity）

在全局配置 `~/.gemini/config/skills.json` 中登记本仓库的 `skills` 目录：

```json
{
  "entries": [
    {
      "path": "~/Desktop/agent-skills/skills"
    }
  ]
}
```

接入后，本机打开任意工作区均会自动发现 `skills/` 下的全部技能，无需重复配置。
