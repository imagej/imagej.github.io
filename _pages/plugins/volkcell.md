---
title: VolkCell
dev-status: Beta
support-status: Active
description: Count the cells in the open image with the VolkCell image analysis service; outlines come back as ROIs.
categories: [Segmentation]
---

**Plugins › VolkCell › Count cells in current image** uploads the image plane on screen to [VolkCell](https://www.volkcell.com), shows the count and any warnings, and adds the outlines to the ROI Manager.

## Installation

1. In Fiji, open {% include bc path='Help|Update...' %} and click **Manage update sites**.
2. Tick **VolkCell** in the list. (If it is missing, click **Add unlisted site**, name it `VolkCell` and enter the URL `https://www.volkcell.com/fiji/`.)
3. Click **Apply and Close**, then **Apply changes**, and restart Fiji.

The plugin is a single Jython script and needs nothing else.

## API key

The plugin needs a VolkCell API key. Create a free account at [www.volkcell.com](https://www.volkcell.com), then make a key on the **API keys** page. Runs use the account's image allowance; a free monthly allowance is included. The plugin asks for the key in a masked field and keeps it in memory until Fiji is closed. It does not write the key to disk, the Log or the macro recorder.

## Usage

1. Open an image and select the plane to count.
2. Run {% include bc path='Plugins|VolkCell|Count cells in current image' %} and choose **Auto**, **Cells in suspension** or **Adherent cells**.
3. The count and any warnings appear in a result window and the Log, and each counted cell is added to the ROI Manager.

VolkCell's cell counter also works in a web browser, without Fiji: [www.volkcell.com/cell-counter](https://www.volkcell.com/cell-counter).

## What is sent

Only the plane on screen, as a TIFF. 8-bit and 16-bit values are sent unchanged and colour images as RGB, with the pixel size if the image has one. Selections, contrast settings, other planes, channels and the image title are not sent.

## Licence

MIT. Install steps and support: [www.volkcell.com/fiji-plugin](https://www.volkcell.com/fiji-plugin).
