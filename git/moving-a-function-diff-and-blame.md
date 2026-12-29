# Splitting a function: how the diff and blame will read

When part of a function moves into a new one, the order of the two functions
decides how readable the diff is.

- **Put the new function where its lines already were.** If the moved lines
  come first in the old function, put the new function above it; if they come
  last, put it below. The lines then stay in order and show as unchanged.
- **How much it matters:** **observed** with git 2.53, moving the first 15
  lines of a 40-line function into a helper:

  | Helper placed | Added | Removed |
  |---|---|---|
  | above the rest | 6 | 1 |
  | below the rest | 22 | 15 |

- **When the order does change, one side has to show as moved.** Git keeps the
  larger matching block in place and shows the other as removed in one spot
  and added in another. The `myers`, `patience` and `histogram` algorithms all
  gave the same counts here.
- **`git diff --anchored=TEXT` forces another pairing,** but only in your own
  diff. **Documented** in git-diff(1). There's no way to choose how GitHub
  pairs the lines on a pull request (**inferred**).

## Blame

Plain `git blame` credits moved lines to the commit that moved them.
`git blame -M` credits lines moved within a file to their original commits.
**Documented** in git-blame(1). **Observed** in the "below" case: the moving
commit got 22 lines with plain blame, and 6 with `-M`.

## Fixing up the commit without an editor

```
git commit --fixup=SHA
GIT_SEQUENCE_EDITOR=true git rebase -i --autosquash BASE
```

`true` accepts the generated list as it is. **Documented** in git-rebase(1)
and git-var(1).
