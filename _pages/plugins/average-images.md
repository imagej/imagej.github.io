---
title: Average Images
name: Average Images
artifact: sc.fiji:VIB_
source-url: https://github.com/fiji/VIB/blob/main/src/main/java/vib/Average_Images.java
source-label: Average_Images.java
categories: [Uncategorized]
team-founders: '@mhl'
team-maintainers: '@mhl'
---

The **Average Images** plugin, available via
{% include bc path='Plugins | Stacks | Average Images' %},
creates an averaged image, in that each point in the result image is the mean
of the values at that point in all the source images. You can drag files into
the file list in order to add them.

All source images must be 8-bit and have the same dimensions. Optionally, the
maximum of the result can be rescaled to 255.
