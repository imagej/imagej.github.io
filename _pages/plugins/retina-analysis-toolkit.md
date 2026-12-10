---
name: RETINA Analysis Toolkit
title: RETINA Analysis Toolkit
doi: 10.1167/iovs.15-17599
categories: [Analysis]
release-date: "2016-07-21"
team-founders:
- "@DanielMaidana"
- "Demetrios G. Vavvas"
team-maintainers: "@DanielMaidana"
website: "https://www.youtube.com/channel/UCqGMCPY9ViyAPWhYciRNuKQ"
source-url: https://github.com/DanielMaidana/TUNEL_Cell_Counter
---

**RETINA Analysis Toolkit** is a free macro toolkit designed and developed for Fiji (ImageJ). The purpose of the RETINA Analysis Toolkit is to perform fast quantitation of digital RGB images from retina cryosections, acquired by fluorescent microscopes. The current components of this toolkit are: TUNEL Cell Counter and RETINA Cell Heatmap.

----

# TUNEL Cell Counter


TUNEL Cell Counter is a customizable tool that processes digital images from retinal cryosections. It segments retinal outer nuclear (ONL) and inner nuclear layers (INL) and quantitates fluorescent-labelled cells in these layers. {% include thumbnail src='/media/plugins/retina-cell-counter-montage.png' title='**TUNEL Cell Counter**: Input a fluorescent-labeled retinal image for ONL & INL layer segmentation and cell quantitation.'%}

## Required Components

The following are required to execute this tool:

1.  **TUNEL Cell Counter**: Macro should be installed in Fiji (ImageJ). [Download it here](https://github.com/DanielMaidana/TUNEL_Cell_Counter/archive/master.zip).
2.  **Digital Image**: Files should be in TIFF format.
3.  **Microscope Spatial Scale**: Pixels/microns.
4.  **Minimum Cell Size & Maximum Cell Area (µm²)**: These values should be determined upfront, according to your image dataset. These measurements can be performed in Fiji with the freehand selection tool, after setting the spatial scale factor.

## How to Use: 2 Minute Tutorial

{% include video platform='youtube' id='NyCXqNA-NTc'%}

## Processing Settings

{% include thumbnail src='/media/plugins/retina-cell-counter-dialog.png' title='**Settings Dialog**: Input the spatial scale obtained from the image metadata or microscope.'%} After importing a TIFF image and executing the counter, the following settings should be selected:

1.  **Microscope Magnification**: Displays the working 20x objective magnification.
2.  **Image Native Resolution**: Displays the imported image resolution.
3.  **Native Spatial Scale**: Input the current image scale in pixels/microns.
4.  **Image Rescaling Options**: If the image is larger than 1300 pixels width, it will be rescaled to speed up the processing. The rescaled image will be saved as a copy.
5.  **Minimum and Maximum Cell Area**: Input the previously measured and selected cutoff values.
6.  **Cell Roundness**: If "All" is selected, all thresholded cells will be counted (Circularity 0-1). If "Mostly rounded" is selected, mostly circular cells will be counted (Circularity 0.5-1.0). If "Mostly not rounded" is selected, mostly not circular cells will be counted (Circularity 0.0-0.5).
7.  **Retina Area Selection**: Choose between automated ONL & INL segmentation or manual freehand selection.
8.  **Threshold Sensitivity**: Choose between a standard and high sensitivity threshold, in case you need to detect cells with low intensity values.
9.  **Channels**: Choose the cells of interest in either the green, red, or combined channels.
10. **Help**: Links directly to this site.

{% capture retina-settings %}
/media/plugins/retina-cell-counter-roundness.png | **Cell Roundness**: Select the desired morphology for cells.
/media/plugins/retina-cell-counter-area.png | **Retina Area Selection**: Choose between automated or manual segmentation.
/media/plugins/retina-cell-counter-threshold.png | **Threshold Sensitivity**: Select the threshold protocol for cell counting.
{% endcapture %}
{% include gallery content=retina-settings %}

## Results

A processed image is generated and saved in a new directory. Results are saved as an Excel (.xls) file.

## Limitations

1.  Acquisition: The macro was designed for images acquired with a 20x/0.8 air objective. We considered this magnification the most suitable to assess a reasonably large area without missing out cell morphology details.
2.  Staining quality: Images need to have an intense cell staining and low background noise.
3.  Image Focus: Uneven image focus will render incomplete layer segmentation.
4.  Indistinguishable Retinal Layers: The macro cannot distinguish between the ONL and INL if you can't either!
5.  Uncentered Image: For best results, acquire images centered in frame.
6.  Significant Shadowing: Shadowing will render incomplete layer segmentation.


To have an idea of suitable images for this macro, we recommend to review the image dataset used for validation:

-   [TUNEL Cell Counter Repository](https://osf.io/9rveh/)

## FAQs

1.  Q: Can I modify the source code?
    -   A: *Yes, you can modify the code to develop new macros or plugins. Please acknowledge previous work that helped or inspired you, and share your contribution with the scientific community!*  
2.  Q: I used this tool for my research. How should I acknowledge it?
    -   A: *Please cite the publication listed under [References](#references).*  
3.  Q: I cannot get accurate segmentation or counting. Any advice?
    -   A: *Check your acquisition and post-processing parameters for the channel of interest. First, reduce background as much as possible to remove any fragments. Next, adjust saturation until cells are easily identifiable. Apply the same settings to the entire dataset if comparison is intended.*  

## Future Developments

Yes, we know there is a lot to improve!  
**In case you have any comments, suggestions, or any difficulties with your images, just send us a message!**

## References

{% include citation %}

------------------------------------------------------------------------

# Macro Setup Instructions

## How to Download and Install ImageJ Macros

{% include video platform='youtube' id='CvhPjZ62cik'%}
