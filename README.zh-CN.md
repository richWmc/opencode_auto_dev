# opencode-pitcrew · 给 OpenCode 用的 AI 维修站团队

[English](README.md) · [MIT](LICENSE) · 需要 [OpenCode](https://opencode.ai) + [GitHub CLI](https://cli.github.com)

> 说一个任务。它定计划、先写测试再写代码、跑你的测试/构建门槛、开 PR、让一个独立的 agent 审核、按审核意见修到通过——然后**停在「PR 就绪，等你合并」**。它是你的 AI 维修站团队：把 PR 调到能上场，最后一圈你来开。它从不合并。

```mermaid
flowchart LR
  U[你：描述任务] --> P[planner-2.0\n把计划写进文件]
  P -->|≤40 行摘要| C{你确认}
  C -->|要改| P
  C -->|可以| W[coder-2.0\nTDD，一次一个波次]
  W --> G[Auto_2.0\n亲自跑门槛]
  G -->|不过| W
  G -->|通过| PR[提交 · push · gh pr create]
  PR --> R[pr-reviewer-2.0\n读 diff，在隔离 worktree\n重跑门槛]
  R -->|REQUEST_CHANGES\n≤3 轮| W
  R -->|APPROVE| D[PR 就绪——你来合并]
```

## 为什么不一样

大多数「自动开发」是一段长提示词，*请求*模型守规矩。Auto_2.0 是四个 agent，中间隔着**权限墙**——编排者改不了文件，coder 提交不了代码，谁都合并不了。越界行为被 OpenCode 的权限系统拦住，而不是靠提示词里的承诺。

| Agent | 做什么 | 被硬性禁止 |
|---|---|---|
| `Auto_2.0` · 编排者 | 拉分支、跑门槛、提交、开 PR、驱动循环、向你汇报 | 改文件、读代码、`git merge`、`gh pr merge`、推默认分支 |
| `planner-2.0` | 读代码，把计划写进文件 | 改文件 |
| `coder-2.0` | 实现一个波次，TDD 先红后绿，回报证据 | `git commit` / `push` / `checkout` / `merge` / `rebase` |
| `pr-reviewer-2.0` | 审 diff，在隔离 worktree 重跑你的门槛，贴结论 | 改文件 |

- **只在四个时刻叫你**——确认计划、裁决不认的审核意见、3 轮审核仍不过、结束时给你 PR 链接。中间全程无人值守。
- **审核员不信任何人。**「测试通过了」是声明，不是证据：它在一次性 worktree 里自己重跑门槛。安全问题永远是 🔴；「无发现」必须附上核实过的清单。
- **修到过为止，最多 3 轮。** 一行机器可读的结论驱动循环。每次复审只看增量，🟢 小项不多跑一轮，范围外的问题只记录、不动。
- **编排者上下文极小 → 用便宜的模型。** 计划在文件里（编排者只看 `head -40`），审核在 PR 上，日志进文件。编排者跑最低推理档；贵的模型只花在计划和审核上。
- **小任务快车道。** ≤2 个文件、≤30 行走 10 行计划；一旦越界就升级成完整计划，而不是悄悄扩大。
- **在 PR 上遥控它。** 中途在 PR 里留条评论：编排者每轮都会重读 PR 评论并当作指令执行。
- **给不看代码的人汇报。** 每次更新 ≤5 行——第几轮、谁在干活、还差什么。细节写在 PR 上，不刷屏。

## 快速开始

需要 [OpenCode](https://opencode.ai) 和已登录的 [`gh`](https://cli.github.com)（`gh auth login`）。面向 OpenCode 2.6 / gh ≥ 2.60。小任务快车道——计划、TDD、门槛、PR、独立审核、APPROVE、停下——已用仓库里这几个文件在一个真实 GitHub 仓库上完整跑通（OpenCode 2.6.7，gh 2.63.2）。

```bash
git clone --depth 1 https://github.com/richWmc/opencode-pitcrew.git /tmp/opencode-pitcrew
mkdir -p ~/.config/opencode/agents && cp /tmp/opencode-pitcrew/agents/*.md ~/.config/opencode/agents/
cd your-repo && opencode   # 切到 Auto_2.0 agent（Tab），描述任务
```

安装就这么点——四个 markdown 文件。没有脚本、没有依赖、不用构建。

## 一个任务怎么跑

1. **准备**——工作区干净、`git fetch`、从默认分支拉分支（`feat/…` 或 `fix/…`）。
2. **计划**——`planner-2.0` 读代码、把计划写进文件；你只看到 ≤40 行的摘要和拟用的分支名、PR 标题。你确认之前什么都不发生。
3. **实现**——`coder-2.0` 一次做一个波次，先写测试。提交由编排者做。
4. **门槛**——编排者亲自跑项目的测试 / 类型检查 / 构建命令，不信任何人的「过了」。
5. **PR**——提交、push、`gh pr create`，正文五段（问题 / 改动 / 测试 / 门槛 / 部署说明），外加「有意不做的事」。
6. **审核循环**——`pr-reviewer-2.0` 审核并贴结论；🔴 / 🟡 交回 `coder-2.0`；修复 push 上去，审核员只复核增量。最多 3 轮。
7. **停下**——APPROVE：给你 PR 链接。3 轮不过：把每条分歧摆给你。无论哪种，合并是你的事。

## 可选进阶

### 在 PR 上显示正式的 ✅ / ❌

默认审核员把结论贴成一条 PR 评论，首行机器可读。GitHub 不允许作者给自己的 PR approve 或 request changes，所以要**正式**审核需要第二个账号：

```bash
export AUTO_DEV_BOT_TOKEN=github_pat_…   # 另一个账号的 token，对该仓库有权限
```

设置后，审核员改用那个账号发 `gh pr review --approve | --request-changes`。

### 模型分档

agent 默认继承会话的模型。想让不同角色用不同档位，在各 agent 的 frontmatter 里加一行 `model:`：

```yaml
# auto-2.0.md——上下文极小，最低推理档就够
model: <provider>/<model>#low
# planner-2.0.md、pr-reviewer-2.0.md——动脑子的活
model: <provider>/<model>#high
# coder-2.0.md——大量工具调用，快模型就行
model: <provider>/<fast-model>#high
```

### 告诉它门槛在哪

编排者跑的是项目 `AGENTS.md` 里列的命令。没有 AGENTS.md 时，`planner-2.0` 会从 `package.json` / `Makefile` / CI 配置里推断，随计划一起让你确认。一个够用的最小示例：

```markdown
## Test
- `npm test` — all green
- `npx tsc --noEmit` — no new errors
## Build
- `npm run build`
```

## FAQ

**它会合并我的 PR 吗？** 不会。`git merge`、`gh pr merge` 和推默认分支都在 agent 权限里被拒绝，不是提示词里的承诺。

**支持哪些模型？** OpenCode 支持的都行。提示词是中文写的——现在的模型都听得懂；想换语言直接改 `.md` 文件。

**支持 Gitea / GitLab 吗？** v1 不支持。PR 通道是 `gh`。

**计划和日志放在哪？** `/tmp/auto-dev-*` 和 `/tmp/opencode-review-*`，从不进仓库。

**审核长什么样？** 第 1 行是隐藏标记，第 2 行是结论（`**结论：APPROVE**` 或 `**结论：REQUEST_CHANGES**`），第 3 行是审核的 head sha，然后是按 🔴 / 🟡 / 🟢 排序的发现（`file:line`、为什么是问题、建议怎么改），最后是核实过没问题的清单。

## License

MIT
