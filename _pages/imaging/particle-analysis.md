---
title: Particle Analysis
section: Learn:Scientific Imaging
nav-links: true
---

## Automatic Particle counting

Automatic particle counting can be done if the image does not have too many individual particles touching. Manual particle counting can be done using the [Multi-point Tool](https://imagej.net/ij/docs/guide/146-19.html#sec:Multi-point-Tool).

[Segmentation](/imaging/segmentation), or the ability to distinguish an object from its background, can be a difficult issue to deal with. Once this has been done, however, the object can then be analyzed.

{% include img src="/media/imaging/raw-threshold-watershed-analyzeparticles2.jpg" caption="**RAW Threshold Watershed \"AnalyzeParticles\"**" %}

### Setting a threshold

#### Manual thresholding

Automatic particle analysis requires a "binary", black and white, image. A threshold range is set to tell the objects of interest apart from the background. All pixels in the image whose values lie under the threshold are converted to black and all pixels with values above the threshold are converted to white, or vice-versa.

{% include img src="/media/imaging/black-white-threshold.png" %} 

There are several ways to set thresholds. Monochrome images are most simply thresholded via the menu command {% include bc path='Image | Adjust | Threshold'%}. The threshold can be set using the slider bars. The pixels within the threshold range are displayed in red. When you are satisfied with the threshold settings, you can then hit *Apply*. This will permanently apply the threshold settings and convert the image to binary. You have different options for setting a manual threshold. The drop-down menu set to *Default* allows you to choose between *Default* and 15 other threshold techniques. The drop-down menu set to *Red* allows you to choose between a red on white color scheme, a black on white color scheme, or an over and under color scheme. The *Dark Background* box will flip the foreground color with the background color. You can also choose to check the Stack histogram box to produce a histogram for an entire stack.

{% include img src='/media/imaging/color-thresholding-manual-threshold2.png' %} 

For color images, setting the threshold is done with the command sequence {% include bc path='Image | Adjust | Color Threshold...'%}. The *Thresholding method* option allows you to choose a thresholding techniqe other than the default. The *Threshold color* option allows you to choose between Red, White, Black, or B&W as the thresholding color. The *Color space* option allows you to choose between HSB, RGB, Lab, and YUV. The background of the thresholded image can be made light or dark. The image can be converted to a binary image via the menu command {% include bc path='Image | Type | 8-bit'%}.

#### Automatic thresholding

There are many algorithms you can use to calculate the threshold without introducing user-bias. An evaluation of over 40 of these can be found in this paper:

{% include citation doi='10.1117/1.1631315' %}

Fiji offers many methods for automatic calculation of an image threshold, both in {% include bc path='Image | Adjust | Threshold'%} and in the [Auto Threshold](/plugins/auto-threshold) plugin ({% include bc path='Image | Adjust | Auto Threshold'%}). These include Otsu's thresholding, maximum entropy threshold, and mixture modelling thresholding. See the [Auto Threshold](/plugins/auto-threshold) page for a complete list of the methods.

![Automatic thresholding 5.1.1.2](/media/imaging/automatic-thresholding-5.1.1.2.jpg)

### Watershed separation

Overlapping objects in a binary image can be separated using the menu command {% include bc path='Process | Binary | Watershed'%}.

First convert the image to binary by thresholding. The black pixels are then replaced with grey pixels of an intensity proportional to their distance from a white pixel. Black pixels closer to the edge are lighter than black pixels that are more central. This is the Euclidian distance map (EDM) of the black area. From this the centers of the objects are calculated. These are the ultimate eroded points (UEPs) of each black area meaning they are equidistant from each edge. These points are then dilated until they touch another black pixel. This meeting point is where a watershed line is drawn.

### Analyze Particles

To analyze the particles in a segmented image, use the menu command {% include bc path='Analyze | Analyze particles...'%}. This will provide you with information about each particle in the image.

{% include img src='/media/imaging/analyze-particles-screenshot.png' %}

Set the minimum size and maximum pixel area size to exclude anything that is not an object of interest in the image. Roundness values between 0.0 and 1.0 can also be selected to help exclude unwanted objects. Select the *Show: Outlines* option to display an image of the detected objects. The *Show* drop-down menu also allows the user to show Nothing, Bare Outlines, Ellipses, Masks, Count Masks, Overlay Outlines, and Overlay Masks. The user can choose whether to *Display results*, *Clear Results*, *Summarize*, *Add to Manager*, *Exclude on edges*, *Include holes*, *Record starts*, and/or *In situ Show*.

The particle analysis can be automated via plugins or macros once the correct threshold value and particle size range has been determined for your objects of interest.

### Nucleus Counter

The [Nucleus Counter](/plugins/nucleus-counter) plugin (part of the [MBF ImageJ](/software/mbf-imagej) bundle; not included in Fiji) automates many of the steps discussed above.

![Nucleus counter 1](/media/imaging/nucleus-counter-1.jpg)

1.  Enter the size range to be counted
2.  Select the automatic thresholding method. This can be either *Current*, *Otsu*, *Maximum Entropy*, *Mixture Modelling* or *k-means* clustering. *Current* uses the threshold that has been set manually, see above.
3.  Perform a background correction.
4.  Use a *Smooth* filter.
5.  Perform a watershed separation.
6.  Add the particles to the ROI manager.
7.  Say yes to a summary.

Other options can easily be added on request.

The count, area, and average size are returned as a text window and the outlined particles are overlaid on a duplicate of the original image.

![Nucleus counter 2](/media/imaging/nucleus-counter-2.jpg)

## Manual Counting

You can use the built-in [Multi-point Tool](https://imagej.net/ij/docs/guide/146-19.html#sec:Multi-point-Tool) to manually count particles.

## Particle tracking

**[Particle Tracker](/plugins/particle-tracker)** is a 2D feature point-tracking plugin for the automated detection and analysis of particle trajectories as recorded by video imaging in cell biology. The algorithm is described in Sbalzarini and Koumoutsakos (2005)[^1]. It is available from the MOSAIC ToolSuite [update site](/update-sites).

**TrackMate** Use the menu command {% include bc path='Plugins | Tracking | TrackMate'%}. This plugin allows you to perform single particle tracking of spot-like structures. For more in-depth information, see the [TrackMate tutorial and explanation](/plugins/trackmate).

**[Manual Tracking](/plugins/manual-tracking)** Use the menu command {% include bc path='Plugins | Tracking | Manual Tracking'%}. This tool allows you to keep track of the movement of a cell.

## References

[^1]: I. F. Sbalzarini and P. Koumoutsakos. [Feature point tracking and trajectory analysis for video imaging in cell biology](https://doi.org/10.1016/j.jsb.2005.06.002), J. Struct. Biol., 151(2):182-195, 2005.
