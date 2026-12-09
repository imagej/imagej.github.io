---
title: Update Site Infrastructure
section: Extend:Update Sites
project: /software/imagej2
nav-links: true
---

This page is for maintainers of the update site infrastructure. To use or create an update site, see [Update Sites](/update-sites) instead.

ImageJ and Fiji distribute plugins through plain HTTPS file stores, paired with a curated registry in [imagej/list-of-update-sites](https://github.com/imagej/list-of-update-sites). Release JARs come from the Maven repositories described in the [SciJava release lifecycle](https://scijava.org/libraries/lifecycle/).

- Plugin maintainers upload files to an update site, such as one hosted on `sites.imagej.net`, via WebDAV or SSH.
- Contributors add update sites to the registry by pull request against `sites.yml`. CI publishes `sites.xml`.
- The Updater downloads files over HTTPS, and lists available sites from the registry.

## Terms

**Update site**
: A plain HTTPS file store described by a `db.xml.gz` manifest of timestamped files distributed to ImageJ and Fiji installations. Hosted on `sites.imagej.net` or third-party servers, and listed in `imagej/list-of-update-sites`.

**Channel**
: In the next-generation Fiji Updater, a coordinated compatibility edition (`A`, `B`, `C`, ...) of an update site, stored under `sites.imagej.net/<site>/<channel>/db.xml.gz`.

**Update versus upgrade**
: In the next-generation Fiji Updater, *update* fetches newer compatible releases within the active channel. *Upgrade* switches an installation to a newer channel.

## Storage format (`sites.imagej.net`)

- **Manifest (`db.xml.gz`):** Gzipped XML listing `<pluginRecords>` with `<plugin>` entries that track *any* file relative to the Fiji root, not only JARs.
- **Timestamped immutable files:** Uploaded files are stored as `<filename>-<YYYYMMDDHHMMSS>`, with the timestamp appended after `.jar`. Superseded files remain on disk and in `db.xml.gz` as `<previous-version>` entries. `timestamp-obsolete` was added around 2020 to disambiguate reinstated files.
- **Statistics:** Aggregated `stats/` directories are generated periodically from web logs, with counts only (no IP addresses). They are unrelated to Updater metadata.
- **Version-suffix gotcha:** Maven version parsing was added to originally unversioned filenames using regex heuristics, which can still misparse part of an `artifactId` as a version suffix.

## Uploads and operational gotchas

- **Protocols:** Downloads use plain HTTPS. Uploads use Apache `mod_dav` (WebDAV, configured as `webdav:<username>` in {% include bc path="Help | Update..." %} Advanced Mode), SSH/SFTP, or the headless command `fiji --update upload-complete-site <site>`.
- **WebDAV lock:** Uploading locks `db.xml.gz`. If Fiji crashes mid-upload, the lock persists until it expires on the server after roughly 10 minutes. Wait for it to expire rather than clearing it by hand.
- **No blind CI uploads:** Automatically uploading from `main` in CI has broken update sites in the past, including the Fiji site, and was reverted in favor of controlled releases.
- **Hosting versus registry:** Space on `sites.imagej.net` is requested on the [Image.sc Forum](https://forum.image.sc/) and set up manually by maintainers. The Updater reads its list of sites from the registry, not from directory listings, so private sites and third-party mirrors work cleanly.

## Registry governance and CI

The public list of update sites lives in `sites.yml` in [imagej/list-of-update-sites](https://github.com/imagej/list-of-update-sites), with fields `name`, `id`, `url`, `description`, and `maintainers`.

Pull request validation (`check-pr.yml`, running `.github/build.sh`):

1. `yamllint` checks YAML syntax and forbids duplicate keys.
2. A duplicate `id:` check across all entries.
3. A case-insensitive alphabetical sort check on community sites.
4. `generate-legacy-pages.py` renders and validates `sites.xml`, `sites_insecure.xml`, and `sites.html`.
5. Cram tests (`tests/updater-urls.t`) verify live Updater redirects and `imagej.net/api.php` XML responses.

On merge to `main`, `deploy.yml` pushes `index.html`, `sites.yml`, `sites.xml`, and `sites_insecure.xml` to `gh-pages`.

**Trusted editors:** a new contributor's first change comes as a pull request. Once a maintainer merges a legitimate pull request, they may invite the author as a collaborator with write access to this repository only, never to the `imagej` organization.

## Updater modules

The production updater spans four repositories:

- [imagej/imagej-updater](https://github.com/imagej/imagej-updater): headless core and command-line interface.
- [imagej/imagej-ui-swing](https://github.com/imagej/imagej-ui-swing): Swing user interface, including {% include bc path="Help | Update..." %}.
- [imagej/imagej-plugins-uploader-webdav](https://github.com/imagej/imagej-plugins-uploader-webdav) and [imagej/imagej-plugins-uploader-ssh](https://github.com/imagej/imagej-plugins-uploader-ssh): upload protocols.

## Next-generation Fiji Updater

**In progress:** a consolidated, modular Java 11 rewrite in [fiji/fiji-updater](https://github.com/fiji/fiji-updater) (`sc.fiji.updater`) is under development. It has not yet replaced the production updater.

- **Multi-channel update sites:** editions are organized into [channels](#terms), separating in-channel *update* from cross-channel *upgrade*. Fiji Stable (Java 8) will not be retrofitted. Channels start clean at `A`.
- **Maven-native update sites:** `<component>` entries declare Maven coordinates (`groupId:artifactId`), so the updater resolves JARs from Maven repositories instead of tracking individual files.

Detailed design documents live in `fiji/fiji-updater` until the new updater ships.
