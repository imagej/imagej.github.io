---
title: Fuzzy Set Intensity Transformations
name: Fuzzy Set
categories: [Filtering]
team-founders: [Robert Erger, Beverly Baird, Pavan Kumar]
---

# Fuzzy Set Intensity Transformations User Guide

## Introduction

FUZZY SET, the application, has evolved from developing a method to transform images as a class project into creating a "plugin" for Fiji users. We include a brief overview of the development and application for the plugin that we will refer to as just "Fuzzy Set". For those users who might want to explore the theory behind the application, we refer to the text Digital Image Processing, by Rafael Gonzalez. Users must also refer to the Fiji website for using more advanced features of the Fiji application.

We began developing a GUI based java application separate from the Fiji platform, but soon discovered the idea of creating a "plugin" as we explored the powerful features of Fiji. We found that the ability to make changes was efficient and simple. Fiji is an open source application that encourages contributions by its users. Being a java friendly application provided an easy platform for developing and modifying the code.

Our application employs the principle of fuzzy sets to transform pixels with the hope of enhancing an image.  The Fuzzy Set plugin inputs the pixels from an image into an array.  The user provides, through the use of an input window, numbers that correspond to values (except z0) in the following equation.

![Fuzzy set transformation formula](/media/plugins/fuzzysetformula.gif)

All images utilize the gray levels of the image; therefore, limiting the range of output values from "0-255" ("0" corresponds to totally black, likewise "255" corresponds to totally white).

Once the user inputs the values, our application analyzes the output values for every pixel "z0".  Every pixel in the image is transformed pixel by pixel.  The program displays the new modified image in its own window.  Two windows appear that display a histogram for both the original image and the modified image.  The final modified image appears illustrating the transformation as delineated by the user.  The user will be able to transform images into many possible outcomes using the features of the Fuzzy Set plugin.  Hopefully with practice, the user can adapt the application to meet their respective needs or just have fun exploring the concept of using fuzzy sets in image processing.

We would like to take this time to thank our professor, Dr. Nikolay Sirakov.  Dr. Sirakov encouraged us to go beyond the scope of a regular graduate course in image processing.  We cannot express our gratitude for his constant prodding, encouragement and feedback that allowed us to contribute to the outside world of image processor users.

## Software Installation

To use our software to transform images, the user must install the software onto their own device. We assume that our users are experienced computer users and have some familiarity with using a browser software such as Google Chrome to link to the fiji website. We would also like to note that every computer will behave somewhat independently and the use of these instructions must be applied with some flexibility and adaptability. Begin by [downloading and installing Fiji](/downloads).

## Plugin Installation

Once the Fiji application has successfully installed, select {% include bc path='Help | Update...' %}. A window will pop up entitled "ImageJ Updater". Select "Manage update sites" and [add](/update-sites/following#add-update-sites) the unlisted update site `https://sites.imagej.net/Rerger/`. Apply the changes. Finally the Fiji application must be restarted to add the plugin into the user's Fiji application.

## Opening an Image

Launch the Fiji application until the following window appears.

![Fiji application main window](/media/plugins/openinganimage.jpg)

Under File, select Open from the drop-down menu and navigate to a location of an image on your computer that you wish to transform.

## Launching the Plugin

Select the Plugin from the application window. See diagram below.

![Launching the Fuzzy Set plugin from Plugins menu](/media/plugins/launchingplugin.jpg)

![Fuzzy Set plugin in the Plugins menu list](/media/plugins/launchingplugin2.jpg)

A user may now set the appropriate user defined values.

![Fuzzy Set control panel for entering transformation values](/media/plugins/selectvalues.jpg)

The Following Windows will appear after selecting the values from the control panel.

## Histogram Window

Below is an example of a histogram window.

![Histogram window showing pixel distribution of original image](/media/plugins/histogramwindow.jpg)

## Modified Histogram Window

Below is an example of the modified Histogram

![Modified histogram window after fuzzy set transformation](/media/plugins/modifiedhistogramwindow.jpg)

## Modified Image Window

Following is an example of the Modified Image Window (image supplied by author)

![Modified image window showing transformed result](/media/plugins/modifiedwindow.jpg)

## Saving Results

The user of the application can save results using the save as feature under the file option.  The Fiji application provides the options to save the image with a wide choice of extensions.

## Demo

We did many experiments with the application, but to show case one such result, we have included a demo below.

![Demo original image](/media/2.jpg) ![Demo transformed image](/media/plugins/modae.jpg)

![Histogram of image before transformation](/media/plugins/hist2.jpg) Histogram of Image Before Transformation

![Histogram of image after transformation](/media/plugins/histmod.jpg) Histogram of Image After Transformation

## Acknowledgements

![Dr. Nikolay Sirakov](/media/dr.jpg)

We would like to thank our professor [Dr. Nikolay Sirakov](http://faculty.tamuc.edu/nsirakov/), [Texas A&M-Commerce](https://www.etamu.edu/). Under his tutelage and guidance we were able to transform a class project into a shared application for the ImageJ community. Special thanks to [Pavan Kumar](mailto:pavan.kumar.pic@gmail.com), our coding partner, who developed the application for the plugin. In addition, we wish to thank Robert Erger and Beverly Baird, the math team, for assistance in developing the algorithm and providing the documentation.

Contact Person: [Email Robert Erger](mailto:rerger@leomail.tamuc.edu)
