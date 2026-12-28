# opencode-pitcrew · an AI pit crew for OpenCode

[中文说明](README.zh-CN.md) · [MIT](LICENSE) · needs [OpenCode](https://opencode.ai) + [GitHub CLI](https://cli.github.com)

> Describe a task. It plans, writes the code test-first, runs your test / build gates, opens a PR, gets it reviewed by an independent agent, fixes what the reviewer flags — and **stops with the PR ready for you to merge.** Your AI pit crew: it gets the PR race-ready, you take the last lap. It never merges.

```mermaid
flowchart LR
  U[You: describe the task] --> P[planner-2.0\nwrites a plan to a file]
  P -->|≤40-line summary| C{You confirm}
  C -->|change it| P
  C -->|ok| W[coder-2.0\nTDD, one wave at a time]
  W --> G[Auto_2.0\nruns the gates itself]
  G -->|fail| W
  G -->|pass| PR[commit · push · gh pr create]
  PR --> R[pr-reviewer-2.0\nreads the diff, re-runs the gates\nin an isolated worktree]
  R -->|REQUEST_CHANGES\n≤ 3 rounds| W
  R -->|APPROVE| D[PR ready — you merge]
```

## Why it's different

Most "autonomous dev" setups are one long prompt that *asks* the model to behave. Auto_2.0 is four agents separated by **permission walls** — the orchestrator cannot edit a file, the coder cannot commit, nobody can merge. Misbehavior is blocked by OpenCode's permission system, not by a promise in the prompt.

| Agent | Does | Hard-denied |
|---|---|---|
| `Auto_2.0` · orchestrator | branch, gates, commits, opens the PR, drives the loop, reports to you | editing files, reading code, `git merge`, `gh pr merge`, pushing to the default branch |
| `planner-2.0` | reads the code, writes a plan to a file | editing files |
| `coder-2.0` | implements one wave, TDD red → green, reports evidence | `git commit` / `push` / `checkout` / `merge` / `rebase` |
| `pr-reviewer-2.0` | reviews the diff, re-runs your gates in an isolated worktree, posts a verdict | editing files |

- **You're called in exactly four times** — to confirm the plan, to rule on a disputed review finding, when 3 review rounds still fail, and at the end with the PR link. Everything in between runs unattended.
- **The reviewer trusts nobody.** "Tests pass" is a claim, not evidence: it re-runs the gates itself in a throwaway worktree. Security issues are always 🔴; "no findings" must come with the list of what was checked.
- **Fix-to-green, capped at 3 rounds.** A machine-readable verdict line drives the loop. Each re-review only looks at the delta, 🟢 nits never buy another round, and out-of-scope problems are recorded, not fixed.
- **A tiny orchestrator context → a cheap model.** Plans live in files (the orchestrator sees `head -40`), reviews live on the PR, logs go to files. Run the orchestrator on the lowest reasoning tier; spend the strong model only on planning and review.
- **Fast lane for small tasks.** ≤ 2 files and ≤ 30 lines get a 10-line plan; the moment it outgrows that boundary it is upgraded to a full plan instead of silently expanding.
- **Steer it from the PR.** Leave a comment on the PR mid-run: the orchestrator re-reads PR comments every round and treats them as instructions.
- **Reports for people who don't read code.** Each update is ≤ 5 lines — which round, who's working, what's left. Details go on the PR, not into your chat.

## Quick start

You need [OpenCode](https://opencode.ai) and [`gh`](https://cli.github.com) logged in (`gh auth login`). Written for OpenCode 2.6 / gh ≥ 2.60. The small-task lane — plan, TDD, gate, PR, independent review, APPROVE, stop — has been run end-to-end on a real GitHub repo with these exact files (OpenCode 2.6.7, gh 2.63.2).

```bash
git clone --depth 1 https://github.com/richWmc/opencode-pitcrew.git /tmp/opencode-pitcrew
mkdir -p ~/.config/opencode/agents && cp /tmp/opencode-pitcrew/agents/*.md ~/.config/opencode/agents/
cd your-repo && opencode   # switch to the Auto_2.0 agent (Tab) and describe the task
```

That's the whole install — four markdown files. No scripts, no dependencies, nothing to build.

## How a task runs

1. **Prepare** — clean tree, `git fetch`, branch off the default branch (`feat/…` or `fix/…`).
2. **Plan** — `planner-2.0` reads the code and writes a plan file; you see only its ≤ 40-line summary plus the proposed branch and PR title. Nothing happens until you confirm.
3. **Implement** — `coder-2.0` works one wave at a time, test first. The orchestrator commits.
4. **Gates** — the orchestrator runs your project's test / type-check / build commands itself and doesn't trust anyone's "it passes".
5. **PR** — commit, push, `gh pr create` with a five-section body (problem / change / tests / gates / deploy notes) plus *what was deliberately not done*.
6. **Review loop** — `pr-reviewer-2.0` reviews and posts a verdict; 🔴 / 🟡 findings go back to `coder-2.0`; the fix is pushed, the reviewer re-checks the delta. Up to 3 rounds.
7. **Stop** — APPROVE: you get the PR link. Three failures: you get every disagreement laid out. Either way, merging is yours.

## Optional upgrades

### A formal ✅ / ❌ on the PR

By default the reviewer posts its verdict as a PR comment with a machine-readable first line. GitHub doesn't let an author approve or request changes on their own PR, so a *formal* review needs a second account:

```bash
export AUTO_DEV_BOT_TOKEN=github_pat_…   # token of another account with access to the repo
```

With it set, the reviewer posts `gh pr review --approve | --request-changes` as that account instead.

### Model tiering

Agents inherit your session's model. To route roles to different tiers, add a `model:` line to each agent's frontmatter:

```yaml
# auto-2.0.md — minimal context, runs on the lowest reasoning tier
model: <provider>/<model>#low
# planner-2.0.md, pr-reviewer-2.0.md — the thinking work
model: <provider>/<model>#high
# coder-2.0.md — many tool calls, a fast model is enough
model: <provider>/<fast-model>#high
```

### Tell it where the gates are

The orchestrator runs whatever commands your project's `AGENTS.md` lists. If there is none, `planner-2.0` infers them from `package.json` / `Makefile` / CI config and you confirm them together with the plan. A good minimum:

```markdown
## Test
- `npm test` — all green
- `npx tsc --noEmit` — no new errors
## Build
- `npm run build`
```

## FAQ

**Can it merge my PR?** No. `git merge`, `gh pr merge` and pushes to the default branch are denied in the agent's permissions, not promised in the prompt.

**Which models does it work with?** Any model OpenCode supports. The prompts are written in Chinese — every current model follows them; edit the `.md` files if you want another language.

**Gitea / GitLab?** Not in v1. The PR channel is `gh`.

**Where do plans and logs go?** `/tmp/auto-dev-*` and `/tmp/opencode-review-*`. Never into the repo.

**What does a review look like?** Line 1 is a hidden marker, line 2 is the verdict (`**结论：APPROVE**` or `**结论：REQUEST_CHANGES**`), line 3 is the reviewed head sha, then findings ordered 🔴 / 🟡 / 🟢 with `file:line`, why it's a problem and a suggested fix, followed by what was verified clean.

## License

MIT
