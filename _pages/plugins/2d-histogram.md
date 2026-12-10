---
title: 2D Histogram
name: 2D Histogram
artifact: sc.fiji:VIB_
categories: [Analysis, Colocalization]
team-founders: '@mhl'
team-maintainers: '@mhl'
---

The **2D Histogram** plugin, available via
{% include bc path='Plugins | Analyze | 2D Histogram' %},
plots a two-dimensional histogram of the corresponding pixel values of two
open images (or stacks) of the same dimensions. Each image may be 8-bit,
16-bit or 32-bit; time series and multi-channel composite images are not
supported.

After choosing the two images (*A* and *B*), you can choose which values to
plot for each pair of bins:

- the probability *p*,
- the log probability ln(*p*), or
- the self-information −log<sub>2</sub>(*p*).

A second dialog lets you adjust the value range and the number of bins
(256 by default) for each image. The resulting histogram is displayed with
the *Fire* lookup table and labeled axes.
