---
title: Image Synthesizer
name: Image Synthesizer
categories: [Visualization]
release-date: "2020-05-24"
update-site: IamMM
source-url: https://github.com/IamMM/Image_Synthesizer
team-founders: Maximilian Maske
team-maintainers: Maximilian Maske
---

## Overview

This plugin generates images from mathematical functions and primitive patterns in all ImageJ image types. It can be used to generate synthetic test-cards to analyze for example the behavior of filter-operations or to test the functionality of various algorithms in image-processing. The tool can also be used in a teaching environment, where example images for presentations can be prepared or even to demonstrate basic principles of digital image processing (e.g. by showing the relation between function values and the generated images). Furthermore, an artistic use to create image stacks or videos is also imaginable.

## Modes

- *Functions to image*: The function value of a two- or three-dimensional function f(x, y) or f(x, y, z) is interpreted as the intensity value of the image.

- *Conditional to image*: Generate primitive patterns using boolean expressions with ImageJ macro code. The conditional will be executed for each pixel in the image inside the given coordinate range.

## Installation

[Enable](/update-sites/following) the *IamMM* update site. The plugin is then available at {% include bc path='Plugins | Image Synthesizer' %}.

## Source

See the [source code on GitHub](https://github.com/IamMM/Image_Synthesizer).
