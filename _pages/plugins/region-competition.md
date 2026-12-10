---
name: Region Competition
title: Region Competition
categories: [Segmentation, Deconvolution]
website: https://sbalzarini-lab.org/MosaicSuiteDoc/regionCompetition.html
source-url: https://github.com/mosaic-group/MosaicSuite
team-maintainers: "@krzysg"
update-site: "MOSAIC ToolSuite"
team-founders: 'MOSAIC Group | https://sbalzarini-lab.org/'
---

**Region Competition** is a 2D and 3D multi-region image segmentation tool. It can segment arbitrary (and not priorly known) numbers of objects in fluorescence microscopy images. The objects can have either constant or varying internal intensity. The segmentation computed by Region Competition can optionally correct for the PSF of the microscope, hence providing deconvolved segmentations as described in Helmuth et al. (2009[^1]) and in Helmuth and Sbalzarini (2009[^2]). Region Competition is part of the [MosaicSuite](/plugins/mosaicsuite), which also offers 3D particle tracking, co-localization analysis, interaction analysis, and much more. The best way to install it is via the MOSAIC ToolSuite update site, as described in the [MosaicSuite documentation](https://sbalzarini-lab.org/MosaicSuiteDoc/install.html). The algorithm is described in Cardinale, Paul, and Sbalzarini (2012[^3]).

Documentation is available in the [MosaicSuite documentation](https://sbalzarini-lab.org/MosaicSuiteDoc/regionCompetition.html).

[^1]: J. A. Helmuth, C. J. Burckhardt, U. F. Greber, and I. F. Sbalzarini. [Shape reconstruction of subcellular structures from live cell fluorescence microscopy images](https://doi.org/10.1016/j.jsb.2009.03.017), Journal of Structural Biology, 167:1–10, 2009

[^2]: J. A. Helmuth and I. F. Sbalzarini. [Deconvolving active contours for fluorescence microscopy images](https://doi.org/10.1007/978-3-642-10331-5_51), In Proc. Intl. Symp. Visual Computing (ISVC), volume 5875 of Lecture Notes in Computer Science, pages 544–553, Las Vegas, USA, November 2009. Springer.

[^3]: J. Cardinale, G. Paul, and I. F. Sbalzarini. [Discrete region competition for unknown numbers of connected regions](https://doi.org/10.1109/TIP.2012.2192129), IEEE Trans. Image Process., 21(8): 3531–3545, 2012
