---
name: Replace Red with Magenta
title: Replace Red with Magenta
project: /software/fiji
categories: [Tutorials]
artifact: sc.fiji:Fiji_Plugins
source-url: https://github.com/fiji/Fiji_Plugins/blob/-/src/main/java/fiji/color/Convert_Red_To_Magenta.java
release-date: "2011-06-27"
team-founders: '@dscho'
team-maintainers: "@dscho"
---

This plugin, available via {% include bc path='Image | Color | Replace Red with Magenta' %}, converts all occurrences of red in a red/green image with magenta, effectively replacing it with a magenta/green merge.

Note: the plugin completely ignores the blue channel, and replaces it with a copy of the red channel.

Example:

| Original                   | Converted                                          |
|----------------------------|----------------------------------------------------|
| ![Clown](/media/clown.jpg) | ![Clown magenta](/media/plugins/clown-magenta.jpg) |

## Replace Red with Magenta (system clipboard)

Frequently all you [want](#why) to do is to replace red by magenta in some images in a text document or a presentation. With this function ({% include bc path='Image | Color | Replace Red with Magenta (system clipboard)' %}), you only need to copy the image into the system clipboard in the other program, call this plugin in Fiji, and then you can paste the corrected image in the other program.

## Why?

8% of the male population is red-green blind. If given the task to find two colors maximizing the number of people who cannot see the difference, red and green are a wise choice. Yet, still way too many figures in scientific publications show red/green merges.

At least magenta/green images help this situation. However, [the only thing human eyes can quantify are numbers](/plugins/spirals).

As a demonstration, call Fiji's {% include bc path='File | Open Samples | Spirals'%} and if you see a bright green and a bright yellow in the dominant spirals, you should look closer.

However, in the 21st century, one should always use proper [Colocalization](/imaging/colocalization-analysis) with scatter plots and statistics. It is [too easy not to](/plugins/coloc-2).
