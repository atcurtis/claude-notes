# Using Maven packages from GitHub Packages

**Documented** in GitHub's
[Maven registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-apache-maven-registry)
page unless a point says otherwise.

- **You need a token even for public packages.** **Observed** too: an anonymous
  request for a public repository's `maven-metadata.xml` got a 401.
- **It must be a classic personal access token,** with `read:packages`.
- **One repository entry can cover an owner:**
  `https://maven.pkg.github.com/OWNER/*` reads packages from all of their
  repositories. To publish, name the repository.
- **The `<repository>` id must match a `<server>` id** in `settings.xml`. If
  they differ, no credentials are sent.
- **In GitHub Actions,** `GITHUB_TOKEN` works for packages of the workflow's own
  repository. For another repository's package, that package must first grant
  yours read access; otherwise use a classic token.
- **To see a public package's files without a token,** open its page on
  github.com. The API needs `read:packages` even to list them (**observed**).

If anyone should be able to use a library, Maven Central is easier for them.
