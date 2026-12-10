---
title: Interactive Rigid
name: Interactive Rigid
categories: [Transform]
artifact: mpicbg:mpicbg_
source-url: https://github.com/axtimwalde/mpicbg/blob/master/mpicbg_/src/main/java/Transform_Rigid.java
release-date: "2008-10-10"
dev-status: Stable
license-url: https://www.gnu.org/licenses/gpl.html
license-label: GPL
team-founders: '@axtimwalde'
team-maintainers: '@axtimwalde'
---

This plugin allows you to apply a rigid transformation (rotation and translation) to a 2D image in an interactive way.

**Premises**: You need an image to be open. The plugin is available at {% include bc path='Plugins | Transform | Interactive Rigid' %}.

**Use**:

1.  When calling the plugin, **two points** (represented as yellow PointRois) will be displayed on the image.
2.  Drag and drop the points to interactively transform the image with a **rigid model** (rotation and translation).
3.  If you are satisfied with the result, press ENTER, otherwise, press ESC.
