---
title: KymographBuilder › Yet Another Kymograph Fiji plugin
name: KymographBuilder
project: /software/fiji
categories: [Kymograph]
artifact: sc.fiji:KymographBuilder
source-url: https://github.com/fiji/KymographBuilder
source-label: on GitHub
team-founders: '@hadim'
team-maintainers: '@ctrueden'
---

## Presentation

*KymographBuilder is Yet Another Kymograph Fiji plugin.*

Features:

-   Build kymograph from a straight or segmented line (a polyline).
-   Build kymograph for images with multiple channels.
-   Take into account the width of the line using maximum projection along its thickness.
-   Built from scratch using the ImageJ2 ecosystem.
-   Fast and easy to use.

How to use:

-   Draw a line: it can be a polyline and you can also set the thickness that will be taken into account by the plugin.
-   Launch KymographBuilder: {% include bc path='Plugins|Kymograph|KymographBuilder'%}
-   You're done.

{% include img src="/media/plugins/kymograph-construction.png" alt="Kymograph construction" width="600" %}

## Scripting

You can script the plugin. Here is an example:

{% include code org='fiji' repo='KymographBuilder' branch='main' path='src/main/resources/script_templates/Examples/MultiKymographBuilder.py' %}

## Related links

-   [Multi Kymograph](/plugins/multi-kymograph): The first kymograph bundled with Fiji, with support for multiple Line ROIs
-   [Source code on GitHub](https://github.com/fiji/KymographBuilder)

## Authors

KymographBuilder has been created by {% include person id='hadim' %}.

This work started in 2016 at the [Gary Brouhard laboratory](https://brouhardlab.mcgill.ca/) at McGill University.
