# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.0] - 2026-12-04

### Added

- Emojis are wrapped when rich text is rendered: the package overrides Wagtail's
  `wagtailcore/shared/richtext.html`. `sites_conformes_rgaa` must now come before
  `wagtail` in `INSTALLED_APPS`.
- The Wagtail content checker runs every axe rule mapped to an RGAA test (`RGAAv4` tag),
  on top of Wagtail's default rules.
- The content checker flags emojis that screen readers would read out, in plain-text
  titles and labels.

### Changed

- Wagtail 8.1 or later is required.

### Removed

- The `wrap_emojis` management command, the publish hook and the
  `SITES_CONFORMES_RGAA_WRAP_EMOJIS` setting: the stored content is no longer modified.
- `wrap_emojis_in_streamfield_raw_data`, `unwrap_emojis_in_html` and
  `unwrap_emojis_in_streamfield_raw_data`.

## [0.1.0] - 2026-11-20

### Added

- First release as a standalone package. The code comes from the
  [plusfraisautravail](https://github.com/incubateur-ademe/plusfraisautravail) repository.
