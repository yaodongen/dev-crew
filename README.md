# dev-crew SKILL

**简体中文** | [English](./README.en.md)

写这个 skill 的背景和思考：[为什么 AI 让编程更累了？我的思考和解决办法](./为什么AI让编程更累了？我的思考和解决办法.md)

dev-crew 用一个虚拟 manager + 多个虚拟程序员 subagent，把需求从复述、调研、设计、审批、实现、review、测试带到验收，推送后还会在后台做一次只查误删误改的核查。大问题在动代码前一次问完，小问题由小组先决定并记录；方案和代码各有独立 review；每一步都落盘。它主要解决四类问题：被打断、review 盲区、跳步或超范围改动、测试没有证据。

它是一个 [Agent Skill](https://agentskills.io)：一个 `SKILL.md`、`references/` 里的模板，以及三个自包含的架构图 HTML 模板，无外部依赖。

## 安装

**Claude Code plugin：**

```
/plugin marketplace add yaodongen/dev-crew
/plugin install dev-crew@dev-crew
```

**DeepSeek Harness（DSH）**

```bash
git clone --depth 1 https://github.com/yaodongen/dev-crew ~/.dsh/skills/dev-crew
```

**Claude Code / 其他 agent，通过 [skills CLI](https://github.com/vercel-labs/skills)：**

```bash
npx skills add yaodongen/dev-crew --global --agent claude-code
npx skills add yaodongen/dev-crew --global --agent codex
npx skills add yaodongen/dev-crew --global --agent '*'
```

手动安装（Claude Code）：`git clone --depth 1 https://github.com/yaodongen/dev-crew ~/.claude/skills/dev-crew`

## 更新

版本号在安装目录的 `.claude-plugin/plugin.json` 里；用 clone 方式装的，`git -C <安装目录> log -1 --oneline` 能看出装到哪个提交。按你的安装方式选一种：

**Claude Code plugin。** 开着自动更新时它会自己升级；手动更新用 `/plugin` → Installed → **Update now**，或者在 shell 里：

```bash
claude plugin update dev-crew@dev-crew
```

要在当前会话立刻生效就执行 `/reload-plugins`，否则下次启动时自动加载。只想刷新 marketplace 列表、不升级插件：`claude plugin marketplace update dev-crew`。

**DSH。** 安装目录是一个 git clone，直接拉：

```bash
git -C ~/.dsh/skills/dev-crew pull --ff-only
```

DSH 会监听技能目录，下次加载技能时读的就是新内容；描述这类元数据变了的话，开个新会话最稳。

**skills CLI。**

```bash
npx skills check              # 看有没有更新
npx skills update dev-crew    # 更新这个技能；不带参数则更新已装的全部
```

**手动 clone。**

```bash
git -C ~/.claude/skills/dev-crew pull --ff-only
```

Claude Code 只在 `plugin.json` 的 `version` 变化时才把插件当成新版本，所以有行为变化、需要让用户拿到新版时才升这个号；只改文档不用升。更新后版本没变，先确认 marketplace 的列表刷新过。

## 使用
```
/dev-crew 订单页增加导出 CSV
```

不想打 `/` 的话，直接用自然语言点名它也行（DSH 和其他 agent 都认）：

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
    S1{{1 复述}} --> S2[2 澄清] --> S3[3 调研/设计] --> S4[4 方案 review]
    S4 --> S5{{5 你审批}} --> S6[6 实现] --> S7[7 代码 review] --> S8[8 测试]
    S8 --> S9{{9 变更总结}} --> S10{{10 你验收}}
    S10 -. 你要求提交/推送后 .-> S11[11 变更核查 · 持续异步]
```

1–2 复述/澄清 → 3–4 调研/设计/方案 review → 5 你审批 → 6–9 实现/代码 review/测试/总结 → 10 你验收 →（你要求提交后）11 持续的异步核查。第 1、2 步最重要；新功能在第 3 步会先看仓库里和业界有没有现成做法；后面发现问题会回退。

代码改在哪里：manager 按项目习惯拟分支；当前目录有未提交改动时自动建独立 worktree，否则问你。

## 关键点

- **小问题先记录。** 选错了事后容易改的，记在 `minor-decisions.md`：可选项 A/B/C、选了哪个、理由。审批时你可以直接说“第 2 条改成 B”。大问题一次问完。
- **新功能先调研。** 第 3 步开头先看仓库内部和业界有没有现成做法，结论写进 `research.md` 和方案；轻量还是完整由 manager 按需求判断，不额外打断你。引入新依赖或复制外部代码会作为大问题请你决定。
- **你审批 `design-approval.md`。** 它是 `design.md` 的易读版；A 核对两者一致性，批准时记录哈希；实现以 `design.md` 为准。批准前不动代码。
- **多模块时 owner 先设计。** 3 个及以上模块，或改模块间接口时，各 owner 先基于需求设计，A 再汇总并调整；文件不重叠的部分可以并行。
- **推送后持续异步核查。** 你让 agent 提交推送后，manager 派后台 reviewer，对照需求和改动范围检查这次推送有没有误删、误改、顺手改和范围外文件。分支之后每改一次、rebase 一次、推一次，就再查一轮，只查增量；rebase 用 `range-diff` 对比新旧 commit 系列。结果写进 `change-review-N.md`，不挡你；有问题再修、再推、再查。直到合并或你说停。

## 留下什么

过程文件在 `.dev-crew/<需求>/`：需求、调研、方案、`minor-decisions.md`、`design-approval.md`、架构图、review、`change-review-N.md`、测试报告、变更总结和 `status.md`。中断后从 `status.md` 继续。

dev-crew 不自动 commit、合并或清理；提交和推送只在你要求时做，推送后在后台跑一次变更核查，不阻塞。需要 git 仓库和 subagent 支持；比直接让 agent 做更费 token。调研会用到联网检索，没有网络时退化为只看仓库。架构图用离线 HTML 模板，放不下时先精简或拆图。

## 更多

流程规则和模板见 [SKILL.md](./SKILL.md) 和 [references/](./references/)。

## License

[MIT](./LICENSE)
