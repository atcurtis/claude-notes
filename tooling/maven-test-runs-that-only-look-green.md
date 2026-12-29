# Maven runs that look like a pass but aren't

All **observed** with Maven 3.9.12 and small test projects, unless a point says
otherwise.

## Tests that never ran

- **JUnit 5 tests with an old surefire.** Versions 2.17 and 2.21.0 ran 0 tests
  and reported `BUILD SUCCESS`, although the only test always fails. 2.22.2 and
  3.5.4 ran it. Check your `maven-surefire-plugin` version; an old parent POM
  can pin it.
- **JUnit 4 tests without the right category.** With surefire's `<groups>` set
  to a category, tests without that `@Category` are left out silently: not
  counted, not even as skipped. New tests are easily missed this way.

So look at the number of tests, not just the result.

## Code that was never compiled

- **Changing the Java release without `clean`.** After a normal build,
  `mvn compile -Dmaven.compiler.release=17` said "Nothing to compile" and
  succeeded, on code that uses a Java 21 method. With `clean` it failed, as it
  should. Always use `clean` to test another release.
- **Maven prints each compile error twice,** so remove duplicates before you
  count them.

## Output that hides the result

- **`mvn -q test | grep 'Tests run'`** prints nothing when the code doesn't
  compile, which can be read as "no failures". The exit status is `grep`'s, not
  Maven's. Write the output to a file and check Maven's own status, or use
  `set -o pipefail` in bash.

## A slow publish step that isn't stuck

- **`mvn package` and then `mvn deploy` runs the tests twice,** because each
  command runs every earlier phase. If the first step tested the same commit,
  `-DskipTests` on the second should avoid it (**inferred**, not tried).
