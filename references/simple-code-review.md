# 变更核查

## 目的

只回答一个问题：**这次改动有没有做「要求之外」的事。**

它是误删、误改、顺手改的安全网，不是第二遍 code review。不查：功能是否正确、设计是否合理、性能、测试覆盖、风格偏好、有没有更好的写法。

判断标准只有一个：这处改动能用 `requirements.md` 的需求、`design.md` 的方案、`summary.md` 的改动范围解释吗？解释不了就是可疑项。每次只判断这一轮新带来的改动。

## 轮次与范围

一轮只比上次核查之后变化的部分，不重复全量。查什么由这一轮发生了什么决定：

| 轮次 | 什么时候用 | 比什么 |
|---|---|---|
| 首轮 | 这个分支第一次核查 | 相对目标分支的 merge-base 到 head 的全量 diff |
| 增量 | 后续普通轮，只加了 commit | 上次核查的 head 到新 head |
| rebase | 这一轮做过 rebase | 新旧两个 commit 系列（`git range-diff`） |
| merge | 这一轮合入目标分支并解决过冲突 | 合并引入的内容、冲突文件的最终内容 |

rebase 轮不用再做增量的树 diff：range-diff 已经覆盖旧 commit 的补丁变化，新增的 commit 在它里面显示为 `>`。同一轮里既 rebase 又加了 commit，也一样用 range-diff。

## 取证

从 `.dev-crew/<需求>/status.md` 读：上次核查的 head、这次操作前的旧 head、推送后的 head、commit 列表、相对目标分支的 merge-base。没有旧 head 就做不了 rebase 轮。

**基线别沿用旧的。** 全量和增量模式的目标分支基线取 `git merge-base <远端目标分支> <head>`；rebase 之后第 1 步记的基线已经前移，用它会把上游的改动也算进来。旧基线只用于 range-diff 的旧系列。

首轮（全量）：

```bash
git -C <工作区> fetch <remote>
git -C <工作区> merge-base <remote>/<目标分支> <head>
git -C <工作区> diff --stat <merge-base>..<head>
git -C <工作区> diff -U0 <merge-base>..<head>
git -C <工作区> diff --word-diff <merge-base>..<head> -- <可疑文件>
git -C <工作区> log --oneline <merge-base>..<head>
```

增量（后续普通轮）：

```bash
git -C <工作区> diff --stat <上次核查的 head>..<head>
git -C <工作区> diff -U0 <上次核查的 head>..<head>
git -C <工作区> log --oneline <上次核查的 head>..<head>
```

- 未跟踪的文件不会出现在 diff 里。有就单独列出来读，它们同样算改动。
- 增量轮只看这段范围；已经核查过的旧改动不要再列一遍。
- 上一轮有报告时先读 `change-review-<N-1>.md`：上一轮的问题改没改、有没有带上新的顺手改。
- 如果上次核查的 head 不是新 head 的祖先（说明中间 rebase 过，但没记下旧系列）：先 `git diff <上次核查的 head>..<head>` 看净差异，再用 `git diff <远端目标分支>..<head>` 把上游带来的变化区分开；旧 head 可能还在 `git reflog show <branch>` 里，能找到就补做 range-diff。都不行就在报告里说明这一轮只能看净差异。

rebase 轮：

```bash
git -C <工作区> range-diff <旧 base>..<旧 head> <新 base>..<新 head>
git -C <工作区> log --oneline <旧 base>..<旧 head>
git -C <工作区> log --oneline <新 base>..<新 head>
```

解读：

- 每个旧 commit 对应一个 `=`（补丁没变）或 `!`（补丁变了）；新系列里多出来的 `>`、消失的 `<` 都要解释。
- 只有 `!` 的那几段值得逐行看：**冲突解决时多写、少写、写错的行都在这里。**
- 基线前移导致的上下文行变化不算问题，看的是补丁本身。
- commit 数变少（被 squash 或丢失）、subject 变化、空 commit，都要单独说明。

merge 轮：

```bash
git -C <工作区> diff HEAD^1 HEAD            # 合并带进来的全部内容
git -C <工作区> show --cc <合并 commit> -- <冲突文件>   # 冲突文件的合并结果
git -C <工作区> log --oneline HEAD^1..HEAD
```

合并结果里出现「两边都没有要求」的改动就是可疑项；冲突标记（`<<<<<<<`、`=======`、`>>>>>>>`）残留一律算问题。

## 检查清单

按顺序看，删除类优先，它们最容易被忽略。

1. **删除**：被删的行、文件、函数或方法、守卫判断、错误处理、日志、测试。
2. **无关修改**：常量、默认值、重试次数、超时、条件、执行顺序、文案。
3. **格式噪声**：整文件重排、换行符变化、行尾空格、import 重排——把真改动埋进去的常见手法。
4. **结构性残留**：import 删了还有引用；新增了没用；重命名只改一半；删掉的符号在别处还被调用。
5. **完整性**：文件被截断、缺右括号、编码变化、末尾换行、残留冲突标记。
6. **调试残留**：print、console.log、debugger、注释掉的代码、临时 TODO。
7. **测试**：测试被删、断言被改弱、`.only`、`.skip`、快照被无理由更新。
8. **范围外文件**：lockfile、生成物、`.env` 或密钥、IDE 配置、版本号、与需求无关的模块。
9. **和 `summary.md` 对不上**：文件清单对不上、改动范围对不上、方案外的改动没有说明。
10. **commit 层面**：空 commit、只改了 message 的 commit、merge commit 里夹带的手工改动、丢失的 commit。

## 判定

- **可疑**：改动无法用需求、方案或总结解释。
- **不算**：需求明确要求的、`summary.md` 里已列出的方案外改动（写明了原因）、纯上下文移动。
- **拿不准就标「需确认」**，不要写成「一定是 bug」。核查产出的是判断依据，不是结论。
- 每条可疑项都要能指到具体文件和行；指不到的别写，避免凑数。

## 大改动

超过约 1000 行或 50 个文件时，按这个顺序看：删除和范围外文件 → 与需求无关的模块 → 其余。报告里写明看了多少、跳过了多少。

## 不做的事

- 不改任何代码、不 commit、不 push；只写报告。
- 不评审功能正确性、设计、性能、测试覆盖——那是第 7 步的事。
- 不臆测意图。意图只来自 `requirements.md`、`design.md`、`summary.md` 和用户的原话。
- 不把「可能」写成「一定」。

## 报告

按 `references/templates.md` 的「change-review-N.md」写，用用户的语言。
