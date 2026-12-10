---
title: Multi Otsu Threshold
name: Multi Otsu Threshold
categories: [Segmentation]
website: "https://imagej.net/ij/plugins/multi-otsu-threshold.html"
source-url: https://imagej.net/ij/plugins/download/Multi_OtsuThreshold.java
source-label: Multi_OtsuThreshold.java
release-date: "2006-04-14"
team-founders: 'Yasunari Tosa'
---

## Purpose

This plugin segments the image in classes by thresholding. It uses the same algorithm found in [Otsu Thresholding](/plugins/auto-threshold#otsu) method, but was adapted to output more than 2 classes out of the process.

## Documentation

This plugin implements an algorithm described in the following paper:

{% include citation doi='10.6688/JISE.2001.17.5.1' %}

A thresholding algorithm will typically classify pixels in two classes (or two set of objects): the one that have their intensity lower than a certain threshold (generally, the background), and the other (the interesting features). This plugin is based on the [Otsu Thresholding](/plugins/auto-threshold#otsu) technique, adapted to generate *multiple* thresholds and *multiple* classes from one single image.

For example, by setting the desired number of classes to 3 (the algorithm then needs to find 2 thresholds), one can get background pixels, bright pixels and intermediate pixels. This might be of interest for images where there is such a pixel populations. In the example depicted below, based on the blob image, one could get the background, the blobs center and the blob edges out of it.

{% capture gallerycontent %}
/media/blobs.png | Original image: blobs on a dark background
/media/blobs-multiotsu-1.png | First class: the dark pixels as background
/media/blobs-multiotsu-2.png | Second class: the intermediate pixels delineate the edges
/media/blobs-multiotsu-3.png | Third class: the bright pixels form the blobs centers
{% endcapture %}
{% include gallery content=gallerycontent %}

The plugin is distributed as Java source code from its [ImageJ 1.x plugin page](https://imagej.net/ij/plugins/multi-otsu-threshold.html); it can be compiled and installed using {% include bc path='Plugins | Compile and Run...' %}.
