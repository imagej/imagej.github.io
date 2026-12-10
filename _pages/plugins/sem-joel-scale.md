---
title: SEM JOEL Scale
name: SEM JOEL Scale
categories: [Microscopy, Import-Export]
update-site: "EM Tool"
source-url: https://github.com/IMBalENce/EM-tool
---

## Overview

This tool sets image scale based on pixel size store in the .txt file associated with a JEOL SEM image. It is part of the [IMBalENce](/plugins/imbalence) suite of electron microscopy tools, installed via the "EM Tool" update site.

## How to use

1. Open an image file acquired from JEOL SEM, and make the image window active.

2. The text file saved from image acquisition have to be in the same folder with the image file.

3. Run {% include bc path="Plugins | EM tool | SEM JOEL Scale" %}; the dimensions of the image will be calibrated based on the pixel size data from the text file.
