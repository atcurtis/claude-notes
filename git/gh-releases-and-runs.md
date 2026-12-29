# gh: releases and workflow runs

- **`gh run view --json conclusion` is empty while a run is in progress**
  (**observed**). Check that `status` is `completed` before reading
  `conclusion`, or a script can take a running job for a finished one.
- **`updatedAt` isn't a sign of progress.** It can stay a few seconds after
  `createdAt` for many minutes while a run is going (**observed**).
- **`--notes-file` and `--generate-notes` work together** in
  `gh release create`: your text comes first and the generated list after it.
  **Observed**, and `--notes` is described that way in the command's help.
