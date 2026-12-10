---
name: "Shape Index Map"
title: Shape Index Map
categories: [Analysis, Feature Extraction]
artifact: sc.fiji:Fiji_Plugins
source-url: https://github.com/fiji/Fiji_Plugins/blob/main/src/main/java/fiji/geom/Shape_Index_Map.java
source-label: Shape_Index_Map.java
team-founders: '@dscho'
team-maintainers: '@dscho'
---

## Explanation

The **Shape Index Map** plugin ({% include bc path='Analyze | Shape Index Map' %}) computes the shape index of an image.

The shape index describes the surface topology of the image interpreted as a [height field](/plugins/3d-surface-plot):

| shape index | 1   | 0.75 | 0.5   | 0.25         | 0      | -0.25      | -0.5 | -0.75  | -1  |
|-------------|-----|------|-------|--------------|--------|------------|------|--------|-----|
| meaning     | cap | dome | ridge | saddle ridge | saddle | saddle rut | rut  | trough | cup |

The shape index is calculated from the principal curvatures of the Hessian, which is very susceptible to noise. Therefore the plugin asks you to specify a radius for Gaussian blurring as a preprocessing step.

## Example

![Shape index orig](/media/plugins/shape-index-orig.jpg)

With radius 2, this results in the following shape index map (bright spots correspond to caps, dark to cups):

![Shape index map](/media/plugins/shape-index-map.jpg)
