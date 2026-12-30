# Agent Skills

个人收录的 Agent Skill 集合，当前为 [poteto/pstack](https://github.com/poteto/plugins/tree/main/pstack/skills) 的 skills 快照。

📋 **[SKILLS-清单.md](SKILLS-清单.md)** —— 大白话版：34 个 skill 逐个讲"它干嘛、啥时候叫它"，不堆术语。

## 内容

| 路径 | 说明 |
|---|---|
| `skills/` | 34 个技能目录，保持上游原名与原结构（`SKILL.md` + 附带的 references / playbooks / scripts） |
| `SKILLS-清单.md` | 名称与功能中文汇总文档 |
| `LICENSE` | 上游 MIT 许可证，Copyright (c) 2026 Lauren Tan |

来源快照：`poteto/plugins` 提交 `74dd229`（2026-06-06），整理于 2026-12-30。共 34 个技能、80 个文件。

## 快速上手

把需要的技能目录复制到你的技能目录即可使用：

```bash
# WorkBuddy / Claude Code（用户级）
cp -r skills/<技能名> ~/.workbuddy/skills/
```

新开一个会话，输入框打 `/` 选择技能；或直接描述任务让自动触发类技能自行加载。
其中 29 个技能带 `disable-model-invocation: true`，只能显式 `/技能名` 调用；
`how`、`why`、`unslop`、`typescript-best-practices`、`setup-pstack` 可被模型自动触发。

## 说明

- 只收录上游 `pstack/skills/` 部分，不含 `.cursor-plugin`、`agents/`、`rules/`、MCP 配置。
- 主入口技能是 `poteto-mode`（内含 15 套剧本，负责调度其它技能）。
- 部分技能假设客户端支持子 agent / MCP；不支持时相关步骤需手工替代。
- 原始出处与完整说明见 [pstack README](https://github.com/poteto/plugins/blob/main/pstack/README.md)。
