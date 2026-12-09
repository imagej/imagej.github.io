---
title: Compute Curvatures
name: Compute Curvatures
artifact: sc.fiji:VIB_
categories: [Analysis]
team-founders: ['@StephanPreibisch', '@mhl']
---

The **Compute Curvatures** plugin, available via
{% include bc path='Plugins | Analyze | Compute Curvatures' %},
computes the principal curvatures of a 2D or 3D image. It calculates the
eigenvalues of the Hessian matrix at each pixel, optionally after smoothing
the image with a Gaussian convolution of a chosen sigma, and displays each
eigenvalue as a separate image.

The options include:

- Which eigenvalues to show (smallest to largest).
- Whether to compute a Gaussian convolution first, and with which sigma.
- Whether to use the image's spatial calibration.
- Whether to order the eigenvalues by absolute value, and whether to normalize them.

See also the [Tubeness](/plugins/tubeness) filter, which is also based on the eigenvalues of the Hessian matrix.
