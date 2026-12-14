---
title: Volumetric Colocalization
description: Measure the percentage of each segmented object occupied by objects in another channel.
categories: [Analysis, Colocalization]
source-url: https://github.com/Jay2owe/VolumetricColocalization
update-site: VolumetricColocalization
release-version: 0.1.1
release-date: 2026-09-30
dev-status: Active
support-status: Active
team-maintainers: '@Jay2owe'
license-url: https://github.com/Jay2owe/VolumetricColocalization/blob/main/LICENSE
license-label: BSD-3-Clause
---

Volumetric Colocalization measures how much of each labelled object overlaps objects in another channel. It compares two to five channels and retains individual partner measurements.

Direction matters. If a small object lies entirely inside a larger one, the small object has 100% overlap. The larger object may have only a few percent overlap.

## Install

In Fiji, open **Help > Update... > Manage update sites**. Enable **VolumetricColocalization** or use **Add unlisted site** with `https://sites.imagej.net/VolumetricColocalization/`. Apply changes and restart Fiji.

## Prepare your data

- **Label Images** accepts aligned 8-, 16- or 32-bit images of matching dimensions. Use zero for background and a distinct positive integer for each object. Split channels and time points before opening the plugin. Segment raw fluorescence images first.
- **ROI Sets** accepts area selections in `.roi` or `.zip` files plus a reference image. A region of interest (ROI) without a slice position extends through every slice. Check positions before measuring a stack.

Check voxel dimensions under **Image > Properties**. Uncalibrated volumes are reported in cubic pixels.

## Measure overlap in both directions

1. Open both label stacks. To practise, use the [three-stack example](https://github.com/Jay2owe/VolumetricColocalization/blob/main/docs/FIJI.md#create-practice-stacks) and choose **Practice A** and **Practice B**. Leave **Practice signal** out of the comparison.
2. Choose **Plugins > Volumetric Colocalization** and select **Label Images**. Assign the two label stacks to A and B.
3. Request both directions, the object table, partner details and summary. Set each channel's threshold to **30%** and the minimum individual partner overlap to **50%**.
4. Run the comparison. In the summary, check the source and partner names before interpreting the percentages. Use **File > Save As** in a results table to save it as CSV.

## Read the results

| Table | What one row represents | What to look for |
| --- | --- | --- |
| Objects | One source object | Its label, volume, overlap percentage, strongest partner and number of partners. |
| Partners | One source and partner pair passing the detail filter | How much of the source that particular partner covers. |
| Summary | One direction | Object count, mean and median overlap, and the percentage of objects passing the source threshold. |

The **source threshold** classifies each object using the combined overlap with all partners. The **partner filter** controls which individual pairs appear in the detail table. Lower it if an object has overlap but no visible partner rows. This leaves the summary unchanged.

## Worked example

Each practice stack contains four blocks. Each block is 8 by 8 pixels across three slices, giving 192 voxels. Moving the second stack two pixels sideways leaves 6 by 8 by 3 shared voxels, or 144 out of 192.

| Direction | Objects | Mean overlap | Source threshold | Objects passing |
| --- | --- | --- | --- | --- |
| A in B | 4 | 75% | 30% | 4 of 4 (100%) |
| B in A | 4 | 75% | 30% | 4 of 4 (100%) |

Change only A's threshold to **80%** and repeat. No A objects now pass. All four B objects still pass. The mean overlap stays at 75% in both directions.

## Process a folder

Choose **Batch...** and use **Preview Groups** before processing. With the default filename pattern, `sample01_A.tif` and `sample01_B.tif` belong to the same group. Check any rows marked **SKIP** for missing or extra channels.

## Automate the practice comparison

With **Practice A** and **Practice B** open, choose **Plugins > New > Macro** and run this example.

```java
run("Volumetric Colocalization",
    "mode=labels image1=[Practice A] image2=[Practice B] " +
    "name1=A name2=B threshold1=30 threshold2=30 " +
    "bidirectional objects summary partners min_overlap_percent=50");
```

For measurements without windows, use the [Groovy practice script and CSV instructions](https://github.com/Jay2owe/VolumetricColocalization/blob/main/docs/Analysis.md). After the analysis call, use these lines to inspect the first direction.

```groovy
def result = run.result
def direction = result.getDirectionResults()[0]
println result.getSummaryTable().getValue("Mean Overlap %", 0)
println result.getPerObjectTable(direction).getRowAsString(0)
println result.getPartnerDetailTable(direction).size()
```
