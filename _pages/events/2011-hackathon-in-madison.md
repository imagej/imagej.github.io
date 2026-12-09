---
title: 2011 Hackathon in Madison
---

The 2011 Madison [Fiji](/software/fiji)/ImageJDev [hackathon](/events/hackathons) took place from Friday, January 28 until Friday, February 11. The topic was "Multidimensional Visualization and Analysis in Fiji."

## Participants

There were 25 people participating at various times, though only a few stayed for the entire duration.

The following table shows who attended, and when:

| Participant | Arrived | Departed |
|-------------|---------|----------|
| Madison locals\* | January 27 | February 13 |
| {% include person id='StephanPreibisch' %} | January 27 | February 9 |
| Mark Rowley | January 27 | January 29 |
| {% include person id='paulbarber' %} | January 27 | January 29 |
| {% include person id='dscho' %} | January 28 | February 13 |
| Grant Harris | January 28 | February 12 |
| Stephan Saalfeld | January 28 | February 7 |
| {% include person id='acardona' %} | January 28 | February 3 |
| {% include person id='tomancak' %} | January 29 | February 5 |
| {% include person id='mhl' %} | January 30 | February 6 |
| Erwin Frise | January 30 | February 5 |
| {% include person id='LeeKamentsky' %} | January 30 | February 4 |
| {% include person id='afraser' %} | January 30 | February 4 |
| {% include person id='arthuredelstein' %} | January 30 | February 4 |
| {% include person id='tpietzsch' %} | January 31 | February 7 |
| {% include person id='bene51' %} | February 1 | February 10 |
| {% include person id='iarganda' %} | February 4 | February 12 |
| {% include person id='larrylindsey' %} | February 6 | February 12 |
| {% include person id='luisibanez' %} | February 6 | February 12 |

\* Madison locals include:

-   {% include person id="bdezonia" %}
-   {% include person id="grislis" %}
-   {% include person id="hinerm" %}
-   {% include person id="ricklentz" %}
-   {% include person id="melissalinkert" %}
-   {% include person id="ctrueden" %}
-   {% include person id="eliceiri" %}

Some locals were not present at the hackathon on weekends.

{%- include img src='2011-madison-hackathon-small' caption='Thanks to all participants!' -%}

## Locations

