---
name: "SME Projection"
title: SME Projection
categories: [Analysis, Visualization]
doi: 10.1038/ncomms15554
source-url: https://github.com/biocompibens/SME
---

Smooth manifold extraction (SME) is a remarkable alternative to the traditional [Maximum Intensity Projection](https://imagej.net/ij/docs/guide/146-28.html#sub:Z-Project...) (MIP). You can read more about it in the [SME manuscript](https://www.nature.com/articles/ncomms15554). Code and binaries are available {% include github org='biocompibens' repo='SME' %}.

## Installation and usage

According to the project's README, download `SME_stacking.zip` from the GitHub repository, unzip it, and place `SME_stacking.jar` in the `plugins` folder of your Fiji or ImageJ installation. Then open an image stack and run {% include bc path='Plugins | SME Stacking' %}. You can choose the reference channel from which the manifold is computed and the imaging modality of the microscope, and optionally add several layers below and above the manifold. Depending on the size of the image, the process can take between 1 and 15 minutes.

## Publication

{% include citation doi='10.1038/ncomms15554' %}
