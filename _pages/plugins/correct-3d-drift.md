---
title: Correct 3D Drift
name: Correct 3D Drift
project: /software/fiji
categories: [Registration]
artifact: sc.fiji:Correct_3D_Drift
---

This Fiji menu command, {% include bc path='Plugins | Registration | Correct 3D drift' %}, is implemented by the script {% include github org='fiji' repo='Correct_3D_Drift' branch='main' path='src/main/resources/scripts/Plugins/Registration/Correct_3D_drift.py' label='Correct_3D_Drift.py' %}.

1.  The script expects the currently open and active image to be a hyperstack (or virtual hyperstack) consisting of 2D or 3D volumes over time. The script registers the time points to each other using the phase correlation implementation of [ImgLib 1](https://imglib2.net/imglib1/).
2.  Once implemented a dialogue box will request the user to select the color channel to use for registration.
3.  If memory is limiting on the system then the user can select to use a virtualstack for the result.
4.  If a virtualstack is selected, a folder to save the aligned stack to needs to be selected.
5.  After some processing (there are progress bars), the resulting, registered volumes are opened. If a virtualstack was selected the registered volume will already be saved in the chosen target folder.

The script was originally written by {% include person id='acardona' %} and [Robert Bryson-Richardson](http://monash.edu/science/about/schools/biological-sciences/staff/bryson-richardson/) while attending the Developmental Imaging EMBO course organized by Gabriel G. Martins.

## Publication

{% include citation doi='10.3791/51086' %}
