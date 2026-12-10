---
name: "Squassh"
title: Squassh
categories: [Segmentation, Colocalization, Deconvolution]
website: https://sbalzarini-lab.org/MosaicSuiteDoc/squassh.html
source-url: https://github.com/mosaic-group/MosaicSuite
dev-status: Stable
team-maintainers: "@krzysg"
update-site: "MOSAIC ToolSuite"
team-founders: 'MOSAIC Group | https://sbalzarini-lab.org/'
---

**Squassh** is a tool for 2D and 3D segmentation and quantification of subcellular shapes in fluorescence microscopy images. It provides globally optimal detection and segmentation of objects with constant internal intensity distribution, followed by object-based colocalization analysis. The segmentation computed by Region Competition can optionally correct for the PSF of the microscope, hence providing optimally deconvolved segmentations as described in Helmuth et al. (2009[^1]) and in Helmuth and Sbalzarini (2009[^2]). The tool was specifically developed to analyze image-based high-content screening data as described in the Squassh protocol. It is part of the [MosaicSuite](/plugins/mosaicsuite), which also offers 3D particle tracking, image segmentation, interaction analysis, and much more. The best way to install it is via the MOSAIC ToolSuite update site, as described in the [MosaicSuite documentation](https://sbalzarini-lab.org/MosaicSuiteDoc/install.html). The algorithm is described in Paul, Cardinale, and Sbalzarini (2013[^3]). The Squassh protocol and the use of the plugin are described in Rizk et al. (2014[^4]).

Documentation is available in the [MosaicSuite documentation](https://sbalzarini-lab.org/MosaicSuiteDoc/squassh.html).

## References

[^1]: J. A. Helmuth, C. J. Burckhardt, U. F. Greber, and I. F. Sbalzarini. [Shape reconstruction of subcellular structures from live cell fluorescence microscopy images](https://doi.org/10.1016/j.jsb.2009.03.017), Journal of Structural Biology, 167:1–10, 2009

[^2]: J. A. Helmuth and I. F. Sbalzarini. Deconvolving active contours for fluorescence microscopy images, In Proc. Intl. Symp. Visual Computing (ISVC), volume 5875 of Lecture Notes in Computer Science, pages 544–553, Las Vegas, USA, November 2009. Springer.

[^3]: G. Paul, J. Cardinale, and I. F. Sbalzarini. [Coupling image restoration and segmentation: A generalized linear model/Bregman perspective](https://doi.org/10.1007/s11263-013-0615-2), Int. J. Comput. Vis., 104(1): 69-93, 2013

[^4]: A. Rizk, G. Paul, P. Incardona, M. Bugarski, M. Mansouri, A. Niemann, U. Ziegler, P. Berger, and I. F. Sbalzarini. [Segmentation and quantification of subcellular structures in fluorescence microscopy images using Squassh](https://doi.org/10.1038/nprot.2014.037) Nature Protocols., 9(3): 586-596, 2014
