---
title: Segment blob in 3D Viewer
name: Segment blob in 3D Viewer
artifact: sc.fiji:3D_Blob_Segmentation
categories: [Segmentation, 3D]
---

Running the plugin {% include bc path='Plugins | Segmentation | Segment blob in 3D Viewer' %} will add capabilities to all existing [3D Viewer](/plugins/3d-viewer) windows. A new 3D Viewer window opens if none are already open.

{% include thumbnail src='/media/blob-segmentation.jpg' title='Segment blob in 3D Viewer: example of resulting mesh (in green) overlaid on the original image volume (the sample file "bat cochlea volume").'%}

# Segmenting a blob

Step 1: add an image volume from {% include bc path='Add | From image' %} in the 3D Viewer window.

Step 2: select the **magic wand** tool.

Step 3: click on a bright place of an image volume.

A results window will open with surface and volume measurements, and the 3d coordinates of the blob.

# Canceling an ongoing segmentation

Push the {% include key key='Esc' %} key. You may have to do so while having the Fiji toolbar window activated.

# Adjusting parameters of the segmentation

Internally, the [Level Sets](/plugins/level-sets) plugin is used. To adjust its many parameters, do a {% include key keys='Shift|Left Click' %} with the magic wand. The dialog will open; it's the same dialog as shown in the [Level Sets](/plugins/level-sets) documentation page.
