---
title: Maximum Entropy Threshold
name: Maximum Entropy Threshold
categories: [Segmentation]
website: "https://imagej.net/ij/plugins/entropy.html"
source-url: https://imagej.net/ij/plugins/download/Entropy_Threshold.java
source-label: Entropy_Threshold.java
release-url: https://imagej.net/ij/plugins/download/Entropy_Threshold.class
release-version: Entropy_Threshold.class
release-date: "2004-02-13"
team-founders: 'Jerek Sacha'
---

## Purpose

This plugin threshold an image using the Maximum Entropy algorithm, which is similar to [Otsu Thresholding](/plugins/auto-threshold#otsu) technique. Here, rather than maximizing the inter-class variance (equivalently, minimizing the within-class variance), the inter-class *entropy* is maximized.

## Documentation

The plugin requires a 8-bit image to process. It outputs directly the thresholded image, replacing the original one.

It processes stacks correctly, by operating on the whole stack histogram to determine the threshold. A new, thresholded stack replace the original one.

## See also

The [Auto Threshold](/plugins/auto-threshold#maxentropy) plugin, as well as
ImageJ's built-in {% include bc path='Image | Adjust | Threshold...' %}
command, also offer a MaxEntropy method.