Our initial meeting place from Friday, January 28 through Sunday, January 30 was the Laboratory for Optical and Computational Instrumentation ([LOCI](/orgs/loci)), located at Room 271 Animal Sciences, 1675 Observatory Dr. ([see map](http://maps.google.com/maps?q=1675+Observatory+Drive,+Madison,+WI))

Starting Monday morning, the hackathon took place at the newly completed [Wisconsin Institutes for Discovery](http://www.discovery.wisc.edu/) (WID), located at 330 N. Orchard St. ([see map](http://maps.google.com/maps?q=330+N.+Orchard+Street,+Madison,+WI))

Those from out of town stayed at the [Best Western InnTowner](http://www.inntowner.com/), located at 2424 University Ave. ([see map](http://maps.google.com/maps?q=2424+University+Avenue,+Madison,+WI))

You can [see a map of all three locations relative to each other](http://maps.google.com/maps?saddr=2424+University+Avenue,+Madison,+WI&daddr=43.0724142,-89.4243605+to:1675+Observatory+Dr,+Madison,+WI+to:330+N+Orchard+Street,+Madison,+WI&dirflg=w).

## Results

Here is a summary of the hackathon results, written by Johannes Schindelin, Stephan Saalfeld and Curtis Rueden. Note that there was simply too much activity to fully describe everything everyone worked on, but we have tried to summarize the most major items. Thanks to all who participated!

The most important work done is certainly the redesign of ImgLib (dubbed "ImgLib2"). Other design questions have been addressed, too:

-   How to reuse ImageJ2's plugin infrastructure (e.g. in the 3D Viewer)
-   How to wrap ImageJ elegantly (Javassist)
-   The strategy how to go about including ImageJ2 in Fiji as early as possible (even gradually)
-   How to support ROIs and annotations in the ImgLib
-   How to unify Dataset/imglib-algorithms/imglib-scripting into imglib-ops
-   How to unify the different places where per-project metadata are stored in Fiji (Maven, Updater, LICENSES, Debian packages)
-   How to integrate Micro-Manager into Fiji (multiple updater sites, preliminary work was done already in October in Berkeley, but now it is clear how we are going to do it for real)

All of these discussions benefited incredibly from the fact that all the people were in a room without telephone and other obligations.

### Fiji

-   The submodules in the fiji.git repository have moved out of the top-level directory.
-   The MacOSX cross-compiler now supports PowerPC, too (Johannes Schindelin).
-   Quite a few usability enhancements for the Script Editor (Albert Cardona).
-   A long-standing bug in Script Editor's GUI handling was fixed (Albert Cardona).
-   16-bit automatic thresholding was fixed.
-   Stephan Saalfeld's Panorama Viewer was integrated.
-   Debian packages are now built automatically every week (Mark Longair).
-   Java code can be inlined into Jython code very easily now (for more performance without leaving the high-level scripting behind) (Albert Cardona).
-   The Image Expression Parser was fixed to accommodate for a breakage in ImageJ.
-   An alternative to the Tubeness algorithm which was published by Frangi was integrated into the Simple Neurite Tracer (Mark Longair).
-   Fiji allows scripts & macros to be inserted anywhere in the menu structure by putting them in the corresponding subdirectory of Fiji.app/plugins/Scripts/ (Curtis Rueden).
-   All scripts and macros inserted into the menus report that they were started, and they can be opened in the Script Editor when Shift was pressed before clicking on the respective menu entry.
-   There is now a "Scale by DPI" Javascript in the {% include bc path="Image|Adjust" %} menu (Curtis Rueden).
-   When Fiji was asked via the properties on MacOSX to run in 32-bit mode, it does so (Erwin Frise).
-   There is a base class for the Command Launcher of ImageJ, reusable for every Swing application (and easily extended to AWT or whatever).
-   There have been too many improvements to the Advanced Trainable Segmentation (AKA WEKA Segmentation) (Ignacio Arganda-Carreras).
-   The OpenCL example from the ImageJ2 repository was ported to Fiji (and is slated to become a "scripting language") (Rick Lentz and Johannes Schindelin).
-   The Fiji Updater (multiple sites) is shaping up nicely; most importantly, there is a regression test now that is easily extended and understandable, which makes it much more straight-forward to go about extending the Updater (Johannes Schindelin).
-   Fiji Build now supports building of native code. This allows us to write plugins which link to, say, ITK.
-   Speaking of ITK, we got it to compile, and even to cross-compile (so far only one platform) in the Fiji framework (Luis Ibáñez).
-   For ITK to cross-compile, the cross-compiler needed to be fixed for C++.
-   In total, there were 390 commits to fiji.git alone, not counting any submodule.

### ImgLib

-   Redesigned ImgLib core gaining the following improvements (Stephan Saalfeld, Stephan Preibisch and Tobias Pietzsch):
    -   Separation of access to the domain and codomain (position vs. type-access)
    -   Separation of iteration and random access
    -   Separation of real and integer coordinate access
    -   Virtualization of how data sets can be accessed, thus allowing generative functions, views on virtually transformed data, unevenly sampled data, and much more
    -   Improved performance
    -   Simplified generalized display
-   Added interactive panorama viewer as a plugin to Fiji (thanks Albert for doing the infrastructure)
-   Added integral images as a library component to the mpicbg submodule of Fiji with the following examplary applications:
    -   Rapid mean filter
    -   Rapid averaging downscaling
    -   Rapid difference of mean filter
-   There is a basic interface design named imglib-ops which will allow a very concise formulation of new algorithms without harming performance (Barry DeZonia).

### ImageJ2

-   Enabled support for ImageJ2-style plugins in the 3D Viewer \[see [r2190](http://trac.imagej.net/changeset/2190)\], which helped to further improve the plugin framework architecture. (Curtis Rueden and Bene Schmid)
-   Finalized the mechanism by which the ImageJ legacy support works, using a tool called Javassist to surgically alter ImageJ behavior where necessary \[see [r2175](http://trac.imagej.net/changeset/2175)\] (Curtis Rueden).
-   Improved how ImageJ plugins are called from ImageJ2 \[see [r2186](http://trac.imagej.net/changeset/2186)\] (Curtis Rueden).
-   Progress on combined spectral-lifetime visualization and analysis in ImageJ2 (Aivar Grislis).
-   Initial development toward a multi-resolution tiled viewer for ImageJ2 (Aivar Grislis).
-   Worked on making ITK available to ImageJ plugins (Luis Ibáñez).

### Bio-Formats

-   \~50 commits to Bio-Formats, more than 20 tickets closed (Melissa Linkert).
-   Some issues for the new LSM 710 format were fixed (Melissa Linkert).
-   Progress toward integration of Bio-Formats with ITK (Luis Ibáñez and Mark Hiner).

### TrakEM2

-   Work on a Reconstruct importer was started (Larry Lindsey).
-   MipMap generation can be disabled (Albert Cardona).
-   TrakEM2 projects can be exported to Web (Albert Cardona & Mark Longair).

### 3D Viewer

-   Six bugs from the bug tracker have been fixed, others marked as fixed (Benjamin Schmid).
-   The 3D Viewer supports full screen now (Benjamin Schmid).
-   The level-sets based object picker was released (Albert Cardona & Benjamin Schmid).
-   The 3D Viewer now uses Swing (Benjamin Schmid).
-   The 3D Viewer is no longer confused by ImageJ interpreting key strokes (Benjamin Schmid).
-   The 3D Viewer has a menu entry to export the current view as a new (2D) image (Benjamin Schmid).
-   The 3D Viewer now has a command launcher, too (Benjamin Schmid).

### Micro-Manager

-   Plans for releases via the Fiji Updater (once it supports multiple update sites) (Arthur Edelstein).
-   Combining Micro-Manager and Fiji for automatic acquisition of insitus using a feedback loop to find the samples (Erwin Frise).


