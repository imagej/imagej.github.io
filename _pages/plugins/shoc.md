---
title: SHOC image alignment
description: A Fiji plugin that aligns the channels of fluorescence microscopy images and corrects drift in time series.
categories: [Registration, Channel alignment]
doi: 10.5281/zenodo.25756899

name: SHOC image alignment
affiliation: ['University of Rochester']
source-url: https://doi.org/10.5281/zenodo.25756899
source-label: on Zenodo
license-url: /licensing/gpl
license-label: GPLv3 or later
update-site: SHOC image alignment
team-founders: 'Joseph Irvin | https://orcid.org/0009-0005-5943-8167'
---

SHOC (Structural High-pass Offset Correction) is a [Fiji](/software/fiji) plugin that aligns the channels of fluorescence microscopy images to one reference channel, and corrects drift in time series. It works on single images, z stacks, time series and z stacks over time, one file or a whole folder at once.

By default, SHOC moves channels by whole pixels and never resamples them, so every value in the aligned image is one the camera recorded. It can also align to a fraction of a pixel, for display and tracking rather than intensity measurements.

# What it corrects

- **Offsets that change from image to image**, as when a turret swaps filter cubes between channels. SHOC measures these on each image.
- **Offsets that are the same in every image**, as through one multiband cube. SHOC measures these once on a reference sample, such as beads, and applies them to your images.
- **Drift in a time series.** SHOC aligns every frame to the first.

Each channel gets one x, y shift for the whole field. SHOC does not correct rotation, scaling, or shifts along z.

# Installation

1. In Fiji, choose {% include bc path="Help | Update..." %}.
2. Click **Manage update sites**, tick **SHOC image alignment**, and close the list.
3. Click **Apply changes**, then restart Fiji.

[FluoroMAP](/plugins/fluoromap) has SHOC's alignment built in, so FluoroMAP users do not need to install it separately.

# Usage

1. Close any open images, then choose {% include bc path="Plugins | SHOC image alignment" %}.
2. Choose a single image or a folder of images, and the corrections to make.
3. Say what each channel is and which one is the reference.
4. Check the measured shifts on the plot, then click **Apply offsets**.

The aligned copies are saved in a new folder beside the originals, with a record of every shift and setting. The full user guide is installed with the plugin, as `README.txt` in `plugins/SHOC image alignment/`.

# Citation

If you use SHOC in your research, please cite both papers:

> Irvin JM, Johnson GVW. SHOC: unified correction of deterministic, stochastic, and time-dependent misalignment in fluorescence microscopy. Software: <https://doi.org/10.5281/zenodo.25756899>

> Irvin JM, Johnson GVW. FluoroMAP: a scalable, generalist platform for quantitative fluorescence microscopy image analysis. Software: <https://doi.org/10.5281/zenodo.25755005>
