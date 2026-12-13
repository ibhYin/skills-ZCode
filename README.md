# ZCode Skills

本仓库即 ZCode 的技能发现目录 `~/.zcode/skills/`，用于版本管理本机的 ZCode skills。

**这里的技能以"在 ZCode 上好用"为唯一标准。** 正文直接按 ZCode 的工具和默认规矩改写，不迁就上游原文；上游要求的、ZCode 做不到或不合理的内容，删掉或换成 ZCode 的做法。

当前内容：

- [superpowers-zh](https://github.com/jnMetaCode/superpowers-zh) v1.8.0 的 21 个技能（15 个翻译 + 4 个中文原创 + 2 个上游历史保留），已按 ZCode 改写
- [ponytail](https://github.com/DietrichGebert/ponytail)（"马尾辫"懒人资深工程师模式）：独立上游，与 superpowers-zh 的重装/卸载互不影响；含主技能 + `ponytail-audit`（全仓库审计）+ `ponytail-debt`（shortcut 注释台账）两个配套。review/gain/help/task-to-pr 等配套未装。升级时从其仓库重新复制对应 `skills/<name>/`

## 技能依赖的 ZCode 机制

全部集中在 [using-superpowers/references/zcode-tools.md](using-superpowers/references/zcode-tools.md)，using-superpowers 在每次对话开始时读它。要点：

- `Agent` 分派不阻塞，结果以通知送达，主对话自动继续；没有模型参数；子智能体不能再派子智能体；用 `SendMessage` 续聊
- Bash 的 `cd` 不跨出会话目录保留；前台最长 10 分钟；`sleep` 满 25 秒被拦；`Read` 每次 2000 行
- 技能脚本用基目录拼绝对路径调用
- 计划审批走计划模式（`ExitPlanMode`），离散选择用 `AskUserQuestion`
- 用户不提就不提交；流程里要逐任务提交的地方，都先问用户

## 各技能相对上游的改动

| 技能 | 改动 |
|---|---|
| `using-superpowers` | 平台列表只留 ZCode；指令文件改为 AGENTS.md；`references/` 只保留 `zcode-tools.md` |
| `using-superpowers/references/zcode-tools.md` | **新增**，上面那份机制速查 |
| `brainstorming` | 建造者检查用 `Agent`（`general-purpose`）分派；设计文档默认不提交；说明 `AskUserQuestion` 只用于离散选择；`visual-companion.md` 的启动方式只留 ZCode |
| `writing-plans` | 不再要求在 worktree 里写计划；计划去掉"频繁 commit"；执行交接改为 ZCode 流程（见下） |
| `subagent-driven-development` | 删掉"模型选择"一节，换成"分派方式"；等待改为"结束回合等通知"；逐任务提交需用户事先同意；脚本用绝对路径；三份提示模板去掉 `model` 行，"不派子代理"压成一句 |
| `subagent-driven-development/scripts/review-package` | HEAD 可写 `WORKTREE`：对未提交的改动生成审查包，含尚未纳入 git 的新文件 |
| `executing-plans` | 同上；新增"不提交"的执行方式；最终审查用 `Agent`（`general-purpose`）分派 |
| `using-git-worktrees` | 明确 ZCode 没有原生 worktree 工具；征求同意用 `AskUserQuestion`；被拒绝且在默认分支时先切功能分支；建好后不依赖 `cd`；依赖环境在仓库外时不重装；长测试用后台运行 |
| `finishing-a-development-branch` | 三选一菜单改为 `AskUserQuestion`；命令不依赖跨目录的 `cd`；建 PR 优先用会话里的 `github:pr`，其次 `gh`，不写 `@用户名`；长测试用后台运行 |
| `requesting-code-review` | 分派不阻塞；改动未提交时审查材料怎么做 |
| `dispatching-parallel-agents` | `Explore` 与 `general-purpose` 的分工；通知到齐前不假设结果 |
| `workflow-runner` | 并行层用同一条回复里的多个 `Agent` 调用；角色文件传绝对路径，不再粘贴全文 |
| `diagnosing-superpowers` | **新增** `references/zcode-sessions.md`（ZCode 会话记录的位置、字段含义、引用格式）；正文两处指向它 |
| `writing-skills` | 技能目录改为 ZCode 路径；CLAUDE.md → AGENTS.md；提交清单项改为"用户要求时" |
| 其余 | `systematic-debugging`、`test-driven-development`、`verification-before-completion`、`receiving-code-review`、`mcp-builder`、4 个 `chinese-*`、`ponytail` 三个：没有与 ZCode 冲突的内容，未改 |

### 计划交接的 ZCode 流程（writing-plans）

brainstorming 产出设计文档并获批 → writing-plans：在计划模式里用 `AskUserQuestion` 问两件事（执行方式；是否逐任务提交），用 `ExitPlanMode` 提交计划审批 → 获批后写入 `docs/superpowers/plans/…` → subagent-driven-development（需要逐任务提交）或 executing-plans（可不提交）。

## 上游版本

- superpowers-zh：本仓库基于 v1.8.0，上游最新 v1.9.1（2026-11-16），尚未合并。**查新时以 GitHub Releases 页为准，不要按 tag 号排序**——仓库里有 v5.x 的旧编号 tag（2026 年 3–5 月），比当前的 v1.9.x 更大但更旧。
- ponytail：已装的三个技能与上游 v5.4.0 一致。上游的 band / hooks 等功能只面向 Claude Code，本仓库只复制 `skills/<name>/`，不受影响。

## 同步上游时注意

重跑 `npx superpowers-zh --global --tool zcode`（或直接覆盖文件）会**用上游版本盖掉上表里的全部改动**。要同步上游时：

1. 把上游对应版本取到临时目录，逐个技能 `git diff` 看上游改了什么
2. 把上游的改动手动并进本仓库的版本，而不是反过来
3. 被盖掉的话，`git diff` 审查后 `git restore .` 回滚，或从提交历史找回：`git checkout HEAD -- <path>`

## 恢复

误删或改坏某个技能：

```bash
git status --short               # 看哪些文件变了
git restore <skill>/             # 回滚未提交的改动
git checkout HEAD -- <skill>/    # 恢复到最近一次提交
git log --oneline                # 查看历史
```
