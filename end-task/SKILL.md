---
name: end-task
description: Close a task started with /new-task. Use when I say "close the task", "close the case", "finish the task", "wrap up this task" or similar. Checks that the task's branch is merged or pushed, removes its worktrees, branches and workspace file, and marks its task file DONE.
argument-hint: "[task name or task file path]"
---

Close a task that `/new-task` started: $ARGUMENTS

Use absolute paths and `git -C`, never `cd`. Never force anything (`--force`, `-D`, `reset`) without asking me first.

## 1. Find the task
- From the argument if given, otherwise from this session: the working directory is `<repo>/.claude/worktrees/<name>`, or the open workspace is `/Users/y.selimdogan/Desktop/NEMROOT/workspaces/<MMDDHHmm>-<name>.code-workspace`.
- Task file: `/Users/y.selimdogan/Desktop/NEMROOT/notes/<MMDDHHmm>-<name>.md` (or the file I named). Workspace file: same stem under `workspaces/`.
- Repos and branch: the task file's **Repos** line and the workspace's `folders`. The mobile app (`/Users/y.selimdogan/Desktop/NEMROOT/NemrootApp`) is a branch in the main checkout, not a worktree.
- If anything is ambiguous (several matches, no match), ask me.

## 2. Check each repo
For each worktree (or the mobile checkout), with `<default>` from `git -C <repo> symbolic-ref refs/remotes/origin/HEAD`, else `git remote show origin`:
1. `git -C <repo> fetch origin <default> <branch>` (the branch may not exist on origin).
2. **Uncommitted work:** `git -C <wt> status --porcelain`. Anything there: stop and ask me (commit it, discard it, or cancel).
3. **Merged?** `git -C <repo> merge-base --is-ancestor <branch> origin/<default>`. If that says no, check for a squash or rebase merge: `git -C <repo> cherry origin/<default> <branch>` shows no `+` lines. Still unsure: ask me.
4. **Pushed?** `git -C <repo> rev-list --count origin/<branch>..<branch>` is 0 (and `origin/<branch>` exists).
5. Note the commit to record: the merge commit on `origin/<default>` that brought the branch in (`git -C <repo> log origin/<default> --merges --ancestry-path <branch>..origin/<default> --reverse -1 --format=%h`, else the branch tip `git -C <repo> rev-parse --short <branch>`).

Show me a short table: repo, branch, merged / pushed / unpushed commits.

## 3. If any repo is not merged
Ask me with AskUserQuestion, per repo if they differ:
- **Merge to main**: follow the repo's CLAUDE.md gate first (here: `pnpm build` and `pnpm e2e` pass on the exact commit, run in a normal checkout, not the worktree). Then merge into `<default>` the way the repo's `git log` shows (merge commits like `Merge branch '<branch>'`) and push `<default>`. Any failure: stop and tell me.
- **Open a PR**: push the branch, `gh pr create`, PR body ends with the attribution line from the system reminder.
- **Just push the branch**: `git -C <wt> push -u origin <branch>`.
- **Cancel**: stop, change nothing.

Branches are deleted only for repos that end up merged. For PR or push-only repos, keep the local and remote branch; still remove the worktree (the branch keeps every commit).

## 4. Clean up
Do the task file first and the worktree last, because this session may be running inside the worktree.
1. **Task file:** add as its first line `Task finished at <YYYY-MM-DD HH:MM> with commit: <sha>` (`date "+%Y-%m-%d %H:%M"`). Several repos: `with commits: nemroot-fe-next <sha>, showroom-websites <sha>`. Not merged: add `(branch <branch> kept: PR <url> | pushed, not merged)`. Then rename it to `DONE-<original file name>` in the same folder.
2. **Workspace file:** delete `/Users/y.selimdogan/Desktop/NEMROOT/workspaces/<MMDDHHmm>-<name>.code-workspace`. VS Code can't close a window from the command line, so tell me to close the task window by hand.
3. **Worktrees:** `git -C <repo> worktree remove <wt>` (ignored files such as `node_modules` and `.env` go with it). If git refuses, show why and ask before using `--force`. Then `git -C <repo> worktree prune`.
4. **Branches, merged repos only:** `git -C <repo> branch -d <branch>`; if it refuses only because the merge was a squash and step 2.3 confirmed it, ask me before `-D`. Then `git -C <repo> push origin --delete <branch>` if it exists on origin.
5. **Mobile app:** if its working tree is clean, `git -C <app> checkout <default>` and `git -C <app> pull --ff-only`, then delete the branch as in 4 if merged. Never remove the checkout.

## 5. Report
A short message: per repo what was merged, pushed or kept, which commit was recorded, what was deleted (worktree, local branch, remote branch), the new task file path, and anything left for me (close the window, review the PR).
