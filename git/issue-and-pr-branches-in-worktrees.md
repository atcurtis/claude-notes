# Issue and PR branches in worktrees, with gh

Working in a separate worktree leaves the main checkout alone, for example when
another session has uncommitted work there. **Observed** with git 2.53 unless a
point says otherwise.

## Starting

```
gh issue develop N --base main --name my-branch
git fetch origin my-branch
git worktree add ../my-branch -b my-branch --track origin/my-branch
```

- **Without `--checkout`, `gh issue develop` only creates the branch on
  GitHub,** linked to the issue. Your checkout doesn't change.
- **Starting from `origin/main` makes the new branch track `main`.**
  `git worktree add -b new PATH origin/main` does this. With `push.default` set
  to `upstream`, a plain `git push` then goes **straight to `main`**. The
  default, `simple`, refuses to push. Add `--no-track` to avoid it, or run
  `git branch --unset-upstream` later.
- **A worktree inside the repository shows up as untracked.** Add its directory
  to `.git/info/exclude` to hide it without changing `.gitignore`.

## Merging

`gh pr merge N --delete-branch`, run in the worktree that has the PR's branch,
also changes things locally. **Documented** in gh 2.46.0's `merge.go`:

1. It merges on GitHub.
2. It checks out the base branch in that worktree, and pulls it.
3. It deletes the local branch with `git branch -D`, so commits you never
   pushed are lost without a warning.
4. It deletes the branch on GitHub.

- **If the base branch is checked out in another worktree, step 2 fails:** git
  says it's "already used by worktree at …". The PR **is** merged by then, but
  neither branch is deleted. The git error is observed; what gh does next is
  from its source.
- **So in a worktree, it's simpler to leave out `--delete-branch`,** then
  remove the worktree and delete the branches yourself.

## Finishing

- **`git worktree remove` doesn't need `--force` for ignored files,** such as
  build output. It deletes them too.
- **Leave the directory first.** Removing the one your shell is in works, but
  later commands fail with `getcwd` errors.
