---
title: Wiki Infrastructure
section: Contribute:Editing the Wiki
nav-links: true
---

This page is for maintainers of the imagej.net site and its search services. To edit pages, see [Editing the Wiki](/editing) instead.

imagej.net is the community wiki for ImageJ, Fiji, and related bioimage tools, built from [imagej/imagej.github.io](https://github.com/imagej/imagej.github.io). It replaced earlier server-side PHP stacks (MediaWiki and Drupal) to reduce security exposure and hosting maintenance.

## Build stack and CI checks

- **Generator:** GitHub Pages with Jekyll, Liquid templates, kramdown, and Rouge syntax highlighting. Search uses Typesense with InstantSearch.js (see [Search services](#search-services)).
- **CI (`.github/workflows/build.yml`):** runs on pushes and pull requests to `main`. It builds with `bundle exec jekyll build`, then runs `_bin/run-all-checks.sh`:
  - `check-page-generation.sh`
  - `check-user-ids.sh`
  - `check-include-usage.sh` and `check-include-help.sh`
  - `check-html-ids.sh`
  - `check-accessibility.sh`
- **Trade-offs:** The live site updates roughly 2 to 10 minutes after a merge. Editing uses Markdown on GitHub rather than a WYSIWYG editor.

## Trusted editors

1. New editors open a pull request. CI catches broken Liquid syntax, invalid IDs, and accessibility problems before merge.
2. After a maintainer merges a legitimate first pull request, they may invite the contributor as a collaborator with write access to `imagej/imagej.github.io` only, not to the `imagej` organization.
3. Git history makes it quick to roll back an accidental edit on `main`.

[imagej/list-of-update-sites](/update-sites/infrastructure#registry-governance-and-ci) uses the same model.

## Sidebars from released POMs

Plugin and library pages declare `artifact: <groupId>:<artifactId>` in their front matter instead of maintaining team tables by hand.

- On page load, client-side JavaScript fetches the **latest released POM** from [maven.scijava.org](https://maven.scijava.org/) to fill in the Vital Statistics and Team sidebar.
- **Gotcha:** Editing `<developers>` or `<contributors>` on `main` does **not** update imagej.net until the component's next release.
- **Known debt:** The sidebar JavaScript still uses legacy Nexus 2 search URL syntax and needs updating.

## Search services

Three different tools are called "search". Knowing which is which avoids editing the wrong repository.

| System | Repository | What it is |
|---|---|---|
| [search.imagej.net](https://search.imagej.net/) | [imagej/search](https://github.com/imagej/search) | Static web portal, served by GitHub Pages, that queries ImageJ and SciJava documentation, GitHub code, and Javadoc. |
| `search.image.sc` | [uw-loci/search-image-sc](https://github.com/uw-loci/search-image-sc) | Typesense backend, hosted by LOCI, that powers the imagej.net search bar. Its results include pages from [scijava.org](https://scijava.org/). |
| In-app search | [scijava/scijava-search](https://github.com/scijava/scijava-search) | SciJava library providing the search bar inside desktop applications such as Fiji. |

### search.image.sc (Typesense)

`assets/js/search.js` in this repository is an InstantSearch.js client configured against the `imagej.net` Typesense collection on `search.image.sc:8108`. Key paths in [uw-loci/search-image-sc](https://github.com/uw-loci/search-image-sc):

- `sources/`: the indexed collections, such as `imagej.net`.
- `clients/`: search-only API keys per collection.
- `client/src/app.js` and `client/rebuild.sh`: build the client search bundle for each entry in `clients/`.
- `server/reindex.sh`: triggers re-indexing on the server.

### search.imagej.net

[imagej/search](https://github.com/imagej/search) is a lightweight static frontend. Change its links, search targets, or styling by pull request to that repository.

## Hosting and monitoring

imagej.net and search.imagej.net are served by GitHub Pages. `sites.imagej.net` and `search.image.sc` are hosted by LOCI. [uw-loci/website-tests](https://github.com/uw-loci/website-tests) runs daily tests against these endpoints, alongside the SciJava services described in the [SciJava hosting overview](https://scijava.org/build/hosting/).
