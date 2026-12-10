---
title: Block Matching
name: Block Matching
project: /software/fiji
categories: [Registration, Feature Extraction]
artifact: sc.fiji:blockmatching_
---

The **Block Matching** component provides tools based on the block matching
correspondence search that underlies the
[elastic alignment](/plugins/elastic-alignment-and-montage) of image series:

- {% include bc path='Plugins | Feature Extraction | Extract Block Matching Correspondences' %}
  finds corresponding points between a source and a target image by block
  matching, and can export the point correspondences as point selections as
  well as the colorized displacement vectors.
- {% include bc path='Plugins | Registration | Elastic | Test Block Matching Parameters' %}
  helps to choose suitable block matching parameters for elastic alignment.

See also [Feature Extraction](/plugins/feature-extraction).
