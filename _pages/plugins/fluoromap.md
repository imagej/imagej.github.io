---
title: FluoroMAP
description: A Fiji platform that takes fluorescence microscopy images from raw files to per-cell measurements, statistics and plots.
categories: [Analysis, Segmentation, Colocalization, Particle Analysis]
doi: 10.5281/zenodo.25755005

name: FluoroMAP
affiliation: ['University of Rochester']
source-url: https://github.com/jirvin-PhD/FluoroMAP
license-url: /licensing/gpl
license-label: GPLv3 or later
update-site: FluoroMAP
team-founders: 'Joseph Irvin | https://orcid.org/0009-0005-5943-8167'
---

FluoroMAP (Fluorescence Microscopy Analysis Platform) analyzes fluorescence microscopy experiments in [Fiji](/software/fiji). It takes a folder of raw images to per-cell measurements, statistics and plots, all from one menu.

# How it works

1. **Prepare the images.** Describe your channels, and FluoroMAP reads your microscope files through [Bio-Formats](/formats/bio-formats). It can also align channels, correct uneven illumination and correct drift.
2. **Find the cells.** Outline them by threshold, with [Cellpose](https://www.cellpose.org/), or by hand.
3. **Measure.** Choose from intensity, colocalization, nuclei, mitochondria, puncta, object tracking and more. Most measurements work on single images, z stacks and time series.
4. **Analyze.** Two apps open in your web browser to combine results, run statistics and make plots.

FluoroMAP saves the settings of every run beside its results, and can repeat a finished analysis on a new experiment.

# Installation

1. In Fiji, choose {% include bc path="Help | Update..." %}.
2. Click **Manage update sites**, tick **FluoroMAP**, and close the list.
3. Click **Apply changes**, then restart Fiji.
4. Choose {% include bc path="Plugins | FluoroMAP" %} to open the main menu.

FluoroMAP needs a Fiji that runs Java 21, and was developed and tested on Windows 11. Cellpose is optional, and FluoroMAP downloads it the first time you use it.

To learn the program, try it on the [example image sets](https://doi.org/10.5281/zenodo.25758828).

# Citation

If you use FluoroMAP in your research, please cite:

> Irvin JM, Johnson GVW. FluoroMAP: a scalable, generalist platform for quantitative fluorescence microscopy image analysis. Software: <https://doi.org/10.5281/zenodo.25755005>

# See also

- [SHOC image alignment](/plugins/shoc), FluoroMAP's channel alignment and drift correction as a plugin of its own
