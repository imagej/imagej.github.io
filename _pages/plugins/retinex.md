---
name: Retinex
title: Retinex
project: /software/fiji
categories: [Tutorials]
artifact: sc.fiji:Fiji_Plugins
source-url: https://github.com/fiji/Fiji_Plugins/blob/-/src/main/java/Retinex_.java
release-date: "2010-08-02"
team-founders: 'Francisco Jiménez Hernández'
team-maintainers: 'Francisco Jiménez Hernández'
---

## Retinex

Retinex filtering is based on Land's theory of image perception, proposed to explain the perceived colour constancy of objects under varying illumination conditions. Several approaches exist to implement the retinex principles, among these the multiscale retinex with colour restoration algorithm (MSRCR) combines colour constancy with local contrast enhancement so images are rendered similarly to how human vision is believed to operate.

## Usage

The plugin is available via {% include bc path='Image | Color | Retinex' %}. Its options are:

**Level**
: specifies distribution of the Gaussian blurring kernel sizes for Scale division values > 2:

  - **Uniform**: tends to treat all image intensities similarly,
  - **Low**: enhances dark regions of the image,
  - **High**: enhances the bright regions of the image.

**Scale**
: specifies the depth of the retinex effect.

**Scale division**
: specifies the number of iterations of the multiscale filter. Values larger than 2 exploit the "multiscale" nature of the algorithm.

**Dynamic**
: adjusts the colour of the result. Large values produce less saturated images.

## Example

Original: ![Photo1](/media/plugins/photo1.jpg)

After Retinex (default parameters): ![Photo1 retinex](/media/plugins/photo1-retinex.jpg)

## Homepage

Please find the original page for the Retinex plugin [here](https://blog.bham.ac.uk/intellimic/g-landini-software/).
