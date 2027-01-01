# Big renames: keeping them readable in git and on GitHub

A commit that moves hundreds of files and also edits what's inside them can
show on a pull request as hundreds of deletes plus hundreds of adds, even
though git still knows they are renames.

## How git decides a file was renamed

- **Git doesn't record renames.** It infers them when it diffs: a deleted
  path and an added path count as a rename if they are similar enough.
  **Documented** in git-diff(1), under `-M[<n>]` / `--find-renames`.
- **The default threshold is 50% similar.** `-M90%` asks for 90%, and
  `-M100%` counts only exact renames. **Documented** in git-diff(1).
- **Rename detection has a size limit.** `diff.renameLimit` sets how many
  files the exhaustive pass considers. It defaults to 1000 (git-config(1)),
  and `merge.renameLimit` defaults to 7000. **Documented** for git 2.49.

## What happens in a large rename

**Observed** on a 602-file commit (git 2.49) that moved a directory and
renamed an identifier prefix inside most of the files:
- `git show -M --name-status` found **500 renames**. 170 were exact
  (`R100`), and most of the rest were 90–99% similar.
- The pull request on GitHub listed many of them as a delete plus an add.
  This was seen by the person reviewing it. The cause is **inferred**, not
  checked: GitHub either applies its own similarity or size limits, or
  gives up on rename detection for a diff that large. It doesn't publish
  the exact rules.

The history is not lost: `git log --follow FILE` goes through the rename,
and `git log --stat -M`, `git show -M` and `git blame -M` show it locally.

## Doing it so that every tool sees a rename

Split it into **two commits**:
1. a pure move: `git mv` only, with no edits. Every file is then 100%
   similar, so any tool, GitHub included, shows a rename;
2. the content edits (identifier renames and so on), as an ordinary diff.

This is **inferred** from how rename detection works (above), and it's the
usual practice. A commit that moves *and* edits a file makes the tool guess.

## Reviewing a pull request like that

- Look at the move commit on its own:
  `git show -M --stat COMMIT`, or `git show -M100% --name-status COMMIT`
  for just the exact moves.
- Compare a moved file with its old self across the rename:
  `git diff -M OLD_COMMIT NEW_COMMIT -- old/path new/path`.
- Skip generated files. If a check proves they are regenerated from a
  source (a "freshness" check that regenerates them and compares the
  result), review the source and the generator instead.
