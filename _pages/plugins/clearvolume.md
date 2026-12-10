---
title: ClearVolume
name: ClearVolume
categories: [Visualization]
doi: 10.1038/nmeth.3372
website: "https://clearvolume.github.io/"
dev-status: Active
team-founders: ["@fjug", "@royerloic", "@maweigert", "@skalarproduktraum"]
team-maintainers: "@fjug"
icon: /media/icons/clearvolume.png
source-url: https://github.com/ClearVolume/imglib2-clearvolume
---

## Problems and Solutions

We work constantly on improving the Fiji and KNIME plugins. Help us doing so by letting us know if you encounter problems.

-   **Problem:** on a Linux machine ClearVolume would not start but throw an ugly exception like

    `java.lang.ExceptionInInitializerError at clearvolume.renderer.opencl.OpenCLAvailability...`.
-   **Solution:** you might not have OpenCL installed or your installation is corrupted.

    On Ubuntu the following instructions turned out to be useful for some of our users: <https://askubuntu.com/questions/541114/how-to-make-opencl-work-on-14-10-nvidia-331-89-drivers>

<!-- -->

-   **Problem:** on a Mac, after ClearVolume opens in Fiji I see a large grey area where the 3D viewer should be.
-   **Solution:** we work on a fix... so far, double click on the grey area to switch to full screen, then double click again to go back to window mode.

## What is ClearVolume?

{% include testimonial person='komodovaran'
  quote='I checked out ClearVolume. Extremely well-made plugin! Does exactly what I want :)'
  source='https://forum.image.sc/t/1907/3' %}

ClearVolume is a volume renderer developed at MPI-CBG. Its sources are open and
can be cloned [from GitHub](https://github.com/ClearVolume). If you use
ClearVolume in your research, please cite it—see reference below.

## Screenshots

{% include img src="/media/clearvolumeinfiji.png" width="750" align="center" caption="The main ClearVolume plugin can render volumetric multi-channel data. Channel LUTs, transparency, rendering quality, etc. can easily be set in the plugins user interface. We thank Tzumin Lee's group at Janelia for being allowed to use their twin-spot MARCM (Yu et al., Nature Neuroscience, 2009) labeled neurons." %}

{% include img src="/media/plugins/clearvolumenetworkclientinfiji.png" width="750" align="center" caption="The ClearVolume network client can be started from Fiji/ImageJ2 and enables users to receive volumetric data from a remote source, e.g. live from a microscope in the basement of your collaborators institute." %}

<!--

See ClearVolume in action!

{% include video platform='youtube' id='IyUpkgTJJvc' %}

-->

## Installing ClearVolume in Fiji

1.  [Download Fiji](/downloads).
2.  Start Fiji and launch the updater ({% include bc path='Help | Update...' %}).
3.  Click on **Manage update sites**, tick the box next to **ClearVolume**, and close the dialog.
4.  Confirm the installation by clicking **Apply changes** and restart Fiji as suggested by the updater.

## Other ways to use ClearVolume

KNIME
: The ClearVolume team provides a plugin for [KNIME Image Processing](/software/knime). See [this page](https://www.knime.com/book/clearvolume) for details.

Stand-alone
: The original purpose of ClearVolume is to bring live volumetric rendering to modern microscopy. Please check the [wiki on GitHub](https://github.com/ClearVolume/ClearVolume/wiki) for detailed information.

## Contact

Feature requests and bug reports can be posted [on GitHub](https://github.com/ClearVolume).
For any further questions please contact any of the authors:
{% include person id='fjug' %}, {% include person id='royerloic' %},
{% include person id='maweigert' %} or {% include person id='skalarproduktraum' %}.

## Publication

{% include citation %}
