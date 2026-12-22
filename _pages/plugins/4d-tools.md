---
title: 4d Tools
description: 4d Tools is a set of macros/plugin for (1) import of legacy 4d datasets as movies (.MOV, .MP4, .AVI); (2) simplified import of Imaris .IMS and Micro-manager 1.4/2.0 datasets into Fiji; and (3) experimental playback of maximum-intensity projections on the fly as a crude attempt to recaptiulate legacy Perkin-Elmer UltraView software.
categories: [Import-Export,Stacks]
release-date: December 22, 2026
release-version: 0.8.0
dev-status: Active
support-status: Active
team-founders: "@jdhardin"
team-maintainers: "@jdhardin"
---

## Overview

4d Tools is a set of macros/plugin for (1) import of legacy 4d datasets as movies (.MOV, .MP4, .AVI); (2) simplified import of Imaris .IMS and Micro-manager 1.4/2.0 datasets into Fiji; and (3) experimental playback of maximum-intensity projections on the fly as a crude attempt to recaptiulate legacy Perkin-Elmer UltraView software.

**Rationale**
1. Import of legacy datasets is useful for many long-established *C. elegans* laboratories, for example, which have large numbers of legacy 4d DIC datasets as movies in xytc format. For this vintage approach, see, for example:
   {% include citation doi="10.1126/science.273.5275.603" %}

2. Micro-Manager has an integrated playback mechanisms built on top of ImageJ, and a free multi-platform Imaris player is avaialble, but in some cases direct import into Fiji is useful, and these macros simplify this process for routine work.

3. Oddly, there doesn't seem to be a stratighforward way to display a "range" of Z slices as a maximium intensity projection in ImageJ/Fiji. Old Perkin-Elmer Ultraview software had this functionality.

## Installation in Fiji

Add the 4d-Tools update site using the Fiji update sites manager. After updating, five new menu items will be added to Fiji:

***4d Import options***

A "4d" submenu will be added to the "Import" menu in Fiji. Four items will be available in this submenu:
1. **Classic 4d AVI to Hyperstack:** Imports a 4d AVI video as a  Virtual Hyperstack. It looks for a plain text file with the same root name as video. If none is found the macro will ask for the number of focal planes.
2. **Classic 4d Movie to Hyperstack:** Imports a 4d Quicktime .MOV or an MPEG4 .MP4 video as a 4d Virtual Hyperstack using FFMpeg. It looks for a plain text file with the same root name as the video. If none is found the macro will ask for the number of focal planes. FFmpeg is very versatile in terms of video formats; it is particularly valuable for classic Quicktime movies.
3. **Classic 4d Viewer to Hyperstack:** Imports classic 4d Viewer data (a folder of .MOV or .mov files) as a 4d Virtual Hyperstack using the Bio-Formats Importer built into Fiji (if the original data was saved in Motion JPEG B format) or as a RAM-resident 4d Hyperstack using Ffmpeg (if another codec was used; a limitation of hyperstacks in ImageJ requires focal planes to be loaded into RAM prior to concatenation in this case). Rather than using the 4d Viewer info file, it simply counts the number of movie files, which are assumed to be the individual focal planes. NOTE: this script only displays the movie data; displaying annotation/overlay information is not supported.
4. **PE AVIs to Hyperstack:** Imports a series of AVIs exported from the old Perkin-Elmer UltraView LCI software into Fiji. The PE software didn't pad the numbers in filenames with leading zeroes. Unless this is done prior to import misordering of images will occur. There are many platform-specific file renaming applications that will do this. For PE AVIs one easy way to pad filenames in Fiji is the [Pad Image Names macro tool](https://dev.mri.cnrs.fr/projects/imagej-macros/wiki/Pad_Image_Names).
5. **PE TIFFs to Hyperstack:** Imports a TIFF data series generated using the old Perkin-Elmer UltraView LCI software into Fiji. This is actually just a wrapper for the [Bio-Formats Importer](https://imagej.net/formats/bio-formats) plugin with a couple of paramaters set via script.
7. **Imaris to Hyperstack:** Imports the highest-resolution dataset in an Imaris .IMS file (a variant of the HDF5 format) as a Virtual Hyperstack using the Bio-Formats Importer built into Fiji.
8. **Movie to Hyperstack macro toolbar** An ImageJ macro toolbar with easy access to the script in this package, as well as toolbar navigation buttons for 4d Hyperstacks.

## Usage

### Classic 4d AVI to Hyperstack

1. Select menu {% include bc path="Import|4d|Classic 4d AVI to Hyperstack" %}.
2. Specify the video file.
3. If no text file with focal plane information is found, specify the number of focal planes.
4. The dataset will be loaded as a Virtual Hyperstack.
5. A window with the focal plane and time point information should be visible.

### Classic 4d Movie to Hyperstack

1. Select menu {% include bc path="Import|4d|Classic 4d Movie to Hyperstack" %}.
2. Specify the video file.
3. If no text file with focal plane information is found, specify the number of focal planes.
4. The dataset will be loaded as a Virtual Hyperstack.
5. A window with the focal plane and time point information should be visible.

### Classic 4d Viewer to Hyperstack

1. Select menu {% include bc path="Import|4d|Classic 4d Viewer to Hyperstack" %}.
2. Specify the directory containing the focal plane movies.
3. If the dataset was originally saved using the Motion JPEGB codec, it will be loaded as a Virtual Hyperstack via Bio-Formats. If the data was saved in a format not readable by Bio-Formats, it will be loaded into RAM using FFmpeg and built-in concatenation routines within Fiji/ImageJ. A warning about the RAM penalty will appear before proceeding.
4. A window with the focal plane and time point information should be visible.
NOTE: this script only loads the movie data; annotation/overlay information is not supported.

### PE AVIs to Hyperstack

1. Running the script will warn the user that the filenames must be numerically padded (...001.avi - ...010.avi, etc. vs. ..1.avi - ...010.avi). The PE software did not pad filenames. For PE AVIs one easy way to pad filenames in Fiji is the [Pad Image Names macro tool](https://dev.mri.cnrs.fr/projects/imagej-macros/wiki/Pad_Image_Names).
2. Specify the first AVI.
3. The script will examine filenames to guess if each AVI is a single focal plane over time or if it is a Z stack of a single time point and populate a dialog allowing the user to confirm the data structure.
4. The dataset will be loaded as a Virtual Hyperstack.

### PE TIFFs to Hyperstack

1. Specify the first TIFF in the dataset.
2. The dataset will be loaded as a Virtual Hyperstack.

### Imaris to Hyperstack

1. Select menu {% include bc path="Import|4d|Imaris to Hyperstack" %}.
2. Specify the data file.
3. The dataset, which is the highest-resolution version of the underlying data, will be loaded as a Virtual Hyperstack.

### Movie to Hyperstack macro tool
{% include img name="4d tools" src="/media/4d_macro_tool.png" width="248px" height="40px" %}
1. The Movie to Hyperstack macro tool will be available as an option in the ImageJ toolbar (click the >> button to see a list of available toolbars).
2. Selecting "Movie to Hyperstack" will load the toolbar. Clicking the leftmost button provides easy selection of the scripts in the {% include bc path="Import|4d" %} submenu.
3. Mousing over the other buttons provides a description of the other buttons, which allow standard navigation through Hyperstacks from the toolbar. 

## Additional information and support

Sample data can be downloaded from the [Hardin Lab microscopy page](https://worms.biology.wisc.edu/research/microscopy/).
