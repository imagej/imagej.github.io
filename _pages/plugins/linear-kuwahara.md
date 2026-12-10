---
title: Linear Kuwahara
name: Linear Kuwahara
project: /software/fiji
categories: [Filtering]
artifact: sc.fiji:Linear_Kuwahara
source-url: https://github.com/fiji/Linear_Kuwahara
source-label: on GitHub
team-founders: '@tischi'
team-maintainers: '@ctrueden'
---

This plugin, available at {% include bc path='Process | Filters | Linear Kuwahara' %}, extends the idea of the [original Kuwahara](/plugins/kuwahara-filter) filter from rectangular kernels to (straight) linear ones.

You can specify how large the generated kernels should be, and for how many different angles they are generated. Additionally, you can specify what criterion is used to select the best orientation.

Example:

![Noisy lines](/media/plugins/noisy-lines.png)

With 30 angles at line length 17 with the criterion *Variance*, the filtered image looks like this:

![Noisy lines kuwahara](/media/plugins/noisy-lines-kuwahara.png)

 
