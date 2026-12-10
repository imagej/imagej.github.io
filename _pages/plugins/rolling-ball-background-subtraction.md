---
name: "Rolling Ball Background Subtraction"
title: Rolling Ball Background Subtraction
categories: [Filtering]
website: "https://imagej.net/ij/plugins/rolling-ball.html"
source-url: https://imagej.net/ij/plugins/download/Rolling_Ball_Background.java
source-label: Rolling_Ball_Background.java
release-date: "2007-11-22"
team-founders: [Michael Castle, Janice Keller]
---

## Documentation

This plugin tries to correct for uneven illuminated background by using a "rolling ball" algorithm.

A local background value is determined for every pixel by averaging over a very large ball around the pixel. This value is hereafter subtracted from the original image, hopefully removing large spatial variations of the background intensities. The radius should be set to at least the size of the largest object that is not part of the background.

This plugin implements the algorithm that ImageJ's built-in {% include bc path='Process | Subtract Background...'%} command used in versions up to 1.39e (ImageJ uses a different algorithm since 1.39f), but adds a useful *Preview* capability and does not support 32-bit images. Also, to display the background subtracted in a separate (new) window, hold the ALT key when pressing "OK" (Preview must be off).

The rolling-ball algorithm was inspired by Stanley Sternberg's article, "Biomedical Image Processing", IEEE Computer, January 1983.

To install the plugin, download [Rolling_Ball_Background.java](https://imagej.net/ij/plugins/download/Rolling_Ball_Background.java) to the `plugins` folder, compile and run it using {% include bc path='Plugins | Compile and Run...'%}, then restart ImageJ.
