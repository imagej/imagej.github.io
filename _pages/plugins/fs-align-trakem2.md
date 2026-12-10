---
title: FS Align TrakEM2
name: FS Align TrakEM2
project: /software/fiji
categories: [TrakEM2, Registration]
artifact: sc.fiji:FS_Align_TrakEM2
team-founders: '@larrylindsey'
---

The **FS Align TrakEM2** plugin, available via {% include bc path='Plugins | Registration | TrakEM2 Folder Watcher' %},
watches a folder for new image files whose names match a given regular expression,
polling it at a chosen frequency. New images are added to the open [TrakEM2](/plugins/trakem2) project
and aligned using the TrakEM2 alignment parameters. This is useful, for instance,
to align serial sections while they are being acquired.

The plugin requires a TrakEM2 project to be open.
