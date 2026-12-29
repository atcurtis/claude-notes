# GitHub Actions: release triggers and confusing failures

## Use `published`, not `created`, to publish on release

- **A workflow on `release: types: [created]` never runs for a release that
  was saved as a draft first.** GitHub doesn't trigger workflows for `created`,
  `edited` or `deleted` on drafts. **Documented** in
  [Events that trigger workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows).
- **`published` covers both cases:** a draft that is published, and a release
  made directly. **Documented** in the
  [webhook reference](https://docs.github.com/en/webhooks/webhook-events-and-payloads).
  **Observed:** publishing a draft started the workflow within seconds.
- **A draft has no tag yet.** It was created on publishing, at the target
  branch's head at that time, so it included a fix merged after the draft was
  written (**observed**).
- **A release made by a workflow with `GITHUB_TOKEN` doesn't start another
  workflow.** That's the general rule for events caused by that token.
  **Documented** in
  [Triggering a workflow](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow).

## Failures that are hard to read

- **Runs that fail after 0 seconds** with "This run likely failed because of a
  workflow file issue" mean invalid YAML. They can be listed under the file's
  path instead of the workflow's name, and appear for branches the workflow
  isn't meant to run on (**observed**), presumably because GitHub can't read
  the branch filter either (**inferred**).
- **"Resource not accessible by integration" (403)** means the token lacks a
  permission. `advanced-security/maven-dependency-submission-action` needs
  `contents: write`. **Observed**, and **documented** in its README.
- **Naming one permission turns off all the others.** In a `permissions` block,
  every scope you don't list becomes `none`. **Documented** in the
  [workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax).
