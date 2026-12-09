---
title: How to upload to the core update site
section: Extend:Update Sites
project: /software/fiji
nav-links: true
nav-title: Core Site
---

## Introduction

This tutorial explains how to upload changes to [Fiji](/software/fiji)'s bundled libraries and plugins.

The typical workflow is:

1.  Update {% include github org='fiji' repo='fiji' label='fiji.git' %} to depend on the latest {% include github org='scijava' repo='pom-scijava' label='pom-scijava' %}
2.  Use `mvn -Dscijava.app.directory=$HOME/Desktop/Fiji/` to install into an existing (up-to-date) Fiji installation
3.  NOTE: if there are any version downgrade warnings at this point, this indicates dependency skew. The Fiji `pom.xml` (or more properly, the versions in the pom-scijava parent) should be updated appropriately, restarting from step 1
4.  Upload changes to the Fiji-Latest update site

## Responsibility of uploaders

To facilitate [reproducibility](https://scijava.org/libraries/architecture/#reproducible-builds) and present a unified application to both users and developers, uploaders should strive to keep the core update site synchronized with its corresponding source code.

Because releases are tied to the source code, the order of update should always be:

1.  Source code
2.  Update site

## Configuring the update site

The Fiji-Latest update site uses {% include wikipedia title='WebDAV' %} authentication. To upload something, you will need to:

- [Ask an administrator](https://forum.image.sc/t/requests-for-creating-imagej-update-sites/40051) to grant permission for uploading to `sites.imagej.net/Fiji` (they will create a WebDAV account for you if you don't already have one).

- In the [*Manage update sites* dialog](following#add-update-sites), on the Fiji-Latest update site line, populate the "Host" column with `webdav:YourWebDAVLogin`, where `YourWebDAVLogin` is the name of your WebDAV account. It should look like this:

  {% include img name="Manage Update Sites dialog with credentials" src="update-site-fiji-creds" width="770px" %}

- Close the *Manage update sites* window and proceed to [Upload files to the update site](setup#uploading-files-to-your-update-site).
