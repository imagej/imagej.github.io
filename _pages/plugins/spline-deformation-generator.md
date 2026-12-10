---
title: Spline Deformation Generator
name: Spline Deformation Generator
project: /software/fiji
categories: [Transform]
artifact: sc.fiji:SplineDeformationGenerator_
---

{% include thumbnail src='/media/plugins/spline-deformations-examples.gif' title='SplineDeformationGenerator available image deformations'%}

**SplineDeformationGenerator** is an image processing interface for image deformations developed as an ImageJ plugin. It can perform 5 different types of image deformations:

-   Elastic deformations (represented as well by cubic B-splines).
-   Fisheye deformations.
-   Perspective deformations.
-   Barrel/pincushion deformations.
-   "Smile" deformations, typical from 2D gels images.

## Documentation

-   Main site's [user manual](https://web.archive.org/web/20120707155050/http://biocomp.cnb.csic.es/%7Eiarganda/SplineDeformationGenerator/index.html) (archived copy; the original site is no longer online)
-   [API documentation](https://javadoc.scijava.org/Fiji/SplineDeformationGenerator/package-summary.html)

## References

\[1\] I. Arganda-Carreras, C. O. S. Sorzano, R. Marabini, J.-M. Carazo, C. Ortiz-de Solorzano, and J. Kybic, ["Consistent and Elastic Registration of Histological Sections using Vector-Spline Regularization,"](https://cmp.felk.cvut.cz/ftp/articles/kybic/Arganda-CVAMIA2006.pdf) Lecture Notes in Computer Science, Springer Berlin / Heidelberg, volume 4241/2006, CVAMIA: Computer Vision Approaches to Medical Image Analysis, pages 85-95, 2006.

\[2\] Carlos O. S. Sorzano, P. Thévenaz, M. Unser, ["Elastic Registration of Biological Images Using Vector-Spline Regularization ,"](https://bigwww.epfl.ch/publications/sorzano0501.html) IEEE Transactions on Biomedical Engineering, vol. 52, no. 4, pp. 652-663, April 2005.

\[3\] P. Thévenaz, T. Blu, M. Unser, ["Interpolation Revisited,"](https://bigwww.epfl.ch/publications/thevenaz0002.html) IEEE Transactions on Medical Imaging, vol. 19, no. 7, pp. 739-758, July 2000.

\[4\] M. Unser, ["Splines: A Perfect Fit for Signal and Image Processing,"](https://bigwww.epfl.ch/publications/unser9902.html) IEEE Signal Processing Magazine, vol. 16, no. 6, pp. 22-38, November 1999.

## License

This program is **free software**; you can redistribute it and/or modify it under the terms of the **GNU General Public License** as published by the Free Software Foundation ([https://www.gnu.org/licenses/gpl.txt](https://www.gnu.org/licenses/gpl.txt)).
