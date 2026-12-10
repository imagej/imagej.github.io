---
title: Calculator Plus
name: Calculator Plus
project: /software/fiji
artifact: sc.fiji:Calculator_Plus
categories: [Filtering]
team-founders: ['@rasband', '@landinig']
---

The **Calculator Plus** plugin, available in Fiji via
{% include bc path='Process | Calculator Plus' %},
adds, subtracts, multiplies or divides two images or stacks.

Unlike the built-in {% include bc path='Process | Image Calculator...' %}
command, it allows results to be scaled to prevent clipping when working with
8-bit and 16-bit images. Also, it works with calibrated images, and the images
do not have to be of the same type. If the first image is a stack and the
second is a single image, the second image is applied to the entire stack.
RGB images are processed plane by plane, which is useful e.g. for correcting
uneven background illumination in brightfield microscopy
(`image / brightfield * 255`).

See the [Calculator Plus page](https://imagej.net/ij/plugins/calculator-plus.html)
on the ImageJ 1.x website for further documentation.
