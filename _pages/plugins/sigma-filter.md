---
name: "Sigma Filter"
title: Sigma Filter
categories: [Filtering]
doi: 10.1016/0734-189X(83)90047-6
website: "https://imagej.net/ij/plugins/sigma-filter.html"
source-url: https://imagej.net/ij/plugins/download/Sigma_Filter_Plus.java
source-label: Sigma_Filter_Plus.java
release-url: https://imagej.net/ij/plugins/download/Sigma_Filter_Plus.class
release-version: Sigma_Filter_Plus.class
release-date: "2007-10-25"
team-founders: [Michael Schmid, Tony Collins]
---

## Purpose

This plugin implements a spatial filter similar to the mean filter. Its particularity is that it tries to preserve edges and to discard outliers by selecting what pixels to include in the mean.

## Documentation

This filter is based on the algorithm described in the following paper:

{% include citation doi='10.1016/0734-189X(83)90047-6' %}

From the website:

"The filter smooths an image by taking an average over the neighboring pixels, but only includes those pixels that have a value not deviating from the current pixel by more than a given range. The range is defined by the standard deviation of the pixel values within the neighborhood ("Use Pixels Within ... Sigmas").

If the number of pixels in this range is too low (less than "Minimum Pixel Fraction"), averaging over all neighboring pixels is performed. With the "Outlier Aware" option, averaging over all neighboring pixels excludes the center pixel. Thus, outliers having a value very different from the surrounding are not included in the average and, thus, completely eliminated."

To install the plugin, copy `Sigma_Filter_Plus.class` to the `plugins` folder and restart ImageJ.
