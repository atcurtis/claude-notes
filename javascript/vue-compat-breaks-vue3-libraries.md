# The Vue 3 migration build and component libraries

`@vue/compat` can break libraries of both kinds: those written for Vue 3 and
those written for Vue 2. **Observed** with `@vue/compat` 3.5.47 unless a point
says otherwise.

## Vue 3 libraries break in Vue 2 mode

The default `MODE: 2` applies to every component, including those inside a
library written for Vue 3.

- **Listeners, `class` and `style` go missing from `$attrs`**
  (`INSTANCE_LISTENERS`, `INSTANCE_ATTRS_CLASS_STYLE`). Libraries that pass
  `$attrs` on lose them. In bootstrap-vue-next, table rows couldn't be
  selected, because the inner row component got no `onClick`.
- **`ATTR_FALSE_VALUE` and `COMPONENT_V_MODEL` apply too:** attributes bound
  to `false` are removed, and `v-model` uses `value` and `input`.
- **Opting out the library's components one by one wasn't enough,** because
  some inner ones aren't exported.

**The fix is to turn it round:** make Vue 3 behaviour the default, and opt in
only your own components that haven't been migrated.

```js
import { configureCompat } from 'vue'
configureCompat({ MODE: 3 })

export default { compatConfig: { MODE: 2 }, /* an old component */ }
```

A Vue 2 component from elsewhere can be wrapped:
`{ ...Comp, compatConfig: { MODE: 2 } }`. Both settings are **documented** in
the [migration build guide](https://v3-migration.vuejs.org/migration-build).

## Vue 2 libraries

- **npm may refuse to install them** (`ERESOLVE`), because of their Vue 2 peer
  dependency. bootstrap-vue 2.23 does this through `portal-vue`. An override
  fixed it, after also removing the old `vue` and `vuex` entries from
  `package-lock.json`:

  ```json
  "overrides": { "portal-vue": { "vue": "$vue" } }
  ```

- **Code that uses what `Vue.component()` returns can break.** One such
  component rendered nothing, with an error about `_vnode`. In Vue 3 the call
  returns the app, not a component constructor (**inferred** as the cause, from
  reading the code).
- **The deprecation warnings appear only in development builds.** Use the dev
  server, not a production build, to collect them.
