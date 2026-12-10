---
title: Colocalization Threshold
name: Colocalization Threshold
artifact: sc.fiji:Colocalisation_Analysis
source-url: https://github.com/fiji/Colocalisation_Analysis/blob/main/src/main/java/sc/fiji/coloc/Colocalisation_Threshold.java
source-label: Colocalisation_Threshold.java
categories: [Colocalization, Color Processing]
website: /imaging/colocalization-analysis#colocalization-threshold
dev-status: Obsolete
team-founders: Tony Collins
team-maintainers: "@chalkie666"
---

{% include warning/deprecated
  old="the Colocalization Threshold plugin"
  new="[Coloc 2](/plugins/coloc-2)" %}


## Purpose

Sets the thresholds for colocalization analysis, and also calculates Manders coefficients, 2D histogram / scatter plot, and other stats.

This plugin, found under {% include bc path='Analyze | Colocalization | Colocalization Threshold' %}, was adapted from the [MBF ImageJ](/software/mbf-imagej) collection.

## Documentation

See the great documentation for this plugin at [Colocalization Analysis](/imaging/colocalization-analysis#colocalization-threshold). The method is that implemented in Costes et al. This uses a Pearson's correlation above and below the thresholds to iteratively find where the correlation between the two images is 0 and sets the thresholds there. It is pretty robust and importantly is reproducible and non subjective.

Use of this plugin should be followed by use of the [Colocalization Test](/plugins/colocalization-test) plugin, to see if the results are statistically significant and better than random overlap of the signal in the images.

See also the [Colocalization Analysis](/imaging/colocalization-analysis) tutorial.
