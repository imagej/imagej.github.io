---
title: SciJava
section: Explore:Libraries
icon: /media/icons/scijava.svg
logo: /media/logos/scijava.png
project-blurb: the core SciJava software libraries
artifact: org.scijava:scijava-common
forum-tag: scijava
ref: Rueden, C., Schindelin, J., Hiner, M. &amp; Eliceiri, K. (2021). SciJava Common [Software]. https://scijava.org/.
---

SciJava is a collaboration of projects providing software for scientific
computing—an effort to cooperate and reuse code when feasible.

It is also a collection of foundational software libraries, upon which
[ImageJ2](/software/imagej2) and [Fiji](/software/fiji) are built. Many parts
of the ImageJ ecosystem, including core ImageJ2 libraries, are built according
to SciJava development practices.

SciJava is documented on its own website:

{% include link-banner url="https://scijava.org/" %}

Good places to start:

-   [What SciJava is](https://scijava.org/), and who builds on it.
-   [Components](https://scijava.org/components/): the SciJava libraries, tools, and build infrastructure.
-   [Software stack](https://scijava.org/components/stack/): how ImageJ, Fiji, and other projects build on SciJava.
-   [The SciJava pledge](https://scijava.org/about/#the-scijava-pledge) to work together and reuse code.

# SciJava Common

SciJava Common is a plugin framework and application container, used by
[ImageJ2](/software/imagej2), [SCIFIO](/libs/scifio), and many other projects.
See [SciJava Common](https://scijava.org/components/scijava-common/) on
scijava.org for its plugin framework, application context, services, modules
and menus.

## Services

ImageJ2 encapsulates its program state in a SciJava application context, as a
collection of *services*. Whereas [ImageJ](/software/imagej) is a
{% include wikipedia title='Singleton pattern' text='singleton'%}, this allows
multiple simultaneous contexts in the same JVM. An instance of the
{% include javadoc package='net/imagej' class='ImageJ' label='net.imagej.ImageJ' %}
class, the "application gateway," is nothing more than a collection of these
services.

SciJava Common provides the [core services](https://scijava.org/components/scijava-common/#application-context).
Some of the services which ImageJ2 adds:

-   **{% include javadoc package='net/imagej' class='DatasetService' %}** - Tools for creating and managing image data.
-   **{% include javadoc package='net/imagej/display' class='ImageDisplayService' %}** - Similar to {% include javadoc package='org/scijava/display' class='DisplayService' %}, but specifically for {% include javadoc package='net/imagej/display' class='ImageDisplay' %}s.
-   **{% include javadoc package='net/imagej/display' class='OverlayService' %}** - Tools for creating and managing image overlays and regions of interest (ROIs).

SCIFIO adds, in particular:

-   **{% include javadoc project='SCIFIO' package='io/scif/services' class='FormatService' %}** - Service for managing available image formats.

## Further reading

-   [SciJava Common presentation](https://scijava.org/scijava-common/scijava-common.html)
-   {% include github org='imagej' repo='tutorials' label='ImageJ tutorials' %}
-   {% include github org='scijava' repo='scijava-common' label='SciJava Common source code' %}
