---
title: Maven
section: Extend:Development:Tools
---

{% include img src='icons/maven' align='right' width=150 caption='**Apache Maven** is a build automation tool.' %}

[ImageJ](/software/imagej), [ImageJ2](/software/imagej2), [Fiji](/software/fiji), and other [SciJava](/libs/scijava)-based projects are built with [Maven](https://maven.apache.org/). To learn why, how a project is laid out, and how to find and add dependencies, see:

{% include link-banner url="https://scijava.org/build/maven/" %}

This page covers what is specific to developing ImageJ and Fiji plugins.

## Starting a plugin project

Copy an example rather than writing a POM from scratch:

-   {% include github org='imagej' repo='example-imagej2-command' label='example-imagej2-command' %}, for an ImageJ2 command.
-   {% include github org='imagej' repo='example-legacy-plugin' label='example-legacy-plugin' %}, for an original ImageJ plugin.
-   The [ImageJ tutorials](https://github.com/imagej/tutorials), for many more.

See [Building a POM](/develop/building-a-pom) for what to change in it.

## Installing your plugin into Fiji

Projects that extend `pom-scijava` can copy the plugin and its dependencies into a Fiji installation as part of the build:

```shell
mvn -Dscijava.app.directory=/path/to/Fiji
```

To make every build do so, create a file `$HOME/.m2/settings.xml` with these contents, adjusting the path to match your Fiji:

```xml
<settings>
  <profiles>
    <profile>
      <id>fiji</id>
      <activation>
        <file>
          <exists>${user.home}/Desktop/Fiji</exists>
        </file>
      </activation>
      <properties>
        <scijava.app.directory>${user.home}/Desktop/Fiji</scijava.app.directory>
      </properties>
    </profile>
  </profiles>
</settings>
```

If the build prints `Property 'scijava.app.directory' unset; skipping populate-app`, no installation was configured, so nothing was copied. This is harmless.

## Depending on an ImageJ plugin

If a dependency you need is itself an ImageJ plugin, consider [contributing it to Fiji](/contribute/fiji): plugins distributed with Fiji are [available as Maven artifacts](/contribute/fiji#maven-artifacts).

## Frequently asked questions

### Which dependencies does my project actually need?

Once your project compiles, ask Maven:

```shell
mvn dependency:analyze
```

It lists dependencies you declared but do not use, and dependencies you use but did not declare. Starting with too many and paring down is easier than building up from nothing.

### Where are the versions of my dependencies?

They are managed by the [SciJava Bill of Materials](https://scijava.org/build/parent-poms/), part of the `pom-scijava` parent, so your POM can leave them out.

### What version should my plugin have?

Use a `SNAPSHOT` version such as `1.0.0-SNAPSHOT` while developing, and a release version such as `1.0.0` when distributing, so that no two different JAR files share a version. See [Versioning](https://scijava.org/build/versioning/) and [Reproducible builds](https://scijava.org/build/reproducible-builds/).

### How can my plugin report its own version?

`pom-scijava` records the version and source revision in the JAR file. Read it with `VersionUtils` from SciJava Common, for example for an About dialog:

```java
String version = org.scijava.util.VersionUtils.getVersion(MyPlugin.class);
```

### How do I run a single test?

```shell
mvn -Dtest='TestCircle#mytest' test
```

### My dependency is not available via Maven. What now?

See [Libraries outside the public repositories](https://scijava.org/build/maven/#libraries-outside-the-public-repositories).

### How do I use an unreleased change from another project?

See [Snapshot couplings during development](https://scijava.org/build/reproducible-builds/#snapshot-couplings-during-development).
