---
title: Dichromacy
name: Dichromacy
project: /software/fiji
categories: [Color Processing]
artifact: sc.fiji:Dichromacy
---

The **Dichromacy** component provides two commands that simulate how an image appears to people with color vision deficiencies:

-   {% include bc path='Image | Color | Dichromacy' %} simulates dichromatic vision (protanopia, deuteranopia or tritanopia) using the algorithm of Brettel, Viénot and Mollon (*Journal of the Optical Society of America A* 14(10), 1997). It was ported to ImageJ by {% include person id='landinig' %} from the GIMP's color blindness display filter.
-   {% include bc path='Image | Color | Simulate Color Blindness' %} simulates several kinds of color blindness, including anomalous trichromacy and monochromacy. It was written by {% include person id='dscho' %}.
