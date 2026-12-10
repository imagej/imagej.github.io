---
title: Update Sites
section: Extend:Update Sites
project: /software/imagej2
nav-links: true
nav-title: Overview
---

An **update site** is web space used by the [Updater](/plugins/updater) which enables users to share their macros, scripts and plugins with other researchers. With update sites, you do not need to manually download and install anything; [ImageJ2](/software/imagej2) takes care of it for you.

## Available update sites

{% include notice icon='info' size='large' content='You can browse the [list of available update sites](/list-of-update-sites).' %}

## Following an update site

{% include notice icon="fiji" content='The [Fiji](/software/fiji) distribution of ImageJ2 ships with both the `ImageJ` and `Fiji` sites enabled. You can transform your ImageJ2 installation into a Fiji one simply by enabling the `Fiji` update site.' %}

Out of the box, Fiji has only the core *Fiji-Latest* update site enabled. To enable additional features, choose {% include bc path='Help|Update...'%}, then click the "Manage update sites" button.

For further details, see [Following an update site](/update-sites/following).

## Check if an update site is activated

If you write scripts or plugins that rely on functionality provided by a specific update site, you can use the `UpdateService` to check whether that update site is activated, and print a message if not. For example, in [Jython](/scripting/jython):

```python
#@ UpdateService updateService

if not updateService.getUpdateSite("IJPB-plugins").isActive():
    print("Please activate the IJPB-plugins update site")
```

## Creating your own update site

Anyone can share their extensions ([plugins](/plugins), [scripts](/scripting), etc.) by [creating their own update site](/update-sites/setup). You can use ImageJ2's [hosted update site](/update-sites/setup#creating-a-hosted-update-site) service, or host it on your own server.

## Frequently asked questions

See the [Update site FAQ](/update-sites/faq).
