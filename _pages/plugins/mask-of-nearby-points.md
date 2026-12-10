---
title: Mask Of Nearby Points
name: Mask Of Nearby Points
artifact: sc.fiji:VIB_
categories: [Mathematical Morphology]
source-url: https://github.com/fiji/VIB/blob/main/src/main/java/util/Mask_Of_Nearby_Points.java
source-label: Mask_Of_Nearby_Points.java
team-founders: '@mhl'
team-maintainers: '@mhl'
---

The **Mask Of Nearby Points** plugin, available via
{% include bc path='Plugins | Process | Mask Of Nearby Points' %},
creates a new mask image stack in which every point within a certain
distance of points over some threshold in the original image is set. In
other words, it "grows" an existing mask by a specified amount.

The main documentation for this plugin can be found at
<https://www.longair.net/edinburgh/imagej/nearby/>.
