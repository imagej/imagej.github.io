---
title: Helmholtz Analysis
name: Helmholtz Analysis
project: /software/fiji
categories: [Analysis]
artifact: sc.fiji:Helmholtz_Analysis
team-founders: Bob Dougherty
---

This plugin, available via {% include bc path='Analyze | Helmholtz Analysis' %}, allows to analyze local direction and frequency of sinusoidal waves. The output are optionally smoothed *lambda* (inversely proportional to the frequency) and *phi* (direction in degrees).

See also <https://www.optinav.info/Helmholtz_Analysis.htm>.

### Example

With an artificial example input like this:

![Helmholtz input](/media/plugins/helmholtz-input.png)

and parameters like this:

![Helmholtzdialog](/media/plugins/helmholtzdialog.png)

the Helmholtz Analysis plugin produces the local estimates:

<img src="/media/plugins/helmholtzanalysisoutput.png" alt="Helmholtz Analysis output" width="750"/>

and the smoothed versions thereof:

<img src="/media/plugins/helmholtzanalysisaverageoutput.png" alt="Helmholtz Analysis smoothed output" width="750"/>
