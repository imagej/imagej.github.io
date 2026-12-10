---
title: Interactive Affine
name: Interactive Affine
categories: [Transform]
artifact: mpicbg:mpicbg_
source-url: https://github.com/axtimwalde/mpicbg/blob/master/mpicbg_/src/main/java/Transform_Affine.java
release-date: "2008-11-09"
dev-status: Stable
license-url: https://www.gnu.org/licenses/gpl.html
license-label: GPL
team-founders: '@axtimwalde'
team-maintainers: '@axtimwalde'
---

This plugin allows you to apply a **free affine transformation** to a 2D image in an interactive way.

**Premises**: You need an image to be open. The plugin is available at {% include bc path='Plugins | Transform | Interactive Affine' %}.

**Use**:

1.  When calling the plugin, **three points** (represented as yellow PointRois) will be displayed on the image.
2.  Drag and drop the points to interactively transform the image with an **affine model**.
3.  If you are satisfied with the result, press ENTER, otherwise, press ESC.
