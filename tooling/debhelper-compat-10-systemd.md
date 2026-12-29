# Packaging systemd units at debhelper compat 10

- **The helpers are `dh_systemd_enable` and `dh_systemd_start`.** `dh` adds
  them by itself at compat 10. From compat 11, `dh_installsystemd` replaces
  both. **Documented** in debhelper-compat-upgrade-checklist(7) and in
  debhelper's `SequencerUtil.pm`.
- **So an `override_dh_installsystemd` target isn't used at compat 10.**
  **Observed.** Override the two older helpers instead.
- **The reverse is caught:** from compat 13, `dh` stops with an error if
  `debian/rules` overrides an obsolete helper such as `dh_systemd_enable`.
  **Documented** in the same checklist.
- **`dh_prep` empties the package build directories,** so files put there
  earlier in the build disappear. **Observed**, and **documented** in
  dh_prep(1). Add them in or after the install step.

## Socket-activated templates

With `foo.socket` and `foo@.service` (`Accept=yes`), each connection gets its
own `foo@….service` instance. The generated prerm script stops only the units
it was given, so stopping the socket on removal should leave running instances
alive (**inferred**, not tested). Stop them explicitly in `prerm`:

```
systemctl stop 'foo@*.service'
```
