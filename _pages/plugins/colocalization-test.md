---
title: Colocalization Test
name: Colocalization Test
artifact: sc.fiji:Colocalisation_Analysis
source-url: https://github.com/fiji/Colocalisation_Analysis/blob/main/src/main/java/sc/fiji/coloc/Colocalisation_Test.java
source-label: Colocalisation_Test.java
categories: [Colocalization, Color Processing]
website: /imaging/colocalization-analysis#colocalization-test
dev-status: Obsolete
team-founders: Tony Collins
team-maintainers: "@chalkie666"
---

{% include warning/deprecated
  old="the Colocalization Test plugin"
  new="[Coloc 2](/plugins/coloc-2)" %}


## Purpose

Performs one of a set of three statistical tests, comparing the Pearson's correlation coefficient of 2 colour channels in the real image data against a white noise image, or the same image data with one of the colour channels spatially shifted, repeated a number of times.

This plugin, found under {% include bc path='Analyze | Colocalization | Colocalization Test' %}, was adapted from the [MBF ImageJ](/software/mbf-imagej) collection.

## Documentation

See the great documentation for this plugin at [Colocalization Analysis](/imaging/colocalization-analysis#colocalization-test).

This tells you if the colocalization that you measure with other plugins, such as [Colocalization Threshold](/plugins/colocalization-threshold) is better than random chance. For a busy image with lots of signal in both channels and very little area with no signal, there will be lots of random overlap, and this is easy to confuse with real colocalization with some biological meaning. It gives a P value (not a p-value) where 1 means all the randomised images had worse correlation than the real images, as you would expect for a real colocalised signal. A P value less than 0.95 is lower than the usual 95% statistical confidence limit.

The methods implemented are White Noise Image Approximation of Costes' image randomisation (most robust, use 100 iterations), van Steensel and Fay (image shift methods). These differ in how the randomised images are generated from the real image or from white noise. None of them implement the Costes image randomisation test as described in his paper. [Coloc 2](/plugins/coloc-2) does though.

See also the [Colocalization Analysis](/imaging/colocalization-analysis) tutorial.
