# dev-crew SKILL

**简体中文** | [English](./README.en.md)

写这个 skill 的背景和思考：[为什么 AI 让编程更累了？我的思考和解决办法](./为什么AI让编程更累了？我的思考和解决办法.md)

dev-crew 用一个虚拟 manager + 多个虚拟程序员 subagent，把需求从复述、设计、审批、实现、review、测试带到验收。大问题在动代码前一次问完，小问题由小组先决定并记录；方案和代码各有独立 review；每一步都有落盘记录。

它主要解决四类问题：写到一半被打断、review 看不出自己的问题、agent 跳步或做没人要求的改动、“测试通过”没有证据。

它是一个 [Agent Skill](https://agentskills.io)：一个 `SKILL.md`、`references/` 里的模板，以及三个自包含的架构图 HTML 模板，无外部依赖。

## 安装

任选一种；装两种会得到两份同样的 skill。

**Claude Code plugin：**

```
/plugin marketplace add yaodongen/dev-crew
/plugin install dev-crew@dev-crew
```

**Claude Code / 其他 agent，通过 [skills CLI](https://github.com/vercel-labs/skills)：**

```bash
npx skills add yaodongen/dev-crew --global --agent claude-code   # Claude Code
npx skills add yaodongen/dev-crew --global --agent codex         # Codex
npx skills add yaodongen/dev-crew --global --agent '*'           # 所有检测到的 agent
```

手动安装：`git clone https://github.com/yaodongen/dev-crew ~/.claude/skills/dev-crew`

## 使用

用任何语言对 agent 说：

```
用 dev-crew 做这个需求：订单页增加导出 CSV
```

```
Use dev-crew for this task: add CSV export to the orders page
```

继续中断的需求：`继续 dev-crew 的 export-csv`

manager 会先用几行说明流程，然后用你的语言回复，过程文件也用你的语言写。适合需要设计和评审的功能开发、重构、较复杂的 bug 修复。

## 流程

```mermaid
flowchart LR
    S1{{1 复述}} --> S2[2 澄清] --> S3[3 设计] --> S4[4 方案 review]
    S4 --> S5{{5 你审批}} --> S6[6 实现] --> S7[7 代码 review] --> S8[8 测试]
    S8 --> S9{{9 变更总结}} --> S10{{10 你验收}}
```

| 阶段 | 做什么 | 你什么时候参与 |
|---|---|---|
| 1–2 复述与澄清 | manager 复述需求，程序员 A 结合代码澄清 | 确认复述；回答大问题 |
| 3–4 设计与方案 review | A 出方案，B 独立 review | 不参与，等第 5 步 |
| 5 审批 | 方案整理成 `design-approval.md`，A 做一致性核对 | 读审批稿并明确批准 |
| 6–9 实现、review、测试、总结 | A 实现，B review，A 测试，manager 对照 diff 写总结 | 不参与 |
| 10 验收 | manager 启动程序或部署 dev，给你验收清单 | 按清单操作并反馈 |

第 1、2 步最重要：没确认复述、还有问题没确认，不会开始设计。后面发现问题会回退到对应步骤。

代码改在哪里：manager 按项目习惯拟分支；当前目录有未提交改动时自动建独立 worktree，否则问你。

## 三个关键行为

- **大问题一次问完，小问题先记录。** 小问题（选错了事后容易改）由小组在 `minor-decisions.md` 里记下可选项 A/B/C、选了哪个和理由；审批时你可以直接说“第 2 条改成 B”。代做的决定默认生效。
- **你审批的是 `design-approval.md`。** 它由 `design.md` 整理成易读版，A 会做一致性核对，批准时记录两份文件的哈希；实现始终以 `design.md` 为准。批准前不动代码。
- **多模块时 owner 先设计。** 涉及 3 个及以上模块，或改变模块间接口时，每个模块的 owner 先基于需求设计，A 再汇总成总体方案并调整模块设计。多个仓库或文件不重叠的模块可以并行实现。

## 它留下什么

过程文件在 `.dev-crew/<需求>/`：需求、方案、`minor-decisions.md`、`design-approval.md`、架构图、review 记录、测试报告、变更总结和 `status.md`。中断后可以从 `status.md` 继续。

dev-crew 不自动 commit、合并或清理。

## 限制

- 需要 git 仓库；变更总结依赖 diff。
- 需要 agent 支持 subagent；不支持时会退化为单 agent，独立 review 就没有了。
- 比直接让 agent 做更费 token 和时间，换来更少的打断、独立 review 和变更审计。
- 架构图用自包含 HTML 模板，不联网；放不下时先精简或拆图。

## 设计细节

流程规则和完整模板见 [SKILL.md](./SKILL.md)、[references/](./references/)；背景和设计取舍见开头的文章。

## License

[MIT](./LICENSE)
