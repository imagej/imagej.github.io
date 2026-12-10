---
name: "SpotTracker"
title: SpotTracker
categories: [Particle Analysis, Tracking]
website: "https://bigwww.epfl.ch/sage/soft/spottracker/"
release-url: https://bigwww.epfl.ch/sage/soft/spottracker/SpotTracker2D_.jar
release-version: SpotTracker2D_.jar
team-founders: '@dasv74'
---

**SpotTracker** is an ImageJ plugin for tracking fluorescent markers in time-lapse microscopy, written by Daniel Sage at the [Biomedical Imaging Group](https://bigwww.epfl.ch/) (BIG) of EPFL. It is optimized for finding the time-trajectory of single particles in very noisy image sequences: the optimal trajectory of the particle is extracted by a dynamic programming optimization procedure. The distribution also includes a "SpotEnhancingFilter" plugin, an optimal filter to enhance a Gaussian-like spot while attenuating the background noise.

To install it, download one of the JAR files from the [SpotTracker website](https://bigwww.epfl.ch/sage/soft/spottracker/) (classic, extended or telomere version) and place it into the `plugins` folder of ImageJ.

## Reference

{% include citation doi='10.1109/TIP.2005.852787' %}
