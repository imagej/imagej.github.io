---
title: Cross Sectional Analyzer
name: Cross Sectional Analyzer
source-url: https://github.com/mattrothman/cross-sectional-analysis
release-url: /media/plugins/cross-sectional-analysis.zip
release-version: cross-sectional-analysis.zip
release-date: "2020-05-14"
team-developers: [Thalia Barr-Malec, Nalin Richardson, Matthew Rothman]
categories: [Segmentation, Analysis]
---

This plugin takes in an image of muscle fibers, outlines and numbers all of the
fibers, and outputs a table of each fiber's area as well as an RGB Color image
of the numbered fiber outlines on a black background.

{% include img src="/media/fibers.png" width="300" caption="Input image" %}
{% include img src="/media/plugins/fiberoutlines.png" width="300" caption="Output image" %}

## Installation

1. Download
   [Cross-sectional-analysis.zip](/media/plugins/cross-sectional-analysis.zip), unzip
   it and locate `Cross_Sectional_Analyzer.jar`.

2. Open the package contents of ImageJ, and navigate to `ImageJ/plugins/Filters`.

3. Put `Cross_Sectional_Analyzer.jar` inside the `ImageJ/plugins/Filters` folder, and restart ImageJ.

4. Once ImageJ opens, open an image to analyze, and calibrate the image. To run
   the plugin, use
   {% include bc path="Plugins|Filters|Cross Sectional Analyzer" %}.
