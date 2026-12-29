# Moving from bootstrap-vue 2.23 to bootstrap-vue-next 1.4.2

Differences that are easy to miss, found while moving an application in
December 2026. **Observed** in use, and where marked † also checked in the
1.4.2 package. The project's online migration guide gave a 404 at the time. The
library changes quickly, so check your own version.

## Setup

- **`createBootstrap()` doesn't register the components.**† Import or register
  the ones you use.
- **Under `@vue/compat`,** see
  [vue-compat-breaks-vue3-libraries.md](vue-compat-breaks-vue3-libraries.md)
  first.

## Tables

| bootstrap-vue | bootstrap-vue-next |
|---|---|
| `items` as a function | the `provider` prop† |
| `busy.sync` | `v-model:busy`† |
| `filter-included-fields` | `filterable`† |
| `#row-details` slot | `#row-expansion`† |
| `toggleDetails` | `toggleExpansion`† |
| `_showDetails` on the item | `v-model:expanded-items`† |

- **With `primary-key` set, `row-selected` gives the key, not the item.**
  `expanded-items` holds keys too, so it survives a refresh of the items.
- **`row-clicked` gives one object:** `{ item, index, event }`.

## Other components

- **`BFormSelect` has no `change` event,** only `update:modelValue`.†
- **A lazy tab stays mounted once it has been shown,** unless you also set
  `unmount-lazy`.
- **`msgBoxConfirm` is gone.** Use `useModal().create({…}).show()`. It resolves
  to an event: compare `event.trigger` with `'ok'`, then call `destroy()`. It
  needs `<BApp>` around the application.†
- **Bootstrap 5 itself changed the styling:** form groups have no bottom
  margin, and `.form-text` is no longer a block.
