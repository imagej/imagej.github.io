---
title: Logging
section: Extend:Development:Guides
project: /libs/scijava
---

[ImageJ2](/software/imagej2) and its plugins log through the `LogService` of [SciJava Common](/libs/scijava#scijava-common). To learn why, and how to log from your code, see:

{% include link-banner url="https://scijava.org/components/logging/" %}

This page covers what happens to log messages in ImageJ2 and Fiji.

## How does logging work in ImageJ2?

[ImageJ2](/software/imagej2) uses the SciJava logging framework for all core logging. And the vanilla ImageJ2 distribution uses the default `StderrLogService`, which prints warnings and errors to the standard error stream, and everything else to the standard output stream.

That said, there is a problem with using the standard output and/or error streams in a GUI-driven application: such messages are not visible by default. To work around this fact, many GUI-driven applications implement their own UI component for log messages, typically a "Log window" of some sort. This solution is how the original [ImageJ](/software/imagej) addresses the logging problem on the GUI side: plugins are expected to call the static `IJ.log` and `IJ.handleException` methods to emit log messages and report exceptions to the user, respectively.

ImageJ2 runs using the [ImageJ](/software/imagej) legacy user interface by default, meaning it inherits this Log window. But in addition, it also provides a separate Console window which logs all messages to stdout and stderr, so that no potentially valuable console output is hidden from the user. The Console window automatically becomes visible whenever any output to stderr occurs. Output to stderr is shown in red, to differentiate it from output to stdout.

Therefore, as long as logging messages end up on stdout or stderr somehow (which they do by default), all is well, and the user will see them. But if you configure your own logging implementation which suppresses that behavior in favor of, e.g., logging to a file somewhere, then you are on your own!

## How does logging work in Fiji?

The [Fiji](/software/fiji) distribution of ImageJ is a more complicated beast, because it ships many plugins, each of which may do its own thing with respect to logging. Rather than {% include wikipedia title='Herding cats' text='herd cats' %}, Fiji simply ships each plugin's required logging framework so that it can function unimpeded.

However, ultimately, the Fiji distribution needs to ship one, and *only* one, [SLF4J](https://www.slf4j.org/) binding; otherwise, SLF4J-based logging does not function properly. Fiji ships the `logback-classic` binding, meaning that SLF4J-based logging can be [configured in all the usual Logback ways](https://logback.qos.ch/manual/configuration.html). Fiji ships a default Logback configuration in the {% include github org='scijava' repo='scijava-config' label='scijava-config' %} library, which sends `INFO` level events to stdout, and more serious levels (`WARN` and `ERROR`) to stderr. If you want to override the configuration, you will need to delete or modify that JAR file, replacing the `logback.xml` with one of your own design. The reason `logback-classic` was chosen is because the [Bio-Formats](/formats/bio-formats) project explicitly depends on it; rather than work around that, Fiji goes with the flow and converges on the same dependency.

## Setting the log level

Pass the `scijava.log.level` system property when launching Fiji from the command line. Java options go before a `--` separator:

```shell
fiji -Dscijava.log.level=debug --
```

Or set the `DEBUG` environment variable before launching.
