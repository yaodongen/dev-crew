# dev-crew SKILL

[简体中文](./README.md) | **English**

Background and the thinking behind this skill (in Chinese): [Why AI made programming more tiring, and what I did about it](./为什么AI让编程更累了？我的思考和解决办法.md)

dev-crew uses one virtual manager and several virtual programmer subagents to take a task from restatement through research, design, approval, implementation, review, test, and acceptance, then runs a background check for accidental edits after the push. Major questions are asked once before any code changes; minor ones are decided and logged; design and code each get an independent review; every step is written to disk. It targets four problems: interruptions, review blind spots, skipped steps or out-of-scope changes, and tests without evidence.

It is an [Agent Skill](https://agentskills.io): a `SKILL.md`, templates under `references/`, and three self-contained HTML architecture-diagram templates. No external dependencies.

## Install

**Claude Code plugin:**

```
/plugin marketplace add yaodongen/dev-crew
/plugin install dev-crew@dev-crew
```

**DeepSeek Harness (DSH)**

```bash
git clone --depth 1 https://github.com/yaodongen/dev-crew ~/.dsh/skills/dev-crew
```

**Claude Code / other agents, via the [skills CLI](https://github.com/vercel-labs/skills):**

```bash
npx skills add yaodongen/dev-crew --global --agent claude-code
npx skills add yaodongen/dev-crew --global --agent codex
npx skills add yaodongen/dev-crew --global --agent '*'
```

Manual install (Claude Code): `git clone --depth 1 https://github.com/yaodongen/dev-crew ~/.claude/skills/dev-crew`

## Update

The version lives in `.claude-plugin/plugin.json` under your install directory; for clone-based installs, `git -C <install dir> log -1 --oneline` shows which commit you have. Pick the method that matches how you installed it:

**Claude Code plugin.** With auto-update on, it updates itself; to update by hand use `/plugin` → Installed → **Update now**, or from a shell:

```bash
claude plugin update dev-crew@dev-crew
```

Run `/reload-plugins` to apply it in the current session, or it loads at the next start. To refresh the marketplace listing without updating plugins: `claude plugin marketplace update dev-crew`.

**DSH.** The install directory is a git clone, so just pull:

```bash
git -C ~/.dsh/skills/dev-crew pull --ff-only
```

DSH watches the skill directory and re-reads a skill when it loads; for metadata changes such as the description, a new session is the safest bet.

**skills CLI.**

```bash
npx skills check              # list available updates
npx skills update dev-crew    # update this skill; no argument updates everything installed
```

**Manual clone.**

```bash
git -C ~/.claude/skills/dev-crew pull --ff-only
```

Claude Code only treats a plugin as a new version when `version` in `plugin.json` changes, so bump it when behavior changes and users should get the new version; documentation-only changes don't need a bump. If the version did not move after updating, make sure the marketplace listing was refreshed first.

## Use
```
/dev-crew add CSV export to the orders page
```

Naming it in plain language works too, in DSH and in other agents:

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
    S1{{1 Restate}} --> S2[2 Clarify] --> S3[3 Research/Design] --> S4[4 Design review]
    S4 --> S5{{5 Your approval}} --> S6[6 Implement] --> S7[7 Code review] --> S8[8 Test]
    S8 --> S9{{9 Change summary}} --> S10{{10 Your acceptance}}
    S10 -. after you ask to commit/push .-> S11[11 Change check · continuous]
```

1–2 restate/clarify → 3–4 research/design/design review → 5 your approval → 6–9 implement/code review/test/summarize → 10 your acceptance → (after you ask to commit) 11 continuous async check. Steps 1 and 2 matter most; for a new feature, step 3 starts by checking for existing approaches in the repo and in the wild; if a later step finds a problem, the workflow goes back.

Where the code changes: the manager proposes a branch that follows your project's convention; if the current directory has uncommitted changes, it creates a separate worktree, otherwise it asks you.

## Key points

- **Minor choices are logged.** Choices that are easy to change later go into `minor-decisions.md` with options A/B/C, the chosen option, and the reason. At approval you can say "change item 2 to B". Major questions are asked once.
- **New features start with research.** Step 3 opens by checking for existing approaches in the repo and in the wild; findings go into `research.md` and the design. The manager decides whether a light or full pass is needed, without interrupting you. New production dependencies or copied external code are raised as major questions for you.
- **You approve `design-approval.md`.** It is a readable version of `design.md`; A checks the two for consistency, and their hashes are recorded at approval. Implementation follows `design.md`. No code is touched before approval.
- **Module owners design first.** When three or more modules are involved, or an interface changes, each module owner designs its part from the requirements first, then A assembles the overall design and may adjust the module designs. Non-overlapping parts can be implemented in parallel.
- **Continuous check after the push.** After you ask the agent to commit and push, the manager dispatches a background reviewer to compare the pushed range against the requirements and the agreed scope, looking only for deleted or altered lines, drive-by edits, and out-of-scope files. Every later edit, rebase, and push gets another round covering just the delta; a rebase round compares the old and new commit series with `range-diff`. Results go to `change-review-N.md` and never block you; if something turns up, it is fixed, pushed, and checked again, until the merge or until you stop it.

## What it leaves behind

Process files live under `.dev-crew/<task>/`: requirements, research, design, `minor-decisions.md`, `design-approval.md`, architecture diagrams, reviews, `change-review-N.md`, the test report, the change summary, and `status.md`. An interrupted session resumes from `status.md`.

dev-crew never commits, merges, or cleans up on its own; it only commits and pushes when you ask, and after a push it runs the change check in the background without blocking. It needs a git repository and subagent support, and uses more tokens than asking an agent to "just do it". The research step uses web search when available and falls back to the repository alone. Architecture diagrams use offline HTML templates; simplify or split one if it does not fit.

## More

Process rules and templates are in [SKILL.md](./SKILL.md) and [references/](./references/).

## License

[MIT](./LICENSE)
