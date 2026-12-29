# Comparing old and new versions of a class with CLASSPATH_PREFIX

To run a server with the old version of one class, without building the whole
project again, compile the old source into a separate directory and start the
launcher made by the Appassembler Maven plugin like this:

```
CLASSPATH_PREFIX=/tmp/old-classes target/appassembler/bin/myapp
```

- **How it works:** the generated Unix script puts `$CLASSPATH_PREFIX` in front
  of its own classpath, so classes there hide the ones in the jars.
  **Documented** in the plugin's `unixBinTemplate` (the `daemon` one was
  checked). **Observed:** a server started this way showed the old behaviour,
  and one without the prefix showed the new.
- **When it's a fair comparison:** only if the old source compiles against the
  rest of the new code, and nothing else that matters has changed.
- **Inner classes count.** Copy every `Name$*.class` file as well, or old and
  new will be mixed (**inferred**).
