# dev-crew SKILL

[简体中文](./README.md) | **English**

Background and the thinking behind this skill (in Chinese): [Why AI made programming more tiring, and what I did about it](./为什么AI让编程更累了？我的思考和解决办法.md)

dev-crew uses one virtual manager and several virtual programmer subagents to take a task from restatement through design, approval, implementation, review, test, and acceptance. Major questions are asked once before any code changes; minor ones are decided and logged; design and code each get an independent review; every step is written to disk.

It targets four problems: interruptions mid-task, reviewers missing their own issues, agents skipping steps or making unrequested changes, and "tests pass" with no evidence.

It is an [Agent Skill](https://agentskills.io): a `SKILL.md`, templates under `references/`, and three self-contained HTML architecture-diagram templates. No external dependencies.

## Install

Pick one; installing both gives you the skill twice.

**Claude Code plugin:**

```
/plugin marketplace add yaodongen/dev-crew
/plugin install dev-crew@dev-crew
```

**Claude Code / other agents, via the [skills CLI](https://github.com/vercel-labs/skills):**

```bash
npx skills add yaodongen/dev-crew --global --agent claude-code   # Claude Code
npx skills add yaodongen/dev-crew --global --agent codex         # Codex
npx skills add yaodongen/dev-crew --global --agent '*'           # every agent it detects
```

Manual install: `git clone https://github.com/yaodongen/dev-crew ~/.claude/skills/dev-crew`

## Use

Tell your agent, in any language:

```
Use dev-crew for this task: add CSV export to the orders page
```

```
用 dev-crew 做这个需求：订单页增加导出 CSV
```

Resume an interrupted task: `Continue the dev-crew task export-csv`

The manager starts with a few lines explaining the flow, then replies in your language and writes the process files in it too. It is for features, refactors, and non-trivial bug fixes that deserve a design and a review.

## Workflow

```mermaid
flowchart LR
    S1{{1 Restate}} --> S2[2 Clarify] --> S3[3 Design] --> S4[4 Design review]
    S4 --> S5{{5 Your approval}} --> S6[6 Implement] --> S7[7 Code review] --> S8[8 Test]
    S8 --> S9{{9 Change summary}} --> S10{{10 Your acceptance}}
```

| Stage | What happens | When you are involved |
|---|---|---|
| 1–2 Restate and clarify | The manager restates the task; programmer A checks it against the code | Confirm the restatement; answer major questions |
| 3–4 Design and design review | A writes the design; B reviews it independently | Nothing, until step 5 |
| 5 Approval | The design becomes a readable `design-approval.md`; A checks it against `design.md` | Read it and explicitly approve |
| 6–9 Implement, review, test, summarize | A implements; B reviews; A tests; the manager reads the real diff and writes the summary | Nothing |
| 10 Acceptance | The manager runs the app locally or deploys to dev, then gives you a checklist | Operate the app and report back |

Steps 1 and 2 matter most: design does not start until you have confirmed the restatement and every question. If a later step finds a problem, the workflow goes back to the right earlier step.

Where the code changes: the manager proposes a branch that follows your project's convention; if the current directory has uncommitted changes, it creates a separate worktree, otherwise it asks you.

## Three key behaviors

- **Major questions once, minor ones logged.** Minor choices (easy to change later) are recorded in `minor-decisions.md` with options A/B/C, the chosen option, and the reason; at approval you can simply say "change item 2 to B". The decisions stand by default.
- **You approve `design-approval.md`.** It is a readable version of `design.md`; A checks the two for consistency, and their hashes are recorded at approval. Implementation always follows `design.md`. No code is touched before approval.
- **Module owners design first.** When three or more modules are involved, or an interface between modules changes, each module owner designs its part from the requirements first, then A assembles the overall design and may adjust the module designs. Repositories or non-overlapping modules can be implemented in parallel.

## What it leaves behind

Process files live under `.dev-crew/<task>/`: requirements, design, `minor-decisions.md`, `design-approval.md`, architecture diagrams, review records, the test report, the change summary, and `status.md`. An interrupted session resumes from `status.md`.

dev-crew never commits, merges, or cleans up on its own.

## Limits

- A git repository; the change summary depends on diffs.
- An agent with subagent support; without it the skill falls back to a single agent, which loses the independent review.
- It uses more tokens and time than asking an agent to "just do it", in exchange for fewer interruptions, independent reviews, and a change audit.
- Architecture diagrams use self-contained HTML templates and work offline; if a template cannot fit the diagram, simplify or split it.

## Design details

The process rules and full templates are in [SKILL.md](./SKILL.md) and [references/](./references/); the background and design tradeoffs are in the article linked above.

## License

[MIT](./LICENSE)
