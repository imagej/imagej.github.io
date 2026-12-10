---
title: Video Editing
project: /software/fiji
categories: [Visualization]
artifact: sc.fiji:Video_Editing
---

{% include warning/stub %}

The **Video Editing** plugins help to assemble movies (e.g. for presentations) frame by frame. A video is stored as a folder of TIFF images, one per frame, which is opened as a writable virtual stack: edits are saved to disk directly, so videos can be larger than the available memory.

The commands are found in {% include bc path='Image | Video Editing' %}:

New Video
: Creates a new, empty video of a given width and height in a chosen folder.

Open Video
: Opens a video previously created with *New Video*.

Add Empty Frame, Duplicate Frame, Delete Frame
: Edit the frames of the video.

Insert Stack
: Inserts the frames of another open stack at a given position.

Make Transition
: Inserts a transition (fade, horizontal stripes or vertical stripes) of a given number of frames.

Draw Roi
: Animates the drawing of the current selection's outline, starting at a given frame and drawing a given number of pixels per frame.

Move Roi
: Animates copying or cutting the content of the current selection and moving it by (dx, dy), at a given number of pixels per frame.
