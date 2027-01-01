---
title: Tile Exposure
categories: [Analysis]
source-url: https://github.com/poyeshsoftware/imagej-tile-exposure/blob/main/src/Tile_Exposure.java
---

Tile Exposure divides a grayscale image or a rectangular selection into a grid. For each tile it reports raw intensity percentiles and the fractions of pixels at or beyond two thresholds. A configurable inset excludes border pixels. It creates a new results table and leaves the source pixels unchanged.

## Installation

In Fiji open {% include bc path="Help | Update..." %} and choose **Manage update sites**. Add the custom update site **Tile Exposure** with the address
`https://poyeshsoftware.github.io/imagej-tile-exposure/`.
Apply the changes and restart Fiji. Alternatively, download the JAR from the [release page](https://github.com/poyeshsoftware/imagej-tile-exposure/releases) and install it manually. Use only one installation method.

## Example

Open the [80 by 80 pixel test target](https://github.com/poyeshsoftware/imagej-tile-exposure/blob/main/examples/sample.tif) without a selection and run {% include bc path="Plugins | Analyze | Tile Exposure..." %}.

1. Choose eight rows and eight columns. Use 20 percent inset per side, low 0, high 255 and a flag at 15 percent.
2. Find the entry with Row0 equal to 2 and Col0 equal to 3. Eighteen of the 36 sampled pixels reach 255. HighPct is 50.
3. Repeat with zero inset. The same 18 pixels now account for 18 percent of a 100-pixel window. At row 1 and column 1, two bright border lines also enter the measurement.

The [reference tables and example code](https://github.com/poyeshsoftware/imagej-tile-exposure/tree/main/examples) include a whole-frame example using a calibration photograph.

## Interpreting the table

Only a single 8-bit or 16-bit grayscale plane is supported. Tile indices start at zero. Pixel bounds include X0 and Y0 and exclude XEnd and YEnd. P10, P50 and P90 use nearest ranks. HighN includes values equal to the high threshold. LowN includes values equal to the low threshold. Both flags can occur in one window.

Thresholds apply to stored pixel values independently of display settings. A high count can come from the target itself, a reflection or a camera setting. Check the original image, compare repeat captures and record the measurement window before attributing any difference to lighting.

[Source, build and test instructions](https://github.com/poyeshsoftware/imagej-tile-exposure) · [Issue tracker](https://github.com/poyeshsoftware/imagej-tile-exposure/issues)
