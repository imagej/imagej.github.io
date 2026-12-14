---
title: Macro Builder
description: Build, preview and reuse ImageJ filters across images and microscope series.
categories: [Automation, Analysis]
source-url: https://github.com/Jay2owe/Macro-Builder
update-site: Macro-Builder
release-version: 0.2.6
release-date: 2026-09-21
dev-status: Active
support-status: Active
team-maintainers: '@Jay2owe'
license-url: https://github.com/Jay2owe/Macro-Builder/blob/main/LICENSE
license-label: BSD-3-Clause
---

Macro Builder lets you assemble a filter on one image, compare the preview with the original and save the steps as an ImageJ macro. You can then apply the same filter to a folder or compare how different thresholds affect object counts.

## Install

In Fiji, open **Help > Update... > Manage update sites**. Enable **Macro-Builder** or choose **Add unlisted site** and enter `https://sites.imagej.net/Macro-Builder/`. Apply changes and restart Fiji. Microscope containers such as CZI and LIF require Bio-Formats.

## Build a filter on one image

1. Open an image in Fiji. For a practice image, open **File > Open Samples > Blobs (25K)**.
2. Choose **Plugins > Macro Builder > Macro Builder**, then **Use current Fiji image**. For a multichannel image, choose the channel to process.
3. Choose **Build Macro**. Under **Available steps**, find **Gaussian Blur** and click **+**. Set sigma to 1 pixel on the uncalibrated sample.
4. Click **Preview full filter**. Compare the edges of the small blobs in the source and output panes. Double-click the step to change sigma and preview again. The source stays unchanged.
5. Save the filter as an `.ijm` macro. Keep the matching `.dag.json` file if you want to reopen the editable branches.

With several steps, **Preview to selected point** helps identify the first step that removes a small object. On calibrated images, check the unit beside each setting. The saved macro stores spatial values in pixels.

## Apply the filter to a folder

Use **Load Saved Macro**, then choose **Run as batch...** under **Loaded Macro**. Select the input files or container series and a separate output folder. Try two images first.

| Output | What to check |
| --- | --- |
| `*_MacroBuilder.tif` | Compare the filtered image with its source at the same zoom. |
| `Macro_Builder_Batch_Run.csv` | Find the row for each file or series and check its status and output path. |

## Compare object counts

Choose **Test Counts...** to compare thresholds on the filtered image. Select a successful row and click **Open mask preview**. Check whether neighbouring objects have merged. **Run batch...** inside this dialog writes count measurements. Use **Run as batch...** in the launcher when you want filtered TIFF files.

For a repeatable check of the counting step, the [practice example](https://github.com/Jay2owe/Macro-Builder/blob/main/docs/Analysis.md#worked-example) uses a 32 by 32 pixel mask containing a single 8 by 8 pixel square.

| Objects | Mean area in pixels | Foreground pixels | Coverage |
| --- | --- | --- | --- |
| 1 | 64 | 64 | 0.0625 (6.25%) |

Coverage is the fraction of the image occupied by foreground. Here, 64 of 1,024 pixels are white.

## Automate a saved filter

In **Plugins > New > Macro**, replace all three paths and run the following ImageJ macro. Use a new output folder.

```java
run("Macro Builder",
    "macro=[C:/analysis/filter.ijm] " +
    "input=[C:/analysis/images] " +
    "output=[C:/analysis/output]");
```

For measurements alone, [run the Groovy example and export CSV](https://github.com/Jay2owe/Macro-Builder/blob/main/docs/Analysis.md). It creates the square mask and exposes the count as `run.result.count` and the coverage fraction as `run.result.coverage`.

## Troubleshooting

If counts change across images, compare their pixel sizes and the **Macro output range** before reusing a fixed threshold. The [control guide](https://github.com/Jay2owe/Macro-Builder/blob/main/docs/USER_GUIDE.md) also covers channel branches and batch count macros.
