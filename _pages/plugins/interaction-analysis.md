---
title: Interaction Analysis
name: MosaicIA - Interaction Analysis
categories: [Particle Analysis, Colocalization]
website: https://sbalzarini-lab.org/
source-url: https://github.com/mosaic-group/MosaicSuite
source-label: on GitHub
dev-status: Active
team-founders: 'MOSAIC Group | https://sbalzarini-lab.org/'
team-maintainers: '@krzysg'
update-site: MOSAIC ToolSuite
---

**Interaction Analysis** is a tool to analyze the spatial distribution of objects in images. It estimates from an observed particle or object distribution what hypothetical interaction between the objects is most likely to have created this distribution. Detection of the objects (particles) can also be directly done in the plugin. It is part of the [MosaicSuite](/plugins/mosaicsuite), which also offers 3D particle tracking, image segmentation, colocalization analysis, and much more, and is available at {% include bc path='Plugins | Mosaic | Interaction Analysis' %}. The best way to install it is to [enable](/update-sites/following) the *MOSAIC ToolSuite* update site. The algorithm is described in Helmuth, Paul, and Sbalzarini (2010[^1]). The tool and its use are described in Shivanandan, Radenovic, and Sbalzarini (2013[^2]).

Documentation is available as [PDF](https://sbalzarini-lab.org/Downloads/IAPManual.pdf).

## References

[^1]: J. A. Helmuth, G. Paul, and I. F. Sbalzarini. [Beyond co-localization: inferring spatial interactions between sub-cellular structures from microscopy images](https://doi.org/10.1186/1471-2105-11-372), BMC Bioinformatics, 11:372, 2010

[^2]: A. Shivanandan, A. Radenovic, and I. F. Sbalzarini. [MosaicIA: an ImageJ/Fiji plugin for spatial pattern and interaction analysis](https://doi.org/10.1186/1471-2105-14-349), BMC Bioinformatics, 14:349, 2013
