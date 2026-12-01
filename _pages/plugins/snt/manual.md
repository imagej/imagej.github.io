---
title: SNT › Manual
nav-links: true
nav-title: Manual
artifact: org.morphonets:SNT
icon: /media/icons/snt.svg
forum-tag: snt
tags: snt,reconstruction,tracing,arbor,neuron,morphometry,dendrite,axon,neuroanatomy
---

{% include snt-modes %}

{% capture version%}
**This page was last revised for [version 5.1.0](https://github.com/morphonets/SNT/releases)**.<br>
Please help us to keep up-to-date documentation by [editing](https://github.com/imagej/imagej.github.io/edit/main/_pages/plugins/snt/manual.md) this page directly to fill in any documentation gap. Do [reach out](https://forum.image.sc/tag/snt) if you need assistance!
{% endcapture %}
{% include notice icon="snt" content=version %}

# SNT Commands
<img align="right" width="50%" src="/media/plugins/snt/snt-shortcuts-window.png" alt="The Shortcuts panel can be toggled using the SNT icon in the ImageJ toolbar" title="The Shortcuts panel can be toggled using the SNT icon in the ImageJ toolbar" />

SNT registers commands in Fiji's menu structure in the {% include bc path='Plugins|Neuroanatomy|' %} sub-menu, namely:

**SNT Shortcuts Window** A toolbar panel listing common entry points to SNT functionality, including viewer, scripts, and analyses. It can be open via {% include bc path='Plugins|Neuroanatomy|' %}, or more easily, by pressing *SNT* in the ImageJ toolbar:

**[Startup...](#startup-prompt)...** Loads SNT's "full suite" interface. This is the recommended choice for operations requiring traditional images (tracing, editing, curation, analyses requiring access to pixel data, etc.)

**[Big Data...](#startup-prompt)...** Loads SNT with [Big Data](./big-data) support, including [SNT Stream](./snt-stream) tracing. This is the recommended choice for large (TB-size) imagery that cannot fit in CPU/GPU memory

**[Rec. Viewer](/plugins/snt/reconstruction-viewer)** Loads _Reconstruction Viewer_: A fast, streamlined 3D viewer for analysis and quantification of existing reconstructions that do not require imagery. This is the recommended choice for analyses that do not require neither access to imagery, nor access to individual nodes of reconstructed structures.

**[Reconstruction Plotter](#reconstruction-plotter)** A smal utility for rendering 2D illustrations of reconstructions (including vector formats) without having to load other interfaces. This is a convenience choice for quick and basic figures. For more capable options, have a look at e.g., [Create Figure](#create-figure)

# Startup Prompt

<img align="right" width="300" src="/media/plugins/snt/snt-startup-prompt.png" alt="Shortcuts Window (v4.0)" title="Shortcuts Window (v4.0)" />
SNT is initialized by running {% include bc path='Plugins|NeuroAnatomy|SNT...' %}. All the options in the startup prompt can be set once SNT is opened, but the startup prompt provides the convenience of setting the most important parameters at once.

- **Image**/**Image file** The image to be traced/analyzed. The drop-down menu will list all images currently open in ImageJ. Alternatively, an image path may be specified by clicking *Browse* and choosing an image file. If no image is chosen, SNT will create an empty display canvas from the computed bounding box of the reconstruction file (if provided).

- **Reconstruction file** The path of the reconstruction file to be imported. SNT will automatically try to fill this field by looking at all the reconstruction files (.traces, .swc, .ndf, or .json) in the image directory and retrieving the filename closer to _Image file_.

- **User interface** Specifies which views to display for 3D images. The default setting provides the XY, ZY, and XZ views and allows for more [accurate node placement](/plugins/snt/walkthroughs#accurate-point-placement) but requires more RAM.

- **Tracing Channel** Specifies the image channel to trace on (this option is ignored with single-channel images).

> Throughout the documentation, {{ crop }} flags features that require an image loaded in memory (a regular image, or a [materialized region](./snt-stream#materialized-regions) of a stream), and {{ stream }} flags features that only exist in [SNT Stream](./snt-stream).

# Main Dialog

{% include img align="center" src="/media/plugins/snt/snt-main-gui.png" caption="Overview of main dialog (left). Note that clicking on the  headings separating the different widgets will point your browser to the relevant section of this manual!" %}

## Menu Commands

### File ›

Lists commands for I/O operations, grouped under the *Load*, *Save & Export*, *Backups & Sessions*, and *External* section headers. Most are self-explanatory. Noteworthy:

#### {{ crop }} Choose Tracing Image...

Specifies the image to trace on without having to restart SNT. Commands include:

- *{% include bc path='From File...'%}* Allows browsing for an image file
- *{% include bc path='From Open Image...'%}* Use this to start tracing on an image already open in Fiji. It allows selection of an image from a a prompt listing all images currently open
- *{% include bc path='From System Clipboard'%}* Loads a 2D image from the system clipboard. Useful, to e.g., trace on [forum-posted](https://forum.image.sc/) images

In either scenario. You should toggle the *validate spatial calibration* checkbox to ensure the image to be imported is compatible with the existing one.

#### Load Tracings ›

Imports of neuronal reconstructions from multiple sources, including:

- **Local Files** *Guess File Type...* (attempts to detect the format automatically), *JSON...*, *NDF...* ([NeuronJ](/plugins/neuronj) data format), *Neurolucida XML...* ([MBF Bioscience](https://neuromorphological-file-specification.readthedocs.io/) format. Both tree structures and markers are imported, with markers loaded as [bookmarks](#bookmarks-tab)), *[SWC](/plugins/snt/faq#what-is-a-swc-file)...*, *[TRACES](/plugins/snt/faq#in-which-format-should-i-save-my-tracings-traces-or-swc)...*, and *Directory or Zip of SWCs...* (bulk import of all the SWC files of a folder or zip archive)

- **{% include bc path='Remote Databases' %}** Import of neuronal reconstructions from [FlyCircuit](http://www.flycircuit.tw/), [InsectBrain](https://insectbraindb.org/app/), [MouseLight](https://ml-neuronbrowser.janelia.org/), and [NeuroMorpho](http://neuromorpho.org/).

- **Remote URL...** Imports a reconstruction file from a web address

{% include img align="center" src="/media/plugins/snt/snt-swc-prompts.png" caption="Prompts for importing and exporting SWC files" %}

{% capture dnd %}
All SNT dialogs (including the _Neuroanatomy Shortcut Window_ support drag-and-drop: E.g., you can import SWC files just by dragging and dropping them either into the main SNT dialog or the Path Manager.
{% endcapture %}
{% include notice icon="info" content=dnd %}

<span id="load-demo-dataset"></span>

#### {{ crop }} Load Demo Dataset/Tutorial...

{% include img src="/media/plugins/snt/load-demo-dialog.png" align="right" width="300px" %}
Loads a demo dataset (a tracing image, a reconstruction, or both), or a tutorial. Use this to familiarize yourself with the software, explore [Walk‑throughs](/plugins/snt/walkthroughs), and to create [Minimal reproducible examples](https://en.wikipedia.org/wiki/Minimal_reproducible_example) when reporting problems. The bottom part of the dialog describes each dataset including source, citation, and DOI (when available). Note that while some of the data is bundled with SNT, the majority of the datasets is downloaded from remote servers (internet connection required).

#### {{ crop }} Load Labels (AmiraMesh)...

This option assumes you are tracing on the same spatial coordinates of an annotated neuropil for which compartments have been segmented (*labeled*) and stored in an [Amira](https://amira.zib.de/) labels file. Once loaded, SNT will report the name of the compartments in the ImageJ status bar when hovering over the image.

#### Save Tracings...
Saves all paths to a TRACES file. Shortcut: {% include key key='ctlcmd|S' %}

#### {{ crop }} Save Tracings &amp; Open Next Image
When an image is loaded the program also checks if there are other images in the same directory. This command saves current tracings alongside the image file, then loads the next image (alphabetically) in the same folder. This facilitates tracing multiple images. Note that only file extensions in _Next/Prev image: suffix filter_ in the [Additional Options...](#misc) prompt are considered (default is ".tif", ".tiff"). Shortcut: {% include key key='ctlcmd|Shift|O' %}

#### {{ crop }} Save Tracings &amp; Open Previous Image
Similar to [Save Tracings &amp; Open Next Image](#save-tracings--open-next-image): Saves the tracing in the same directory, then loads the previous image in the same folder. Shortcut: {% include key key='ctlcmd|Alt|O' %}

#### Save Tracings As...
Saves all traced paths to a new TRACES file.

#### Export As SWC...
Exports all traced paths in the SWC format. Note that it is also possible to export subsets of paths using the [Path Manager](#path-manager).

#### Save Tables &amp; Analysis Plots...
Allows saving of any measurements and plots generated by analysis commands. Tables are saved in the {% include wikipedia title="Comma-separated values" %} file format.

{% capture workspace_tip %}
SNT organizes backups and sessions under a dedicated **workspace directory** (`~/SNT-workspace/` by default).
Using a workspace keeps all tracing-related files in one predictable location, makes it easy to recover from mistakes, and allows you to resume where you left off between sessions.
The workspace location can be set/revealed by clicking on the workspace icon in the [status bar](#status-bar).
{% endcapture %}
{% include notice icon="info" content=workspace_tip %}

#### Backup Tracings
Saves a timestamped copy of the current tracings to the `backups/` subfolder of the active workspace.
Unlike {% include bc path='File|Save Tracings|Save' %} ({% include key key='ctlcmd|S' %}), which overwrites the working file, this command always creates a new, uniquely named file. Use it at meaningful milestones, e.g., before making structural edits you may want to undo. Shortcut: {% include key key='ctlcmd|Shift|S' %}

#### Revert to Backup...

Presents a list of previously created backups and replaces the current tracings with the selected one, allowing you to go 'back in time'.
To use this feature:
{% include img src="/media/plugins/snt/snt-recover-from-snapshot.png" align="right" width="300px" %}

1. Trace one or more paths
2. Save them to a local file using {% include key key='ctlcmd|S' %} ({% include bc path='File|Save Tracings|Save' %})
3. Keep tracing paths. When pertinent, press {% include key key='ctlcmd|Shift|S' %} ({% include bc path='File|Backup Tracings' %}) to save current progress to a timestamped backup file
4. Reinstate progress from backed up data using {% include bc path='File|Revert to Backup...' %}, which allows you to go 'back in time'

#### Manage Backups...

Offers ways to manage and inspect backups, with options to delete older backups.

#### Save Session...

Saves the current tracing effort (paths, [bookmarks](#bookmarks-tab), [curation thresholds]((./curation#curation-assistant)) [notes](#notes-tab), charts, tables, and any available ROIs (e.g., from [delineations](#delineations-tab)) as a named _session_ in the `sessions/` subfolder of the active workspace.

#### Restore Session...
Restores a selected section, reopening the associated tracings, [bookmarks](#bookmarks-tab),  [curation thresholds]((./curation#curation-assistant), [notes](#notes-tab), and [ROIs](#delineations-tab).

#### Reveal Directory
Convenience shortcuts to open common directories (scripts, backups, folder of image being traced, etc.) in the native file explorer. Entries include: *Current Workspace*, *Change Workspace...* (prompts for a new workspace directory), *Backup(s)*, *Sessions*, *Cache*, *Current TRACES File*, *Image Being Traced*, *Last Accessed Folder*, *Secondary Layer Image*, and *Fiji Scripts*.

#### Send to TrakEM2
Sends current paths to [TrakEM2](/plugins/trakem2/) instances attached to SNT.

#### Reset and Restart...
Resets all preferences and restarts SNT using default options. A prompt allows choosing whether SNT restarts in *Standard Mode* or in [SNT Stream](./snt-stream) mode. It is recommended to reset SNT after a major version release.

#### Quit
Exits the program.

### Auto-trace ›

Lists commands for automated reconstruction and feature detection, grouped under the *Guided*, *Interactive Tracing*, *Interactive Detection*, and *Batch Processing* section headers. See [Auto-tracing](/plugins/snt/auto-tracing) for details.

#### Guided Auto-trace...
Opens a wizard that reconstructs neurons by walking through data check, example paths, training, region selection, and tracing. See [Auto-tracing](/plugins/snt/auto-tracing#guided-auto-trace) for details.

#### Guided Feature Detection...
Opens a wizard that helps choosing and running the detector for a given feature: somas, tips, tufts, roots, or swellings/maxima. Detected features are added as [seeds](/plugins/snt/seeds) (probabilistic detections) to the [Seeds tab](#seeds-tab).

#### Intensity Image (Single Cell)...
Runs fully automated tracing of a single cell directly from an **intensity (grayscale) image** already open in SNT, or from a secondary image layer (no binarization required). See [Autotracing › Grayscale Images](/plugins/snt/auto-tracing#intensity-images) for details.

#### Intensity Image (Multiple Cells)...
Runs automated tracing of **multiple cells** in a single intensity image. Automatically detects all soma locations, then traces each cell independently using exclusion masks to prevent territory overlap. See [Auto-tracing › Multiple Cells](/plugins/snt/auto-tracing#multiple-cells) for details.

#### {{ stream }} Region (Select in Viewer)...
Draws a region on the data displayed in the Big Data Viewer (BDV) or Big Volume Viewer (BVV), loads it into memory, and opens the automated tracing prompt for it. See [Materialized Regions](./snt-stream#materialized-regions).

#### Segmented Image...

Runs fully automated tracing on a segmented image that is already open. A segmented image can be a binary mask or a thresholded image, where background pixels have been set to zero. See [Auto-tracing › Segmented Images](/plugins/snt/auto-tracing#segmented-images) for details.

#### Detect Soma(s)...
Standalone tool for automatic soma/root detection in neuronal images, and can export results as a path node or ROI (point, contour, circle) for annotation or seeding autotracing. Options include:

- **Scope** Whether to detect only the single brightest/largest soma or all somata in the image. When detecting all somata, additional filtering parameters become available

- **Output type** How results are exported: as a _Single-node path_ (for seeding autotracing), _Point ROI_, _Area ROI_ (contour from thresholding), or _Circular ROI_ (circle with EDT-derived radius)

Remaining options are described in [Auto-tracing › Soma Detection](/plugins/snt/auto-tracing#soma-detection). To add somas as [seeds](/plugins/snt/seeds), use *Guided Feature Detection...* or the [Seeds tab](#seeds-tab).

#### Detect Features (Advanced)...
Switches to the [Seeds tab](#seeds-tab), from which all detectors (somas, tips, tufts, roots, swellings, and maxima) can be run directly.

#### Intensity Image File(s) (Single Cell)...
Batch-capable variant that loads intensity images from a **file** or **directory**, traces a single cell per image using GWDT autotracing, and exports reconstructions as SWC files. Parameters are entered manually (see [Intensity Image (Single Cell)...](#intensity-image-single-cell) to learn them). See [Auto-tracing › Grayscale Images](/plugins/snt/auto-tracing#intensity-images) and [Batch Processing](/plugins/snt/auto-tracing#batch-processing) for details.

#### Intensity Image File(s) (Multiple Cells)...
Batch-capable variant that loads intensity images from a **file too large to be loaded into memory** (e.g., an OME-ZARR, or .IMS file) or **directory**, detects all soma locations, and traces each cell independently using GWDT autotracing with exclusion masks. Results are exported as SWC files (one per detected cell). Parameters are entered manually (see [Intensity Image (Multiple Cells)...](#intensity-image-multiple-cells) to learn them). See [Auto-tracing › Multiple Cells](/plugins/snt/auto-tracing#multiple-cells) and [Batch Processing](/plugins/snt/auto-tracing#batch-processing) for details.

#### Segmented Image File(s)...

Batch-capable variant that loads segmented images from a **file** or **directory**, traces each image, and exports the resulting reconstructions as SWC files. Parameters are entered manually (see [Segmented Image...](#segmented-image) to learn them). See [Auto-tracing › Segmented Images](/plugins/snt/auto-tracing#segmented-images) and [Batch Processing](/plugins/snt/auto-tracing#batch-processing) for details.

### Analysis ›

Lists commands that operate on complete cells (analyses operating on selected paths or sub-cellular structures are listed in the [Path Manager](#path-manager)'s *Analyze* menu). Commands are grouped under the *Measurements*, *Morphometry*, *Frequency Analysis*, *Atlas Annotations*, and *Visualization* section headers.

#### Measure...

Provides a comprehensive selection of measurements to apply to one connected component (i.e., rooted tree structure) from the Path Manager. See [Analysis › Measurements](/plugins/snt/analysis#measurements) for details.

#### Quick Measurements

Shortcut for running {% include bc path='Measure...' %} with common metrics.

#### Sholl Analysis.../Sholl Analysis (by Focal Point)...

*Sholl Analysis...* runs the analysis using pre-defined focal points. *Sholl Analysis (by Focal Point)...* displays instructions on how to start the analysis from a specific node: right-click near a node and choose *Sholl Analysis at Nearest Node* from the [contextual menu](#image-contextual-menu). See [Analysis › Sholl Analysis](/plugins/snt/analysis#sholl-analysis).

#### Strahler Analysis...

See [Analysis › Strahler Analysis](/plugins/snt/analysis#strahler-analysis).

#### Root Angle Analysis...
See [Analysis › Root Angle Analysis](/plugins/snt/analysis#root-angle-analysis).

#### Persistent Homology...
See [Analysis › Persistent Homology Analysis](/plugins/snt/analysis#persistent-homology).

#### Convex Hull...
See [Analysis › Convex hull Analysis](/plugins/snt/analysis#convex-hull-analysis).

<span id="compare-reconstructionscell-groups"></span>

#### Compare Arbors/Cell Groups...
Allows morphometric comparisons of two single reconstruction files or multiple groups of reconstruction files (including statistical reports and two-sample t-test/one-way ANOVA analysis). Color-coded montages of analyzed groups can also be generated. See [Comparing Reconstructions](/plugins/snt/analysis#comparing-reconstructions) for details.

#### Path-based ›
Lists *Path Order Analysis* and *Path Properties: Export CSV...*. See [Analysis › Path-based Analysis](/plugins/snt/analysis#path-based-analysis).

#### Cell-based Distributions...
Computes frequency histograms for measurements of complete arbors. Same as {% include bc path='Path Manager|Analyze|Frequency Analysis|Cell-based Distributions...' %}, see [Frequency Analysis](#frequency-analysis-).

#### Two-Dimensional Histograms...
Computes distributions of two-dimensional (bivariate) data. Same as {% include bc path='Path Manager|Analyze|Frequency Analysis|Two-Dimensional Histograms...' %}, see [Frequency Analysis](#frequency-analysis-).

#### Annotation Graph...
Creates flow plots and Ferris-wheel diagrams from annotated trees (e.g., MouseLight data). See [Analysis › Annotation Graphs](/plugins/snt/analysis#annotations-graphs).

#### Brain Area Frequencies...
Distribution analysis of projection patterns across brain areas. See [Analysis › Atlas-based Analysis](/plugins/snt/analysis#atlas-based-analysis).

#### Ontology Browser...
Opens a standalone reference window for browsing brain-region ontologies (currently Allen CCF and Drosophila FBbt). The browser is intended for quickly looking up an acronym or ID while tracing or analyzing data.

The browser is shared across ontology-aware features in SNT, including the [Reconstruction Viewer](/plugins/snt/reconstruction-viewer)'s atlas navigator and the [Delineations tab](#delineations-tab) when using atlas annotations.

#### Cell-based Color Mapping...
Color codes complete arbors using connectivity-dependent metrics. Same as {% include bc path='Path Manager|Analyze|Color Mapping|Cell-based Color Mapping...' %}, see [Color Mapping](#color-mapping-).

#### Create Dendrogram
Generates a Dendrogram plot of a connected component (i.e, one rooted tree structure in the Path Manager). See [Analysis › Graph-based Analysis](/plugins/snt/analysis#graph-based-analysis) for details.

#### Create Figure...

<img align="right" src="/media/plugins/snt/snt-create-figure.png" title="Create Figure... prompt" width="350px" alt="Create Figure... prompt" />
Creates multi-panel figures from chosen reconstructions, according to the following options:

- **Style**: Whether cells should be rendered in a single pane or in a multi-panel montage with 1 cell per pane. This option is only available when multiple cells exist
- **Type**: Whether the illustration should be a bitmap image (typically rendered at 1micron per pixel); a scalable graphics 2D image (see [Reconstruction Plotter](#reconstruction-plotter)), or an interactive 3D scene (see [Reconstruction Viewer](/plugins/snt/reconstruction-viewer))
- **View**: The display plane of the scene: XY (the default), XZ, or ZY. This option pertains only to static 2D scenes
- **Positioning**: Whether reconstructions should be rendered under the original coordinates, or whether every cell in the scene should be translated to a common xyz coordinate (0,0,0). This option is only available when multiple cells exist
- **Rotation**: Whether cell(s) should be rotated to a _guessed_ 'vertical' position. Options include:
  - _None_: No rotation is performed
  - _Longest geodesic_: Assumes the longest shortest path in the arbor reflects its overall orientation. May be best suitable for polarized architectures (e.g., dendrites of pyramidal cells)
  - _Tips_: Assumes the vector defined by the soma and the centroid of all tips in the arbor reflects its overall orientation. May be best suitable for symmetrical or radial architectures (e.g., dendrites of starburst amacrine cells)

<div align="center">
  <img src="/media/plugins/snt/snt-create-figure-demo.gif" title="Create figure: 3D (interactive) multi-panel montage" width="60%" alt="Create figure: 3D (interactive) multi-panel montage" />
</div>

<span id="plotter"></span>

#### Reconstruction Plotter...

_Reconstruction Plotter_ is a whole-purpose 2D viewer for neuronal reconstructions by plotting 2D projections of traced paths. Its major ability is to produce publication-quality (vector-based) renditions of neuronal reconstructions. A control panel  allows for adjustment of the spatial orientation of the tracing. By default, the plot is monochrome. If paths are assigned color tags, or the structure has been color-coded  use {% include bc path='Actions|Render final (colorized) plot' %} from the control panel to render a (static) plot with color-mapped paths, with the final orientation matching that of the dynamic plot. Features (accessed via plotter's contextual menu) include:
<img align="right" src="/media/plugins/snt/snt-reconstruction-plotter.png" title="Reconstruction Plotter overview" width="50%" alt="Reconstruction Plotter overview" />
- Dark/light theme
- Customization controls for font, axes, etc.
- Export as PDF or SVG (vector graphics)
- Color legends when color mappings are present
- Can be combined in multi-panel viewers (mainly via scripting)

#### More in Path Manager...
Opens the [Path Manager](#path-manager) and reveals its *Analyze* menu, which lists analyses that operate on selected paths or sub-cellular structures.

### Scripts›

Lists bundled and local scripts, and provides access to script-authoring tools, including SNT's [Script Recorder](/plugins/snt/scripting#script-recorder). Commands are grouped under the following section headers. See [SNT: Scripting](/plugins/snt/scripting) for details:

- **Templates** Bundled scripts, organized by category (`Analysis`, `Batch`, `Big_Data`, `Render`, `Skeletons_and_ROIs`, `Spines_and_Varicosities`, `Time-lapses`, `Tracing`, and `Misc`)

- **Learn** *Demos* (teaching examples: save your work before running a demo mid-tracing) and *Recipes*

- **All Scripts** *Full List* of scripts, and *Reload Scripts...*, which rescans the scripts directory for newly added scripts

- **Develop** Script-authoring tools: *New Script* (*From Boilerplate...* creates a script in BeanShell, Groovy, or Python (Jython) from a template, and *From Clipboard...* creates one from the contents of the clipboard), *REPL* (a terminal to run and evaluate code in real time), and *Agentic Scripting* (tools for scripting SNT with AI coding agents: *API Lookup*, *Inspect Session*, *Download Agent Skill...*, and *Agentic Script Help*)

- **Record... (Experimental)** Opens the Script Recorder

- **About SNT Scripts...** Describes how the list of scripts is populated

### View›

Contains commands for organizing tracing views on screen, plus commands for displaying cached data used for computation of paths. Commands are grouped under the *Windows* and *Views* section headers:

- **{% include bc path='Arrange Dialogs' %}** Resets the on-screen positions of dialogs and widgets.

- {{ crop }} **{% include bc path='Arrange Tracing Views' %}**  Resets the on-screen positions of tracing views.

- **{% include bc path='Toggle Fiji Console' %}** Toggles the visibility of Fiji's Console. The console displays errors and exceptions as well as informational messages when _Debug mode_ is activated.

- {{ crop }} **{% include bc path='Hide Tracing Views' %}**  Allows toggling of the visibility of the three orthogonal view tracing panes (XY, ZY, XZ) as well as the BDV, BVV, and Legacy 3D Viewer windows.

- {{ crop }} **{% include bc path='Display Secondary Image' %}** Displays the cached filtered image being used as secondary tracing layer.

### Help›

Lists the Command Palette, followed by commands for troubleshooting, learning, and exploring SNT, grouped under the *Troubleshoot*, *Learn*, *Develop*, and *Explore* section headers.

##### Command Palette

{% include img src="/media/plugins/snt/command-palette.png" align="right" width="450px" %}
The Command Palette is the fastest way to access actions and discover their respective shortcuts:

1. Press {% include key keys='ctlcmd|Shift|P' %} in either SNT or [Reconstruction Viewer](/plugins/snt/reconstruction-viewer)
2. Start typing to filter actions, scripts and available commands
3. Press {% include key keys='up' %} or {% include key keys='down' %} (or use the  {% include key keys='mouse wheel' %}) to select a command
4. Press {% include key keys='Enter' %} to run it. If the <i>Reveal</i> button is toggled, the widget associated with the command (button, menu, etc.) is highlighted. This allows you to locate an entry in the GUI.

By default, commands and actions are filtered using approximate string matching. Exact matching can be enabled by toggling the _Match Case/Whitespace_ buttons. Press the <i>Pin</i> button to display the Command Palette above all windows. Press the <i>Auto-Hide</i> button to keep the Palette open after running a command.

The remaining commands are:

- **Troubleshoot** [*Run SNT Doctor...*](#run-snt-doctor) (checks memory, compute, graphics, disk, network, and the SNT installation), *FAQs*, *Known Issues* (SNT's issue tracker), and *Ask a Question* (the [Image.sc Forum](https://forum.image.sc/tag/snt))

- **Learn** Links to documentation pages: *Main Documentation Page*, *User Manual*, *Analysis*, *Auto-tracing*, *Big Data*, *Reconstruction Viewer*, *Complementary Tools*, *List of Shortcuts*, *Screencasts*, and *Walkthroughs*

- **Develop** Links to developer resources: *Java API*, *Python API (PySNT)*, and *Scripting Documentation*

- **Explore** *Computational Neuroanatomy*, *Implemented Algorithms*, *Release Notes*, and *SNT Manuscripts*

- **About SNT...** Displays SNT's About dialog, which includes a _Run SNT Doctor..._ button

##### Run SNT Doctor...

The SNT Doctor reports what the current computer can be expected to handle, and is the first thing to run when SNT is slow, a 3D viewer misbehaves, or something fails. It is also available from the About dialog, and from notices that SNT displays when it detects a likely cause (e.g., insufficient memory). It runs a series of checks, each reported as _OK_, _Limited_, _Unavailable_, _Failed_ or _Unknown_, together with a tip on how to address the finding when there is one. A status other than _Unknown_ is only assigned when there is an objective cause (e.g., software OpenGL rendering, heap well below the computer's RAM). The checks cover:

- **Java** and **Launcher**: Java version and architecture, and how Fiji was started
- **Memory** and **Compute**: Memory available to Fiji/SNT and the largest image that can comfortably be processed, and the number of cores and threads
- **Graphics**: Whether OpenGL is available and hardware-accelerated, which determines the speed of the 3D viewers
- **Disk**: Free space and write access in the SNT workspace
- **Network**: Whether online resources (demo images, remote datasets) can be reached
- **Updates** and **Integrations**: State of the Fiji update sites, and of optional integrations
- **Image**: Properties of the image being traced, if any, that may affect performance
- **Sanity test**: Loads a demo neuron and traces a path in a synthetic image, to confirm that core functions work

The report window then has options to attach the report to a new post on the [Image.sc Forum](https://forum.image.sc/tag/snt) or a new [GitHub](https://github.com/morphonets/SNT/issues) issue. Both require a free account. Review the report for private information (e.g., file paths) before posting.

Tip: The same checks can be run from a script using `sc.fiji.snt.util.SNTDoctor.run()`.

## Main Tab

This *home* tab aggregated widgets for tracing and frequent operations.

{% include notice icon="snt-stream" content="Some widgets that require images to be fully loaded into memory may be disabled in [Stream Mode](./snt-stream)." %}

### {{ crop }} Data Source
<span id="data-source"></span>

<img align="right" alt="SNT data source widget" src="/media/plugins/snt/snt-data-source-widget.png" width="300" />
If tracing on a multidimensional image (i.e., one with multiple channels and/or multiple time points), a particular channel/frame can be loaded into the views by selecting each and pressing the "Reload" button. By default, new values need to be confirmed in a confirmation prompt. If this is too cumbersome, the *Auto-load CT position of new paths* option automatically loads the active channel/frame when a new path is started. Note that this option may not be compatible with [secondary layers](#tracing-on-secondary-image-layer) and [Z-projection overlays](#views).

### {{ crop }} Cursor Auto-snapping
<span id="cursor-auto-snapping"></span>

**Enable Snapping** If active (the default) the cursor snaps to the brightest voxel in its vicinity (Toggling shortcut: {% include key key='S' %}). To accomplish this, SNT takes the cuboid of the specified dimensions (in pixels) centered on the current cursor position, searches quickly for local maxima in that neighborhood, and moves the cursor to that position. The Z-plane in which the maximum was found is automatically selected if the "Z" parameter is greater than 0. Noteworthy:

<img align="right" width="300" src="/media/plugins/snt/cursor-snap.png" alt="Cursor auto-snapping in 2D or 3D" title="Cursor auto-snapping in 2D or 3D" />

- This feature assumes the signal is brighter than the background as typically found in fluorescent images.

- If multiple maxima exist (e.g., when the signal is saturated), it snaps to their centroid.

- To streamline the computation: XYZ dimensions are constrained to even numbers and limited range.

- Snapping occurs in 2D (i.e., in the active plane) if Z=0.

- The XZ, ZY views are synchronized when 3D snapping is active (i.e., Z&gt;0).

- This functionality was inspired by <a href="/plugins/neuronj">NeuronJ</a>, that described it like this in its manual:
  
  > To facilitate accurate positioning of starting points, so that they are really on a neurite rather than close to one, the program carries out a local snapping operation. This means that when moving the mouse within the image, the program quickly searches in a small window around the current mouse position for the pixel that is most likely to be on a neurite.


{% include notice icon="info" content="Cursor snapping occurs in the [secondary layer](#tracing-on-secondary-image-layer) when active." %}

### Interactive Tracing
<span id="auto-tracing"></span>

<img align="right" width="450" src="/media/plugins/snt/snt-interactive-tracing.png" alt="Interactive-tracing options" title="Interactive-tracing options" />
- {{ crop }} **Enable A\* search algorithm** By default, SNT uses the {% include wikipedia title="A* search algorithm" text="A* search algorithm" %} to automatically trace paths between two manually selected points. To manually place nodes along a path, toggle this feature off. Note that it is also possible to enable other built-in algorithms or algorithms provided by external SNT add-ons. Current options include:

- **A\* search**: Canonical and proven implementation of the historic algorithm, ported from [Simple Neurite Tracer](/plugins/snt/faq#what-is-the-difference-between-snt-and-simple-neurite-tracer)

- **NBA\* search (New Bidirectional A\*)**: [Newer implementation](https://repub.eur.nl/pub/16100/ei2009-10.pdf) of A* expected to be faster than original but not as thoroughly tested

- **Fast marching**: Provided by [Tubular Geodesics](/plugins/snt/tubular-geodesics), an external SNT add-on
  
#### Algorithm Settings

 Independently of the algorithm used, the algorithm drop-down menu in this pane provides options to tweak the performance, accuracy and efficieny of the computations involved in the search. These include:
  
- **Data structure** {{ crop }} Defines how data is stored internally: Either _Map_ (slightly slower, but lower computation footprint), or _Array_ (slightly faster, but higher footprint)

{% include img src="/media/plugins/snt/snt-cost-function-wizard.png" align="right" caption="Not sure which cost function suits your image? Use _Cost Function Selection Wizard..._ to compare all variants on a representative neurite segment: Each variant's candidate path is overlaid on a cropped view of the source image so you can pick the most suitable. The wizard accepts either a short traced path, a Path Manager selection, or (in-memory images only) a multi-point ROI (2+ points) as the probe segment" width="450px" %}

- **Cost Function**  Interactive tracing algorithms aim to find a path to the destination node under the smallest _cost_ of deviating from the signal along a neurite. A successful search between two points is thus the _cheapest_ path with the least deviations. This is implemented through a _cost function_ in which voxels along a neurite are assigned lower costs, while voxels outside the neurite are assigned higher costs or penalties. SNT implements several _cost functions_, namely:

  - **Reciprocal of Intensity** The default, robust under a wide range of conditions
    
  - **Difference of Intensity** Fast on images with right-shifted histograms (mean >> 0)
    
  - **Difference of Intensity Squared** (Usually) Faster flavor of _Difference of Intensity_
    
  - **Probability of Intensity** Fast, specially on noisy images. To be used with 'Real-time statistics' (see below)
 
- **Image Statistics** Successful cost functions rely on _a priori_ understanding of the image (simpler cost functions may only require access to the image minimum (dimmest intensity) and maximum (brightest intensity), but many others may need access to the image's mean, standard deviation, etc.). Options include:
    
  - **Compute Real-Time** The default. Image statistics are computed during _each_ interactive tracing operation, along a bounding-box defined by the start and end points of the search
    
  - **Specify Manually** Advanced option for users with a quantitative understanding of the image. Searches may consider pixels outside neurites when maximum in over-estimated, and may take significantly longer when it is under-estimated, since each pixel will carry a greater-than-reasonable cost
    
  - **Compute Now For Whole Image** Statistics are computed once for the whole image (may take a while for large images) and stored in memory. If enough RAM is available this _may_ speed up searches. Although in real-word usage any speed-gains relatively to _Compute Real-Time_ seem negligible on modern hardware

- {{ crop }} **Tracing Mode** Allows toggling between _Standard_ (the default) and _Live Preview_. In _Live Preview_ (also known as "rubber band" tracing), the path to the cursor position is continuously displayed as you move the mouse. Note that this option is only recommended for 2D images

### Tracing on Secondary Image (Layer)

<span id="tracing-on-secondary-image"></span>
<img align="right" width="450" src="/media/plugins/snt/snt-secondary-layer-menu.png" alt="Secondary layer controls" title="Secondary layer controls" />
This is one of SNT's most advanced and useful features. The [default tracing algorithm](#interactive-tracing) provides an immediate way to detect structures by their likelihood of *belonging* to a tube-like structure (such as a neurite). However, it is just _one_ approach for "tube-like" classification. What if your data requires different filtering?, or you want to experiment with other approaches?, or the perfect processing algorithm for your images is not yet available in SNT?

*Tracing on Secondary Layer* is the answer to these questions: It allows you to feed SNT with a pre-processed image on which the A\* star search will operate. Because this option can be toggled at will, it becomes a secondary _layer_ for interactive tracing: E.g., you may decide to trace certain neurites on the original image, while tracing other neurites on the secondary layer.

For the most part, the secondary layer remains hidden because feedback on the path search is always provided in the original image. When RAM is not limited, one can ping-pong between _secondary_ and _original_ image simply, by pressing {% include key key='L' %}, the shortcut for the _Trace/Fill on Secondary **L**ayer_ checkbox. Here are some specific usages for this feature:

- **Frangi *Vesselness* filtering** For certain datasets [Frangi](/plugins/frangi) filtering  is quite effective at enhancing tubular structures. However, it is more computation intensive, and thus, less suitable to be adopted by "compute-as-needed" approaches. Thus, Frangi-filtering can be computed once for the whole image, and the result loaded as secondary layer

- **Image Processing at multiple scales** Consider a structure formed simultaneously by very thick and very thin processes (e.g. axons and dendrites). To trace structures of variable diameters more effectively, one could pre-filter a copy of the current image at multiple scales, and load the result as _secondary layer_

- **Probability maps (p-maps)** Probability maps of classified images generated by [machine learning](./machine-learning) may not be 100% accurate. We find that, in many cases it is more effective to use p-maps as secondary layers, rather than attempting fully automated p-map reconstructions that typically require time-consuming _post-hoc_ corrections

#### Creating Secondary layers

<img align="right" width="400" src="/media/plugins/snt/snt-secondary-layer-wizard-prompt.png" alt="Secondary layer wizard" title="Secondary layer wizard" />

Secondary layers are created/load using the "Layers" drop-down menu in the _Interactive Tracing_ panel. The most common way to create a new layer is by calling the _Secondary Layer Creation Wizard_:

The wizard needs two types of information from the user: The type of filtering operation and the size(s) (scale(s)) of the structures being traced, which control the spatial scale of the filter (known as σ). For _Spectral Similarity_, σ values are replaced by a reference color vector (see details below).

- **Filter** The filtering operation, including *Tubeness*, *Frangi*, *Gaussian blur*, *Median*, and *Spectral Similarity*:
  
  - **Tubeness** This corresponds to the _Hessian-based analysis_ of older SNT versions. This filter enhances tube-like structures in the image, using an improved [Tubeness](/plugins/tubeness) approach, modified to support multiple scale(s)
  
  - **Frangi vesselness** A proven and consistent strategy for filtering tube-like structures. Described in [Frangi](/plugins/frangi)
  
  - **Gaussian blur** Filter for noise removal, capable of gentle smoothing with some ability to preserve neurite edges, specially under small σ values.
  
  - **Median** Filter for noise removal able to preserve neurite edges. Note that _Median_ accepts only one σ value, i.e., a single scale.
  
  - **Spectral Similarity (Brainbow / Multichannel)** A filter designed for multichannel images in which neurites are labeled by multiple fluorophores such as Brainbow data. Instead of enhancing structural features, it computes how well each voxel's color (channel-intensity vector) matches a reference color derived from traced paths. The output combines cosine similarity (directional match) with an intensity factor (brightness match), producing a scalar map in [0, 1] where high values indicate voxels matching the target neuron's spectral signature. This filter does not require σ values: the _Scale(s)_ field is automatically set to "unused". See _Scale(s)_ below for how to define the reference color.

{% include notice icon="snt-stream" content="Filters that require the entire image to reside in memory require a [materialized region](./snt-stream#materialized-regions) when in [Stream Mode](./snt-stream)." %}

- **Scale(s)** Also known as _sigma(s)_ (σ). These should reflect average radii of the structures being traced. If smaller values are specified, the filter becomes more sensitive to noise. Larger values on the other hand, make the filtering operation less sensitive to local shape characteristics. There are two ways to select this values:
  
  - **Select visually...**: The wizard will prompt you to click on a representative region of the image which has a meaningful structure. Once you click there, a preview palette is generated showing increasing values of σ (from top-left to bottom-right) applied to that region of the image. Select the suitable scales
  
  - **Estimate programmatically...**: This allows automated estimation of radii across the image, which can inform the choice of scale(s). The only parameter required is *Dimmest intensity (approx.)*: Pixel values below this value are treated as background when computing thicknesses. Use -1 to adopt the default cutoff value (half of the image max). After pressing *OK*, a color-mapped image (based off local radius) and a histogram showing the distribution of radii across the image are shown. The histogram can be used to validate values chosen _visually_ in the preview palette.
    
    NB: Analysis is performed via the *Local Thickness (complete process)* plugin ({% include bc path='Analyze|Local Thickness|Local Thickness (complete process)' %} in Fiji's menu bar).
  
  NB: When _Spectral Similarity_ is selected, σ values are not applicable and the _Scale(s)_ field is set to "unused". Instead, the wizard needs a reference color vector. The button label changes to _"Now Select Path(s) Defining Avg. Color"_, and it operates in two modes: (1) Select one or more paths in the Path Manager, then press _Run_: the average color is computed from the selected paths. (2) Press _"Estimate Programmatically..."_ to compute the average color from all paths currently in the Path Manager. In both cases, the per-channel average intensities are displayed for verification before the similarity map is computed.

NB: The wizard also allows you to use a backup copy of the image being traced as secondary layer. This is only useful if you intend to modify the original image during a tracing session, but want to have convenient access to the initial image at a later time.

<div align="center">
 <img  width="900" src="/media/plugins/snt/snt-secondary-layer-wizard.png" alt="Secondary layer wizard previewers" title="Secondary layer wizard previewers" />
<br>
<b>Secondary Layer Wizard</b>.<br>
<b>Left</b>:  Visual selection of filtering kernel(s) using the <i>Pick Sigma(s)</i> palette. The palette features its own offline manual accessible by pressing <i>H</i> or <i>F1</i>. <b>Right</b>: Programmatic estimation of radii across the whole image using <i>local thickness</i>.
</div>
<br>

{% include notice icon="snt-stream" content="The _Pick Sigma(s)_ palette is initialized differently in [Stream Mode](./snt-stream): Rather than clicking on a representative structure in the image canvas, activate BDV/BVVV, navigate to a representative structure, hover over it, then press 'P' (Mnemonic: _<u>P</u>ick structure_)" %}


#### Loading Secondary layers

The "Layers" drop-down menu in the _Interactive Tracing_ panel also allows for importing secondary images processed elsewhere: Either from a file or an image already open in Fiji.  See the [Generating Filtered Images](/plugins/snt/walkthroughs#generating-filtered-images) walkthrough for more details.

The same menu also provides options to import a [Labkit/Weka](./machine-learning) model. In this case the model is applied to the image being traced, and the resulting 'p-map' is loaded as secondary layer.


### Computation Settings
This widget reports current settings (cost function, image statistics, etc.). Report can be copied to the clipboard, or logged to the [Script Recorder](./scripting/#script-recorder).


### Path Display Filters
<span id="filters-for-visibility-of-paths"></span>

<img align="right" alt="SNT path visibility filters" src="/media/plugins/snt/path-visibility-filters.png"  width="300" />
By default, all the nodes of a path are projected onto the current Z-slice. This is useful to see how much has been completed and gives a sense of the overall structure of the reconstruction. However, SNT provides three additional visibility options for paths:

1. {{ crop }} **Only selected paths (hide deselected)** Only show paths that have been manually selected in the Path Manager or with the {% include key key='G' %} key ({% include key keys='Shift|G' %} to select multiple paths).

2. {{ crop }} **Only nodes within {x} nearby Z-slices** Only highlight nodes within {x} number of Z-slices on either side of the current slice. The projected skeletons of all paths remain visible.

3. **Only paths from active channel/frame** If tracing on a multichannel image or an image with a time axis, only show paths from the active channel or frame.

Any combination of these options may be toggled simultaneously. Note that these options do not apply to [Rec. Viewer](/plugins/snt/reconstruction-viewer) and [sciview](/plugins/sciview), and some filters may be disabled in [Stream Mode](./snt-stream).


### Default Path Colors

<img align="right" src="/media/plugins/snt/cmyk-color-model.png" alt="CMYK color selection UI" title="CMYK color selection UI" width="300" />
By default, finished paths are colored by their selection status (only selected paths can be edited, or extended). The default colors are <font color="#00FF00">Green</font> (selected paths) and <font color="#FF00FF">Magenta</font> (deselected). Default colors can be customized by pressing the respective button in the widget . For customizing unconfirmed and temporary paths, see the *Colors* option in the [UI Interaction](#ui-interaction) widget.

**Enforce default colors (ignore color tags)** If active, SNT will force all paths to conform to the default "Selected" and "Deselected" color buttons.
Any custom color tags will be ignored until the option is toggled off. Note that this options does not apply to [Rec. Viewer](/plugins/snt/reconstruction-viewer) and [sciview](/plugins/sciview).

{% capture tip %}
The [Path Manager](#path-manager) offers several ways to colorize Paths:

1. Using {% include bc path='Tag | Color' %} swatches (custom colors can be temporarily assigned to empty swatches, by right-clicking on them)
2. Using {% include bc path='Analyze|Color Mapping...' %}, providing morphometric-based [color mapping](#analyze).

<center>
  {% include img src="path-manager-color-tag" width=272 %}
  {% include img src="color-tag-result" width=158 %}
  {% include img src="color-tag-result-image" width=221 %}
</center>
{% endcapture %}
{% include notice icon="info" content=tip %}

## Options Tab

This tab aggregated widgets for advanced settings.

### {{ crop }} Views
<span id="views"></span>

<img align="right" width="300" src="/media/plugins/snt/snt-options-tab.png" alt="Options tab" title="Options tab" />
- **Overlay MIP(s) at X% opacity** Overlays the {% include wikipedia title="Maximum intensity projection" %} of the image "over" the image canvas at the specified opacity. The overlaid projection is only used as a visualization aid and is ignored by the tracing algorithms. It is rendered using the LUT of the channel currently being traced. To reload the overlay (e.g., in case the image being traced changes during a tracing session) toggle the checkbox twice.

<div align="center">
  <img src="/media/plugins/snt/op1-without-mip.png" title="OP1 demo dataset without MIP overlay" width="250" alt="Image without MIP overlay" />
  <img src="/media/plugins/snt/op1-with-mip.png" title="OP1 demo dataset with MIP overlay at 30%" width="250" alt="Image with MIP overlay at 30%" />
</div>

- **Apply zoom changes to all views** If a zoom change is applied to any one of the XY, ZY or XZ views, apply the same change to the two other views if they are open. Since in ImageJ zooming may resize the image window, you can use {% include bc path='Views|Arrange Views' %} to reset their positions

- **Invert LUT** <i class="fa fa-circle-half-stroke"></i> Convenience shortcut for inverting the LUT of tracing image. If using a display canvas, the button toggles between a white, gray, or black backgrounds

The contents of this widget changes between traditional (in-memory) images and [SNT Stream](./snt-stream). With traditional images it hosts two extra buttons:

- **Create/Resize Canvas** If using a display canvas to view reconstructions, reset its dimensions to the default.  If the tracing image has been closed, it creates a display canvas for current paths. Note that this command does not resize the actual image being traced. To do so, use ImageJ's command {% include bc path='Image | Adjust | Canvas Size...' %}

- **Display ZY/XZ views** If currently using the XY only view, display the ZY and XZ views as well.

With {{ stream }} streamed data, it includes a **[Materialize Region](./snt-stream#materialized-regions)** option that allows you to obtain in-memory portions of the streamed volume.
<span id="materialized-regions"></span>

### Temporary Paths

- **Confirm temporary segments** If active, prompts for either confirmation or denial of whether to keep an unconfirmed path segment. If inactive, automatically confirms the path segment created on each subsequent node placement after starting a path. Applies to both auto-traced and manually traced path segments. The following two settings are only toggle-able when this setting is active:
  
  - **Pressing 'Y' twice finishes path** Finish a temporary path on two successive {% include key key='Y' %} key presses.
  - **Pressing 'N' twice cancels path** Discard a temporary or unconfirmed path, including the start node, on two successive {% include key key='N' %} key presses.

{% capture finishtip%}
{% include key keys='Double Click' %} can always be use to finish a path directly.
{% endcapture %}
{% include notice icon="info" content=finishtip %}

- **Finishing a path selects it**
Whether a path should be automatically selected once finished.

- **Require 'Shift' to branch off a path**
If selected the default shortcut for branching off a path ( {% include key key='Alt|Left-click' %} ) becomes {% include key key='Shift|Alt|Left-click' %}, which avoids conflict with OS-level shortcuts (in several Linux distributions, {% include key key='Alt|Left-click' %} is a common shortcut for dragging windows around the screen).


### {{ crop }} Path Rendering
<span id="path-rendering"></span>

- **Draw diameters** Displays the stored diameter (if any) in the XY view for all existing nodes. Each diameter is drawn as a line segment with length = diameter, which is bisected by the orthogonal tangent vector to the path at that node.

<div align="center">
    <img src="/media/plugins/snt/draw-diameters-disabled.png" title="Draw diameters - disabled" width="200" alt="Draw diameters - disabled" />
    <img src="/media/plugins/snt/draw-diameters-enabled.png" title="Draw diameters - enabled" width="200" alt="Draw diameters - enabled" />
</div>

- **Assign diameter (Ctrl+mouse wheel)**
Diameter assigned to path nodes via {% include key keys='Ctrl|Mouse Wheel' %}, which adjusts the cursor size until it matches the thickness of the neurite being traced. Set it to 0 to disable this option.

- **Centerline opacity (%)**
The render opacity (in percentage) for node diameters and segments connecting path nodes.

- **Out-of-plane opacity (%)**
The render opacity (in percentage) for path segments that are above/below the active Z-plane. It is only considered when tracing 3D images and [visibility filters](#path-display-filters) are set to _Only nodes within {x} nearby Z-slices_.

- **Rendering scale** Adjusts the radius of the drawn circles representing path nodes. A path node is rendered as a circle centered at the XYZ coordinate of the point annotation. The default scale is inferred from the current zoom level.


### Misc
- **Colors** Specifies how components should be rendered, including:
  - **Canvas annotations** The label shown in the top-left corner of the views indicating the state of the UI ("Tracing Paused", "Choosing Sigma", etc.)
  - **Fills** The pixels that have been reached by the Fill search
  - **Unconfirmed** and **Temporary** paths.

- {{ crop }} **Activate canvas on mouse hovering** If active, moving the mouse cursor over any of the views automatically brings the view window into focus, allowing it to receive input.

- **Skip confirmation dialogs** If active, disables the "*Are you sure?*" prompt preceding major actions. Note that this option does not apply to irreversible actions such as deleting paths.

- **Debug mode** If active, logs detailed information about actions in the console.

- **Additional Options...** Allows setting other preferences, namely:
  - The max number of parallel threads to be used by SNT, as specified in ImageJ's {% include bc path='Edit|Options|Memory & Threads...' %}
  - Path of workspace directory
  - Suffix filter defining which extensions/ filename patterns should be considered by the [Open Next/Prev commands](#save-tracings--open-next-image)
  - Whether {% include wikipedia title="Gzip" %} compression (lossless) should be used to reduce the storage footprint of ".traces" files.
  - How single-node soma-tagged paths should be displayed in the tracing image: Either as a circular node (the default), or with a triangular shape
  - Whether the position of dialogs should be remembered across restarts
  - *Reset All Preferences...* Resets all options to their default values. A restart of SNT may be required for changes to take effect.

<span id="curation"></span>
<span id="curation-assistant"></span>

## Assistant Tab
Described in [Curation Assistant](./curation#curation-assistant).

<span id="bookmarks"></span>
<span id="bookmark-manager"></span>

## Bookmarks Tab

This tab hosts the Bookmark Manager, a utility that stores image locations to be (re)visited during tracing (e.g., a location of an ambiguous branching point or an ambiguous cross-over between two neurites). Bookmarked locations can also be used as [spine/varicosity markers](/plugins/snt/spines-varicosities#manual-annotation) or as output from the [Label Proximity Detector](/plugins/snt/spines-varicosities#label-proximity). The basic usage is as follows:

{% include notice icon="snt-stream" content="In [SNT Stream](./snt-stream), bookmarks are called _Markers_ so that they do not interfere with BDV/BVV's native bookmarks framework, but they function in the exact same way." %}

{% capture bookmarks-vs-seeds %}
**Bookmarks vs. seeds**: Bookmarks are locations that _you_ place and name by hand: they are certain, and carry only coordinates (X, Y, Z, C, T), a label, a color tag, and a display size. [Seeds](/plugins/snt/seeds) are typically produced by detectors or imported from other programs: they are _probabilistic_ candidates, with a confidence, radius, type, and source, that are meant to be filtered, curated, and used to drive [auto-tracing](/plugins/snt/seeds#using-seeds). Both tables share most of their commands, and bookmarks can be converted into seeds (see _Send to Seed Manager..._ below).
{% endcapture %}
{% include notice icon="info" content=bookmarks-vs-seeds %}

<img align="right" width="300" src="/media/plugins/snt/snt-bookmarks-tab.png" alt="Bookmarks tab" title="Bookmarks tab" />

- To create a bookmark logging the cursor's X, Y, Z, C, T coordinates:
  - With traditional images: Right-click on the image and choose {% include bc path='Bookmark Cursor Position' %} from the image contextual menu (shortcut: {% include key key='Shift|B' %})
  - With [big data](./big-data)/[SNT Stream](./snt-stream) press {% include key key='M' %}. NB: A BVV/BDV viewer opened against a regular, already-open image does not support {% include key key='M' %}: bookmark from the original image as above

- To visit a bookmarked location, double-click on its entry. The image will be centered at that position under the specified zoom in {% include bc path='Preferred Zoom Level (%)' %}. The _Go To Location..._ toolbar button zooms into a specific coordinate

- To rename an existing bookmark, select it and start typing its new label. Alternatively, use {% include bc path='Rename...' %} in the list right-click menu

- Use the toolbar's highlight toggle to display the bookmarked locations on the image (all of them, or only the selected ones)

- Use the {% include bc path='Import' %} button to load bookmarks from: 1) a CSV file, 2) Existing ROIs in ImageJ's ROI Manager, 3) Existing ROIs in the overlay of the image being traced, or 4) the workspace. Note that when loading an area ROI, the bookmark is registered at the ROI's centroid

- Use the {% include bc path='Export' %} button to save the current list to: 1) a CSV file, 2) ImageJ's ROI Manager, 3) the overlay of the active image, or 4) the workspace. Note that when images are saved as TIFF, ROIs are saved in the file's header, and automatically loaded by ImageJ when the image is open.

### Bookmarks Table Menu

{% include key keys='Right Click' %} on the table opens a menu of commands that act on the selected bookmarks (or on all of them, if none is selected). Most of its commands work as described for the [Seeds table contextual menu](/plugins/snt/seeds#contextual-menu), except that bookmarks have no confidence or source. These are:

- **Select/Deselect All**, and **Delete...**
- **Combine**: _Merge by Distance..._, _Merge Selection into One_, and _Colocalize..._ (matching bookmarks across channels within a distance threshold: useful to identify co-labeled structures in multichannel images)
- **Analyze**: _Nearest Neighbor Distribution..._
- **Table Controls**: Resize/Reset Columns, and Detach/Dock Table

Commands specific to bookmarks are:

- **Rename...** Edits the label of the selected bookmark. If several bookmarks are selected, they are all assigned a common label followed by a sequential number
- **Adjust**
  - **Tag ›**: Assigns a color tag to the selected bookmarks. _Grouping Tags..._ assigns distinct colors, either one color per entry or one color per group of matching labels. Groups can be defined by the exact label (e.g. "M1"/"M1"), a common leading token (e.g. "Soma 1"/"Soma-2" to "Soma"), or a common trailing token (e.g. "Left Soma"/"Right Soma" to "Soma"), making it easy to color-code bookmarks that follow a shared naming convention
  - **Size ›**: _Set..._, _Increase Size..._, and _Decrease Size..._ control the size used to display the selected bookmarks
- **Analyze**
  - **Sort by Distance ›**: Sorts the table by distance, either to a reference location you specify, or to the currently selected entry
- **Transfer**
  - **Send to Seed Manager...** Converts the selected bookmarks into [seeds](/plugins/snt/seeds) (source: _bookmark_), after prompting for their type (default: _tip_), radius, and confidence (default: 1). The bookmarks can optionally be removed from the list
  - **Copy snt:// Link to Selected Location** Copies a link that flies to the selected bookmark


## 3D Tab

<img align="right" width="250" src="/media/plugins/snt/snt-3d-tab.png" alt="3D tab" title="3D tab" />
This tab aggregates widgets related to 3D interaction.

### Reconstruction Viewer

This widget provides an entry point to a dedicated [Reconstruction Viewer](/plugins/snt/reconstruction-viewer) that loads all the paths currently listed in the [Path Manager](#path-manager). Note that the behavior of this dedicated viewer is slightly different from standalone viewers:

- Paths are aggregated under a common "Path Manager Contents" object

- Changes to paths performed in the Path Manager _should_ percolate in real time to the viewer. However, some operations may require manual synchronization using [Sync Path Manager Changes](./reconstruction-viewer#sync-path-manager-changes) in the [Scene Controls](./reconstruction-viewer#scene-controls) menu

- Initializing a viewer from this widget will always load the current contents of the Path Manager. To start a viewer with an empty scene, press *Reconstruction Viewer* on the [Neuroanatomy Shortcuts Window](#snt-commands) dialog

### sciview

This option assumes [sciview](/plugins/sciview) to be successfully installed. sciview is a modern replacement for the [Legacy 3D Viewer](#legacy-3d-viewer), providing sophisticated 3D visualization and virtual reality capabilities for arbitrarily large image volumes and meshes. sciview scenes support image volumes, meshes, and paths, as well as integration with [Cx3D](https://github.com/morphonets/cx3d). The latter enables simulation of neurodevelopmental processes, including neuronal growth and formation of cortical circuits. See [SNT: Modeling](/plugins/snt/modeling) for details.

### Big Data Viewer

[Big Data Viewer (BDV)](/plugins/bdv) is Fiji's reslicing browser for TB-size images. 

### Big Volume Viewer

Big Volume Viewer (BVV) is the 3D counterpart of [BigDataViewer](/plugins/bdv) capable of GPU volume rendering of images too large to fit into memory. Since v5 it is also a functional tracing canvas, and includes [Slab View](./big-data#slab-view) for restricting rendering to a thin, adjustable region of the volume. Two entry points are provided:

1. **Standard Images**: For regular, in-core images, already open in SNT, click the _BVV_ button in the 3D tab of SNT. NB: Bookmarks are still created from the original image using {% include key keys='Shift|B' %} ; {% include key keys='M' %} y marker placement is only available in [SNT Stream](./snt-stream)

2. **Large/Pyramidal Datasets**: For massive files (such as OME-Zarr), please follow the instructions in [Big Data](./big-data#getting-started). Tracing directly on such streamed datasets is handled by [SNT Stream](./snt-stream)

{% include img align="center" name="BVV integration" src="/media/plugins/snt/snt-bvv.png" caption="BVV integration" %}

### Legacy 3D Viewer

The Legacy 3D Viewer is a functional tracing canvas and allows images to be traced interactively in 3D. SNTv5 has implemented several improvements that have restored/improved functionality relatively to earlier versions. However, the legacy viewer relies on libraries that are not actively maintained and _may_ not function reliably during complex tasks. Please consider using [Big Volume Viewer](#big-volume-viewer) instead. For usage instructions, see [Tracing using the Legacy 3D Viewer](/plugins/snt/walkthroughs#tracing-in-the-legacy-3d-viewer).

<span id="delineations"></span>
<span id="delineations-manager"></span>

## Delineations Tab
<img align="right" width="300" src="/media/plugins/snt/snt-delineations-tab.png" alt="Delineations tab" title="Delineations tab" />
<img align="right" width="300" src="/media/plugins/snt/snt-notes-tab.png" alt="Notes tab" title="Notes tab" />

This tab hosts the Delineations Manager, a utility that allows measuring proportions of paths within other structures defined by ROIs or neuropil annotations (e.g., cortical layers, biomarkers, or counterstaining landmarks). Delineation analyses are described in detail in [Delineation Analysis](/plugins/snt/delineations).

## Seeds Tab
Described in [Seeded Tracing Assistant](./seeds#seeded-tracing-assistant). It lists seeds (probabilistic detections such as somas, tips, or tufts) in a table with a [contextual menu](./seeds#contextual-menu), and provides commands to [import](./seeds#importing-seeds) and [export](./seeds#exporting-seeds) seeds, [detect features](./seeds#detecting-features), and [trace from seeds](./seeds#auto-tracing-from-seeds).

<span id="notepad"></span>

## Notes Tab
This tab hosts a simple notepad allowing you to jot down notes without disrupting the tracing workflow. Notes are not stored in neither .TRACES nor .SWC files and must be saved manually. The notepad is rather simple but supports [markdown markup](https://en.wikipedia.org/wiki/Markdown), and features a dedicated toolbar for insertion of automated text, such as name and path of image being traced, current time, computation settings, etc.


## Status Bar
The status bar at the bottom of the Main Dialog displays brief messages about ongoing operations. By default, the status bar reports the image title and the CT position being traced. It also provides convenience access to utilities that are common to all SNT workflows, including:

- <i class="fas fa-lightbulb"></i> **Hints**: Displays a usage tip 
- <i class="fas fa-keyboard"></i> **List of Keyboard Shortcuts**: Displays an offline version of [keyboard shortcuts](/plugins/snt/key-shortcuts)
- <i class="fas fa-house-laptop"></i> **Workspace indicator**: Creates/Reveals the workspace directory
- <i class="fas fa-bolt"></i> **Quick Toggles**: Convenience access to common toggles (visibility filters, diameter rendering, etc.)


# Image Contextual Menu

Right-clicking on any of the tracing views will bring up a menu with various editing tools. The corresponding [keyboard shortcuts](/plugins/snt/key-shortcuts) are shown to the right of each option. The list includes:


### Grab Nearest Path {% include key key='G' %}
Selects ("<u>G</u>roups") the path closest to the mouse cursor.

### Add Nearest Path to Selection {% include key key='Shift|G' %}
Keeps appending the closest path to the existing path selection.

### Deselect Last Path {% include key key='Alt|G' %}
Removes the most recently selected path from the selection (leaving nothing selected if only one path was selected).

### Select None {% include key key='Shift|Alt|G' %}
Clears the path selection.

### {{ crop }} Lasso Select Paths
A convenience utility to select path(s) quickly. One the command is run, it is possible to draw an area ROI around the paths of interest, so that path(s) intersecting ROI boundaries can be selected. The shape of the ROI (rectangle, oval, freehand, etc.) is determined by the area ROI tool currently selected in ImageJ's main toolbar

### Hide Paths (Hold {% include key key='H' %})
Temporarily hides all paths and annotations to reveal the underlying image while held. Useful for:
- Inspecting image features obscured by dense tracings
- Verifying path accuracy against the original signal
- Taking screenshots of the unobstructed image

### {{ crop }} Path Orientation (Hold {% include key key='O' %})
Temporarily displays directional arrows along paths indicating their orientation (start→end) while held. Useful for:
- Verifying directionality when merging or connecting paths
- Checking path orientation before analysis
- Identifying the root/origin of auto-traced structures
{% include img align="right" width="320" name="contextual menu" src="/media/plugins/snt/snt-contextual-menu.png" %}

### Bookmark Cursor Position {% include key key='Shift|B' %}
Described in [Bookmarks Tab](#bookmarks-tab).

### Sholl Analysis at Nearest Node {% include key keys='Shift|Alt|A' %}
Described in [Analysis › Sholl Analysis (by Focal Point)](/plugins/snt/analysis#sholl-analysis-by-focal-point).

### {{ crop }} Click on Brightest Voxel Above/Below Cursor {% include key key='V' %}
Finds the brightest Voxel above and below the current x,y position and automatically clicks on it. If multiple maxima exist, their average positioning is used. Note that this feature assumes that neurites are brighter than the background.

### Continue Extending Path
Allows continued tracing of previously finished paths. Note only one path may be extended at a time. To extend a path: first select it, choose this option, then place additional nodes as shown in [Step-By-Step Instructions](/plugins/snt/walkthroughs#ii-pick-a-subsequent-point).

### Fork at Nearest Node {% include key keys='Alt|Left Click' %}
Creates a fork point at the node closest to the mouse cursor. Once a fork point is made, the branch may be extended as described in [Step-By-Step Instructions](/plugins/snt/walkthroughs#branching-start-a-path-on-an-existing-path). Note that the shortcut can be set to {% include key keys='Shift|Alt|Left Click' %} in the [Options tab](#temporary-paths).

### Undo Last Segment {% include key key='Z' %}
Removes the last segment from the temporary path.

### Finish Path {% include key key='F' %}
Finishes the temporary path. Note that a path can always be finished by {% include key key='double click' %}

## Edit Mode {% include key keys='Shift|E' %}
Pressing *Edit Mode*, selects the nearest path for editing, unlocking the edit options. When *Edit Mode* is active, moving the mouse cursor along the path will highlight the nearest node with a crosshair icon and synchronize the current Z-slice to the location of that node. Note that the ability to create new paths is temporarily disabled when in *Edit Mode*. For brush-based editing of multiple nodes at once, see [Paint Mode](#paint-mode-p) below.

### {{ crop }} Bring Active Node to Current Z-plane {% include key key='B' %}
Moves the active node to the active Z-plane. Note that the translation is only done in Z. XY positions are unchanged.

### Connect To (...) {% include key key='C' %}
<img align="right" src="/media/plugins/snt/snt-connect-to.png" alt="Connect To..." title="Connect To..." width="375" />

Connects two paths under a parent-child relationship. To connect paths:

1. Select the parent path and enter Edit Mode ({% include key key='Shift|E' %})
2. Hover over the node where the child should branch from
3. Press {% include key key='G' %} to switch to the **child** path
4. Select the child's connection node
5. Press {% include key key='C' %} to connect (or use the menu entry)

A preview of the connection is displayed over the image using the current [annotation color](#misc).
A confirmation dialog shows the connection summary with an option to swap parent/child roles. Parent/child roles are inferred from tree depth and path size; the swap option is pre-selected if the current assignment seems reversed.

**Notes:**
- Child paths are automatically re-oriented to maintain proper tree structure
- If connection points are spatially distant, a bridging segment is created
- If the child's selected node is mid-path, the path is split to form a T-junction
- Loop-forming connections are not allowed

See also this [walkthrough](/plugins/snt/walkthroughs#mergingjoining-paths).

### {{ stream }} Quick Connect...  {% include key key='Shift|C' %}
This is an expedite strategy for branching off paths, only available in [Stream mode](./snt-stream):

1. Press {% include key keys='Shift|C' %} (or choose _Quick Connect..._ from the contextual menu) with the cursor near the node of the edited path that should be connected
2. Move the cursor over the node to connect to: the cursor snaps to the closest node of any other path (within 150 pixels), a dotted line shows the link, and the status message reports the gap
3. Click, press {% include key key='Enter' %}, or press {% include key keys='Shift|C' %} again to connect. Press {% include key key='Esc' %} to cancel

The edited path becomes the child of the target. Branches of the edited path are dimmed, since connecting to them would create a loop.

<img align="right" src="/media/plugins/snt/snt-path-edit-right-click-menu-active.png" alt="Editing paths: contextual menu (v4.2)" title="Editing paths: contextual menu (v4.2)" width="300" />

### Delete Active Node {% include key key='D' %}
Removes the active node from the path.

### Insert New Node At Cursor Position {% include key key='I' %}
Inserts a new node at the cursor position. The inserted node is placed between the active node and its parent.

### Lock Active Node  {% include key key='L' %}
Ensures the active node won't change on cursor movement. Useful for e.g., ensuring that a merge operation is not affected by accidental cursor movement.

### Move Active Node to Cursor Position {% include key key='M' %}
Moves the active node to the cursor location.

### Set Active Node Radius... {% include key key='R' %}
Allows radius of active node to be modified. Options include: 1) Assign a specific value or a scaling factor; 2) half of the minimum voxel size; 3) The average radius of flanking nodes; or 4) the average path radius.

### Tag Active Node... {% include key key='T' %}
Assigns a color tag to the active node. Note paths with color-coded nodes may be rendered differently from default paths in terms of opacity, rendering scale, etc.

### Set Active Node as Tree Root
Reorganizes the existing tree so that the active node becomes its root.

### Split Tree at Active Node {% include key key='X' %}
Splits the current tree into two subtrees by disconnecting the active node from its parent structure

### {{ crop }} Paint Mode {% include key key='P' %}
Toggles Paint Mode, a brush-based sub-mode of Edit Mode for adjusting paths. In Paint Mode, operations fade smoothly from full effect at the cursor to no effect at the brush edge, like a soft brush in image editors. The brush radius (number of flanking nodes affected) is displayed in the status label.

**{% include key keys='Drag' %}**  Moves nodes within the brush radius toward the cursor, weighted by proximity to the center node (Gaussian-like displacement)

**{% include key keys='Alt|Drag' %}** Blends radii from the center node outward. Each flanking node's radius is pulled toward the center node's radius with fading falloff. Dashed arcs show the brush extent during the operation. 

**{% include key keys='Ctrl|Mouse Wheel' %}** Adjusts the brush radius (number of flanking nodes). Transient dashed arcs preview the brush extent.

Press {% include key key='P' %} again or exit Edit Mode to leave Paint Mode. Undo ({% include key key='Z' %}) reverts the last paint stroke.

{% capture tip-paint%}
Use {% include key key='R' %} to set the center node's radius first, then {% include key keys='Alt|Drag' %} to propagate it smoothly along the path.
{% endcapture %}
{% include notice icon="tip" content=tip-paint %}


## Pause Tracing {% include key keys='Shift|P' %}
Disables tracing functions until this option is deselected. Tracing views are annotated with the *Tracing Paused* [label](#misc) to indicate this state.

## Pause SNT
Waives all keyboard and mouse inputs to ImageJ, allowing you to interleave image processing routines with tracing operations. Note that if the image contents change while SNT is paused, the image should be reloaded so that SNT is aware of the changes. Tracing views are annotated with the *SNT Paused* [label](#misc) to indicate this state.


# Path Manager

<img align="right" width="380" src="/media/plugins/snt/snt-path-manager.png" alt="Path Manager (v5.0)" title="Path Manager (v5.0)" />
The Path Manager dialog displays all existing paths in a hierarchical structure, where one path is "primary" or "root" (path 1) and all other paths (paths 2...N) are children of the primary path. This pattern repeats for each structure (arbor) being traced. The dialog also contains several menus with various editing, tagging, refinement/fitting, filling and analysis options. Paths can be searched by name and/or tags in the text filter, with more sophisticated search capabilities in the Advanced Filtering Menu.

{% include notice icon="info" content="Path Manager commands are applied to all paths if no paths are selected." %}


## Navigation Toolbar
<img align="right" width="400" src="/media/plugins/snt/snt-navigation-toolbar.png" alt="Navigation Toolbar (v5.0)" title="Navigation Toolbar (v5.0)" />

The navigation toolbar allows for better handling of multiple arbors. An arbor is a primary (root‑level) path together with all of its children. In the Path Manager list, each arbor appears as a top‑level entry containing its dependent paths. The toolbar is designed to help you quickly navigate, filter, zoom, and bookmark image locations in larger projects. It includes the following controls:

### Sort Arbors / Root‑level Structures
<i class="fas fa-arrow-up-a-z"></i> Reorders the arbors in the Path Manager using sorting options such as _Arbor ID_, _Cell label_, _Traced channel_, etc.

### Arbor Chooser
This section of the toolbar allow for filtering the display of arbors in the Path Manager list. It includes the following controls:

- **Drop‑down Choice**: Allows you to 'Jump to' a specific arbor in the list. If _Hide others_ (see below) is active, choosing an arbor limits the list to only that arbor’s paths

- <i class="fas fa-low-vision"></i> **Hide Others**: Shows only the arbor chosen in the drop‑down. If selected the Path Manager list is filtered to the select choice. If unselected all arbors are shown. Toolbar actions (Zoom, Bookmark, etc.) honor this filter

- <i class="fas fa-eye"></i> **Show All**: Clears any filtering and shows all paths in the list

## Zoom to Path(s)
<i class="fas fa-search-plus"></i> Centers and zooms the image view to encompass the selected paths

## Zoom to Node(s)
<i class="fas fa-search-location"></i> Navigates the canvas to a notable node along the selected path(s). The popup menu groups options into four categories:

- **Path Positions**: First Node, Last Node, Midpoint
- **Structure**: First Branch Point, Last Branch Point, Sharpest Angle Node
- **Thickness**: Smallest/Largest Radius Node (for paths with defined or fitted radii)
- **Intensity**: Brightest/Dimmest Node (requires an image)

With multiple paths selected, the *Path Positions* and *Structure* items collect one node per path and zoom out to fit them all in view: useful as a population overview (e.g., zoom to the bounding box of every terminal). The *Thickness* and *Intensity* items instead navigate to the single global extremum across the entire selection (the thinnest node anywhere, the dimmest node anywhere, etc.).

## Bookmark Locations
<i class="fas fa-bookmark"></i> This menu creates [bookmarks](#bookmarks-tab) from key locations along selected path(s). The popup menu groups options into two categories:

- **Topology**: Branch Points, End Points, Start Points
- **Annotations**: Manually Tagged Nodes (nodes color-tagged via the canvas's [Tag Active Node](#tag-active-node-t) command)

Each entry adds one bookmark per matching node, accumulating across every selected path.

{% capture qc-locations%}
For algorithmically-detected quality control (QC) locations (invalid radii, putative crossovers, parallel bundles, etc.), use the [Curation Assistant](./curation#curation-assistant) instead.
{% endcapture %}
{% include notice icon="info" content=qc-locations %}


## Menu Commands

### Edit ›

Lists commands for editing paths, grouped under the *Connectivity*, *Attributes*, *Geometry*, and *Repair* section headers (*Delete...*, *Duplicate...*, and *Rename...* are listed above them).

#### Delete...

Removes selected Path(s) from the Path Manager. Note that children of selected paths are not deleted by default unless selected. To include them, choose _Append Children To Selection_ from Path Manager's contextual menu. Also, if no Paths are selected, all Paths are deleted.

#### Duplicate...

Duplicates the selected path with options to duplicate just a sub-segment or a full duplication with or without child paths. Options include:

- **Portion to be duplicated** Either: _Full length_, _Specified percentage of length_, _Up to first branch point_, or _Up to last branch point_

- **Children** Whether to include child paths in the duplication (either _immediate_ or _all_ children). Note that inclusion of children requires the path to be duplicated in full length

- **Assign to Channel/Frame** The CT position of the duplicated path. Useful when 'transferring' paths across frames in [timelapse videos](step-by-step-instructions#time-lapse-analysis)

- **Make primary** Whether the duplicated path (or group of paths) should be disconnected from their parent
<img align="right" width="300" src="/media/plugins/snt/snt-duplicate-path.png" alt="Duplicate... (v4.3)" title="Duplicate... (v4.3)" />

#### Rename...
Renames the selected Path. Path names are expected to be unique, so only one Path can be renamed at a time. If multiple Paths are selected (or if none are, in which case all Paths are considered), the command does bulk renaming using replace-by-pattern instead. Case-matching and wildcard matches are supported and read from the [filter toolbar](#filter-toolbar).

#### Auto-connect...

Connects two paths in a parent-child relationship. The fork-point between the two will be automatically guessed.

#### Disconnect...

Disconnects selected path(s) from all of its connections. Note that this is an undoable operation and will force connectivity of remaining paths to be rearranged.

#### Create Shared Root (Soma)...

Connects two or more primary paths to a new single-node root path. A dialog prompts for the location of the shared root:

- **Averaged origin of selected paths**: Places the root at the centroid of the starting nodes of the selected paths

- **Centroid of soma ROI**: Places the root at the centroid of the active ROI. Soma-delineating ROIs can be created by [Auto-trace › Detect Soma...](/plugins/snt/auto-tracing#soma-detection)

- **Auto-orient paths toward root**: When enabled (default), automatically reverses paths whose end node is closer to the root than their start node. This ensures all paths point away from the shared root, which is useful when paths have inconsistent orientations. Child branch points are updated accordingly

This is useful, e.g., when paths around a soma have been traced without passing through it. Note that this operation alters parent-child relationships and cannot be undone.

{% capture hotip%}
Use Path Orientation (hold {% include key keys='O' %}) to verify path orientations.
{% endcapture %}
{% include notice icon="info" content=hotip %}

#### Combine...

Combines (connects) two or more _disconnected_ paths into one (undoable operation).

#### Concatenate...

Concatenates two or more paths into a single un-branched segment. Concatenated paths must be oriented in the same direction. Can be used to merge non-contiguous fragments from [full-automated tracing](/plugins/snt/auto-tracing) belonging to the same neurite.

{% capture hotip%}
Use Path Orientation (hold {% include key keys='O' %}) to verify path orientations.
{% endcapture %}
{% include notice icon="info" content=hotip %}

#### Reverse...

Reverses (flips) the orientation of primary path(s) so that the starting node becomes the end-node and vice versa. Can be used to correct 'anti-sense' paths created by full-automated tracing. Options:

- **Reverse orientation only**: Flips node order without updating child connections. Use with caution as branch point indices may become invalid
- **Reverse and update child branch point(s)**: Flips node order and recalculates all child branch point indices to maintain correct connections
- **Orient tree toward root**: Only reverses paths whose end node is closer to the root than their start node, ensuring all paths in the tree point away from the root. This is useful for batch-correcting inconsistent orientations without affecting already-correct paths. Child branch points are updated automatically

#### Specify Channel/Frame...
Changes channel & time positions of selected path(s).

#### Specify Constant Radius...

Assigns a constant radius to all the nodes of selected path(s). This setting only applies to unfitted paths and overrides any existing values.

#### Specify No. Spine/Varicosity Markers...

Assigns the no. of markers (e.g., spines or varicosities) to be associated to selected path(s) (see [Spine/Varicosity/Label Analysis](/plugins/snt/spines-varicosities)).

#### Correct Z-Shrinkage...

Corrects Z-axis shrinkage from tissue processing (e.g., histological sectioning and mounting). The command prompts for a correction factor, typically the ratio of *cut thickness / mounted thickness*. Values greater than 1 expand Z coordinates; values less than 1 compress them. If an image is loaded, a warning is displayed when corrected nodes would fall outside image bounds. This operation cannot be undone.

#### Downsample...

Simplifies paths by reducing their node density using Ramer-Douglas-Peuker downsampling. Given an inputted maximum permitted distance between adjacent nodes, performs {% include wikipedia title="Ramer–Douglas–Peucker algorithm" %} downsampling on the selected Path(s) (undoable operation).

#### Rebuild...

Analyzes and rebuilds path relationships to fix structural issues. The command first scans all paths for problems, then offers to rebuild if issues are found. Detected issues include:

- Orphaned paths: Non-primary paths without a parent connection
- Inconsistent tree IDs: Child paths with different tree IDs than their parent
- Incorrect path orders: Paths with order values that don't match their hierarchy depth
- Disconnected children: Paths not properly registered in their parent's children list
- Misoriented paths (warning): Paths that may be pointing away from their tree root

Rebuilding will reset all tree IDs, recalculate path orders, and reestablish parent-child connections. This is useful for repairing relationships broken by manual edits or imports.

{% include notice icon="info" content='Misoriented paths are reported as warnings but not auto-corrected. Use [Reverse...](#reverse) with the "Orient tree toward root" option to fix orientation issues.' %}

### Tag ›

Assigns tags to Paths. Tags allow for paths to be searched, selected, and bookmarked. Note that only SWC-type tags are preserved across restarts when saving traces in the SWC format. All others require data to be saved in SNT's own .Traces format. Tags are organized in the following categories:

#### Type ›

<img align="right" src="/media/plugins/snt/snt-swc-type-tags.png" title="SWC tags" width="300" alt="SWC tags" />
Type of neurite compartment (*Axon*, *(Basal) Dendrite*, *Soma*, etc.), as per [SWC specification](https://swc-specification.readthedocs.io/en/latest/index.html). It is also possible to pair each type with a color tag through the {% include bc path='Options...' %} dialog. These tags are considered to be essential annotations and are not eliminated by the *Remove All Tags* command. Paths are assigned the *Undefined*-type tag when created.

#### Color ›

A preset swatch color, or a custom one chosen from the color chooser (right-click on a blank swatch). Additional commands in this menu include *Other...* (tags paths with a color not listed in the swatches), *Distinct Colors* (assigns unique colors to a group of paths), and *Distinct Colors (CVD)* (same as above, using colors that are safe for color vision deficiency). Metric-based color mapping can also be applied using the {% include bc path='Analyze|Color Mapping...' %} command. Note that paths containing multiple colors (e.g., after node color mapping or after tagging individual nodes) are assigned a multicolor gradient icon in the Path Manager list.

#### Image Properties ›

Information on hyperstack position details (e.g., channel, frame or slice labels on which a path was traced): *Traced Channel*, *Traced Frame*, *Z-slice of First Node*, and *Slice Labels* (applies slice labels, a.k.a. image subtitles, as custom tags. Note that most images do not have meaningful slice labels unless they have been explicitly set).
<img align="right" src="/media/plugins/snt/snt-proofreading-toolbar.png" title="Proofreading toolbar" width="300" alt="Proofreading toolbar" />

#### Morphometry ›

Morphometric properties: *Arbor ID*, *Extension Angle...*, *Length*, *Mean Radius*, *No. of Children*, *No. of Spine/Varicosity Markers*, and *[Path Order](/plugins/snt/analysis#path-order-analysis)*.

#### Proofreading Toolbar

The proofreading toolbar allows for path-reviewing tags to be applied to selected paths in a convenient manner. Only one proofreading tag can be applied, because the previous assigned tag is replaced by the most recent assignment. Press "None" to remove existing tags, right-click on the toolbar and choose {% include bc path='Change Colors...' %} to edit tags. The toolbar also includes an option to summarize current tag assignments, by listing the proportions of tagged paths.

#### Other...
Ad-hoc tag(s) can be typed in a dialog prompt (comma-separated list supported).

#### Replace...
Allows existing tag(s) to be replaced/swapped by new values. Note that SWC-type tags are not affected by this command.
<img align="right" src="/media/plugins/snt/snt-replace-tags.png" title="Replace Tag(s)" width="300" alt="Replace tags" />

#### Remove Tags...
Allows tags to be removed. Note that SWC-type tags are not affected by this command.

<span id="refinefit"></span>

### Refine/Fit ›

{% capture text%}
Fitted radii are only exported to [SWC files](/plugins/snt/faq#in-which-format-should-i-save-my-tracings-traces-or-swc) when _Replace existing nodes_ is chosen in {% include bc path='Refine|Parameters...' %}.
{% endcapture %}
{% include notice icon="info" content=text %}

SNT can use the fluorescent signal around traced Paths to optimize curvatures and estimate the thickness of traced structures to sub-voxel accuracy. The optimization algorithm uses pixel intensities to fit circular cross-sections around each node. Once computed, fitted cross-sections can be used to: 1) Infer the radius of nodes, and/or 2) refine node positioning, by snapping their coordinates to the cross-section centroid.

Assuming you chose to fit both centroids and radii, a fitted path might look like the rightmost image below. Notice how the nodes follow the center line of the structure more closely, and how each node now has a non-zero radius approximating that of the traced axon.

<div align="center">
    <img src="/media/plugins/snt/fit-parameter-prompt.png" title="Fitting parameters" height="330px" alt="Fitting parameters" />
    <img src="/media/plugins/snt/before-fitting.png" title="Before fitting" height="330px" alt="Before fitting" />
    <img src="/media/plugins/snt/after-fitting.png" title="Fitted path" height="330px" alt="Fitted path" />
</div>

The {% include bc path='Refine/Fit|' %} menu contains several commands:

#### Fit Path(s)...

Fits selected path(s) to the signal, i.e., computes refined radii and/or node positions (see [Parameters...](#parameters)). Existing fits are re-used unless you choose to recompute them.

#### Un-fit Path(s)

Reverts selected path(s) to their raw (unfitted) geometry. This operation is reversible: fits are kept in memory and can be re-applied using *Fit Path(s)...*. Use [Discard Fit(s)...](#discard-fits) to delete them permanently.

#### Explore/Preview Fit

{% include img align="right" name="Explore Fit Animation" src="/media/plugins/snt/explore-fit-preview.png" caption="Explore/Preview Fit command: The 'fly-through' animation can be used to peruse successful (left) and failed (right) fits at each node location. Not that there is nothing inherently _wrong_ about an invalid fit (in this example the failed fit is quite reasonable). The _invalid_ classification only means that the fit violates at least one constraint put in place (see [Fitting Parameters](#parameters)) to avoid rogue displacements of original coordinates." %}

Carves out a region of the image along and around each Path node, generating an animated cross-view (normal plane rendering) allowing to "fly-through" the result of the fitting operation. The animation is synchronized with the tracing image so that the active node in the animation becomes highlighted in the main image. The animation is annotated with the following details:

- **Fitting score** A  "Quality Score" (QS) of fit, with higher values reflecting better fits (akin to a circularity score). It is normalized so that the worst fit in the path is set to zero, the best to 1.
- **Angles** The angle between a node and parent tangent vectors. It is displayed in orange (dashed lines).
- **Modal radius of possible fits** The mode of the radii of all the possible fits attempted by the algorithm at the given location. If the fitting fails, this mode can be used as a 'best guess' radius for that location (as per  {% include bc path='Refine|Parameters...' %}). It is displayed in orange (dashed circumference) and is centered on the original node coordinates.
- **Fallback strategy** The strategy for radius value fallback as specified in  {% include bc path='Refine|Parameters...' %}.
- **Fitted coordinates and radius** Displayed in green when fit is valid, in red when invalid (filled circumference and dot). With invalid fits, the displacement between fitted and original coordinates is highlighted by a connecting line.

#### Parameters...

This command sets fitting options and should be run before computing a fit. Options include:

- **Type of Refinement** Either 1) *Assign radii of fitted cross-sections to nodes*, 2) *Snap node coordinates to cross-section centroids*, or 1) & 2) *Assign fitted radii and snap node coordinates*

- **Max. Radius** Defines (in physical units) the largest radius allowed in the fit. It constrains the optimization to minimize fitting artifacts caused by neighboring structures. This is the most critical parameter influencing the fit. Default is a distance matching ~10 pixels on each side of the path. If you are unsure about suitable values for your images:
  
  1. Estimate expected thicknesses using manual measurements or using the [Secondary Layer Wizard](#creating-secondary-layers)
  2. As a rule of thumb, consider using 1.5--2× the largest radius in the traced structure
  3. When in doubt, start with a smaller radius and repeat fitting under small increments using  {% include bc path='Explore/Preview Fit' %} to peruse the result

- **Radius fallback** This setting defines what should happen when radii are being fitted but fitting fails at certain node location(s). It allows such nodes to be assigned a 'best guess' (see explanation of *mode* in {% include bc path='Explore/Preview Fit' %}), the smallest radius possible (i.e., minimum voxel separation), or _NaN_. Note that the latter may cause statistical measurements to fail. See [Correct Radii](#correct-radii) for details on how to handle *fallback values*.

- **Min. angle** This is an advanced, micro-optimization setting defining (in degrees) the smallest angle between the fitted node and parent tangent vectors. It minimizes abrupt jittering between neighboring nodes. For most structures, this value is expected to be between 60 and 90 degrees. Acuter angles are more permissive but may induce more drastic displacements between nodes.

- **Target image** If a [secondary tracing layer](#tracing-on-secondary-image-layer) is being used, this setting defines with image data should be used for fitting.

- **Replace nodes** Defines whether fitted coordinates/radii should replace (override) those of input path(s). Note that SWC export requires fitted values to override original coordinates/radii.

- **Multithreading** The number of parallel threads to be used by SNT while fitting. By default, it is the number of threads specified in [Preferences](#misc)

#### Discard Fit(s)...

Deletes the existing fit(s) for the selected Path(s), or all fits if no Paths are selected. This operation cannot be undone: use *Un-fit Path(s)* to temporarily revert to raw geometry.

#### Flatten Fit(s)...

Makes the fitted geometry of selected path(s) permanent: the fitted nodes replace the original ones, and the raw (unfitted) geometry is permanently discarded. A prompt asks for confirmation and, if some of the selected paths are currently displaying their raw geometry, whether those should be flattened as well.

#### Correct Radii...

<img align="right" width="550px" src="/media/plugins/snt/correct-radii.png" alt="Correct Radii..." title="Correct Radii..." />
If the fitting fails at a certain location (e.g., because the shape of the cross-section is too irregular, or because the fitted centroid is too far off) the program will skip that node moving on to the next. Skipped nodes will retain their original coordinates but their radius may become unset (see _Radius fallback_ in [parameters](#parameters)). This command collects such nodes from selected paths, and assigns them new radii using linear interpolation based on remaining nodes with valid radii. It can apply the interpolation immediately, or simply preview it. Note that by default _NaN_ and negative values are always corrected. The criterion specified in the prompt is used as an extra correction condition.

#### Re-trace With A*...

Re-traces selected path(s) with [A\* search](./auto-tracing#intensity-images), treating each path's existing nodes as waypoints and re-deriving the geometry between them via a fresh search. Intended for paths traced manually against streamed data (e.g., in [SNT Stream](./snt-stream)), where running A\* interactively is often impractical: trace by eye first, then re-trace once A\* is practical (e.g., once the region is cached locally, or as an overnight batch job).

There is no parameter prompt: the command reuses whichever cost function/search settings are already configured (see [Parameters...](#parameters)). When multiple paths are selected, they are re-traced in parallel, all sharing the same settings so results stay consistent even if the configuration is changed while the batch is still running.
Successfully re-traced paths are renamed with a `[Retraced*]` suffix; any that fail are left untouched, with a summary logged to the Console.

#### Multispectral Refinement...

This command refines traced paths in multi-color labeled images such as Brainbow data. In such images, uneven overlap between fluorescent reporters can cause traces to deviate from the neurite's true centerline. The algorithm repositions nodes by scoring candidate positions around each node against a multi-criteria cost function that combines brightness, color fidelity, and cross-section compactness. It works in tandem with the [Spectral Similarity](#creating-secondary-layers) secondary layer: while the secondary layer improves the _tracing_ step by producing a scalar similarity map for A\* search, multispectral refinement improves the _post-hoc_ step by refining an already-traced path using the full channel-intensity vector.

The refinement dialog groups its settings into several categories:

- **Relative importance of matching criteria** Controls how much each criterion influences node placement. The algorithm repositions nodes to minimize a combined penalty based on brightness, color fidelity, and cross-section compactness. Each weight can be increased to make that criterion dominate:
  - _Brightness importance_: How strongly voxels outside the expected brightness range are penalized. Higher values keep nodes in well-lit regions of the neurite
  - _Color-match importance_: How strongly voxels whose hue differs from the reference color are penalized. Higher values keep nodes on the labeled neurite's spectral channel
  - _Radius importance_: How strongly large radii are penalized, favoring tight cross-sections. Higher values prefer thinner fits; lower values allow wider ones

- **Detection criteria** Define when a voxel is considered part of the neurite vs. background:
  - _Color-match stringency_: How closely a voxel's color must match the neurite's reference color (0–1). Higher values are stricter, rejecting weakly colored voxels
  - _Background sensitivity_: Fraction of dim voxels (in a local sphere) that flags a node as background (0–1). Lower values are more aggressive at discarding nodes in dim regions
  - _Max. radius_: Largest cross-section radius tested during optimization (in physical units). As a rule of thumb, should be 2–3× the expected neurite thickness

- **Reference color strategy** How the reference color vector is computed. Two modes are available:
  - _Global_: A single reference color is computed per path from the average channel intensities of all its nodes. This is the default and works well for short paths or paths with consistent coloring
  - _Sliding window_: The reference color is recomputed locally for each node using ±N neighboring nodes. This adapts to gradual color changes along long neurites where spectral drift is common. The _Window extent (±nodes)_ parameter controls how many neighbors on each side contribute to the local reference; larger values smooth more, smaller values track finer color shifts

- **Signal intensity range** The expected brightness range of the neurite signal (summed across all channels). Can be auto-calibrated from the image bit-depth and number of channels, or specified manually. When auto-calibrating, the min/max fields are computed automatically and their manual values are ignored

- **Brightness tolerance** How forgiving the brightness assessment is when deciding if a voxel belongs to the neurite. Dim neurites get a wider tolerance; bright neurites get a stricter one. The two parameters define the endpoints of this range:
  - _Tolerance (bright signal)_: Strictest tolerance, applied to the brightest neurites
  - _Tolerance (dim signal)_: Most permissive tolerance, applied to the dimmest neurites

- **Global Options**
  - _Auto-tune from traced paths_: Automatically adjusts max. radius, color-match stringency, and signal intensity range based on the actual path data. Manual values above are used as starting points and may be overridden per-path during refinement. This is recommended when processing many paths with varying properties.
  - _No. of parallel threads_: Number of threads used during refinement. Defaults to the number available on your computer. Set to 0 to reset to the default.

### Fill ›

This menu contains options to start the filling process for selected paths. For detailed instructions see [Filling: Step-By-Step Instructions](/plugins/snt/walkthroughs#filling).

### Process ›
This menu lists commands pertaining to ROIs and image processing routines, grouped under the *Convert & Export* and *Semantic Segmentation* section headers.

#### Convert to ROIs...

<img align="right" width="400" src="/media/plugins/snt/snt-convert-to-rois.png" alt="Convert to ROIs prompt prompt" title="Convert to ROIs prompt prompt" />
Allows conversion of Path(s) to ImageJ [ROIs](https://imagej.net/ij/docs/guide/146-10.html#sec:Selections-Intro) (Regions of Interest). Opens the [ROI Manager](https://imagej.net/ij/docs/guide/146-30.html#fig:The-ROI-Manager), if closed. Options include:

- *Convert* Drop-down menu specifying the structure(s) to convert. Options are:
  - _Paths_: Complete paths converted to a series of 2D polylines (1 per Z-plane)
  - _Branches_: Either [Inner](/plugins/snt/metrics#no-of-inner-branches), [Primary](/plugins/snt/metrics#no-of-primary-branches), or [Terminal](/plugins/snt/metrics#no-of-terminal-branches). Note that this option assumes that the path(s) selected for conversion define a single cell, i.e., a single-rooted structure with no loops
  - _Branch points_, _Tips_, and _Root(s)_: Converted as multi-point ROIs

- *View* Drop-down menu specifying which view to overlay the ROIs (applies only to 3D images/paths)

- *Impose SWC colors*. If selected, ROIs are colored as per their SWC-type tag. Applies only to path segments, point ROIs are not affected.

- *Adopt path diameter as line thickness* Applies only to paths with known radius, point ROIs are not affected.

#### Skeletonize...

Outputs a binary image that is a topographic skeleton, ie, it generates an empty (zero-filled) image of the same dimensions of the one being traced, then paints a pixel at each node coordinates following the topographic rules of bitmap skeletons in which fork points, tips and slab voxels are determined by voxel connectivity. This command has a couple of configurable settings:

- *ROI filtering*: If an area ROI exists over the image (you may need to pause SNT to create such an ROI), then only paths inside it will be converted
- *Run "Analyze Skeleton" after conversion* Runs the [AnalyzeSkeleton](/plugins/analyze-skeleton) plugin on the skeletonized output image

<img align="right" width="400" alt="Highlighted path in cyan straightened using Path Manager Analyze>Straighten... command" src="/media/plugins/snt/snt-straightened-path.png" title="Highlighted path in cyan 'straightened' using Path Manager Analyze>Straighten... command" />

#### Straighten...

Creates a 'linear image' from the pixels associated with a single paths, similarly to [ImageJ's Straighten](/plugins/straighten) command. Useful to e.g., display intensity gradients or featured landmarks along a neurite.

#### Export Selection as SWC...

Exports the selected subset of Path(s) as an [SWC](/plugins/snt/faq#what-is-a-swc-file) file. Note the paths to be exported must include a primary path (i.e., one at the top level in the Path Manager hierarchy).

#### Load Labkit With Selected Path(s)...

Uses selected Path(s) to train -- in [Labkit](/plugins/labkit) -- a random forest classifier algorithm for semantic segmentation aimed at classifying neurite-associated pixels. Described in [Machine Learning](machine-learning).

#### Load TWS With Selected Path(s)...

Uses selected Path(s) to train -- in [TWS](/plugins/tws) -- a random forest classifier algorithm for semantic segmentation aimed at classifying neurite-associated pixels. Described in [Machine Learning](machine-learning).

### Analyze ›

This menu contains several options which provide quick ways to analyze and visualize numerical properties of paths and associated branches, grouped under the *Statistics & Plots*, *Visualization*, *Intensity Profilers*, and *Specialized* section headers. Note that these operations are only applied to the subset of currently selected Path(s). To apply these operations to the entire Tree, deselect all Paths first.

#### Measurements ›

Commands for retrieving a table of summary statistics for selected paths/cells: *Measure Cell(s)...* (complete arbors) and *Measure Path(s)...* (selected path(s), independently of their connectivity). See [Analysis › Measurements](/plugins/snt/analysis#measurements) for details.

#### Frequency Analysis ›
Commands for retrieving histograms of selected path/branch metric(s): *Cell-based Distributions...* (complete arbors), *Path-based Distributions...* (selected path(s), independently of their connectivity), and *Two-Dimensional Histograms...*. The first two commands prompt for the following settings:

- *Measurement* Drop-down menu with the available metrics.

- *Polar* Whether the histogram should be plotted using polar coordinates. Typically, this assumes that the data being profiled ranges between 0 and 360 degrees (e.g., bifurcation angles)

*Two-Dimensional Histograms...* displays two-dimensional (bivariate) histograms in which two distributions are plotted.

{% include gallery content=
"
/media/plugins/snt/snt-combined-histograms.png | Distributions of branch-based metrics...
/media/plugins/snt/snt-2d-histogram.png | Two-dimensional histogram
"
%}

#### Multimetric Plot...

Plots a Path metric against several others.

#### Color Mapping ›

<img align="right" width="400" src="/media/plugins/snt/snt-color-mapping-prompt.png" alt="Color Mapping" title="Color Mapping" />

This menu lists commands for mapping morphological traits into lookup tables that are then used to render reconstructions. It contains commands to map path-based or cell-based metrics: _Path-based Color Mapping..._ accepts _any_ type of structures (i.e., any group of selected paths, even those belonging to different cells) but offers limited mapping metrics, while _Cell-based Color Mapping..._ requires structures to be valid mathematical trees (with more mapping metrics available). These commands prompt for the following settings:

- *Color by* Drop-down menu containing the metrics which inform the color mapping.

- *LUT* Drop-down menu containing the LUTs ("Look Up Tables") that define the color ramps to be mapped to the metric. Available choices reflect all the LUTs installed in Fiji. The selected LUT is displayed in the color bar directly underneath.

- *Rec. Viewer Color Map* If active, opens a [Reconstruction Viewer](/plugins/snt/reconstruction-viewer) instance with the selected paths mapped to the selected LUT.

- *Rec. Plotter Color Map* If active, opens a [Reconstruction Plotter](#reconstruction-plotter) instance with the selected paths mapped to the selected LUT.

The *Remove Existing Color Mapping(s)...* command removes existing color mapping from the selected paths.

#### Node Profiler...
<img align="right" src="/media/plugins/snt/snt-node-and-path-profiler.png" width="700px" alt="Node and Path Profilers (v4.3)" title="Node and Path Profilers (v4.3)" />

Displays a cross-section profile of the path. The X-axis represents distance across the path and the Y-axis a measure of pixel intensity. Pixel Intensities are retrieve using a 'shaped cursor' described in [Path Profiler...](#path-profiler).

#### Path Profiler...

Displays an XY, *Intensity vs. Distance* plot of the intensities of pixels along path(s). The X-axis represents distance along the path and the Y-axis a measure of pixel intensity. Pixel Intensities are retrieve using a 'shaped cursor' that collects intensities at each path node. It is defined by two parameters:

- *Shape* The geometric shape centered at each node from which intensities are retrieved. Options include: **Circle (hollow)**, **Disk (filled)**, **Sphere (filled)**, **2D line** or **None**.
NB:
   - Shapes are always centered at the node
   - Shapes are assembled orthogonally to the path in the node's plane. E.g., If *2D line*, intensities are retrieved along a line perpendicular to the path at the node's location (i.e., similar to the way radii of traced paths are rendered in the tracing image)
   - If *None* is selected, a single intensity is retrieved at the node
   - For profiles of paths across time (e.g., calcium dynamics along a neurite), have a look at [Time-lapse Analysis](/plugins/snt/walkthroughs#time-lapse-analysis)

- *Radius* The radius (in pixels) of the shape, or half-length if shape is *2D Line*. If set to zero and the path has radii, each shape is resized to the radius of its node.

- *Integration metric* The statistics (Mean, Median, Sum, etc.) integrating pixel intensities within *shape*.

#### Spine/Varicosities/Labels ›

This menu contains tools for detecting and analyzing spines, varicosities, boutons, and other features along or around traced paths, as well as proximity contacts with labeled structures from segmentation images. Commands are grouped as follows:

- **Automated Detectors**
  - **Detect Label Proximity...**: Detection of contact points between paths and labeled surfaces from a segmentation image (e.g., from [Labkit](/plugins/labkit), [Weka](/plugins/tws), or cellpose). Computes calibrated distance transforms for each label and identifies path nodes within a configurable distance threshold. Supports both threshold mode (all nodes within distance) and closest-approach mode (one detection per pair of path and label)
  - **Detect Maxima Around Paths...**: Detection of intensity peaks in perpendicular cross-sections outside the path centerline (off-skeleton)
  - **Detect Swellings Along Paths...**: Detection of radius swellings along the neurite centerline (on-skeleton)

- **Post-Annotation** Commands that assume spine/varicosity markers have already been assigned to selected path(s), either manually or by one of the detectors above:
  - **Compute Densities from Annotations...**: Associates markers (multi-point ROIs or bookmarked locations) with their closest path and tallies the counts
  - **Color Code Paths Using Densities...**: Color codes selected paths by their average marker density
  - **Density Profiles...**: Plots density profiles of the assigned markers

- **External Tools**
  - **Start Spot Spine...**: Starts [Spot Spine](/plugins/spot-spine), for complete shape analysis of dendritic spines

- **Spine/Varicosity Analysis Help...**: Offline instructions on how to count and analyze spines and varicosities

These tools are detailed in [Spine/Varicosity/Label Analysis](/plugins/snt/spines-varicosities).

#### Time-lapses ›

This menu contains commands for analyzing time-lapse videos, and assumes that the same structure has been traced across multiple frames. Refer to [Step-by-step instructions](/plugins/snt/walkthroughs#time-lapse-analysis) for more details. Commands are grouped as follows:

- **Generic commands** (do not require paths to be matched across time)
  - **Color Code Paths Across Time...**: Color codes selected paths by the frame in which they were traced
  - **Time Profile (Intensities)...**: Creates [intensity profiles](#path-profiler) across time (e.g., to monitor calcium dynamics along a neurite)
  - **Time Profile (Morphometry)...**: Monitors a measurement (e.g., cable length) across time

- **Neurite-based Analysis** (requires paths to be matched across time)
  - **Match Paths Across Time...**: Tags the paths of a time series so that those associated with the same neurite share a common tag
  - **Summarized Growth...**: Variant of *Time Profile (Morphometry)...* in which measurements are grouped by matched neurite
  - **Growth Analysis...**: Growth rate and growth phase analysis of matched paths (see [Growth Analysis](/plugins/snt/analysis#growth-analysis))

- **Time-lapse Utilities Help**: Opens the time-lapse [walkthrough](/plugins/snt/walkthroughs#time-lapse-analysis)

#### More in Analysis Menu...

Brings the main SNT dialog to the front and reveals its [Analysis menu](#analysis-), which lists analyses that operate on whole cells (e.g., Sholl, Strahler, Root Angle).

## Filter Toolbar

<img align="right" width="400px" src="/media/plugins/snt/snt-path-manager-filter-toolbar.png" alt="Filter toolbar (v5.0)" title="Filter toolbar (v5.0)" />
The filter toolbar allows paths to be searched and filtered quickly using tags, colors, SWC-type, or morphometric properties. The toolbar is organized in two sections: Text-based filtering and Propertied-based filtering:

### Text-based Filters

The text field is used for text-based searches (recent searches can be recovered through its history drop-down menu). The <i class="fas fa-caret-up"></i> and <i class="fas fa-caret-down"></i> buttons find the next/previous occurrence of the entered phrase, while the <i class="fas fa-check-double"></i> button selects all occurrences of the searched text.
The trailing buttons in the text field control case-sensitive matching and wildcard support. Currently, two wildcards are supported:

- `?`: any single character, e.g., `b?g` matches "bag" and "big", but not "bang"
- `*`: any string, e.g., `* arbor` matches both "axonal arbor" and "dendritic arbor"

Other search settings can be accessed through the text field drop-down menu.

### Tag-based Filters
<img align="right" width="350px" src="/media/plugins/snt/snt-tag-filtering.png" alt="Tag filtering (v5.0)" title="Tag filtering (v5.0)" />
#### ID Filters <i class="fa fa-id-badge"></i>
Allows filtering of Paths by SWC-type ID tags (axon, dendrite, glia process, etc.).  Note that Paths must have been [tagged](/plugins/snt/manual#tag) using the {% include bc path='Tag|Type|' %} menu

#### Color Filters <i class="fa fa-palette"></i>
Allows filtering of Paths by color tags

#### Tag Filters <i class="fa fa-tag"></i>
Allows filtering of tags set via the {% include bc path='Tag|Other...' %} command or the [Proofreading Toolbar](#proofreading-toolbar). The prompt will generate a multiple-choice list of the tags associated with the selected paths (all paths if none is selected).


#### Morphology Filters <i class="fa fa-ruler-combined"></i>
Allows filtering of Paths by selected morphological properties (including cell identity). Note that these filters _do not_ require Paths to be labeled using {% include bc path='Tag|Morphology| ' %}. Typically a morphological filter requires an input range. Here are some examples:


| Filter              | Example Query         | Description |
| ------------------  | --------------------- | ----------- |
| Path Order...       | `1-2`                 | selects all primary and secondary paths |
|                     | `max-max` (or `max` ) | selects all paths with highest order |
| Length...           | `10-20`               | selects all Paths with lengths between 10 and 20μm |
|                     | `max-max` (or `max`)  | selects the longest path(s) |
| No. of Children...  | `0-0`                 | selects all terminal paths |
| Path Contraction... | `min-min` (or `min`)  | selects the most 'curvy' or tortuous path(s) |


#### Combining Filters

Filters can be combined using the <i class="fa fa-filter"></i> button: It restricts filtering to the subset of Path(s) already selected. Example: Selecting the thinnest paths between 10-50μm of length:


1. Step 1: <i class="fa fa-ruler-combined"></i>  {% include bc path=' | Length...' %} query: `10-50`
2. Activate <i class="fa fa-filter"></i> (works like an AND operator)
3. <i class="fa fa-ruler-combined"></i>  {% include bc path=' | Mean Radius...' %} query: `min-min`


## Contextual Menu

The Path Manager contextual menu offers convenience options to collapse/expand selections, access children of Paths, etc.

# Fill Manager

Provides controls for all filling operations. It is described in more detail in the [Filling: Step-By-Step Instructions](/plugins/snt/walkthroughs#filling).

### Search Type
Reports the target image and cost function of the current fill search. Both are modifiable in the main dialog.

### Search Status
Reports the current distance threshold, the maximum threshold explored so far, and the cursor position (updated as you move the mouse over the image).

### Distance Threshold for Fill Search
Defines how far the fill extends from the filled paths. The threshold can be set by clicking on a traced structure (preferred), specified manually, or set to the explored maximum. _Defaults_ restores the default choice. See [Understanding Fill Distances](/plugins/snt/walkthroughs#iii-understanding-fill-distances-and-distance-threshold).

### Performance Impacting Options
- **One fill per path**: Fills each path independently, allowing unique labels in exported images
- **Store above-threshold nodes**: Allows resuming progress with the same fill, at the cost of performance
- **Transparent overlay**: Eases inspection of fills, but may slow down filling

<span id="stored-fill(s)"></span>
### Stored Fills
Lists the fills stored so far. A contextual menu provides commands to select, unload, and reload fills.
