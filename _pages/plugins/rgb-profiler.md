---
name: RGB Profiler
title: RGB Profiler
categories: [Color Processing]
release-date: "2004-02-02"
website: https://imagej.net/ij/plugins/rgb-profiler.html
source-url: https://imagej.net/ij/plugins/download/RGB_Profiler.java
source-label: RGB_Profiler.java
team-founders: [Christophe Laummonerie, '@mutterer']
---

## Purpose

From the plugin webpage:

"This Plugin draw the Red, Green and Blue profile plot of an RGB image on the same Plot, for each type of line selection. This profile is refreshed when a new selection is made. Large parts of this code were taken from plugins by {% include person id='rasband' %}."

{% capture rgb-profiler-gallery %}
/media/rgb-profile-example-1.png | Original RGB image and line selection (black)
/media/rgb-profile-example-2.png | Resulting profile
{% endcapture %}
{% include gallery content=rgb-profiler-gallery %}
