---
title: Archipelago Plugins
name: Archipelago Plugins
project: /software/fiji
artifact: sc.fiji:Archipelago_Plugins
categories: [Segmentation, Machine Learning]
---

The **Archipelago Plugins** component contains plugins that run on a
computing cluster managed by [Fiji Archipelago](/plugins/fijiarchipelago).

It currently provides
{% include bc path='Plugins | Cluster | Batch | Trainable Segmentation 2D' %},
which applies a classifier created with the
[Trainable Weka Segmentation](/plugins/tws) plugin to the images of the
current (virtual) stack. Each image is split into blocks of a given size
(512 pixels by default) with a given overlap (32 pixels by default), the
blocks are segmented in parallel on the cluster, and the resulting
probability maps are displayed as new stacks.
