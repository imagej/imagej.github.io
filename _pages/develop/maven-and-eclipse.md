---
title: Using Maven with Eclipse
---

To take full advantage of a Maven-based project from within Eclipse, you need Eclipse's Maven integration, [m2e](https://eclipse.dev/m2e/).

For more information about Maven, see the [Maven website](https://maven.apache.org/) and the [Maven](/develop/maven) page on this wiki.

## Install m2e

The *Eclipse IDE for Java Developers* package includes m2e out of the box. If your {% include bc path='File | Import' %} dialog offers a *Maven* section, you have it already.

Otherwise, install it via {% include bc path='Help | Install New Software...'%}, using the update site listed on the [m2e website](https://eclipse.dev/m2e/).

## Configure Eclipse to use a JDK

Eclipse needs a Java Development Kit (JDK), not just a Java runtime, to build and debug Maven projects. First, download and install a JDK, e.g. [OpenJDK 21 from Azul](https://www.azul.com/downloads/?version=java-21-lts&package=jdk).

Take note of where the JDK installation ended up; we will use "C:\\Program Files\\Zulu\\zulu-21" below, though your path is likely to be different.

If Eclipse does not start, or starts with the wrong Java, follow [these instructions](https://wiki.eclipse.org/Eclipse.ini) to specify the JVM in your `eclipse.ini` file using the `-vm` flag.

Then make Eclipse aware of the JDK:

-   Launch Eclipse
-   From the menu choose {% include bc path='Window | Preferences'%}
-   Select {% include bc path='Java | Installed JREs'%}
-   Click Search..., navigate to "C:\\Program Files\\Zulu\\zulu-21" and click OK
-   Check the box next to the JDK that appears and click OK

## Troubleshooting

### On macOS, behind a firewall

I ([Jean-Yves](/people/tinevez) speaking) noticed a very annoying problem. At work, I live behind a firewall, and whatever I did, the version of maven shipped with Eclipse (Indigo or Juno) never managed to reach out the outside world (even tweaking proxy configuration). This resulted in the impossibility to import any maven project.

One solution that worked for me was to configure Eclipse not to use the maven version it shipped. Instead, I used the one shipped with [fink](http://pdb.finkproject.org/pdb/package.php/maven) accessible from the command line, and with a system proxy configured correctly.
