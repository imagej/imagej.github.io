---
title: Panorama
name: Panorama
project: /software/fiji
categories: [Visualization, Transform]
artifact: sc.fiji:panorama_
---

The **Panorama** plugin, available via
{% include bc path='Plugins | Transform | Panorama equirectangular view' %},
is an interactive viewer for equirectangular panorama images, i.e. images
covering a full or partial sphere of viewing directions. After specifying the
field of view covered by the image and the size of the viewer, you can look
around in the panorama with a rectilinear (perspective) projection.

Pan and tilt the panorama by dragging the image in the canvas, and zoom in and
out using the mouse wheel. The following keys are available:

| Key                                            | Action                                  |
|------------------------------------------------|-----------------------------------------|
| Cursor keys                                    | Pan left/right, tilt up/down            |
| {% include key key='Shift' %}                  | Move 10× faster                         |
| {% include key key='Ctrl' %}                   | Move 10× slower                         |
| {% include key key='I' %}                      | Toggle interpolation                    |
| {% include key key='V' %}                      | Toggle field-of-view visualization      |
| {% include key key='R' %}                      | Roll mode (roll via mouse drag)         |
| {% include key key='P' %}                      | Pan/tilt mode (pan/tilt via mouse drag) |
| {% include key key='F1' %}                     | Show help                               |
| {% include key key='Enter' %} / {% include key key='Esc' %} | Leave interactive mode     |
