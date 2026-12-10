---
title: Moving Least Squares
name: Moving Least Squares registration
project: /software/fiji
categories: [Registration, Transform]
doi: 10.1145/1179352.1141920
artifact: sc.fiji:VIB_
source-url: https://github.com/fiji/VIB/blob/main/src/main/java/Moving_Least_Squares.java
source-label: Moving_Least_Squares.java
team-founders: '@dscho'
---

This plugin implements the algorithms described in (Schaefer 2006)[^1] to deform an image given a set of landmarks.

## Tutorial

Load the original and choose the landmarks:

![Mls orig](/media/plugins/mls-orig.jpg)

By clicking on the menu entry {% include bc path='Edit | Selection | Add to Manager'%} add this landmark set to the ROI Manager:

![Mls roi manager](/media/plugins/mls-roi-manager.jpg)

Duplicate the image ({% include bc path='Image | Duplicate...'%}), click on the selection in the ROI manager and move the landmarks to their target location:

![Mls new1](/media/plugins/mls-new1.jpg)

Now, run the plugin via {% include bc path='Plugins | Registration | Moving Least Squares' %}:

![Mls dialog](/media/plugins/mls-dialog.jpg)

And you get the result:

![Mls new2](/media/plugins/mls-new2.jpg)

## References

{% include citation fn=1 %}
