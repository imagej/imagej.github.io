---
title: Raspberry Pi
section: Learn:ImageJ Basics:Supported Platforms
---

{% include img src='icons/pi' align='right' class="box" width=150 caption='Learn programming through fun, practical projects!' %}

The {% include wikipedia title='Raspberry Pi' text='Raspberry Pi' %} is an inexpensive single-board computer system which runs {% include wikipedia title='Raspberry Pi OS' text='Raspberry Pi OS' %}, a flavor of Debian [Linux](/platforms/linux). This page provides advice and guidance for running [ImageJ](/software/imagej), [ImageJ2](/software/imagej2), and [Fiji](/software/fiji) on Raspberry Pi systems.

# Installation

{% include aside content='You might notice there is as an `imagej` package available from your package manager. Please be aware that this provides the original [ImageJ](/software/imagej) only, packaged by a third party. You will not have access to any [ImageJ2](/software/imagej2)-specific features such as [parameterized scripts](/scripting/parameters), and you will likely have permissions errors because it is a system-wide ImageJ installation.' %}

The following steps describe how to install Fiji on a Raspberry Pi:

1. Download and extract the [Linux arm64 distribution of Fiji](https://downloads.imagej.net/fiji/latest/fiji-latest-linux-arm64-jdk.zip)
2. Launch Fiji using the executable `fiji-linux-arm64`

# Desktop Icon

The following steps describe how to create a desktop icon to launch Fiji on a Raspberry Pi:

1.  Download the [Fiji icon](/media/icons/fiji.png)
2.  Press {% include key keys='ctrl|alt|t' %} to open the terminal window
3.  Type `nano Fiji.desktop` and press return. This will load Nano which will allow you to create a desktop icon.
4.  Type the following code, replacing `/path/to` with the paths to the `fiji-linux-arm64` file and the Fiji icon:

<!-- -->

    [Desktop Entry]
    Name=Fiji
    Version=1.0
    Comment=Launches Fiji
    Exec=/path/to/fiji-linux-arm64
    Icon=/path/to/48px-Fiji-icon.png
    Terminal=false
    Type=Application
    Categories=Education

1.  Press {% include key keys='ctrl|x' %} and then press {% include key key='Y' %} to exit and save the new desktop icon.
2.  Enter your desired file name, such as `Fiji.desktop` and press return. Once complete, an icon should be visible on the desktop.
3.  Press {% include key keys='ctrl|x' %} to return to the terminal window
4.  In the terminal window, type the following to navigate to the Desktop `cd ~/Desktop`
5.  Then type the following to make the new icon executable `chmod +x Fiji.desktop`

# 3D Visualization

It is supposedly possible to run [Java 3D](/libs/java-3d) on the Pi; see [this StackOverflow thread](http://stackoverflow.com/questions/28529344/how-to-run-java3d-on-rpi-2). However, there have been no official reported successes on ImageJ community channels yet. If you get it working, please edit this section to describe the steps you used!

Even better, if you get [ClearVolume](/plugins/clearvolume) and/or [sciview](/plugins/sciview) working on the Pi, please update this page, and announce it on the [Image.sc Forum](/discuss)!

# Troubleshooting

See the [Troubleshooting](/learn/troubleshooting) page.

# Frequently Asked Questions

See the [Frequently Asked Questions](/learn/faq) page.

# See also

-   Topics tagged [raspberry-pi](https://forum.image.sc/tags/raspberry-pi) on the [Image.sc Forum](/discuss).
-   The [Linux](/platforms/linux) page, for general information about ImageJ on Linux systems.


