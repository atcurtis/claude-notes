# Filling placeholders in HTML safely with Commons Text

How to use `StringSubstitutor` for `${name}` and `${name:-default}` in a
template, when the values come from configuration or users. **Observed** with
Commons Text 1.14.0.

```java
Function<String, String> lookup = name -> {
    String value = config.get(name);
    return value == null ? null : StringEscapeUtils.escapeXml10(value);
};
String html = new StringSubstitutor(
        StringLookupFactory.INSTANCE.functionStringLookup(lookup))
    .setDisableSubstitutionInValues(true)
    .replace(template);
```

- **Escape inside the lookup.** Then values are escaped, but the template and
  its `:-default` texts aren't. Returning null selects the default.
- **Turn off substitution in values.** By default, a value that contains
  `${other}` is expanded again, so whoever controls one value can read the
  others. Escaping doesn't prevent this, because it leaves `${…}` alone.
- **Don't use `StringSubstitutor.createInterpolator()` on untrusted text.** It
  adds lookups for environment variables, files and more. Before 1.10.0 they
  included scripts and URLs, which allowed remote code execution
  (CVE-2022-42889, "Text4Shell"). **Documented** on the
  [Commons Text security page](https://commons.apache.org/proper/commons-text/security.html).
- **A function lookup has none of those.** `${env:HOME}` and
  `${script:javascript:1+1}` were left in the text as they were.
