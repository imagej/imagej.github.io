---
name: "Temporal Median"
title: Temporal Median
categories: [Tracking, Filtering]
source-url: https://github.com/graemeball/IJ_Temporal
team-founders: Graeme Ball
---

**Temporal Median** can be used to find moving foreground features, which can be a powerful way to suppress false background detections in subsequent tracking steps.

According to the project's README:

-   You set the time window, and the number of standard deviations above background for foreground.
-   The time window should be more than 2× larger than the time taken for a feature to traverse a pixel (the total window is 2× half-width + 1).
-   Moving foreground is identified by intensity increase relative to the background average (i.e. median) for a pixel over the given time window.
-   The result is a "soft" segmentation, yielding a foreground probability related to the excess intensity (in standard deviations) over the background level.
-   A crude Anscombe transform is applied to the data to stabilize the variance.

The plugin was written by Graeme Ball at Micron Oxford in 2013, together with a **Trails** plugin which averages slices over a time window. The `Temporal_plugins.jar` file was formerly downloadable from the Micron Oxford website, but that link is no longer available; the source code is {% include github org='graemeball' repo='IJ_Temporal' label='on GitHub' %}.
