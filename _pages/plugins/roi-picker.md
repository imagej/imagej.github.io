---
name: "ROI Picker"
title: ROI Picker
categories: [Image Annotation]
artifact: sc.fiji:Stitching_
source-url: https://github.com/fiji/Stitching/blob/main/src/main/java/tools/RoiPicker.java
source-label: RoiPicker.java
team-founders: '@hinerm'
team-maintainers: '@hinerm'
---

## Purpose

{% include thumbnail src='/media/plugins/roi-picker.png' title='The ROI Picker tool selected.'%}

This tool allows clicking to select existing ROIs. Clicking within the bounds of a ROI will select it in the ROI Manager. If multiple ROIs overlap over the clicked area, the union of the ROIs will be selected. Repeated clicks with the tool will then cycle through all individual ROIs in the union.

The tool is part of the [Image Stitching](/plugins/image-stitching) plugin, which enables and selects it when stitched tiles are added as ROIs.
