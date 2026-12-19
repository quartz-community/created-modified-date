## 1.0.6

### Patch Changes

- 2fbdff7: Builds from a shallow clone warn that git dates are wrong: with depth 1 (Cloudflare Pages, Netlify and others), every page gets the latest commit's date, which also goes into the sitemap and RSS. The warning says how to fetch the full history.

## 1.0.5

### Patch Changes

- 964c33f: fix: a date no source gives is still the build time (RSS, sitemaps and page lists need one), but it is now listed in `file.data.fallbackDates` (for example `["published"]` for a page without `published:`), so Quartz can leave it out of `contentIndex.json` and the page's `article:published_time` instead of presenting the build time as a real date. An invalid frontmatter date (with its warning) no longer blocks the next source: `modified: garbage` falls back to git or the file system, as a missing value does.
- 964c33f: fix: whether git dates are used is decided per note, by the repository that contains it. Before, a content folder outside any git repository turned git off for the whole build, so a folder in it that links to a vault with its own repository got file-system dates. Notes outside every repository now get their dates from the next source in `priority`.

## 1.0.4

### Patch Changes

- d568989: fix: git dates resolve when `content/` (or a folder in it) is a symlink to a vault in another git repository. The file path is resolved with `realpath` and looked up in the repository that contains the real file, instead of being made relative to that repository from the project directory (which pointed back out of it, so every page warned "isn't yet tracked by git" and fell back to filesystem dates).

## 1.0.3

### Patch Changes

- 77682ba: Git dates of notes in folders work on Windows. The note's path was passed to git with Windows separators (`content\notes\a.md`), while git stores `/`-separated paths, so every note outside the top folder could fall back to "isn't yet tracked by git" and got its filesystem date. The path is now always `/`-separated.

## 1.0.2

### Patch Changes

- 6618dd1: Releases are published from GitHub Actions with npm trusted publishing, so each version on npm now carries provenance linking it to the commit and workflow that built it. No changes to the package itself.

## 1.0.1

### Patch Changes

- Widen the `@napi-rs/simple-git` peer range to `^0.1.19 || ^1.0.0`.

  Quartz core now depends on `@napi-rs/simple-git@1.x`, which fell outside the previous
  peer range and caused `npm install`/`npm ci` to fail with ERESOLVE. Widening is additive
  and does not break existing consumers on 0.1.x.

# Changelog

## 1.0.0

### Major Changes

- Stable 1.0 release. All `@quartz-community/*` dependencies now use `^1.0.0` ranges.

  Pre-1.0 caret ranges pinned the minor version (`^0.2.1` means `>=0.2.1 <0.3.0`), so
  published fixes to shared packages could never be resolved by dependents. Moving the
  ecosystem to 1.0 makes caret ranges behave conventionally.

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Initial Quartz community plugin template.
