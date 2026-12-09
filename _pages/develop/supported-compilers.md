---
title: Supported Compilers
---

Components of the Fiji project are compiled with a current OpenJDK release
(Fiji's own continuous integration builds use OpenJDK 21). The Java version
that each component targets is set by the `scijava.jvm.version` property of
its [parent POM](/develop/architecture#bill-of-materials); by default,
components built with `pom-scijava` target Java 11 bytecode.
