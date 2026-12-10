---
title: SEM FEI metadata scale
name: SEM FEI metadata scale
categories: [Microscopy, Import-Export]
update-site: "EM Tool"
source-url: https://github.com/IMBalENce/EM-tool
---

## Overview

This tool reads FEI SEM acquisition metadata from tiff tags and set image scale based on pixel size. It is part of the [IMBalENce](/plugins/imbalence) suite of electron microscopy tools, installed via the "EM Tool" update site.

Note: This macro use Bio-Formats plugin to read metadata. Fiji includes the plugin by default. Otherwise, install Bio-Formats manually in ImageJ.

## How to use

1. Open a ".tif" file acquired from a FEI SEM/FIB (currently acquired by Thermofisher), and make the image window active. Note that the image dimensions are not calibrated.

   {% include img src="/media/plugins/emtool-04.jpg" width=550 alt="Uncalibrated FEI SEM image" %}

2. Run {% include bc path="Plugins | EM tool | SEM FEI metadata Scale" %}; the metadata for the image will be displayed in the log window.

   {% include img src="/media/plugins/emtool-05.jpg" width=300 alt="FEI SEM metadata in the Log window" %}

3. The image dimensions are also calibrated based on the pixel size in the metadata. Scale bar can be added using the ImageJ tool {% include bc path="Analyze|Tools|Scale Bar..." %}.

   {% include img src="/media/plugins/emtool-06.jpg" width=550 alt="Calibrated FEI SEM image with scale bar" %}
