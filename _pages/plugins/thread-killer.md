---
title: Thread Killer
name: Thread Killer
project: /software/fiji
categories: [Utilities]
artifact: sc.fiji:Thread_Killer
---

{% include warning/stub %}

The **Thread Killer**, available via {% include bc path='Plugins | Utilities | Thread killer' %}, lets you stop a running thread, e.g. a plugin or macro that hangs.

It lists the running threads (excluding a few internal ones of ImageJ and Java), and asks which one to kill. After stopping the selected thread, it unlocks all open images.

{% include notice icon="warning" content="The plugin uses Java's `Thread.stop()` method, which is no longer supported since Java 20. With recent Java versions (such as the Java 21 bundled with current Fiji), the plugin cannot actually stop threads." %}
