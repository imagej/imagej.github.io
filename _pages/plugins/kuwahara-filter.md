---
title: Kuwahara Filter
name: Kuwahara Filter
project: /software/fiji
categories: [Filtering]
artifact: sc.fiji:Kuwahara_Filter
source-url: https://github.com/fiji/Kuwahara_Filter/blob/main/src/main/java/Kuwahara_Filter.java
website: https://imagej.net/ij/plugins/kuwahara.html
team-founders: '@rasband'
team-maintainers: '@ctrueden'
---

The Kuwahara filter is a noise-reduction filter that preserves edges. It is available at {% include bc path='Process | Filters | Kuwahara Filter' %}.

In the case of a 5x5 sampling window, the mean brightness and the variance of each of the four overlapping 3x3 regions in the corners of the window are calculated, and the value of the center pixel is set to the mean value of the region with the smallest variance.

The filter works on 8-bit, 16-bit and RGB images. Its only parameter is the *Sampling window width*, which must be odd. For RGB images, it filters the intensity by default; check *Filter all 3 channels* to filter each color channel separately (slower).

See also the [Linear Kuwahara](/plugins/linear-kuwahara) plugin, which extends the idea to linear kernels.
