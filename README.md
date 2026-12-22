# agent-skills

通用 AI 智能体技能（Agent Skills）仓库，遵循 `skills/<skill-name>/SKILL.md` 开放目录规范，支持在 **Antigravity、Claude Code、Cursor、Codex** 等主流 AI 编程工具中开箱复用。

## 目录结构

```text
agent-skills/
├── LICENSE
├── README.md
├── .claude-plugin/
│   ├── marketplace.json                         # Claude Code 插件市场清单
│   └── plugin.json                              # 插件元数据定义
└── skills/
    └── multi-dim-audit/
        ├── SKILL.md                             # 多维全链路审计（主指令、护栏、分档与分级标准）
        ├── references/
        │   ├── dimensions-checklist.md          # 六大核心维度详细自查清单（跨技术栈通用）
        │   └── report-template.md               # 完整审计档标准输出模板
        └── examples/
            └── sample-audit-report.md           # 脱敏完整审计报告示例
```

---

## 技能一览

### `multi-dim-audit`（多维全链路审计）

在重构旧模块、翻新老系统、核心功能改造或重要需求落地前，引导 AI 执行**只读、证据驱动、技术栈自适应**的端到端体检，覆盖六大维度（代码质量与性能、功能完整性与闭环、流程与安全风控、数据一致性与模型健康、模块集成与关联性、业务通用性与扩展性），输出按 `P0–P3` 排序的问题清单与分阶段改造计划。

#### 典型触发话术

推荐使用 **`使用多维审计来...`** 触发（模型也会按任务意图自动识别档位）：

- **完整审计档（大模块重构 / 旧系统翻新 / 核心基座体检）**
  - `使用多维审计来全面梳理用户与权限模块，重构前先给我评估报告`
  - `使用多维审计来评估订单系统的旧代码和表结构，给出重构方案与迁移风险`
- **轻量审计档（局部改造 / 单个接口或页面 / 发版前快检）**
  - `使用多维审计来快速体检一下这次导出接口的改造`
  - `使用多维审计来检查当前 PR 改动有没有安全和前后端契约风险`

查看完整产出效果：[sample-audit-report.md](./skills/multi-dim-audit/examples/sample-audit-report.md)

---

## 接入与安装方式

### 方式一：一键 CLI 安装（推荐，兼容多款工具）

```bash
npx skills add shagnguan/agent-skills
```

仅安装单个技能：

```bash
npx skills add shagnguan/agent-skills --skill multi-dim-audit
```

### 方式二：Claude Code 插件市场安装

在 Claude Code 中依次执行：

```text
/plugin marketplace add shagnguan/agent-skills
/plugin install agent-skills@shagnguan-agent-skills
```

### 方式三：手动克隆并接入各工具

先将本仓库克隆到本地任意路径（以下用 `<path-to-agent-skills>` 表示）：

```bash
git clone https://github.com/shagnguan/agent-skills.git <path-to-agent-skills>
```

- **Antigravity**
  - **本机全局生效**：在 `~/.gemini/config/skills.json` 中登记 `skills` 目录：
    ```json
    {
      "entries": [
        {
          "path": "<path-to-agent-skills>/skills"
        }
      ]
    }
    ```
  - **单项目团队共享**：将 `skills/multi-dim-audit/` 复制到目标项目的 `.agents/skills/multi-dim-audit/` 并提交到 Git。
- **Claude Code**
  - **个人全局生效**：复制到 `~/.claude/skills/multi-dim-audit/`；**项目共享**放到 `.claude/skills/multi-dim-audit/`。
- **Cursor**
  - **个人全局生效**：复制到 `~/.cursor/skills/multi-dim-audit/`；**项目共享**放到 `.cursor/skills/multi-dim-audit/`。
- **其他支持 Agent Skills 规范的工具（Codex 等）**
  - 将 `skills/<skill-name>/` 目录直接复制或挂载到对应工具的技能发现目录即可。

---

## 新增技能规范

1. 在 `skills/` 下新建独立子目录：`skills/<skill-name>/SKILL.md`（名称小写连字符、语义通用）。
2. `SKILL.md` 开头必须包含标准 YAML frontmatter（`name` 与清晰的 `description` 触发条件）。
3. 保持 `SKILL.md` 精简，采用**渐进式披露**：详细检查清单、模板、脚本与示例按需拆到 `references/`、`scripts/`、`examples/` 中。
4. 避免在通用技能中硬编码特定项目路径、特定业务行业术语、私有角色名称或内网地址，确保跨团队可复用。

## License

本项目采用 [MIT License](./LICENSE) 开源。
