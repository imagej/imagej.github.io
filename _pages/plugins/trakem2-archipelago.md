---
title: TrakEM2 Archipelago
name: TrakEM2 Archipelago
project: /software/fiji
categories: [Registration]
artifact: sc.fiji:TrakEM2_Archipelago
---

{% include warning/stub %}

The **TrakEM2 Archipelago** component is a [TrakEM2 plugin](/plugins/trakem2/tplugin) that lets [TrakEM2](/plugins/trakem2) run some of its computations on a computing cluster managed by [Fiji Archipelago](/plugins/fijiarchipelago).

It adds a *Cluster* command to the TrakEM2 display. While a cluster is running, TrakEM2 uses it as its executor service provider; once the cluster stops, TrakEM2 falls back to its default, local executor service.
