---
name: "Surfaceness"
title: Surfaceness
categories: [Filtering, Feature Extraction]
artifact: sc.fiji:VIB_
source-url: https://github.com/fiji/VIB/blob/main/src/main/java/features/Surfaceness_.java
source-label: Surfaceness_.java
team-founders: ['@mhl', '@StephanPreibisch']
team-maintainers: '@mhl'
---

The **Surfaceness** plugin, available via {% include bc path='Plugins | Analyze | Surfaceness' %},
computes a measure of how much each voxel of a 3D image (stack) belongs to a bright, sheet-like structure.
It only works on stacks, not on single 2D images.

The plugin calculates the eigenvalues of the Hessian matrix at each voxel, after smoothing the image with a
Gaussian of the chosen sigma (by default, the pixel width). Voxels where either of the two eigenvalues of
largest magnitude is positive (i.e. curvature towards higher intensities) are given a value of zero.
The result is displayed as a new image titled "surfaceness of ...".

The options are:

- **Sigma**: the standard deviation of the Gaussian smoothing.
- **Use calibration information**: whether to take the image's spatial calibration into account.

See also the [Tubeness](/plugins/tubeness) filter, which is based on the same approach but detects tube-like structures.
