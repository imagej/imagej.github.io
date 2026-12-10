---
title: ImageJ Server
name: ImageJ Server
categories: [Automation]
artifact: net.imagej:imagej-server
update-site: "Server"
dev-status: Unstable
team-founders: 'ImageJ developers'
team-maintainers: 'ImageJ developers'
---

The ImageJ Server is an extension and [update site](/update-sites) for ImageJ that enables ImageJ to act as a {% include wikipedia title='Representational state transfer' text='RESTful'%} image server.

Client software can:

-   Send images to, and receive images from, the server.
-   Discover and execute ImageJ modules.

## Installation

-   [Enable](/update-sites/following) the Server [update site](/update-sites).
-   Start the server via the {% include bc path='Plugins | Utilities | Start Server'%} command.
-   Or launch Fiji in server mode using the `--server` flag (e.g. `./fiji --server`, adding `--headless` for headless mode).

## Documentation

See the {% include github org='imagej' repo='imagej-server' label='GitHub site' %}.
