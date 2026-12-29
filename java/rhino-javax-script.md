# Running Mozilla Rhino through javax.script

Traps when using `rhino-engine` as a `ScriptEngine`. **Observed** with 1.8.1
and 1.9.2 on Java 25 unless a point says otherwise.

## In the script

- **There are no browser objects:** no `console`, no `localStorage`. `Proxy`
  is there.
- **Java strings stay Java objects.** If a host method returns `"abc"`, then
  `typeof` gives `object`, `=== 'abc'` is false and `== 'abc'` is true. Use
  `String(x)` first.
- **`print('a', 'b')` prints `ab`,** with no separator.
- **`Object.keys()` on a Proxy returns whatever `ownKeys` returns,** even with
  no `getOwnPropertyDescriptor` trap. The JavaScript standard leaves out keys
  without an enumerable descriptor, so the same script can behave differently
  elsewhere. Return only data keys from `ownKeys`.

## In the host

- **`print()` always writes to the first writer the engine was used with.**
  The engine sets it up during its first `eval()` and keeps it. A
  `ScriptContext` with another writer makes no difference later: 400 of 400
  runs with their own writers captured nothing useful. **Documented** in
  `RhinoScriptEngine` and `Builtins`.
- **The top-level scope is shared by all evals on an engine** (same source),
  so scripts that run at the same time, or one after another, can affect each
  other through the built-in objects.
- **The simple fix for both is a new engine for each run:**
  `engine.getFactory().getScriptEngine()`. With a trivial eval it took about
  1 ms here.
- **Set the file name on the engine.** `ScriptEngine.FILENAME` in the context
  passed to `eval()` is ignored, and errors say `eval`. After
  `engine.put(ScriptEngine.FILENAME, "x.js")` they say `x.js`.
- **`eval()` counts lines from 0,** so an error on the second line is reported
  as line 1. Compiled scripts count from 1. **Documented** in
  `RhinoScriptEngine`; the `eval()` case was also observed.
