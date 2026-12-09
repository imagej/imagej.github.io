---
title: Kotlin
---

You can develop ImageJ plugins in [Kotlin](https://kotlinlang.org/). The main
requirement is that the SciJava annotation processor runs over your Kotlin
code, so that ImageJ can discover your `@Plugin`-annotated commands and add
them to its menus. In Kotlin, annotation processing is done by `kapt`.

## Maven

If your project inherits from [pom-scijava](/develop/architecture#bill-of-materials), Kotlin
support (including `kapt`) is enabled automatically when your project has a
`src/main/kotlin` directory: no extra configuration is needed.

See the
{% include github org='imagej' repo='example-imagej2-command-kotlin' label='example-imagej2-command-kotlin' %}
project for a complete example.

## Gradle

If [Gradle](/develop/gradle) is your build system of choice, enable the
`kapt` plugin and declare ImageJ as an annotation processor dependency, e.g.
in `build.gradle.kts`:

```kotlin
plugins {
    kotlin("jvm") version embeddedKotlinVersion
    kotlin("kapt") version embeddedKotlinVersion
}

dependencies {
    kapt("net.imagej:imagej:<version>")
    implementation("net.imagej:imagej:<version>")
}
```

The
{% include github org='imagej' repo='example-imagej2-command-kotlin' path='build.gradle.kts' label='build.gradle.kts' %}
file of the example project shows a complete build.
