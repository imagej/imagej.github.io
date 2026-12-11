---
title: Maven
section: Extend:Development:Tools
---

{% include img src='icons/maven' align='right' width=150 caption='**Apache Maven** is a build automation tool.' %}

[ImageJ](/software/imagej), [ImageJ2](/software/imagej2), [Fiji](/software/fiji), and other [SciJava](/libs/scijava)-based projects use [Maven](https://maven.apache.org/) for their project infrastructure. Why, how a SciJava-based Maven project is laid out, and how to find and add dependencies is documented on scijava.org:

- [Maven](https://scijava.org/build/maven/)
- [Maven repositories](https://scijava.org/build/maven-and-repos/)
- [Parent POMs and the SciJava BOM](https://scijava.org/build/parent-poms/)

To start an ImageJ plugin project, copy an example such as the [ImageJ tutorials](https://github.com/imagej/tutorials) rather than writing a POM from scratch. See also the [Maven FAQ](/develop/maven-faq).

If a dependency you need is itself an ImageJ plugin, consider [contributing it to Fiji](/contribute/fiji): plugins distributed with Fiji are [available as Maven artifacts](/contribute/fiji#maven-artifacts).
