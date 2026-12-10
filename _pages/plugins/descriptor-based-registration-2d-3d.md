---
title: Descriptor-based registration (2d/3d)
name: Descriptor-based registration
artifact: sc.fiji:Descriptor_based_registration
categories: [Registration]
team-founders: '@StephanPreibisch'
team-maintainers: '@StephanPreibisch'
---

The **Descriptor-based registration (2d/3d)** plugin, available via
{% include bc path='Plugins | Registration | Descriptor-based registration (2d/3d)' %},
registers two 2D or 3D images to each other using geometric descriptors of
detected interest points (for example, fluorescent beads or nuclei).
The companion command
{% include bc path='Plugins | Registration | Descriptor-based series registration (2d/3d + t)' %}
registers all images of a time series.

I uploaded two HowTos to YouTube that illustrate the basic usage of the plugin, which makes use of the algorithms implemented in [BigStitcher](/plugins/bigstitcher).

Video 1: [Using the Descriptor-based Registration and automate it through macro-recording](https://www.youtube.com/watch?v=SKW1xwhsxdo)

Video 2: [Calling the Descriptor-based Registration Fiji macro from the command line](https://www.youtube.com/watch?v=5qL0jR-hqNs)

Dan White: Need to write docs here for how to use this plugin for measuring chromatic shift in multi channel z stacks, or 2D images of a field of beads, and apply the transform to the biological images.
