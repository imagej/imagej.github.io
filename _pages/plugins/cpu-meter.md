---
title: CPU Meter
name: CPU Meter
project: /software/fiji
artifact: sc.fiji:CPU_Meter
categories: [Utilities]
---

The **CPU Meter** command, available via {% include bc path='Plugins | Utilities | CPU Meter' %},
opens a plot window showing the system load average over time, as reported by the
operating system's `getloadavg` function. The plot is updated every second
(every five seconds on Linux), until the window is closed.
