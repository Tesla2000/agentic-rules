# Worktrees

## Rules

- Create worktrees outside the repository and outside `.claude`, under `/home/dev/worktrees/<repo>/<name>`.
- Create them with `git worktree add /home/dev/worktrees/<repo>/<name> -b <branch>` and enter them with `EnterWorktree` using `path`.
- Never use the default `.claude/worktrees` location.
- Run every git command from inside the worktree, never from the shared checkout.
- Remove the worktree with `git worktree remove` once its branch is merged.
