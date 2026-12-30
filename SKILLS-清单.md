# pstack Skills 清单 —— 名称与功能汇总

> 来源：[poteto/plugins · pstack/skills](https://github.com/poteto/plugins/tree/main/pstack/skills)（Cursor 官方插件仓库中由 Lauren Tan 维护的 pstack 插件）
> 快照版本：`74dd229`（2026-06-06），整理日期：2026-12-30
> 收录 **34 个 skill / 80 个文件**，许可证 MIT（见 `LICENSE`）
> 一句话定位：*"if you want to go fast, go deep first"* —— 用更严谨的 agent 工作流，写更少但质量更高的代码。

---

## 一、目录结构

```
E:\Agent\
├── SKILLS-清单.md      ← 本文档（名称 + 功能汇总）
├── README.md           ← 仓库说明与快速上手
├── LICENSE             ← 上游 MIT 许可证
└── skills\             ← 34 个 skill，保持原名与原结构
    ├── architect\
    │   ├── SKILL.md
    │   └── references\        ← 部分 skill 附带参考模板 / 提示词
    ├── ...
    └── why\
```

目录名即技能名（`frontmatter.name` 与目录名一致），未做改名或合并，以保证 `poteto-mode` 等技能内部的按名引用可用。
其中 8 个 skill 除 `SKILL.md` 外还带 `references/`、`playbooks/` 或 `scripts/`；唯一的可执行脚本是 `show-me-your-work/scripts/log.sh`，作用仅是向 TSV 决策日志追加一行（并对表格公式注入做了转义），无网络请求与危险操作。

**调用方式**：29 个 skill 的 frontmatter 带 `disable-model-invocation: true`，只能显式 `/技能名` 调用；仅 5 个（`how`、`why`、`unslop`、`typescript-best-practices`、`setup-pstack`）可由模型按 description 自动触发。所有 skill 的 frontmatter 字段只有 `name` / `description` / `disable-model-invocation`，符合 WorkBuddy、Claude Code 等通用 Skill 格式。

---

## 二、速查总表（34 个）

| # | 技能名 | 分类 | 功能 | 调用 |
|---:|---|---|---|---|
| 1 | `poteto-mode` | 入口编排 | 默认总入口：严谨简洁的工作风格 + 15 套剧本，按任务匹配剧本并调度其它技能 | `/poteto-mode` |
| 2 | `figure-it-out` | 入口编排 | 没有现成剧本时，现场设计一套可审计的执行流程（大型迁移、多部分改动、无人值守） | `/figure-it-out` |
| 3 | `architect` | 入口编排 | 写代码前先定类型、签名、模块结构，实现阶段持续对照草图，架构错了就推倒 | `/architect` |
| 4 | `arena` | 入口编排 | 同一任务并行 N 个候选，交叉评审、挑基底、嫁接落选方案强项、再验证 | `/arena` |
| 5 | `show-me-your-work` | 入口编排 | 用 TSV 决策日志留可复核的决策轨迹（做了什么/为什么/证据/结果） | `/show-me-your-work` |
| 6 | `how` | 理解评审 | 讲解子系统架构与运行时流程；也回答"代码放哪/谁负责/层级对不对"，可切批判模式 | 自动 / `/how` |
| 7 | `why` | 理解评审 | 查"为什么这样设计"：发现可用 MCP，并行检索版本历史、issue、文档、聊天、监控、错误追踪、分析数仓，给带引用的结论 | 自动 / `/why` |
| 8 | `interrogate` | 理解评审 | 对抗式多模型评审：多个 LLM 评审员从不同角度挑 diff 毛病，再汇总由主 agent 定夺 | `/interrogate` |
| 9 | `reflect` | 理解评审 | 起 3 个并行评审子 agent 复盘会话，提炼经验并落到现有 skill 的具体修改 | `/reflect` |
| 10 | `unslop` | 理解评审 | 去除写作中的 AI 腔与套话，始终生效的文风约束 | 自动 / `/unslop` |
| 11 | `tdd` | 工程配置 | 仅在明确要求或存在廉价本地测试目标时，先写失败测试再修；否则跳过 | `/tdd` |
| 12 | `typescript-best-practices` | 工程配置 | 读写 `.ts` / `.tsx` 时的 TypeScript 最佳实践，把类型纪律落到语法层 | 自动 |
| 13 | `automate-me` | 工程配置 | 从实际工作习惯/会话记录起草或修订一个属于你自己的 `-mode` skill | `/automate-me` |
| 14 | `setup-pstack` | 工程配置 | 探测可用模型，写一条全局规则，覆盖各角色（编码、判断、评审组）的默认模型 | 自动 / `/setup-pstack` |
| 15 | `principle-laziness-protocol` | 原则·core | 偏向删除与最小改动，不加抽象、层级和信号透传 | `/principle-laziness-protocol` |
| 16 | `principle-foundational-thinking` | 原则·core | 写逻辑前先把核心类型、数据结构、并发共享关系想对 | `/principle-foundational-thinking` |
| 17 | `principle-redesign-from-first-principles` | 原则·core | 新需求按"它从第一天就是基础假设"重设计，而不是外挂 | `/principle-redesign-from-first-principles` |
| 18 | `principle-subtract-before-you-add` | 原则·core | 先删死代码、冗余校验、stub 引用，再在更简单的基座上构建 | `/principle-subtract-before-you-add` |
| 19 | `principle-minimize-reader-load` | 原则·core | 数清"从问题到答案"的层数与读者需记的隐藏状态，合并单调用方包装、缩小可变作用域 | `/principle-minimize-reader-load` |
| 20 | `principle-outcome-oriented-execution` | 原则·core | 有阶段边界的重写/迁移直接收敛到目标架构，不写一次性兼容代码维持中间态 | `/principle-outcome-oriented-execution` |
| 21 | `principle-experience-first` | 原则·core | 产品/UX/功能取舍优先用户愉悦，宁可少而精 | `/principle-experience-first` |
| 22 | `principle-exhaust-the-design-space` | 原则·core | 无先例的 UI 交互或架构决策，做 2–3 个竞争原型并排比较再定 | `/principle-exhaust-the-design-space` |
| 23 | `principle-build-the-lever` | 原则·core | 非琐碎工作先造能完成或证明它的工具（codemod/脚本/生成器/skill），工具即交付物 | `/principle-build-the-lever` |
| 24 | `principle-boundary-discipline` | 原则·架构 | 校验、错误处理、框架适配集中在系统边界；内部信任类型，业务逻辑保持纯函数 | `/principle-boundary-discipline` |
| 25 | `principle-type-system-discipline` | 原则·架构 | 让非法状态不可表示、品牌化语义原语、边界解析外部数据、穷尽变体、从权威 schema 派生 | `/principle-type-system-discipline` |
| 26 | `principle-make-operations-idempotent` | 原则·架构 | 命令/生命周期/处理循环面对崩溃、重启、重试收敛到同一终态 | `/principle-make-operations-idempotent` |
| 27 | `principle-migrate-callers-then-delete-legacy-apis` | 原则·架构 | 引入新内部 API 时同一波迁完调用方并删旧 API，不留兼容层 | `/principle-migrate-callers-then-delete-legacy-apis` |
| 28 | `principle-separate-before-serializing-shared-state` | 原则·架构 | 并发写同一文件/分支/key/状态时先消除共享，确需单一写者时才结构性串行化 | `/principle-separate-before-serializing-shared-state` |
| 29 | `principle-prove-it-works` | 原则·验证 | 宣布完成前对真实产物验证（跑功能、读实际值、看 diff），不靠"能编译"或自述 | `/principle-prove-it-works` |
| 30 | `principle-fix-root-causes` | 原则·验证 | 调试先复现、连问为什么直到根因，在根因处修，不用判空 guard 压掉崩溃 | `/principle-fix-root-causes` |
| 31 | `principle-sequence-verifiable-units` | 原则·验证 | 多步工作拆成每步可验证的小单元，逐步检查，让提交/PR 顺序自证 | `/principle-sequence-verifiable-units` |
| 32 | `principle-guard-the-context-window` | 原则·委派 | 上下文快满时把批量活路由给子 agent，主线程只留摘要 | `/principle-guard-the-context-window` |
| 33 | `principle-never-block-on-the-human` | 原则·委派 | 可逆工作别问"要不要做"，直接做完让人事后纠偏；确认只留给不可逆动作 | `/principle-never-block-on-the-human` |
| 34 | `principle-encode-lessons-in-structure` | 原则·meta | 同一指令写第二遍时，把规则固化成 lint、元数据标记、运行时检查或脚本 | `/principle-encode-lessons-in-structure` |

---

## 三、分类说明

### 1. 入口与任务编排（5 个）
`poteto-mode` 是主入口，内含 15 套剧本：investigation、bug fix、perf、runtime forensics、trace forensics、feature、refactoring、prototype、visual parity、authoring a skill、eval、autonomous run、session pickup、pause safely、multi-phase plan。它先读内联的原则索引，再按任务选剧本、逐字复制步骤、在需要时路由到其它技能。`figure-it-out` 负责"剧本都不合用"的兜底，`architect`/`arena` 分别解决"形状先定"和"多方案竞争"，`show-me-your-work` 提供决策留痕。

### 2. 理解、评审与表达（5 个）
`how` 管运行时行为与结构，`why` 管设计动机与历史证据（二者互补）；`interrogate` 是事前/事中的对抗式评审，`reflect` 是事后的经验沉淀；`unslop` 约束输出文风，始终生效。

### 3. 工程实践与个性化配置（4 个）
`tdd` 与 `typescript-best-practices` 是具体的编码规约；`automate-me` 把个人工作风格写成自己的 `-mode` skill；`setup-pstack` 配置各角色使用的模型（不配置时各技能回退到合理默认值）。

### 4. 工程原则（20 个）
每条原则一个独立 skill，便于其他技能按名引用，也便于 `poteto-mode` 的索引指向完整规则。沿用上游的 5 个子类：
- **core（9）**：laziness-protocol、foundational-thinking、redesign-from-first-principles、subtract-before-you-add、minimize-reader-load、outcome-oriented-execution、experience-first、exhaust-the-design-space、build-the-lever
- **architecture（5）**：boundary-discipline、type-system-discipline、make-operations-idempotent、migrate-callers-then-delete-legacy-apis、separate-before-serializing-shared-state
- **verification（3）**：prove-it-works、fix-root-causes、sequence-verifiable-units
- **delegation（2）**：guard-the-context-window、never-block-on-the-human
- **meta（1）**：encode-lessons-in-structure

---

## 四、怎么用

**在 WorkBuddy / Claude Code 里**：把 `skills\<名称>\` 整个目录复制到用户级技能目录
`C:\Users\aiweidong\.workbuddy\skills\`（或项目级 `工作区\.workbuddy\skills\`），新开一个会话后在输入框打 `/` 选择技能；也可直接描述任务，让自动触发类的技能自行加载。

**在 Cursor 里**：上游的完整安装方式是 `/add-plugin pstack`，会连同 agents、rules、MCP 配置一起装；本仓库只收录其中的 `skills/` 部分。

**注意**：
- 这是上游插件的**快照**，不含 `.cursor-plugin/plugin.json`、`agents/`、`rules/` 等其它内容；`poteto-mode` 提到的 `/deslop`、`control-cli`、`control-ui` 属于 `cursor-team-kit` 插件，`/babysit`、`/create-skill` 是 Cursor 内置，本仓库均未收录。
- 部分技能假设能派生子 agent 或调用 MCP 服务；在不支持这些能力的客户端里，相关步骤需要手工替代。
- `why` 的 `references/` 有 13 个文件，`poteto-mode` 有 18 个（含 16 个 playbook），是内容最重的两个技能。
