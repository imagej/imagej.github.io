---
name: "Find Maxima Detector for TrackMate"
title: Find maxima (TrackMate module)
categories: [Tracking, Particle Analysis]
source-url: https://github.com/thorstenwagner/ij-trackmate-findmaxima
release-url: https://github.com/thorstenwagner/ij-trackmate-findmaxima/releases/latest
release-version: "1.0.1"
release-date: "2016-07-31"
team-founders: ["@thorstenwagner", "@tinevez"]
team-maintainers: "@thorstenwagner"
---

## Purpose

This plugin implements the find maxima detection algorithm for [TrackMate](/plugins/trackmate). It tries to reproduce the approach of the {% include bc path="Process | Find Maxima..." %} command. The results are almost the same. Subpixel accuracy is activated by default.

## Installation

Download the `TrackMate_FindMaxima` jar file from the [latest release](https://github.com/thorstenwagner/ij-trackmate-findmaxima/releases/latest) and copy it into your Fiji `plugins` folder. If you start TrackMate it is detected automatically and you can choose it as detector.

## Parameters

<img src="/media/plugins/trackmate/findmaxima-gui.png" width="400" alt="Find Maxima detector parameters"/>

**Estimated blob diameter:** To achieve subpixel accuracy this region is used for refining the positions.

**Tolerance:** As for the {% include bc path="Process | Find Maxima..." %} command: "Maxima are ignored if they do not stand out from the surroundings by more than this value. In other words, a threshold is set at the maximum value minus noise tolerance and the contiguous area around the maximum above the threshold is analyzed. For accepting a maximum, this area must not contain any point with a value higher than the maximum. Only one maximum within this area is accepted."

## Example

The example shows a typical image of scattering nanoparticles. The detection was done with an **estimated blob diameter** of 10 and **tolerance** of 10:

![Findmax result](/media/plugins/trackmate/findmax-result.png)
