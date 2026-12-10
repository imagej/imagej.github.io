---
title: 3D Mathematical Morphology
categories: [3D, Mathematical Morphology]
---

## 3D Mathematical Morphology

Various algorithms for 3D Mathematical Morphology, as part of the [3D ImageJ Suite](/plugins/3d-imagej-suite).

Updated documentation is available on the 3D ImageJ Suite website, e.g. for [3D Fill Holes](https://mcib3d.frama.io/3d-suite-imagej/plugins/Binary/3D-Fill-Holes/), [3D Distance Map and EVF](https://mcib3d.frama.io/3d-suite-imagej/plugins/Binary/3D-Distance-Map-EVF/) and [3D Close Labels](https://mcib3d.frama.io/3d-suite-imagej/plugins/Binary/3D-Close-Labels/).

## Author

{% include person id='mcib3d' %}

## Description

3D mathematical **operations** (erosion, dilation, ...) are available in [3D Filters](/plugins/3d-imagej-suite/filters) using minimum and maximum filters.

A 3D **Fill Holes** is available, works the same way as in 2D but will not fill holes if it is not closed in the Z dimension.

A 3D **Euclidean Distance Map** (also called *EDT*) is available that takes into account the calibration of the image stack. A 3D normalized distance map (called Eroded Volume Fraction, or **EVF**) is also available.

<img src="/media/plugins/3d-imagej-suite/groom-raw.png" alt="Groom raw" width="200"/><img src="/media/plugins/3d-imagej-suite/groom-bin.png" alt="Groom bin" width="200"/>

Left, raw image of a lymph node ((c) J. Groom, WEHI). Right, binary thresholded image.

<img src="/media/plugins/3d-imagej-suite/groom-edt.png" alt="Groom edt" width="200"/><img src="/media/plugins/3d-imagej-suite/groom-evf.png" alt="Groom evf" width="200"/>

Left, EDT image . Right, EVF image.

In the case of labelled objects (as count masks) a **Binary Close Labels** is available, that permits to perform closing on individual objects, hence avoiding objects to touch during the dilation operation.

<img src="/media/plugins/3d-imagej-suite/ollion-raw.png" alt="Ollion raw" width="200"/><img src="/media/plugins/3d-imagej-suite/ollion-seg.png" alt="Ollion seg" width="200"/><img src="/media/plugins/3d-imagej-suite/ollion-closelabels.png" alt="Ollion closelabels" width="200"/>

Nuclear regions ((c) J. Ollion, MNHN) : raw image, segmented labelled image, close labels image.

## Download

For details go to the [3D ImageJ Suite](/plugins/3d-imagej-suite).

## Citation

When using the *3D Mathematical Morphology* plugins for publication, please refer to :

{% include citation doi='10.1093/bioinformatics/btt276' %}

## License

GPL distribution (see [license](http://www.cecill.info/licences/Licence_CeCILL_V2.1-en.html)). Sources are available freely.

## Changelog

-   30/03/2016 V3.74: bug fixed in EDT
