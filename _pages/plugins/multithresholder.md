---
title: MultiThresholder
name: MultiThresholder
categories: [Segmentation]
release-url: https://imagej.net/ij/plugins/download/jars/Multi_Thresholder.jar
release-version: Multi_Thresholder.jar
release-date: "2007-01-25"
source-label: Included in the .jar file
website: "https://imagej.net/ij/plugins/multi-thresholder.html"
team-founders: 'Kevin (Gali) Baler'
---

{%- capture removed-from-fiji -%}
This plugin was removed, as the [Auto Threshold](/plugins/auto-threshold)
plugin from {% include person id='landinig' %} does a better job.
{%- endcapture removed-from-fiji -%}
{% include notice icon="info" content=removed-from-fiji %}

## Purpose

This plugin allows the user to apply four different automatic thresholding
algorithms. The four algorithms are ImageJ's built in IsoData algorithm,
[Maximum Entropy Threshold](/plugins/maximum-entropy-threshold),
[Otsu Thresholding](https://imagej.net/ij/plugins/otsu-thresholding.html), and
[Mixture Modeling](/plugins/mixture-modeling-thresholding). More information
about thresholding and the algorithms employed here can be found in the
[Auto Threshold](/plugins/auto-threshold) documentation.

## Usage

This plugin is quite convenient, for it groups different techniques in one. It
has nevertheless a major drawback when used on stacks. When operating on a
stack, it computes the threshold on the *single* image currently displayed, and
will apply this threshold value to *all* of the other images, which might not
be relevant.
