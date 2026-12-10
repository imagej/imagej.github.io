---
title: Minimum/Maximum/Median
name: Minimum/Maximum/Median
artifact: sc.fiji:VIB_
categories: [Filtering, 3D]
source-url: https://github.com/fiji/VIB/tree/main/src/main/java/process3d
team-founders: '@bene51'
team-maintainers: '@bene51'
---

## Purpose

A 3D version of the minimum, maximum and median filter.

## Description

Each voxel is set to the minimum, maximum or median value of its neighborhood.

The neighborhood is defined by a kernel, which has a diameter of 3 voxels.

The filters are available via {% include bc path='Plugins | Process | Minimum (3D)' %},
{% include bc path='Plugins | Process | Maximum (3D)' %} and
{% include bc path='Plugins | Process | Median (3D)' %}.

The image below shows the effect of each of the filters, using the MRI sample image which comes with ImageJ and Fiji.

![Minmaxmedian](/media/plugins/minmaxmedian.png)
