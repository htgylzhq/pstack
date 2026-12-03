# 同步上游（htgylzhq/pstack）

上游是 `backnotprop/pstack` 的 `main`（它再镜像 `cursor/plugins` 的 `pstack/`，步骤在 `MIRROR.md`）。

- 只从 `backnotprop/pstack` 同步，不直接拷 Cursor，也不用 GitHub 的 Sync fork 按钮（它直接改主分支）。
- 我们自己的改动保持少而集中。
- 每周查一次上游。
- **同步 PR 用合并提交，其余 PR 照旧 rebase。** 同步分支上有了合并提交后不要 rebase，也不要改那个合并提交；后续修改 amend 在最后那个提交里。

分工：实施方合并、跑检查、提 PR、装机；审查方查上游变化、通读改动、审 PR。两者不能是同一方。

## 每次照做

1. **看有没有实质变化**

   ```bash
   git remote add upstream https://github.com/backnotprop/pstack   # 只需一次
   git fetch origin main && git fetch upstream main
   git diff --stat "$(git merge-base origin/main upstream/main)" upstream/main
   ```

   只有 `SYNC-LOG.md` 变就结束，不开 PR。

2. **先读再合**：技能会在本机带着凭据执行。逐条读新增或改动的脚本和 `SKILL.md`，重点看联网、执行命令、读写家目录和指示 agent 做的事。有疑点先问用户。

3. **合并**

   ```bash
   git switch -c codex/sync-<版本> origin/main
   git merge --no-ff upstream/main
   ```

   冲突时保留上游的新意思，再补回我们的路由写法。改了路由脚本或说明的，跑 `sh mirror-assets/sync-model-settings.sh` 刷新各技能里的副本。

4. **检查**（在 macOS 跑；默认临时目录 `/var` 是软链，测试比路径会失败，先换掉）

   ```bash
   export TMPDIR="$(cd "$(mktemp -d)" && pwd -P)"
   sh mirror-assets/sync-model-settings.sh --check
   python3 mirror-assets/codex-policy.py --check
   python3 mirror-assets/test-model-config-path.py
   cmp agents/comment-sicko.md skills/no-comments/references/comment-sicko.md
   ```

   - 改到带测试的技能，同步前后各跑一次它自己的测试，失败项要对得上。
   - 搜新增行里有没有写死 `pstack-models.md` 路径或 Cursor 专用写法。
   - 比对 `git diff upstream/main HEAD`，只应剩我们自己的改动。

5. **PR**（不设草稿）：写清版本、实质变化、检查结果、自有改动有没有变。另一位审查并记 `Reviewed-SHA`，满足合并闸门后合并：

   ```bash
   gh pr merge <号> --merge --match-head-commit <sha>
   ```

6. **装到各台机器**：不留备份，旧版都在 git 里。

   ```bash
   npx skills update -g -y --source htgylzhq/pstack
   ```

   核对每个技能的内容等于新提交。上游新增、删除的技能列给用户定，不自动装、不自动删。`~/.claude/rules/pstack-models.md` 不动。已开着的会话重启后才用新技能。

7. **回退**：机器用同一个安装工具装旧提交，只列这次更新到的技能（第 6 步输出里的那些）。`-a` 两个客户端都写：第 6 步的更新会写共享目录，只写一个会漏。

   ```bash
   npx skills add https://github.com/htgylzhq/pstack/tree/<旧提交全 SHA> -g -y -s <技能> -s <技能> -a claude-code codex
   ```

   核对内容等于旧提交，重启会话。锁文件会钉在旧提交上，`npx skills update` 不再动这几个技能；修好后去掉 `/tree/<旧提交全 SHA>` 再装一次，恢复跟随主分支。仓用 `git revert -m 1 <合并提交>` 走 PR；以后要再合同一批，得先撤销这次 revert。

## 使用注意

`/statechart` 分析 `.lean` 文件时会执行那个项目里的代码，并带着当前环境变量（包括凭据）。只对信得过的 Lean 项目用。
