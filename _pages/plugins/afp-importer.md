---
title: AFP Importer and Exporter
description: Measure rendered AFP print pages and embedded image pixels in Fiji. Export ImageJ slices as raster AFP pages.
categories: [Import-Export]
name: AFP Importer and Exporter
source-url: https://github.com/carstenartur/afp/tree/main/afp-imageio
license-label: MIT
license-url: https://github.com/carstenartur/afp/blob/main/LICENSE
team-maintainers: 'Carsten Hammer | https://github.com/carstenartur'
update-site: AFP Importer and Exporter
---

AFP Importer and Exporter opens Advanced Function Presentation (AFP)
print jobs in [Fiji](/software/fiji). Use a rendered page to measure the
printed size of a feature. Open an embedded raster to inspect its original
pixel dimensions before the page scales or rotates the image.

## Installation

Use [Fiji](/software/fiji/downloads) with **Java 21 or later**. Remove
any manually installed copy of the AFP plugin before updating.

1. Choose **Help › Update... › Manage update sites**.
2. Enable **AFP Importer and Exporter**. If it is missing, choose
   **Add Unlisted Site** and enter that name and the URL below.
3. Apply the changes and restart Fiji.

```text
https://carstenartur.github.io/afp/fiji/afp/
```

## Measure a printed feature

Download [sheets.afp](https://carstenartur.github.io/afp/fiji/afp/sheets.afp).
Each page is two inches wide and one inch high. A black bar near the top
doubles in length between pages.

1. Choose **File › Import › AFP print job...** and open the sample.
2. Set **Resolution** to **300** dpi and **Page** to **0** for all pages.
   Fiji opens two RGB slices, each 600 × 300 pixels, calibrated in inches.
3. Choose **Image › Show Info...** to check the page range, physical
   dimensions, resolution and virtual stack setting.
4. To reproduce the measurement, close the stack and download
   [measure.ijm](https://carstenartur.github.io/afp/fiji/afp/measure.ijm).
   Choose **Plugins › Macros › Run...**, open the macro and select the sample.

The macro counts black pixels along row 25, counting rows from zero.
The Log window should report 80 pixels (6.77 mm) on page 1 and
160 pixels (13.55 mm) on [page 2](https://carstenartur.github.io/afp/fiji/afp/page-2.png).

## Inspect an embedded image

Choose **File › Import › AFP embedded raster...**. Select the same file,
page 2 and image 1. This extracts a 600 × 300 pixel raster. Rendering that
page at 150 dpi gives 300 × 150 pixels. The embedded image still contains
the original 600 × 300 pixels.

The command counts supported raster placements in drawing order, including
Image Object Content Architecture (IOCA) images. Repeated placements count
separately. The output is RGB. Original CMYK channels are available through
the [Java API for standalone IOCA objects](https://github.com/carstenartur/afp/blob/main/docs/imageio.md).

## Work with large print jobs

Choose **Virtual stack** with page 0 to render pages on demand. Keep the
source file unchanged while browsing. Duplicate a slice before editing it.
If paper sizes differ, select one page by number, starting at 1.

An ordinary stack or export is limited to 4,096 slices and 40 million
pixels in total. In virtual mode the pixel limit applies to each page.
Lower the resolution if a page exceeds that limit or 16,384 pixels per axis.

## Export and automate

Choose **File › Save As › AFP raster job...** and select a resolution and
slice number. Slice 0 exports all slices. Choose a new filename. Each output
page contains the displayed RGB pixels. Text, vectors and other document
structure are lost during raster export.

Use **Plugins › Macros › Record...** to capture your settings. This example
opens the virtual stack, extracts the source image from the second page and
saves that image as a new one-page print job. Adapt both paths before running.

```javascript
run("AFP print job...", "open=[/data/sheets.afp] resolution=300 page=0 virtual");
run("AFP embedded raster...", "open=[/data/sheets.afp] page=2 image=1");
run("AFP raster job...", "resolution=300 slice=1 save=[/data/copy.afp]");
```
