---
name: "Show Color Surfaces"
title: Show Color Surfaces
categories: [Visualization, 3D]
artifact: sc.fiji:3D_Viewer
source-url: https://github.com/fiji/3D_Viewer/blob/main/src/main/java/isosurface/Show_Colour_Surfaces.java
source-label: Show_Colour_Surfaces.java
dev-status: Stable
team-founders: '@mhl'
team-maintainers: '@mhl'
---

This plugin allows you to add surfaces generated from *label field stacks* to a new or existing 3D viewer.

A *label field* is an 8-bit image stack where the numbers attached to each pixels refer to a specific class rather than an intensity. Usually, label fields are visualized using a lookup table so that different classes are shown as different colors.

The *Show Color Surfaces* command calculates surfaces embedded into the [3D Viewer](/plugins/3d-viewer) from label fields:

![Show color surfaces reduced](/media/plugins/show-color-surfaces-reduced.png)

## Menu path

{% include bc path='Plugins | Process | Show Color Surfaces'%}


