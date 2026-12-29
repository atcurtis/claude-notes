# gh pr edit fails with "Projects (classic) is being deprecated"

`gh pr edit` can fail even when the edit has nothing to do with projects:

```
GraphQL: Projects (classic) is being deprecated in favor of the new Projects
experience … (repository.pullRequest.projectCards)
```

- **Cause:** older `gh` versions ask for the pull request's classic project
  cards, which GitHub's API no longer serves. It's
  [cli/cli#11983](https://github.com/cli/cli/issues/11983).
- **Fix:** upgrade. Users in that issue report that 2.82.0 works.
  Distribution packages can be much older: Ubuntu 26.04 has 2.46.0.
- **Workaround without upgrading:** use the REST API. **Observed** to work,
  and **documented** under
  [Update a pull request](https://docs.github.com/en/rest/pulls/pulls).

```
gh api -X PATCH repos/OWNER/REPO/pulls/N -f title='New title' -F body=@body.md
```

`-F` with `@` reads the value from a file; `-f` always sends plain text.
