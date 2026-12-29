# Two things that can break going from Vite 7 to 8

**Observed** in one application's upgrade in December 2026.

- **A build that passes can still crash when the page loads,** with
  `(0, x.default) is not a function`. Vite 8 changed what a default import from
  a CommonJS package means. It broke `vuex-shared-mutations`, which was
  imported with both a default and named imports.
  - `legacy: { inconsistentCjsInterop: true }` brings the old behaviour back.
    The option is deprecated. **Documented** in the
    [migration guide](https://vite.dev/guide/migration).
  - Load the built pages after upgrading. A green build doesn't show this.
- **Old CSS hacks can fail the build.** Lightning CSS is now the default CSS
  minifier (**documented** in the same guide), and it rejects invalid CSS such
  as the old Internet Explorer `*display`, often in someone else's stylesheet.
  - `css: { lightningcss: { errorRecovery: true } }` skips such rules.
  - `build: { cssMinify: 'esbuild' }` goes back to the old minifier
    (**documented**, not tried).
- **The error you see may not be the real one.** A favicon plugin's
  `NO_FILES_FOUND` hid the CSS error, because the plugin ran after the failure
  and complained that nothing had been built. Turn such plugins off for one
  build to see the first error.
