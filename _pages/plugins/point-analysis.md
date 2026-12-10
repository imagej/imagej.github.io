---
name: Point Analysis
title: Point Analysis
categories: [Analysis]
release-date: "2016-12-29"
dev-status: Unstable
team-founders: 'Simon Klein'
team-maintainers: 'Simon Klein'
update-site: SimonKlein
source-url: https://github.com/kleinsimon/MicroStructureToolBox
---

**Point Analysis** is a plugin for ImageJ to measure domains (e.g. phases) in images using a grid of points. It is now part of the [MicroStructureToolBox](https://github.com/kleinsimon/MicroStructureToolBox), where more information can be found.

For automatic installation in Fiji, add the *SimonKlein* [update site](/update-sites/following).

## Usage

Open one image. Start the plugin via {% include bc path='Plugins | Analyze | Point Analysis (multiple domains)' %} and enter the number of domains you want to measure and the number of points to seed. Optionally, the points can be placed randomly instead of a grid.

You can then try to automatically assign the points by entering a threshold between 0 and 255 and a property to match (H=Hue, S=Saturation, B=Brightness); this may only be useful for two domains. By clicking single points, you can change the assigned domain (left click cycles forward, right click backward). When clicking OK, the number of points for each domain is printed.
