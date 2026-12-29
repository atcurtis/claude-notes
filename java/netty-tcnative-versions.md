# Choosing a netty-tcnative artifact and version

**Documented** in the `netty-bom` 4.2.22.Final POM unless a point says
otherwise.

- **Use the version your Netty BOM names,** in its `tcnative.version`
  property, not the newest release. For 4.2.22.Final that's 2.0.86.Final,
  although 2.0.87.Final already existed (**observed**).
- **Plain `netty-tcnative` is managed only with a classifier** (such as
  `linux-x86_64` or `osx-aarch_64`). Without one, Maven fails with
  "'dependencies.dependency.version' … is missing" (**observed**). Add a
  classifier or give the version yourself.
- **`netty-tcnative-boringssl-static` is managed without one too.** That jar
  contains the binaries for all of its platforms.
- **There are no FreeBSD binaries of `boringssl-static`.** On
  [Maven Central](https://repo1.maven.org/maven2/io/netty/netty-tcnative-boringssl-static/2.0.86.Final/),
  2.0.86.Final has only Linux, macOS and Windows ones. FreeBSD needs plain
  `netty-tcnative` built for it and the system's OpenSSL (**inferred**).
